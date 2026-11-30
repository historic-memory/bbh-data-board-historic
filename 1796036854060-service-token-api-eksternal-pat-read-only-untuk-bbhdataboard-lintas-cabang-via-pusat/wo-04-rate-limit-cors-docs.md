---
title: 'WO-04: Rate limit + CORS + dokumentasi + draft balasan issue #3'
description: "Rate limit per token (default 300 rpm) → 429 + Retry-After termasuk kegagalan auth; CORS default deny jalur PAT dengan whitelist eksplisit; dokumentasi kontrak + .env.example; draft balasan issue #3 untuk owner."
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---

# WO-04: Rate Limit + CORS + Dokumentasi + Draft Balasan Issue #3

## Referensi

- SPEC: `spec.md` D-11/D-12, §5 AC-9/15; §3 WO-04
- Asal kebutuhan: GitHub issue `AkasaTechDev/bbh-data-board#3`

## Tugas

1. **Rate limit per token** (D-11):
   - Batas dari kolom `rate_limit_rpm` (default 300); melewati batas → **429** + header `Retry-After`.
   - Kegagalan auth (401) dari satu token juga dihitung ke limit (brute force tidak gratis).
2. **CORS** (D-12):
   - Jalur PAT **default deny** untuk akses browser langsung.
   - Whitelist origin eksplisit via config (`localhost:4321`, `100.125.175.34:4321` bila suatu saat dibutuhkan) — wildcard ditolak.
3. **Dokumentasi kontrak** (untuk tim bbhdataboard):
   - Cara pakai: `Authorization: Bearer stb_…`, daftar route read ber-scope per domain (dashboard/resident/visit/hsh/sec/warehouse), contoh request lintas cabang via `X-Branch-Endpoint`.
   - Prosedur rotasi/revocation dari sisi tim kami (CLI), policy expiry default 365 hari.
   - Update `.env.example` untuk variabel CORS/limit baru (pelajaran T-2 WO-05 federasi: env baru harus terdokumentasi).
4. **Draft balasan issue #3**: ringkasan keputusan (PAT hash-based, scope read-only = permission RBAC, gateway pusat, CORS, rate limit, prosedur rotasi) — **draft saja**, dikirim owner setelah review.

## Batasan

- Jangan menambah dependensi baru untuk rate limit bila pola yang ada cukup.
- Balasan issue **tidak dikirim otomatis** oleh agent — owner yang mengirim (tindakan eksternal).

## Kriteria Terima

| # | AC |
|---|---|
| 1 | AC-9: melewati `rate_limit_rpm` → 429 + `Retry-After`; kegagalan auth beruntun ikut terhitung. |
| 2 | AC-15: CORS default deny untuk jalur PAT; whitelist eksplisit bekerja per origin; wildcard ditolak. |
| 3 | Dokumentasi kontrak tersedia di `docs/` dan `.env.example` memuat variabel baru. |
| 4 | Draft balasan issue #3 siap untuk direview owner (tidak dikirim oleh agent). |
| 5 | `go build` / `go vet` / `go test` / `gofmt` lulus. |
