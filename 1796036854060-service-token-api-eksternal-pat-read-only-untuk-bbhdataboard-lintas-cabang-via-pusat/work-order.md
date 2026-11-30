---
title: "Work Order (Master Index): Service Token API Eksternal — PAT read-only untuk bbhdataboard"
description: "Master index WO kontrak akses API eksternal (issue #3): tabel service_tokens (PAT hash + prefix), CLI issuance/rotate/revoke, guard API read-only + audit, rate limit + CORS + dokumentasi. Lintas cabang via gateway federasi."
status: draft
created: "2026-11-30"
updated: "2026-11-30"
---

# Work Order (Master Index): Service Token API Eksternal

## Referensi

- SPEC: `spec.md` di topic ini (D-1..D-14, AC-1..AC-15)
- Asal: GitHub issue `AkasaTechDev/bbh-data-board#3`
- SPEC terkait: Federated Branch Endpoints (`1793013271539`) — D-7 memakai gateway federasinya

## Latar Belakang

Frontend eksternal `bbhdataboard` (repo terpisah, **SSR/Node**) meminta kontrak akses API: service token statis read-only + akses lintas cabang + CORS + hardening. Keputusan owner (2026-11-30): **Path B** — tabel service token khusus mesin, bukan akun admin; lintas cabang via pusat. Detail konteks: SPEC §0–§1.

## Prinsip

1. **Read-only ditegakkan di pintu penerbitan** — CLI menolak scope non-`*.read` (D-4).
2. **Plaintext token hanya ada sekali** — saat issuance; DB menyimpan hash + prefix (D-2).
3. **Izin per request dari DB** — revoke/expiry berlaku seketika, tanpa cache (D-5).
4. **PAT tidak pernah keluar dari pusat** — forwarding ke cabang memakai kredensial endpoint terdaftar (D-7).
5. **Jalur PAT dan jalur admin JWT tidak saling menerima** (D-14).
6. **Setiap request PAT teraudit** — tanpa body/token (D-14).
7. Migrasi versioned di `plugins/auth/migrations/postgres`; `CREATE TABLE` nol di kode Go (D-13).

## Daftar WO

| # | File | Scope | Status |
|---|---|---|---|
| 1 | [`wo-01-service-token-schema.md`](rev 1) | **Skema** — migrasi versioned `service_tokens` + `service_token_audit` (+ down), index `token_hash` unique & audit, model struct, tanpa `CREATE TABLE` di Go | planned |
| 2 | [`wo-02-service-token-cli.md`](rev 1) | **CLI console** — `auth token issue/list/show/rotate/revoke`; generate 256-bit, SHA-256 hash + prefix, cetak sekali; whitelist scope `*.read`; expiry default 365 hari (`--expires-in`/`--no-expiry` warning) | planned |
| 3 | [`wo-03-service-token-guard-audit.md`](rev 1) | **Guard API + audit + forwarding** — middleware Bearer PAT (verifikasi hash, is_active/revoked/expired, resolve scope per request), 401/403/429 semantik, audit `service_token_audit` tanpa body/token, forwarding `X-Branch-Endpoint` via kredensial endpoint terdaftar, anti-loop tetap | planned |
| 4 | [`wo-04-rate-limit-cors-docs.md`](rev 1) | **Rate limit + CORS + docs** — limit per token (default 300 rpm) → 429 + `Retry-After`, hitung kegagalan auth, CORS default deny + whitelist eksplisit, dokumentasi kontrak + `.env.example`, draft balasan issue #3 | planned |

## Urutan Eksekusi

WO-01 → WO-02 → WO-03 → WO-04 (masing-masing satu commit; WO-02 bergantung WO-01, WO-03 bergantung WO-01+02, WO-04 bergantung WO-03).

## Kriteria Selesai Topic

- Semua AC-1..AC-15 SPEC terbukti oleh Manager (bukan hanya diklaim Dev Agent).
- `go build` / `go vet` / `go test` / `gofmt` lulus; swagger regenerasi mencakup route baru bila ada.
- Regresi AC-14: alur admin JWT/SSO tidak berubah.
- Draft balasan issue #3 disiapkan untuk owner (owner yang mengirim).
