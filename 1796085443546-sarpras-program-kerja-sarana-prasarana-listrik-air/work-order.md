---
title: 'Work Order (Master Index): Projects — Program Kerja Sarana & Prasarana'
description: 'Master index 5 WO plugin projects (issue feature Program Kerja Sarpras): WO-01 skema+model+permission+registrasi, WO-02 API backend CRUD+transaksi+photos+swagger, WO-03 frontend list+detail, WO-04 frontend form+alur keputusan, WO-05 data awal+polish. Memuat peta source file:line untuk Dev Agent.'
status: complete
created: "2026-12-01"
updated: "2026-12-01"
---
# Work Order (Master Index): Projects — Program Kerja Sarana & Prasarana

## Referensi

- SPEC: `spec.md` di topic ini (D-1..D-13, AC-1..AC-13, ERD §3, DDL §4, sequence §5) — **sumber kebenaran kontrak & keputusan**.
- SPEC terkait: Service Token PAT (`1796036854060`) — guard `RequireReadAccess/RequireWriteAccess` otomatis membuka jalur PAT read-only; SPEC Federasi (`1793013271539`) — dasar tanpa `branch_id`.

## Daftar WO & urutan eksekusi

| WO | File | Isi ringkas | Dependen |
|---|---|---|---|
| WO-01 | `wo-01-skema-model.md` | Migrasi 6 tabel + seed permission + model gorm + skeleton plugin + registrasi entrypoint | — |
| WO-02 | `wo-02-api-backend.md` | Services + handlers + routes + guard + photos (storage) + swagger + test | WO-01 |
| WO-03 | `wo-03-frontend-list-detail.md` | Route + menu + `api/projects.ts` (semua fungsi) + list page + detail page read-only | WO-02 |
| WO-04 | `wo-04-frontend-form-flow.md` | Dialog form + task + penawaran + select/reject + RAB + upload foto + lightbox + transisi status | WO-03 |
| WO-05 | `wo-05-data-awal-polish.md` | Input data awal 2 program (listrik & air) + smoke test + docs | WO-04 |

Aturan eksekusi: **satu WO per putaran dev**, jangan mencampur scope antar-WO. Kontrak API dibekukan di WO-02 — WO-03/04 hanya konsumen; perubahan kontrak = balik ke Manager (revisi SPEC dulu).

## Peta Source (Working Area Dev Agent)

Kerjakan di pohon utama repo `bbh-data-board`. Framework = **`github.com/rolldone/donisgo v0.2.0`**.

> ⚠️ `DONISGO.md` **usang** untuk detail interface — sumber kebenaran: module cache `/home/donny/go/pkg/mod/github.com/rolldone/donisgo@v0.2.0/`.

### Backend

