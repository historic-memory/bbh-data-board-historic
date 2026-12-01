---
title: 'WO-02: API Backend Plugin projects — CRUD, Transaksi Keputusan, Photos, Swagger'
description: 'Services + handlers + routes plugin projects: CRUD project/task/quotation(+items)/budget-item, select penawaran atomik (partial unique), recalc uang via SQL numerik, transisi status, upload/serve/delete foto via storage.Store, guard projects.read/write, swagger + test. Kontrak API dibekukan di WO ini.'
status: progress
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-02: API Backend Plugin `projects`

## Referensi

- SPEC `spec.md`: D-3 (uang), D-5 (status), D-6 (select atomik), D-7/D-8 (notes & delete), §5.1-5.4 sequence; AC-2..AC-8, AC-10, AC-12.
- Master index `work-order.md`: peta source (envelope `visit/handlers/handlers.go`, sentinel `services/service.go`, upload `ingest`, storage `donisgo/storage/types.go`).

## Kontrak API (BEKU — frontend WO-03/04 menuruti ini)

Group gin: `api.Group("/admin/projects")` di `RegisterRoutes` (prefix `/api` sudah ada → path penuh `/api/admin/projects…`). Guard: read = `RequireReadAccess(authSvc, "projects.read")`, write = `RequireWriteAccess(authSvc, "projects.write")` (pola `plugins/visit/plugin.go:65-70`; `authSvc := authservices.New(p.db)`).

| Method + path (relatif group) | Guard | Payload → Respons |
|---|---|---|
| `GET ""` | read | query `q, category, status, limit(25/200), offset` → `ListResponse{items: ProjectRow[], total}` |
| `POST ""` | write | `CreateProjectInput{title*, category*, scope_type?, target_duration_weeks?, start_date?, target_end_date?, notes?, tasks?[]}` → **201** `ProjectDetail` |
| `GET "/:id"` | read | → `ProjectDetail` agregat |
| `PATCH "/:id"` | write | `PatchProjectInput` (field parsial + `status` tervalidasi transisi) → `ProjectDetail` |
| `DELETE "/:id"` | write | hanya `draft`; selain itu **409** (D-8) + hapus foto (row + objek store) |
| `POST "/:id/tasks"` | write | `{title*, detail?, seq?, target_date?}` → **201** |
| `PATCH "/tasks/:task_id"` | write | `{title?, detail?, seq?, target_date?, status? (todo/berjalan/selesai)}` |
| `DELETE "/tasks/:task_id"` | write | 200/404 |
| `POST "/:id/quotations"` | write | `{vendor_name?, received_date?, notes?, items[]: {name*, qty?, unit?, unit_price*, seq?}}` → **201** quotation+items |
| `PATCH "/quotations/:quotation_id"` | write | `{vendor_name?, received_date?, notes?, items? (full replace)}`; status hanya `masuk↔ditolak` (`dipilih` terkunci) |
| `POST "/quotations/:quotation_id/select"` | write | tx atomik §5.3 → **200** `{quotation, project}` |
| `POST "/:id/budget-items"` | write | `{name*, unit?, volume?, unit_price*, seq?}` → **201** |
| `PATCH "/budget-items/:item_id"` | write | field parsial (recalc subtotal) |
| `DELETE "/budget-items/:item_id"` | write | 200/404 |
| `POST "/photos"` | write | multipart: `file*`, `entity_type* (project/task/quotation)`, `entity_id*`, `caption?` → **201** `ProjectPhoto` (`url` = `/api/admin/projects/photos/:id`) |
| `GET "/photos/:photo_id"` | read | bytes inline: `c.Data(200, contentType, bytes)` (pola `visit/handlers/template.go:29-33`) |
| `DELETE "/photos/:photo_id"` | write | hapus row + `store.Delete` |

`ProjectRow` (list): id, title, category, scope_type, status, target_duration_weeks, start_date, target_end_date, notes, `progress{done,total}`, `rab_total`, `selected_total`, created_at, updated_at.
`ProjectDetail`: `project` + `tasks[]` + `quotations[]` (masing-masing `items[]`) + `budget_items[]` + `photos[]` + `progress` + `rab_total` + `selected_total` + `difference` (RAB − terpilih).

