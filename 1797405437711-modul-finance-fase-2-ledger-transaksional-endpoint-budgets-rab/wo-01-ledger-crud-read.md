---
title: 'WO-01 (fase 2): Ledger finance_ledger_entries — tabel, CRUD admin, read PAT'
description: 'Migrasi versioned finance_ledger_entries; CRUD admin JWT finance.write (POST/PATCH/DELETE); read list+detail JWT atau PAT finance.read (envelope {items,total}, limit/offset, sort date DESC, filter branch_key+direction+range); tests.'
status: complete
created: "2026-12-16"
updated: "2026-12-16"
---
# WO-01: Ledger finance_ledger_entries — tabel, CRUD admin, read

Sumber kebenaran: SPEC fase 2 §2 (data model), §3.1–3.2 (API), Q1–Q4.

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `plugins/finance/migrations/postgres/2026_12_16_*_create_finance_ledger_entries.{up,down}.sql` | baru | DDL tabel + index |
| `plugins/finance/model/models.go` | update | struct `FinanceLedgerEntry` |
| `plugins/finance/services/*` | baru/update | service ledger (validasi, list/filter, CRUD) |
| `plugins/finance/handlers/handlers.go` | update | handler list/detail/create/patch/delete |
| `plugins/finance/plugin.go` | update | registrasi rute `/ledger` |
| test finance | baru | test service + guard PAT/JWT |

## Ketentuan ketat

- DDL sesuai SPEC §2: `id` TEXT PK UUIDv7 **dibuat aplikasi** (tanpa DEFAULT DB); `branch_key` TEXT NOT NULL; `date` DATE NOT NULL; `description` TEXT NOT NULL; `amount` BIGINT NOT NULL CHECK (`amount >= 0`); `direction` TEXT NOT NULL CHECK (`IN`/`OUT`); `sumber` TEXT NULL; `created_at`/`updated_at` TIMESTAMPTZ. Index `(branch_key, date DESC)` dan `(date DESC)`. Tanpa unique constraint.
- Rute: `POST/PATCH/DELETE /api/admin/finance/ledger[/:id]` → JWT-only, guard `RequireWriteAccess finance.write`. `GET /api/admin/finance/ledger` + `GET /:id` → `RequireReadAccess finance.read` (JWT **atau** PAT).
- List: envelope `{items,total}`; query `branch_key`, `direction`, `limit`, `offset`, opsional `from`/`to`; sort default `date DESC`. Validasi: direction invalid → 400; date invalid → 400; limit/offset tidak valid → 400.
- Item shape: `{id, branch_key, date, description, amount, direction, sumber, created_at, updated_at}`.
- Pola salin dari WO-02 fase 1 (monthly-summary) — jangan menciptakan pola baru: middleware `read := middleware.RequireReadAccess(authSvc, "finance.read")` / `write := middleware.RequireWriteAccess(authSvc, "finance.write")` sudah ada di `RegisterRoutes` (`plugin.go` 75–76); daftarkan grup baru `api.Group("/admin/finance/ledger")` (jangan bentrok dengan grup `/admin/finance/monthly-summary`).
- DDL mengikuti gaya migrasi existing (`2026_12_03_130000_create_finance_monthly_summary.up.sql`): komentar header, nama constraint `ck_finance_*`; `down.sql` = DROP TABLE.
- Validasi input (400): `date` format `YYYY-MM-DD`; `direction` hanya `IN`/`OUT`; `branch_key` & `description` non-kosong; `amount` >= 0. List query: `limit` default 50 maks 200, `offset` default 0; `from`/`to` format `YYYY-MM-DD`.
- Envelope list: pakai `model.ListResponse` (`{items,total}`) + helper ala `listResponse` di `handlers.go` (buat helper untuk tipe ledger).

## Dilarang

- Logika derivasi monthly-summary (WO-02), budgets (WO-03), docs/swagger (WO-04).
- Mengubah plugin selain `plugins/finance`.

## Acceptance

