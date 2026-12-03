---
title: 'WO-01: Skema finance_monthly_summary & model'
description: 'Migrasi versioned plugins/finance/migrations/postgres: tabel finance_monthly_summary (branch_key, period YYYY-MM, expense_total bigint, collected_total bigint, unique(branch_key, period)); model Go + serializer JSON; skeleton plugin finance; tanpa CREATE TABLE di kode Go.'
status: pending
created: "2026-12-03"
updated: "2026-12-03"
---
# WO-01: Skema `finance_monthly_summary` & model

## Tujuan
Fondasi modul finance: skeleton plugin `finance` + tabel tunggal + model. Kontrak di SPEC D-1..D-2.

## Working area

| File | Aksi | Catatan |
|---|---|---|
| `plugins/finance/plugin.go` | baru | Skeleton plugin (pola `plugins/warehouse/plugin.go`), route kosong dulu, wiring bootstrap menyusul di WO-02/03. |
| `plugins/finance/migrations/postgres/<ts>_create_finance_monthly_summary.up.sql` | baru | Tabel `finance_monthly_summary`: `id` (uuid pk default gen_random_uuid()), `branch_key text not null`, `period text not null` (CHECK format `YYYY-MM`), `expense_total bigint not null default 0 check >= 0`, `collected_total bigint not null default 0 check >= 0`, `unique(branch_key, period)`. |
| `plugins/finance/migrations/postgres/<ts>_create_finance_monthly_summary.down.sql` | baru | Drop tabel. |
| `plugins/finance/model/models.go` | baru | Struct `FinanceMonthlySummary` + tag `db`/`json` (json: `branch_key`, `period`, `expense_total`, `collected_total`). |

## Ketentuan

- **Tanpa** `CREATE TABLE` di kode Go — migrasi versioned saja (aturan repo).
- `period` disimpan sebagai `text` `YYYY-MM` (bukan date) agar kontrak JSON langsung 1:1 dengan konsumen.
- Nilai uang `bigint` IDR integer tanpa desimal (SPEC D-6).
- `branch_key` bukan FK (SPEC D-7).
- Skeleton plugin **belum** terdaftar di bootstrap bila menyebabkan route konflik; daftarkan minimal agar build hijau.

## Acceptance

- Migrasi up/down jalan bersih di Postgres lokal.
- Unique constraint menolak duplikat `(branch_key, period)`.
- `go build ./...` dan `go test ./...` hijau.
