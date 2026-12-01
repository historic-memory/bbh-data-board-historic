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
