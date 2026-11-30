---
title: 'WO-01: Skema service token (migrasi versioned)'
description: "Migrasi versioned tabel service_tokens + service_token_audit di plugins/auth/migrations/postgres, index token_hash unique & audit, model struct, tanpa CREATE TABLE di kode Go."
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---

# WO-01: Skema Service Token (Migrasi Versioned)

## Referensi

- SPEC: `spec.md` §4 (model data), D-1/D-2/D-13, AC-13
- Pola migrasi: `plugins/auth/migrations/postgres/` (contoh: `create_rbac_tables`, `admins_sso_enrollment`)

## Tugas

1. Migrasi versioned **up + down** di `plugins/auth/migrations/postgres/`:
   - `service_tokens` sesuai SPEC §4 (kolom: `id`, `name` unique, `prefix`, `token_hash` unique, `scopes TEXT[]`, `rate_limit_rpm` default 300, `is_active` default TRUE, `expires_at` nullable, `last_used_at`, `revoked_at`, `created_at`, `updated_at`).
   - `service_token_audit` sesuai SPEC §4 (`token_id`, `token_name`, `request_id`, `method`, `path`, `status_code`, `duration_ms`, `forwarded_to`, `created_at`).
   - Index: `service_token_audit (token_id, created_at DESC)`.
2. Model struct + konstanta status yang dipakai WO berikutnya (guard/CLI) — **tanpa logika bisnis**.
3. `.down.sql` drop keduanya bersih (audit dulu, lalu tokens).

## Batasan

- `CREATE TABLE` **nol** di kode Go — skema hanya lewat migrasi (D-13).
- Plaintext token tidak punya kolom (D-2: hanya `token_hash` + `prefix`).
- Jangan menyentuh tabel `admins`/RBAC yang ada.

## Kriteria Terima

| # | AC |
|---|---|
| 1 | Migrasi up jalan di DB bersih; kedua tabel + index sesuai SPEC §4. |
| 2 | Migrasi down menghapus keduanya bersih tanpa sisa; dijalankan ulang up → idempoten. |
| 3 | `go build` / `go vet` / `go test` lulus. |
| 4 | Tidak ada perubahan pada tabel/route yang ada (diff hanya menambah). |
