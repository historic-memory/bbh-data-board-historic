---
title: 'WO-02: Admin CRUD manual (JWT, guard finance.write)'
description: 'Service + handler CRUD admin untuk finance_monthly_summary: list (filter branch_key/period, sort period DESC), detail :id, upsert by (branch_key, period), delete; guard RequireWriteAccess finance.write; CLI console finance summary opsional; test upsert & validasi.'
status: complete
created: "2026-12-03"
updated: "2026-12-10"
---
# WO-02: Admin CRUD manual (JWT)

Sumber kebenaran: SPEC §6.3 (rute), §6.4 (payload), §6.5 (error). Prasyarat: WO-01 selesai.

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `plugins/finance/services/service.go` | baru | `Service{db}` dengan metode: `List(branchKey, period string) ([]model.FinanceMonthlySummary, int64, error)`; `Get(id)`; `Upsert(branchKey, period string, expense, collected int64) (row, created bool, err)`; `Delete(id) error`. |
| `plugins/finance/handlers/handlers.go` | baru | `Handler{svc}`: `List`, `Get`, `Upsert`, `Delete` — pola `plugins/warehouse/handlers/handlers.go` termasuk `ListResponse{Items, Total}` lokal + helper `newListResponse`. |
| `plugins/finance/plugin.go` | edit | Isi `RegisterRoutes`: rute **admin-mutation saja dulu** (POST, DELETE, GET `:id`, GET list) memakai guard `RequireWriteAccess`/`RequireReadAccess` — wiring guard didefinisikan di sini, seed scope menyusul WO-03. |
| `plugins/finance/cli.go` | baru (opsional) | `finance summary upsert --branch --period --expense --collected` dan `finance summary list` — pola CLI `warehouse` (`cli.go` + registrasi cobra). Boleh ditunda bila WO melebar; tandai eksplisit di commit message bila ditunda. |

## Ketentuan ketat

- **POST = upsert by `(branch_key, period)`** (SPEC D-3): konflik unique → `UPDATE expense_total, collected_total, updated_at` → 200 + baris; baru → insert → 201 + baris. Klien tidak mengirim `id`.
- Validasi service (sebelum SQL): `branch_key` non-kosong (trim), `period` match regex YYYY-MM, `expense_total`/`collected_total` >= 0 → else **400** pesan field-level (SPEC §6.5).
- List: filter opsional `branch_key`, `period` (exact match, bukan LIKE); sort tetap `period DESC, branch_key ASC`; `total` = count penuh (bukan count halaman); envelope `{items, total}`.
- `id` UUID v7 dibuat aplikasi saat insert (TANPA DEFAULT DB).
- Semua query via gorm, transaksi tunggal per mutasi; mutasi mengembalikan **baris tunggal** (konvensi repo, lihat docs/projects.md).
- Route read `RequireReadAccess(authSvc, "finance.read")`, mutasi `RequireWriteAccess(authSvc, "finance.write")` — ** nama scope sudah final sekarang**; route tetap fail-closed 403 sampai seed WO-03 jalan. `authSvc := authservices.New(p.db)` seperti `warehouse`.

## Dilarang (di luar scope WO ini)

- Seed permission / migrasi `auth` (WO-03).
- Edit `plugins/auth/middleware/**` — guard existing dipakai apa adanya.
- Endpoint tambahan (export, aggregate, summary-kedua) — SPEC §4.
- Pagination kursor/limit-offset — volume kecil, tidak diminta konsumen.

## Acceptance (test wajib)

1. Upsert baru → 201; ulang `(branch_key, period)` sama → 200 dan nilai menimpa (bukan duplikat); `updated_at` berubah.
2. List default sort + filter `branch_key` + filter `period` benar dan `total` akurat.
3. Payload invalid (period `2026-13`, expense negatif, branch kosong) → 400.
4. Tanpa permission `finance.write` → 403 (fail-closed; seed belum ada = semua 403).
5. `go build ./...`, `go test ./...` hijau; satu commit `feat(finance): WO-02 admin CRUD monthly-summary` (tanpa push).
