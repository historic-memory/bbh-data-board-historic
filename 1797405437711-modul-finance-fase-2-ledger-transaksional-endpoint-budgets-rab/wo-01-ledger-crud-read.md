---
title: 'WO-01 (fase 2): Ledger finance_ledger_entries — tabel, CRUD admin, read PAT'
description: 'Migrasi versioned finance_ledger_entries; CRUD admin JWT finance.write (POST/PATCH/DELETE); read list+detail JWT atau PAT finance.read (envelope {items,total}, limit/offset, sort date DESC, filter branch_key+direction+range); tests.'
status: pending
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
- Pola salin dari WO-02 fase 1 (monthly-summary) — jangan menciptakan pola baru.
- Registrasi rute dicek tidak bentrok dengan rute finance existing.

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
