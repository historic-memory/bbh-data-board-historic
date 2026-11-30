---
title: 'WO-03: Guard API PAT + audit + forwarding lintas cabang'
description: "File baru plugins/auth/middleware/service_token.go: RequireServiceToken + dispatcher RequireReadAccess (pilih jalur PAT/JWT by bentuk token, tanpa saling menerima); chain read-only 6 domain diganti; 401/403 semantik; audit tanpa body/token; last_used_at; forwarding X-Branch-Endpoint via kredensial endpoint terdaftar + strip Authorization outbound."
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---

# WO-03: Guard API PAT + Audit + Forwarding Lintas Cabang

## Referensi

- SPEC: `spec.md` D-5/D-6/D-7/D-14, §5 AC-3/4/5/8/10/11/12
- Peta source: `work-order.md` §"Peta Source"
- Guard lama (JANGAN diubah semantiknya): `plugins/auth/middleware/middleware.go` — `RequirePermission` (:68)
- Contoh route read: `plugins/dashboard/plugin.go:51-64`
- Proxy federasi: `plugins/federation/proxy.go` (:161-205 strip + swap kredensial)

## File yang dibuat/diubah

| File | Aksi |
|---|---|
| `plugins/auth/middleware/service_token.go` | **Baru** — `RequireServiceToken(svc, perm)` + `RequireReadAccess(authSvc, tokSvc, perm)` |
| Route read-only 6 domain (`plugins/dashboard/plugin.go`, `plugins/resident/…`, `visit`, `hsh`, `sec`, `warehouse`) | Ganti chain guard read-only: `RequirePermission` → `RequireReadAccess` (pola sama seperti `dashboard/plugin.go:62-64`) |
| `plugins/federation/proxy.go` | Verifikasi/patch strip header outbound (lihat §Forwarding) |
| `plugins/auth/middleware/service_token_test.go` | **Baru** — unit test guard |

## Perilaku guard (middleware/service_token.go)

1. **Dispatcher `RequireReadAccess`** — satu chain untuk route read:
   - Token berawalan `stb_` → jalur PAT (`RequireServiceToken`).
   - Selain itu → jalur JWT (`RequirePermission` yang sudah ada).
   - Kedua jalur **tidak saling menerima** (D-14): PAT tidak pernah diproses sebagai sesi admin, JWT tidak pernah diproses sebagai PAT. Dispatcer hanya memilih jalur; tidak ada fallback.
2. **Jalur PAT** (urutan cek):
   - Parse `Authorization: Bearer stb_…`; format salah → **401** (AC-10, bukan 500).
   - Hash SHA-256 → lookup by `token_hash` (indexed) → tidak ada → **401**.
   - Cek berurutan: `is_active=false`, `revoked_at` terisi, `expires_at` lewat → **401**.
   - Resolve `scopes` per request dari DB — **tanpa cache** (D-5); update `last_used_at` (throttle tulis ≤ 1×/menit per token boleh).
   - Route butuh permission `X` → `X ∉ scopes` → **403** dengan pesan jelas (AC-4).
   - Route di `/api/admin/...` atau method non-GET → PAT **selalu 403** (jalur PAT hanya read).
3. **Audit** (D-14): setiap request PAT (sukses/gagal) insert `service_token_audit` — request_id, method, path, status, durasi, `forwarded_to`; **tanpa body maupun token**. Gagal DB audit tidak boleh mengubah status response audit-nya sendiri (log + lanjut).

## Forwarding lintas cabang (D-7)

- `X-Branch-Endpoint: <key>` pada request PAT diproses proxy federasi seperti biasa — guard PAT terjadi **sebelum** forwarding; `forwarded_to` diisi di audit.
- **Di `proxy.go` wajib terverifikasi/patch:**
  1. Loop strip (:161) harus menghapus `Authorization` inbound — outbound di-set ulang dari `HeaderPortalToken` atau kredensial endpoint (`ep.TokenEnc` via `secrets.DecryptBlob`).
  2. PAT (`stb_…`) **tidak boleh** diperlakukan sebagai portal token — `stb_` tidak sama dengan `X-Portal-Token`.
  3. Bila `ep.AuthKind == none` → **hapus** header `Authorization` outbound sepenuhnya (uji eksplisit: cabang tidak melihat PAT).
- Anti-loop `X-Forwarded-Instance` tetap berlaku apa adanya (AC-12).

## Batasan

- Jangan mengubah perilaku guard admin JWT/SSO yang ada (regresi = AC-14).
- Jangan meneruskan PAT ke cabang dalam bentuk apa pun (header/query/body).
- Audit tidak pernah menyimpan token/body (AC-8).

## Kriteria Terima

| # | AC |
|---|---|
| 1 | AC-3: request Bearer PAT ber-scope → 200; ubah `scopes` langsung mengubah akses tanpa terbit token baru (bukti resolve per request). |
| 2 | AC-4: scope kurang → 403 dengan pesan jelas. |
| 3 | AC-5: `auth token revoke` → request berikutnya 401 seketika. |
| 4 | AC-8: audit terisi untuk sukses & gagal; grep log = 0 token/body. |
| 5 | AC-10: token rusak/tidak dikenal → 401 (bukan 500). |
| 6 | PAT pada `/api/admin/...` atau method POST/PUT/DELETE → 403. |
| 7 | AC-11: forwarding memakai kredensial endpoint terdaftar; PAT tidak muncul di request keluar (uji: `ep.AuthKind=none` → tanpa Authorization; `bearer` → kredensial endpoint). |
| 8 | AC-12: request dengan `X-Forwarded-Instance` ditolak. |
| 9 | AC-14: regresi login admin, guard RBAC, portal token tetap sama; JWT admin ditolak di jalur PAT dan PAT ditolak di jalur admin. |
| 10 | `go build ./... && go vet ./... && go test ./...` lulus; `gofmt -l .` kosong; `./build.sh` lulus (swagger regen). |