- [ ] Migrasi up/down bersih; tabel + index sesuai SPEC §2.
- [ ] List: filter `branch_key`/`direction`/`from`/`to` bekerja; sort `date DESC`; limit/offset; envelope `{items,total}`.
- [ ] Detail 404 bila tidak ada.
- [ ] JWT `finance.write` POST/PATCH/DELETE sukses; PAT ke mutasi → 403.
- [ ] Read via PAT `finance.read` → 200; tanpa scope → 403; tanpa token → 401.
- [ ] Validasi 400 (direction/date/limit invalid).
- [ ] Test lolos; satu commit `feat(finance): WO-01 fase 2 ledger entries CRUD + read` (tanpa push).

## Implementation log (WAJIB diisi selama eksekusi)

> Diisi Dev Agent selama pengerjaan — jangan menunggu selesai. Format bebas: tanggal, langkah, keputusan kecil, hasil test, kendala.

- (belum ada)

### 2026-12-16 — Eksekusi WO-01
- `plugins/finance/migrations/postgres/2026_12_16_100000_create_finance_ledger_entries.up.sql`: DDL `finance_ledger_entries` sesuai SPEC §2 — `id TEXT PK` (tanpa DEFAULT, UUIDv7 app), `date DATE`, `amount BIGINT` + CHECK `ck_finance_ledger_amount_non_negative`, `direction` + CHECK `ck_finance_ledger_direction` (IN/OUT), `sumber TEXT NULL`, index `(branch_key, date DESC)` dan `(date DESC)`; tanpa unique. `down.sql` = DROP TABLE.
- `plugins/finance/model/models.go:59`: tipe `Date` (scan DATE → `YYYY-MM-DD` JSON, `sql.Scanner`/`driver.Valuer`) supaya kontrak field `date` tetap date-only (Q1).
- `plugins/finance/model/models.go:118`: `FinanceLedgerEntry` (shape `{id, branch_key, date, description, amount, direction, sumber, created_at, updated_at}`) + `LedgerListResponse` `{items,total}`.
- `plugins/finance/services/ledger.go:76`: `normalizeLedgerInput` — validasi branch/description non-kosong, date `YYYY-MM-DD`, direction IN/OUT, amount >= 0, sumber blank → NULL (400 field-level).
- `plugins/finance/services/ledger.go:103`: `ListLedger` — filter `branch_key`/`direction`/`from`/`to`, limit default 50 maks 200, offset 0, sort `date DESC, created_at DESC, id DESC`, total seluruh baris cocok; validasi query (direction/date/limit/offset invalid → `ErrInvalid`).
- `plugins/finance/services/ledger.go:173`: `GetLedger` id absen → `ErrNotFound` (404).
- `plugins/finance/services/ledger.go:192`: `CreateLedger` — insert eksplisit id app-generated; belum ada derivasi (WO-02).
- `plugins/finance/services/ledger.go:213`: `UpdateLedger` — patch parsial map, validasi field, `updated_at` di-set eksplisit, id absen → `ErrNotFound`.
- `plugins/finance/services/ledger.go:274`: `DeleteLedger` — `RowsAffected==0` → `ErrNotFound`.
- `plugins/finance/handlers/handlers.go:237`: 5 handler ledger + anotasi swagger; parsing `limit`/`offset` query invalid → 400; envelope list via `ledgerListResponse`.
- `plugins/finance/plugin.go:87`: grup `/admin/finance/ledger` — GET list/detail `RequireReadAccess finance.read` (JWT/PAT), POST/PATCH/DELETE `RequireWriteAccess finance.write` (JWT-only; PAT 403).
- `plugins/finance/services/ledger_db_test.go`: test CRUD/validasi, filter/range/sort/pagination, patch pindah tanggal, JSON date.
- `plugins/finance/ledger_pat_test.go`: test guard route — PAT read 200, scope salah 403, tanpa token 401, PAT mutasi 403, viewer/JWT write, validasi 400, detail 404.
- Migrasi diterapkan di DB dev (`console migrate up --plugin finance`) → `finance applied 2026_12_16_100000_create_finance_ledger_entries`; test `go test ./plugins/finance/...` PASS (semua DB test RUN, tidak skip). Commit kode: `2d744ff`.
