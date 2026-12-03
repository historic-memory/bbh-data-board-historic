---
title: 'WO-03: Seed scope finance.read/finance.write + jalur PAT'
description: 'Migrasi seed permission finance.read/finance.write di plugins/auth (idempoten, pola resident_permissions); verifikasi jalur PAT GET-only di route finance via RequireReadAccess (dispatcher topic 1796036854060) + test 200/403/401/429; tanpa edit middleware.'
status: pending
created: "2026-12-03"
updated: "2026-12-03"
---
# WO-03: Seed scope + jalur PAT

Sumber kebenaran: SPEC §6.3, §6.5, §6.6. Prasyarat: WO-02 selesai.

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `plugins/auth/migrations/postgres/2026_12_03_131000_seed_finance_permissions.up.sql` | baru | Seed SQL **persis SPEC §6.6** (idempoten `ON CONFLICT`, admin read+write, viewer read, `root` tidak disentuh). |
| `plugins/auth/migrations/postgres/2026_12_03_131000_seed_finance_permissions.down.sql` | baru | Hapus baris `group_permissions` lalu `permissions` untuk `finance.*` (bukan drop tabel). |
| `plugins/finance/*_test.go` | baru | Test jalur PAT + RBAC (daftar di Acceptance). |
| README/CHANGELOG kecil bila ada | edit minimal | Hanya bila repo punya daftar plugin/scope yang harus diperbarui. |

## Ketentuan ketat

- **Tidak ada kode guard baru.** Route read dari WO-02 sudah memakai `middleware.RequireReadAccess(authSvc, "finance.read")` — dispatcher topic `1796036854060` memilih jalur PAT/JWT by bentuk token. WO ini hanya: (a) seed permission, (b) bukti jalur PAT lewat test.
- PAT **GET-only**: pastikan tidak ada handler mutasi yang ter-cap PAT — `RequireWriteAccess` harus menolak PAT (mutasi JWT-only, D-14 topic #3). Jika guard `RequireWriteAccess` sudah menolak PAT by design, cukup test; jika tidak, **laporkan ke Manager, jangan patch middleware** (out of scope §4).
- Audit PAT otomatis via guard existing (`service_token_audit`, tanpa body/token) — tidak ada kode logging baru.
- CLI issuance PAT (`auth token issue`) sudah whitelist `*.read` → scope `finance.read` otomatis diterima; `finance.write` otomatis ditolak sebagai scope PAT. Tidak perlu perubahan CLI.

## Dilarang (di luar scope WO ini)

- Edit `plugins/auth/middleware/service_token.go`, `cli_token.go`, atau file guard lain.
- Membuat token di migrasi/seeder (token di-issue manual via CLI oleh owner).
- Menambah endpoint `/api/pat/*` terpisah — satu route-set saja (SPEC §6.3).

## Acceptance (test wajib)

1. Migrasi up → `finance.read` & `finance.write` muncul di `permissions`; grup `admin` pegang keduanya, `viewer` hanya read; down → hilang; up/down/up idempoten.
2. **PAT + scope `finance.read`** → GET monthly-summary = 200 `{items, total}` (issue token via CLI test-harness); **PAT tanpa scope** → 403; token invalid → 401; kegagalan tercatat di `service_token_audit`.
3. **PAT mencoba POST/DELETE** → ditolak (JWT-only) — bukti GET-only.
4. JWT admin tanpa `finance.read` → 403; dengan → 200.
5. Rate limit per token menyala untuk endpoint ini (429 + `Retry-After` bila config diubah kecil di test).
6. `go build ./...`, `go test ./...` hijau; satu commit `feat(finance): WO-03 seed finance scope + jalur PAT monthly-summary` (tanpa push).
