---
title: 'WO-01: Skema finance_monthly_summary & model'
description: 'Skeleton plugin plugins/finance + migrasi versioned finance_monthly_summary (id UUIDv7 app-gen, branch_key, period YYYY-MM dengan CHECK format, expense/collected BIGINT >= 0, unique(branch_key, period)) + model Go ListResponse; registrasi bootstrap; tanpa CREATE TABLE di kode Go.'
status: pending
created: "2026-12-03"
updated: "2026-12-03"
---
# WO-01: Skema `finance_monthly_summary` & model

Sumber kebenaran: SPEC §6.1–6.2 (DDL & struct di SPEC — **salin apa adanya, jangan improvasi**).

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `plugins/finance/plugin.go` | baru | Skeleton persis pola `plugins/warehouse/plugin.go`: struct `Plugin{db, svc, h}` (svc/h dulu `nil`-safe), `ID() = "finance"`, `RegisterServices`, `RegisterMiddleware` → `nil`, `RegisterRoutes` → stub kosong (diisi WO-02/03). Komentar header: "Package finance implements the operational-funds monthly summary module, per SPEC topic 1796168481673." |
| `plugins/finance/migrations/postgres/2026_12_03_130000_create_finance_monthly_summary.up.sql` | baru | DDL persis SPEC §6.1 (termasuk constraint format periode, unique index, index `branch_key`). |
| `plugins/finance/migrations/postgres/2026_12_03_130000_create_finance_monthly_summary.down.sql` | baru | `DROP TABLE IF EXISTS finance_monthly_summary;` (+ drop index implisit). |
| `plugins/finance/model/models.go` | baru | Struct `FinanceMonthlySummary` + `ListResponse` persis SPEC §6.2. |
| Bootstrap/registrasi plugin | edit minimal | Daftarkan plugin `finance` di tempat plugin lain didaftarkan (cari `warehouse.New()` di kode bootstrap, tirukan barisnya). Tidak ada perubahan lain. |

## Ketentuan ketat

- PK `id` = **TEXT UUID v7 yang dibuat aplikasi, TANPA DEFAULT DB** (konvensi repo; lihat komentar migrasi `wh_core_tables`).
- `period` TEXT dengan CHECK regex `^[0-9]{4}-(0[1-9]|1[0-2])$` — bukan tipe date (kontrak JSON 1:1).
- Tabel ini **berbeda sadar** dari konvensi `warehouse`: membawa `branch_key` eksplisit karena diinput terpusat per cabang (SPEC D-7). JANGAN menghapus kolom itu demi "konsistensi konvensi".
- **Tanpa** seed data, **tanpa** tabel kedua, **tanpa** kolom ekstra (no `note`, no `category`, no `direction`).
- `go build ./...`, `go test ./...` hijau sebelum commit.

## Dilarang (di luar scope WO ini)

- Membuat handler/route/CLI apapun (WO-02/03).
- Menyentuh `plugins/auth/**`, `plugins/warehouse/**`, atau file bootstrap di luar baris registrasi.
- Menambah test table-driven besar — cukup test unik constraint + format periode via migrasi di DB lokal.

## Acceptance

1. Migrasi up → tabel terbentuk; down → terhapus; up/down/up bersih di Postgres lokal.
2. Insert `(jogja, 2026-11)` dua kali → error unique; insert `2026-13` → error CHECK; insert nilai negatif → error CHECK.
3. Build + test hijau; satu commit `feat(finance): WO-01 skeleton plugin + migrasi finance_monthly_summary` (tanpa push).