| Area | Lokasi | Acuan untuk |
|---|---|---|
| Interface plugin | `donisgo@v0.2.0/plugins/types.go:31-38` — `Plugin{ID, RegisterServices(ServiceDeps{DB,Store}), RegisterMiddleware, RegisterRoutes(*gin.Engine, admin, api *gin.RouterGroup), Seed, ConsoleCommands}` | Skeleton plugin (WO-01) |
| Wiring plugin | `plugins/visit/plugin.go:26-70` — struct `{db, svc, h}`; `services.New(deps.DB)`; `authSvc := authservices.New(p.db)`; guard di :68-70 | Pola wiring (WO-01/02) |
| Guard | `plugins/auth/middleware/service_token.go:83-123` — `RequireReadAccess(svc, perm)` / `RequireWriteAccess(svc, perm)` (PAT write → 403 otomatis) | Routes (WO-02) |
| Model | `plugins/visit/model/models.go:14-25` — plain struct, tag `column:`, nullable = pointer, `TableName()`; `plugins/visit/model/id.go:8-12` — `NewID()` UUID v7 | Model projects (WO-01) |
| Migrasi | `plugins/visit/migrations/postgres/` — penamaan `2026_11_21_110000_create_visit_visitor_merges.{up,down}.sql` | WO-01 |
| Seed permission | `plugins/auth/migrations/postgres/2026_11_03_100100_add_visit_permissions.up.sql:8-28` — INSERT `permissions` ON CONFLICT + `group_permissions` untuk group `admin` (read+write) & `viewer` (read) | WO-01 |
| Envelope handler | `plugins/visit/handlers/handlers.go:31-44` — `ListResponse{items,total}` (items never null), `ErrorResponse{error}`, `MessageResponse`; trick blank var swagger di :15-19 | WO-02 |
| Error→HTTP | `plugins/visit/handlers/errors.go:37-59` — `errors.Is` sentinel: 404/409/400, default 500 | WO-02 |
| Handler CRUD | `plugins/visit/handlers/visitor.go:26-92` — list + create + `queryInt` (:18-24) | WO-02 |
| Service | `plugins/visit/services/service.go:17-31` sentinel; :48-69 `New` (silent logger); `visit.go:77-128` list builder; `:190-195` **`db.Transaction(func(tx))`**; `:103-116` `wrapUnique` (23505→ErrDuplicate) | WO-02 |
| Pagination | `services/visitor.go:41-56` — `normalizePaging` (default 25, max 200) | WO-02 |
| Upload multipart | `plugins/ingest/handlers/uploads.go:46-100` — `c.FormFile` → `io.LimitReader(max+1)` → 415/413/503 fail-closed; `plugins/ingest/services/uploads.go:149-176` — key acak, cleanup `store.Delete` bila insert gagal; `plugins/ingest/plugin.go:51-57` — `deps.Store` boleh nil | Photos (WO-02) |
| Storage interface | `donisgo@v0.2.0/storage/types.go:16-41` — `Put/Get/Delete/Stat/List/PublicURL` | WO-02 |
| Serve bytes | `plugins/visit/handlers/template.go:29-33` — `c.Header` + `c.Data` | GET photo (WO-02) |
| Entrypoint | `cmd/server/main.go:56-73` (visitplugin di :70; **`pagesplugin.New()` wajib TERAKHIR**, komentar :61-67); `cmd/console/main.go:32` — `RegisterAdditionalPlugins([...])` | Registrasi (WO-01) |
| Test | `plugins/visit/services/phone_test.go` (table-driven murni); `visit_db_test.go:17-27` — `newTestService` skip bila `db.GetGormDB()` error / `HasTable` false | WO-01/02 |

### Frontend (`sub_app/webapp`)

| Area | Lokasi | Acuan untuk |
|---|---|---|
| Route | `src/App.tsx:29-34` import statis, `:109-117` route `/visits*` — **statis sebelum `/:id`**; guard di layout (`RequireAuth` > `AdminLayout`), permission per halaman via `PermissionGate` | Routes `/projects*` (WO-03) |
| Menu | `src/navigation/menu.ts:36-53` tipe `NavItem/NavGroup`, `:62-137` `NAV_GROUPS` (tambah group baru; contoh `kunjungan` :99-107), icon lucide-react | Group "Program Kerja" (WO-03) |
| API client | `src/api/client.ts` — axios; `/api/admin/...` → `apiLocal` + `Bearer`; error 401 handler; `src/api/visit.ts:13` kontrak `{items,total}`, `:83-98` tipe, `:120-156` list/CRUD PATCH parsial | `api/projects.ts` (WO-03) |
| List page | `src/pages/admin/visits/VisitListPage.tsx` — :7-23 Table primitives, :45-59 state, :79-103 load `useCallback`, :203-229 Alert/skeleton/empty, :257-263 `Pagination`; `components/ui/Table.tsx` | List projects (WO-03) |
| Form modal | `src/pages/admin/facilities/FacilityFormModal.tsx:21-34,49-87,89-126` — state manual (bukan react-hook-form), `Modal`+`Field`+`Input`/`Select`+`Alert`, `toast.push`, `statusOf` 409/400 | Dialog (WO-04) |
| Upload FormData | `src/api/ingest.ts:331-347` — **header `multipart/form-data` wajib eksplisit** (jebakan boundary); `pages/admin/ingest/IngestUploadPanel.tsx:26-41,184-190` — `validateFile` + hidden input + ref | Upload foto (WO-04) |
| Formatter | `src/lib/format.ts:8-38` (`formatDate` UTC, `orDash`); `src/lib/hshFields.ts:66-79` (`formatRupiah`, `formatQty`) | Uang & tanggal (WO-03/04) |
| Badge | `src/components/ui/Badge.tsx:4-13` TONES; pola per-domain `src/lib/visitFields.ts:33-42` + `pages/admin/visits/shared.tsx:38-41` | `lib/projectFields.ts` + shared badge (WO-03) |
| Detail page | `src/pages/admin/visits/VisitDetailPage.tsx:225-277` — **Card ber-stack** (repo TIDAK punya primitif Tabs) | Detail projects (WO-03) |
| Error API | `src/lib/apiError.ts` — `errorMessage`, `statusOf`, `toApiFailure` | Semua halaman (WO-03/04) |