## Aturan Service (WAJIB)

1. **Sentinel & envelope**: salin pola `plugins/visit/services/service.go:17-31` (`ErrNotFound/ErrInvalid/ErrDuplicate`) dan `handlers/errors.go:37-59` (404/400/409/500). Envelope dari `handlers.go:31-44` — salin ke `plugins/projects/handlers/` (JANGAN import paket visit).
2. **Recalc uang via SQL numerik** di dalam transaksi (bukan float Go):
   ```sql
   UPDATE project_quotation_items SET line_total = ROUND(qty*unit_price)::BIGINT WHERE quotation_id = ?;
   UPDATE project_quotations SET total_amount = (SELECT COALESCE(SUM(line_total),0) FROM project_quotation_items WHERE quotation_id = ?) WHERE id = ?;
   -- budget: subtotal = ROUND(volume*unit_price)::BIGINT per item; rab_total = SUM(subtotal)
   ```
   Terapkan setelah create/patch/delete items & budget items.
3. **Transaksi**: closure `db.Transaction(func(tx) error)` (pola `visit.go:190-195`), bukan Begin/Commit manual.
4. **Select penawaran (§5.3)**: satu tx — (a) `UPDATE project_quotations SET status='masuk' WHERE project_id=? AND status='dipilih'`; (b) set target `dipilih`; (c) promote `projects.status 'menunggu_penawaran'→'disetujui'`. Pelanggaran partial unique index → `wrapUnique` → 409 (D-6, AC-5).
5. **Transisi status project** (PATCH `status`; salah → `ErrInvalid` 400):
   `draft → {menunggu_penawaran, dibatalkan}`; `menunggu_penawaran → {disetujui(auto via select), dibatalkan, ditunda}`; `disetujui → {berjalan, ditunda, dibatalkan}`; `berjalan → {selesai, ditunda, dibatalkan}`; `ditunda → {berjalan, dibatalkan}`; `selesai`/`dibatalkan` terminal.
6. **Edit-lock (D-8)**: mutasi tasks/quotations/budget/photos ditolak (`ErrInvalid`) bila project `selesai`/`dibatalkan`; DELETE project hanya `draft` → selain itu **409**.
7. **Photos** (pola `plugins/ingest/handlers/uploads.go:46-100` + `services/uploads.go:149-176`):
   - Validasi ext `.jpg/.jpeg/.png/.webp` (415) + ukuran ≤ 8 MiB via `io.LimitReader(n+1)` (413); `store == nil` → **503** fail-closed.
   - Key objek: `"projects/photos/" + model.NewID() + ext` (nama asli user tidak pernah jadi path).
   - Insert metadata gagal → `_ = store.Delete(ctx, key)`; `entity_id` wajib ada di induknya (cek di service); `created_by` dari admin JWT bila tersedia.
   - GET photo: `store.Get` → `c.Data` inline, `Content-Type` dari ext.
8. **Pagination & filter list**: `queryInt` + `normalizePaging` (25/200); `q` = ILIKE title; sort `updated_at DESC`.
9. **Swagger**: godoc per handler (pola `visitor.go:26-49`), trick blank var untuk model (`handlers.go:15-19`), lalu **`./build.sh`** (WARNING → exit 1 = gagal).
10. **Test**: unit table-driven (transisi status, mapping error) + `*_db_test.go` skip-pattern (`db.GetGormDB`/`HasTable "projects"`): CRUD project, recalc total (AC-4), select double (AC-5), delete non-draft 409 (AC-10), upload photo validasi (AC-8).

## Di Luar Ruang Lingkup (DON'T)

- Frontend apa pun; data awal; CLI console; perubahan guard/auth existing; `RequirePermission` lama.

## Kriteria Penerimaan (subset SPEC)

