---
title: 'WO-03 (fase 2): Endpoint budgets — RAB projects + ledger IN'
description: 'GET /api/admin/finance/budgets?project_id&branch_key (finance.read JWT/PAT, GET-only): {target_budget, funds_raised, progress, is_active} dari data RAB projects (via service layer) + Σ ledger IN; tests.'
status: complete
created: "2026-12-16"
updated: "2026-12-16"
---
# WO-03: Endpoint budgets — RAB projects + ledger IN

Sumber: SPEC §3.4, D3, Q5–Q9. Prasyarat: WO-01 & WO-02 selesai (tabel ledger + derivasi ada).

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `plugins/finance/services/*`, `handlers/handlers.go`, `plugin.go` | update | service + handler + rute budgets |
| `plugins/projects/**` | **TIDAK diubah** | Pakai API service existing: import `plugins/projects/services`, `New(deps.DB, deps.Store)` lalu `GetProject(id)` → `ProjectDetail` (`Project.Status`, `Progress{Done,Total}`, `RabTotal`) — sudah cukup |
| test finance | baru | test budgets |

## Ketentuan ketat

- `GET /api/admin/finance/budgets?project_id=<id>&branch_key=<key>` — `RequireReadAccess finance.read` (JWT atau PAT), GET-only.
- Response SATU objek: `{target_budget, funds_raised, progress, is_active}`.
  - `target_budget` = `rab_total` project (Σ `project_budget_items.subtotal`).
  - `funds_raised` = Σ ledger IN untuk `branch_key` (0 bila ledger kosong).
  - `progress` = tasks done/total × 100 rounded (0 bila total 0); independen dari raised/target.
  - `is_active` = `project.status` ∈ {`disetujui`, `berjalan`}.
- Akses data projects **via layer service plugin projects** (Q9): pakai `GetProject(id)` existing (`ProjectDetail`: `Progress` done/total + `RabTotal` + `Project.Status`) — jangan join SQL langsung ke tabel projects. `plugins/projects` tidak perlu diubah; bila API-nya kurang → **STOP, laporkan ke Manager**.
- Nilai: `is_active` = `project.status` ∈ {`disetujui`, `berjalan`} (const `ProjectDisetujui`/`ProjectBerjalan`, `plugins/projects/services/status.go`); `progress` = `round(done/total*100)`, 0 bila total 0; `funds_raised` = Σ `amount` ledger IN untuk `branch_key` (tabel finance sendiri).
- `project_id` dan `branch_key` wajib (400 bila kosong); project tidak ditemukan → 404.

## Dilarang

- Mengubah perilaku/endpoint projects existing (penambahan baca additive boleh).
- Mengubah monthly-summary/derivasi (WO-02), ledger CRUD (WO-01), docs (WO-04).

## Acceptance

- [ ] Response shape tepat; nilai sesuai data projects + ledger.
- [ ] `funds_raised` 0 saat ledger kosong; mengikuti ledger IN saat ada.
- [ ] `is_active` true untuk status disetujui/berjalan; false lainnya.
- [ ] PAT read 200; tanpa scope 403; mutasi ditolak 403/405.
- [ ] 404 project tidak ada; 400 param invalid.
- [ ] Test lolos; satu commit `feat(finance): WO-03 fase 2 endpoint budgets` (tanpa push).

## Implementation log (WAJIB diisi selama eksekusi)

> Diisi Dev Agent selama pengerjaan — jangan menunggu selesai. Format bebas: tanggal, langkah, keputusan kecil, hasil test, kendala.

- (belum ada)

### 2026-12-16 — Eksekusi WO-03
- `plugins/finance/services/service.go:45`: `SetProjects` menyuntik `projects/services.Service` ke service finance (Q9 — akses data projects lewat layer service, bukan SQL lintas plugin).
- `plugins/finance/plugin.go:57`: `RegisterServices` membangun `projectsservices.New(deps.DB, deps.Store)` lalu `SetProjects` (plugin projects TIDAK diubah).
- `plugins/finance/services/budget.go:26`: `Budgets(project_id, branch_key)` — `project_id`/`branch_key` kosong → `ErrInvalid` (400); `GetProject` via projects service (not found → `ErrNotFound` 404); `target_budget` = `RabTotal`; `funds_raised` = `COALESCE(SUM(amount),0)` ledger `direction='IN'` untuk branch (0 bila kosong); `progress` = `round(done/total*100)` clamp 0–100 (0 bila total 0); `is_active` = status `disetujui`/`berjalan` (const projects `ProjectDisetujui`/`ProjectBerjalan`).
- `plugins/finance/handlers/handlers.go:397`: handler `Budgets` — response SATU objek `{target_budget, funds_raised, progress, is_active}` + anotasi swagger `GET /api/admin/finance/budgets`.
- `plugins/finance/handlers/handlers.go:413`: `BudgetsMethodNotAllowed` — jawaban **405** untuk non-GET (mutasi ditolak, GET-only).
- `plugins/finance/plugin.go:100`: route `GET /api/admin/finance/budgets` guard `RequireReadAccess finance.read` (JWT atau PAT); method POST/PUT/PATCH/DELETE dijawab 405.
- `plugins/finance/services/budget_db_test.go`: test nilai derived dengan project nyata via service projects (RAB 1.000.000, 1/2 task done → progress 50, ledger IN 300.000 branch uji vs OUT & branch lain tidak ikut, draft → inactive, select quotation → disetujui aktif, berjalan aktif); 400 param, 404 project.
- `plugins/finance/budget_http_test.go`: test PAT read 200 shape 4 field, tanpa scope 403, tanpa token 401, mutasi POST/PUT/PATCH/DELETE 405, 400 param, 404 project.
- Data uji (project + ledger/summary branch uji) dibersihkan via cleanup test. `go test -count=1 ./plugins/finance/...` PASS semua (termasuk test DB).
