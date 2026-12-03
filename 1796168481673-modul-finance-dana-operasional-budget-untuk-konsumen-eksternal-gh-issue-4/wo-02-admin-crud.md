---
title: 'WO-02: Admin CRUD manual (JWT, guard finance.write)'
description: 'Endpoint admin GET/POST/PATCH/DELETE untuk finance_monthly_summary (upsert per branch_key+period) di plugins/finance, guard JWT admin dengan permission finance.write; CLI console finance summary upsert/list opsional.'
status: pending
created: "2026-12-03"
updated: "2026-12-03"
---
# WO-02: Admin CRUD manual (JWT)

## Tujuan
Input manual data ringkasan bulanan oleh admin — sumber data modul ini (SPEC D-3).

## Working area

| File | Aksi | Catatan |
|---|---|---|
| `plugins/finance/handlers/handlers.go` | baru | CRUD admin di bawah `/api/admin/finance/monthly-summary` (pola `warehouse`). |
| `plugins/finance/services/service.go` | baru | Upsert `(branch_key, period)`, list dengan filter opsional `branch_key`/`period`, validasi format periode & nilai non-negatif. |
| `plugins/finance/cli.go` | baru (opsional) | `finance summary upsert/list` — pola CLI per plugin. |

## Ketentuan

- Guard: JWT admin + permission **`finance.write`** (mutasi) / `finance.read` (list) — sesuai grup scope yang di-seed WO-03. Fail-closed: tanpa permission → 403.
- Semua respons list pakai envelope `{items, total}`.
- Mutasi anak mengembalikan baris tunggal (bukan agregat) — konsistensi konvensi repo (lihat docs/projects.md).
- PATCH/POST upsert: duplikat `(branch_key, period)` menimpa nilai, tidak error.

## Acceptance

- Admin dengan `finance.write` dapat create/update/delete baris; tanpa permission → 403.
- `go build ./...`, `go test ./...` hijau; test service upsert/list tersedia.