AC-2 (403 tanpa izin), AC-3 (draft default + validasi enum 400), AC-4 (recalc server-side), AC-5 (double-select tak pernah 2 `dipilih`), AC-6 (RAB + selisih di detail), AC-7 (progress via API), AC-8 (upload/serve foto + tolak non-gambar), AC-10 (409 delete non-draft + cascade + cleanup store), AC-12 (`go build/vet/test` + `./build.sh` lulus).

## Verifikasi

```sh
go build ./... && go vet ./... && go test ./plugins/projects/... && gofmt -l plugins/projects
./build.sh                                   # regen docs/swagger — gagal bila WARNING
# smoke manual (server dev + token admin):
#   POST /api/admin/projects → 201 draft; PATCH status salah → 400;
#   POST quotations (2x) → select A → select B → A otomatis masuk;
#   POST /photos (pdf) → 415; DELETE project berjalan → 409.
```

## Catatan Implementasi (Dev)

Commit kode: `0ba5aa7` (14 file, +3039/−9). Semua lokal, tanpa push.

| Berkas:baris | Yang dilakukan | Kenapa |
|---|---|---|
| `services/service.go:20-41` | Sentinel `ErrNotFound/ErrInvalid/ErrDuplicate/ErrConflict/ErrStorageNotConfigured/ErrUnsupportedMedia/ErrTooLarge` | Pola `visit/services/service.go:17-31` (D-12: salin, jangan import); `ErrConflict` khusus 409 delete non-draft (D-8) + unique violation select (D-6) |
| `services/service.go:63-68` | `New(db, store)`; `db.Session(Logger: Silent)`; `db`/`store` boleh nil | Pola visit:48-60 + `ingest`: store nil = fail-closed, bukan panic (peringatan WO #4) |
| `services/service.go:88-104` | `normalizePaging(25/200)`, `nilIfBlank`, `trimToNil`, `wrapUnique` | Pola `visit/services/visitor.go:41-56`; `wrapUnique` menangkap SQLSTATE 23505 → `ErrDuplicate` 409 |
| `services/status.go:60-95` | Tabel transisi D-5; `menunggu_penawaran→disetujui` **sengaja tidak** didaftarkan | Sesuai WO §Aturan 5: promosi hanya lewat endpoint select (§5.3); mencegah PATCH melompati keputusan |
| `services/status.go:131-145` | `CanTransition` no-op (`from==to`) = true; `isLockedStatus` = selesai/dibatalkan | PATCH tanpa perubahan status bukan error; edit-lock D-8 dipusatkan satu fungsi, dipakai task/quotation/budget/photo |
| `services/project.go:196-226` | `projectSelect` + `projectJoins`: subquery agregat `progress` (COUNT FILTER), `rab_total` (SUM subtotal), `selected_total` (SUM total_amount WHERE status='dipilih') | AC-6/AC-7 satu round-trip; **bug tertangkap test**: `ListProjects` sempat lupa `Joins(projectJoins)` → SQLSTATE 42P01 `missing FROM-clause entry for table "t"`, diperbaiki `project.go:184` |
| `services/project.go:333-341` | Create: `status: ProjectDraft` selalu | AC-3 — klien tidak bisa membuat project langsung `disetujui` |
| `services/project.go:377-421` | Patch: validasi enum + `validateTransition(cur,next)` sebelum menulis | Transisi salah → `ErrInvalid` 400 (bukan 500 dari CHECK DB) |
| `services/project.go:428-473` | Delete: cek status `draft` → selain itu `ErrConflict`; key foto dikumpulkan **sebelum** DELETE; sesudah tx → `deleteStoredObjects` best-effort | AC-10: 409 + cascade FK + cleanup objek; cleanup tidak boleh menggagalkan respons karena baris DB sudah hilang |
| `services/task.go:100-115` | `recomputeQuotationMoney`: `ROUND(qty*unit_price)::BIGINT` lalu `SUM(line_total)` | Aturan WO: recalc uang **SQL numerik di dalam transaksi**, bukan aritmetika float Go (D-3, gotcha `visits:2.5`) |
| `services/task.go:118-124` | `recomputeBudgetItem`: `ROUND(volume*unit_price)::BIGINT` per baris | AC-6 |
| `services/task.go:186-192` | `touchProject` = `UPDATE projects SET updated_at=NOW()` | List diurut `updated_at DESC`; GORM map-update tidak menyentuh `updated_at` (gotcha warehouse WO-03) |
| `services/quotation.go:288-334` | `SelectQuotation` satu `db.Transaction`: (a) reset `dipilih` lama (kecuali target) → `masuk`; (b) target → `dipilih`; (c) project `menunggu_penawaran` → `disetujui` | D-6/AC-5; urutan (a) sebelum (b) penting agar partial unique index tidak pernah melihat dua baris `dipilih` |
| `services/quotation.go:293-298` | `AND id <> ?` pada reset | Memilih ulang penawaran yang sama tidak melepas dirinya sendiri |
| `services/quotation.go:320` | `wrapUnique(res.Error)` pada UPDATE target | Pelanggaran index parsial (race) tetap jadi 409, bukan 500 |
| `services/quotation.go:236-244` | `PatchQuotation`: `dipilih` ditolak & status `dipilih` terkunci | WO kontrak: "status hanya `masuk↔ditolak` (`dipilih` terkunci)" |
| `services/quotation.go:255-270` | `items != nil` → DELETE semua item lalu insert ulang (full replace) sebelum recalc | Kontrak PATCH: `items? (full replace)`; recalc dijalankan **setelah** C/U/D |
| `services/photo.go:51-62` | `ValidatePhotoExt` hanya `.jpg/.jpeg/.png/.webp` → `ErrUnsupportedMedia` 415 | AC-8 |
| `services/photo.go:186-197` | Batas ganda: `in.Size > MaxPhotoBytes` (tolak cepat) + `io.ReadAll(LimitReader(MaxPhotoBytes+1))` (tolak sebenarnya) | WO: `io.LimitReader(8MiB+1)`; cek ukuran deklaratif saja bisa dibohongi klien |
| `services/photo.go:199` | Key objek `projects/photos/<uuid7><ext>` | Nama berkas pengguna tidak pernah menjadi path (path traversal / tabrakan) |
| `services/photo.go:206-209` | Insert metadata gagal → `_ = store.Delete(ctx,key)` | Cegah objek yatim (pola `ingest/services/uploads.go:149-176`) |
| `services/photo.go:110-118` | `ensureEntityExists` + `entityProjectID` sebelum menyimpan | `entity_id` wajib ada di induknya (D-4 polymorphic tanpa FK) **dan** edit-lock D-8 untuk foto task/quotation |
| `services/photo.go:225-236` | `OpenPhoto`: store nil → 503; `store.Get` gagal → 404 (bukan 500) | Foto hilang di storage bukan kesalahan server |
| `services/photo.go:262-281` | `listPhotosForProject`: project + foto task + foto quotation | Detail page butuh galeri gabungan |
| `handlers/handlers.go:20-33` | Blank var untuk 6 model + 5 tipe services | Trick swag (`visit/handlers/handlers.go:15-19`): swag me-resolve tipe **per-file** |
| `handlers/handlers.go:71-95` | `writeError` map 404/400/409/413/415/503/500 | Pola `visit/handlers/errors.go:37-59` + dua status baru (foto) |
| `handlers/photo.go:33-40` | `StoreEnabled()` cek di handler **sebelum** `c.FormFile` | 503 lebih jelas daripada 400 "file hilang" saat storage memang tidak ada |
| `handlers/photo.go:80-88` | GET: `store.Get` → `io.ReadAll` → `c.Data(200, contentType, data)` | `capture UI` butuh bytes inline (pola `visit/handlers/template.go:29-33`) |
| `plugin.go:74-119` | RegisterRoutes: guard `RequireReadAccess/RequireWriteAccess("projects.*")`; 17 route; **`/:id` wildcard didaftarkan TERAKHIR** | D-9 + PAT `stb_` otomatis read-only tanpa kode tambahan; gin 1.9.1 mengizinkan static sibling, tapi urutan eksplisit memudahkan audit kontrak. Diverifikasi: 17 route muncul di log gin |
| `services/status_test.go` | Table-driven transisi (23 kasus) + enum + lock + ext + content-type + parse tanggal | Test unit tanpa DB |
| `services/project_db_test.go:17-27` | Skip-pattern `db.GetGormDB()` error / `HasTable("projects")` false | Pola `visit/services/visit_db_test.go:17-27` — suite hijau di CI tanpa Postgres |
| `services/project_db_test.go:335-377` | `TestSelectQuotationIsExclusive` + `assertSelectedCount` | AC-5 dibuktikan: setelah select B, `COUNT(status='dipilih')=1` dan A kembali `masuk` |

### Bukti verifikasi

```
go build ./... && go vet ./... && gofmt -l plugins/projects   → exit 0, kosong
go test ./plugins/projects/...                                → ok (3 paket, di container: test DB RUN)
./build.sh (container app)                                    → BUILD OK, swagger diperbarui, tanpa WARNING
swagger projects                                              → 11 path / 17 operasi (tepat 17 endpoint kontrak)
                                                              → total repo 155 path / 229 operasi
```

Smoke manual (server dev `:8080`, admin JWT root):

| Skenario | Hasil |
|---|---|
| `POST /api/admin/projects` | **201**, `status=draft`, task awal tersimpan (`progress total=1`) |
| `PATCH {status: selesai}` dari draft | **400** `transisi status "draft" -> "selesai" tidak diizinkan` |
| `PATCH {status: menunggu_penawaran}` | **200** |
| POST 2 penawaran | `total_amount` 750000 (1.5×500000) & 2000000 — dihitung server |
| select A → select B | 200 / 200; state akhir: `A=masuk`, `B=dipilih`, `project=disetujui`, `selected_total=2000000`, `difference=-2000000` (RAB kosong) |
| `POST /photos` file PDF | **415** `tipe berkas tidak didukung` |
| `POST /photos` `entity_id` kosong | **400** `entity_id wajib` |
| `POST /photos` PNG valid | **201**, `url=/api/admin/projects/photos/<id>` |
| `GET /photos/:id` | **200** `image/png` 8 byte (inline) |
| `DELETE /photos/:id` → GET ulang | **200** lalu **404** |
| `DELETE` project `disetujui` | **409** `hanya project berstatus draft yang boleh dihapus` |
| `DELETE` project draft (dengan task) | **200**, task ikut cascade, GET ulang **404** |
| viewer (`projects.read`): GET list / POST create | **200** / **403** `butuh projects.write` (AC-2) |

Data uji dibersihkan (`projects=0`, `project_quotations=0`, `project_tasks=0`, admin uji dihapus).

### Kegagalan suite yang PRE-EXISTING (bukan regresi WO-02)

1. `plugins/pages TestProxyPath` — `/` dilayani homepage statis (`bbe6376`), test masih mengharapkan proxy landing. Tidak menyentuh `plugins/pages`.
2. `plugins/resident TestGenerateResidentCodeSequenceAndGaps` — sisa data dev `residents.resident_code='BBH-26-P-001'`.

### Catatan kontrak untuk WO-03/04

- `POST /{id}/tasks`, `PATCH /tasks/{task_id}`, `POST /{id}/budget-items`, `PATCH /budget-items/{item_id}` mengembalikan **baris tunggal** (`model.ProjectTask` / `model.ProjectBudgetItem`) sesuai kolom "Respons" di tabel kontrak; frontend sebaiknya memuat ulang detail (`GET /{id}`) setelah mutasi agar agregat `progress`/`rab_total` segar.
- `GET /photos/{id}` mengirim bytes inline (bukan JSON) dan **butuh header Bearer** → preview wajib pola axios blob + ObjectURL (peringatan WO #7).
- `difference` = `rab_total − selected_total`; bernilai negatif bila penawaran terpilih melebihi RAB (kasus nyata program air).
