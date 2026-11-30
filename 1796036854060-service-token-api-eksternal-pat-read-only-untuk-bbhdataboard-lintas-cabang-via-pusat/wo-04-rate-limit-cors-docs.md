---
title: 'WO-04: Rate limit + CORS + dokumentasi kontrak'
description: 'Limiter in-memory per token (default 300 rpm) → 429 + Retry-After termasuk kegagalan 401; tolak request PAT ber-Origin di luar CORS_ALLOWED_ORIGINS (default deny browser-direct); dokumentasi kontrak di docs/ + .env.example; balasan issue #3 sudah diposting owner — jaga konsistensi.'
status: complete
created: "2026-11-30"
updated: "2026-11-30"
---
# WO-04: Rate Limit + CORS + Dokumentasi Kontrak

## Referensi

- SPEC: `spec.md` D-11/D-12, §5 AC-9/15
- Peta source: `work-order.md` §"Peta Source"
- Guard PAT: hasil WO-03 (`plugins/auth/middleware/service_token.go`)
- CORS env: `.env.example:69-72` (`CORS_ALLOWED_ORIGINS`, global comma-separated)

## Tugas teknis

1. **Rate limit per token** (D-11):
   - Limiter **in-memory** (map + mutex, window 60 detik, key = `token_id`) di guard jalur PAT (WO-03) — satu titik, tidak perlu middleware kedua.
   - Cek **sebelum** handler: hit > `rate_limit_rpm` → **429** + header `Retry-After` (detik tersisa).
   - Kegagalan auth (401) dari satu token juga menghitung limiter (brute force tidak gratis).
   - Reset state limiter saat token di-revoke/rotate (hindari memory leak: bersihkan entri idle > 10 menit).
2. **Default deny browser-direct** (D-12):
   - Request PAT yang membawa header `Origin` yang **tidak ada** di `CORS_ALLOWED_ORIGINS` → **403** dengan pesan jelas.
   - Dasar: browser cross-origin **selalu** mengirim `Origin`; panggilan SSR server-to-server **tidak** mengirim `Origin` — jadi aturan ini menolak browser langsung tanpa menyentuh SSR, memakai env CORS global yang sudah ada (tanpa var baru).
   - `http://localhost:4321` sudah ada di `CORS_ALLOWED_ORIGINS` (`.env.example:72`); `http://100.125.175.34:4321` **belum** — tambahkan baris dokumentasi (var sudah dipakai framework, tidak perlu kode baru).
3. **Dokumentasi kontrak** untuk tim bbhdataboard:
   - File baru mengikuti struktur `docs/` yang ada (mis. `docs/service-token.md`): cara pakai `Authorization: Bearer stb_…`, daftar route read per domain (dashboard/resident/visit/hsh/sec/warehouse), contoh `X-Branch-Endpoint: jogja`, prosedur rotasi/revoke dari sisi kami, policy expiry default 365 hari, limit 300 rpm → 429 + `Retry-After`, aturan browser-direct (Origin check).
   - Update `.env.example`: komentar CORS + catatan PAT (`stb_`, 300 rpm, Origin check) — pelajaran T-2 WO-05 federasi: **var/kebijakan baru wajib terdokumentasi**.
   - Regenerasi swagger hanya bila ada route/handler baru yang terekspos; jalankan `./build.sh` dan pastikan lulus.
4. **Balasan issue #3**: sudah diposting owner 2026-11-30 (`issuecomment-7276820823`) — **tidak ada posting baru**; cukup pastikan dokumen `docs/` konsisten dengan isi komentar.

## Batasan

- Tanpa dependensi baru untuk rate limit (stdlib cukup).
- Limiter in-memory = perilaku per-instance (satu instance API = satu limiter) — catat keterbatasan ini di `docs/`, jangan buat redis/tabel baru.
- Jangan mengubah `CORS_ALLOWED_ORIGINS` default secara global selain dokumentasi; aturan Origin hanya berlaku pada request PAT (jalur admin tidak disentuh).

## Kriteria Terima

| # | AC |
|---|---|
| 1 | AC-9: >300 req/menit dari satu token → 429 + `Retry-After` benar; kegagalan 401 beruntun juga kena limit. |
| 2 | AC-15: request PAT dengan `Origin` tak terdaftar → 403; SSR (tanpa `Origin`) tetap 200; `Origin: http://localhost:4321` diterima. |
| 3 | Revoke/rotate membersihkan state limiter (token lama tidak meninggalkan entri aktif). |
| 4 | Dokumen kontrak ada di `docs/`, konsisten dengan komentar issue #3; `.env.example` memuat catatan PAT + origin tambahan. |
| 5 | `go build ./... && go vet ./... && go test ./...` lulus; `gofmt -l .` kosong; `./build.sh` lulus. |
