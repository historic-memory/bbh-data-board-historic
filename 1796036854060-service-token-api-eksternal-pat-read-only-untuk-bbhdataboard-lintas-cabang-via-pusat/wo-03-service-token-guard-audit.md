---
title: 'WO-03: Guard API PAT + audit + forwarding lintas cabang'
description: "Middleware Bearer PAT: verifikasi hash, cek is_active/revoked/expired, resolve scope per request tanpa cache, semantik 401/403, audit service_token_audit tanpa body/token, forwarding X-Branch-Endpoint memakai kredensial endpoint terdaftar, anti-loop tetap."
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---

# WO-03: Guard API PAT + Audit + Forwarding Lintas Cabang

## Referensi

- SPEC: `spec.md` D-5/D-6/D-7/D-14, §5 AC-3/4/5/8/10/11/12; §3 WO-03
- Plugin `federation` (proxy `X-Branch-Endpoint`, anti-loop `X-Forwarded-Instance`, kredensial endpoint terdaftar)

## Tugas

1. **Middleware guard PAT** (`plugins/auth`):
   - Baca `Authorization: Bearer stb_…`; token bukan format PAT → biarkan guard admin bekerja (pemisahan jalur D-14, tidak saling menerima).
   - Verifikasi SHA-256 hash (constant-time), lalu cek berurutan: `is_active`, `revoked_at`, `expires_at` → gagal mana pun → **401**.
   - Resolve scope per request dari DB by `token_hash` (indexed), **tanpa cache** (D-5); update `last_used_at`.
   - Cek permission route (kunci guard `RequirePermission` yang sudah ada) → scope kurang → **403** dengan pesan jelas.
   - Token salah format/tidak dikenal → **401**, tanpa membuka informasi internal (AC-10).
2. **Audit**: setiap request PAT (sukses maupun gagal) tercatat di `service_token_audit`: request_id, method, path, status, durasi, `forwarded_to`; **tanpa body maupun token** (D-14).
3. **Forwarding lintas cabang**: request PAT dengan `X-Branch-Endpoint: <key>` → proxy federasi memanggil cabang memakai **kredensial endpoint terdaftar** (`endpoints.token_enc`); PAT tidak pernah ada di request keluar (D-7); anti-loop `X-Forwarded-Instance` tetap ditolak.
4. **Jalur PAT hanya untuk route read ber-scope**: guard menolak PAT pada route admin (`/api/admin/...`) dan route tulis — kegagalan selalu 403.

## Batasan

- Jangan mengubah perilaku guard admin JWT/SSO yang ada (AC-14 regresi).
- Jangan meneruskan PAT ke cabang dalam bentuk apa pun (header, query, body).
- Audit tidak pernah menyimpan token/body (AC-8).

## Kriteria Terima

| # | AC |
|---|---|
| 1 | AC-3: request Bearer PAT ber-scope → 200; mengubah scopes langsung mengubah akses tanpa terbit token baru (bukti resolve per request). |
| 2 | AC-4: scope kurang → 403 dengan pesan jelas. |
| 3 | AC-5: `revoke` → request berikutnya 401 seketika. |
| 4 | AC-8: audit terisi untuk sukses & gagal; grep log nol kebocoran token. |
| 5 | AC-10: token rusak/tidak dikenal → 401 (bukan 500). |
| 6 | AC-11: forwarding ke cabang memakai kredensial endpoint terdaftar; PAT tidak muncul di request keluar (dibuktikan via log/audit). |
| 7 | AC-12: request dengan `X-Forwarded-Instance` ditolak. |
| 8 | AC-14: regresi login admin, guard RBAC, portal token: perilaku tetap sama; PAT ditolak di jalur admin, JWT admin ditolak di jalur PAT. |
| 9 | `go build` / `go vet` / `go test` / `gofmt` lulus. |