### Peringatan

1. **ID = `TEXT` UUID v7 dibuat aplikasi** (`model.NewID()`); DB tidak auto-generate; `created_by` TEXT tanpa FK lintas-plugin (D-13, merevisi draf BIGSERIAL).
2. **Tanpa `Begin/Commit` manual** — pakai closure `db.Transaction` (pola `visit.go:190-195`).
3. **`pagesplugin.New()` tetap TERAKHIR** di kedua entrypoint (memegang `NoRoute`).
4. **`deps.Store` boleh nil** → endpoint foto fail-closed **503**, bukan panic.
5. Recalc uang (`line_total`/`subtotal`/`total_amount`) via **SQL numerik** (`ROUND(qty*unit_price)::BIGINT`) di dalam transaksi — bukan aritmetika float di Go.
6. Jalur PAT (`stb_...`) otomatis read-only lewat `RequireWriteAccess` — tanpa kode tambahan.
7. `<img src>` tidak membawa header Bearer → preview foto wajib pola **axios blob + ObjectURL** (lihat WO-03), bukan URL langsung.
8. Abaikan `.kilo/worktrees/` lama; grep di pohon utama saja.
9. `lucide-react` ada di node_modules tapi belum eksplisit di `package.json` — bila build gagal, tambahkan dependency-nya.
10. **Sesi dev paralel di working tree yang sama: JANGAN `git commit -a`** — commit dengan daftar file eksplisit (`git add <paths> && git commit`). Kecelakaan nyata 2026-12-01: perubahan WO-03 (`App.tsx` + `menu.ts`) tersapu ke commit `b1e7f4e` (refactor visit). Konten benar, label commit menyesatkan — sengaja TIDAK di-rewrite (risiko rebase dengan sesi paralel > manfaat).
11. **Menambah log implementasi ke file WO: JANGAN menimpa seluruh file.** Frontmatter Historic (`---` YAML di atas) adalah identitas file terkelola — WAJIB dipertahankan. Selalu tambahkan bagian baru (`## Catatan Implementasi (Dev)`) di akhir isi, bukan menulis ulang dari nol. Kecelakaan nyata 2026-12-01: `wo-03-frontend-list-detail.md` tertimpa log saja (frontmatter + isi hilang) — dipulihkan dari snapshot internal git Historic (`7b709d0`).

### Perintah verifikasi (setiap WO)

```sh
# backend
go build ./... && go vet ./... && go test ./... && gofmt -l plugins/projects cmd
# bila route/handler berubah (swagger, WARNING → exit 1):
./build.sh
# frontend
cd sub_app/webapp && npm run build
```

## Prinsip

1. Uang = `BIGINT` Rupiah bulat; semua recalc di server (D-3, AC-4/6/11).
2. Tepat satu penawaran `dipilih` per project — transaksi atomik + partial unique index (D-6, AC-5).
3. Hapus project hanya `draft` (409 selain itu); foto ikut dibersihkan dari store (D-8, AC-10).
4. Semua route read di-guard `projects.read`, tulis `projects.write` (D-9, AC-2).
5. Envelope respons & sentinel error konsisten dengan plugin `visit` — jangan import paket visit; salin polanya.
6. Notes/eksklusi selalu tampil di UI (D-7, AC-9).
