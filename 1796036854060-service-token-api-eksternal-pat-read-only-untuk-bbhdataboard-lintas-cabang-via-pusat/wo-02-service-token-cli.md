---
title: 'WO-02: CLI console auth token (issue/list/show/rotate/revoke)'
description: "Perintah CLI di internal/console: issuance PAT 256-bit (SHA-256 hash + prefix, cetak sekali), list/show tanpa plaintext, rotate dengan grace opsional, revoke instan; whitelist scope *.read; expiry default 365 hari."
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---

# WO-02: CLI Console `auth token`

## Referensi

- SPEC: `spec.md` D-3/D-4/D-8/D-9/D-10, §5 AC-1/2/6/7; §3 WO-02
- Pola CLI: `internal/console` (`endpoint …`, `auth group …`)

## Tugas

1. `auth token issue --name <nama> --scope <key>... [--expires-in <durasi>] [--no-expiry] [--rate-limit <rpm>]`
   - Generate token: `stb_` + 256-bit random base64url.
   - Simpan **SHA-256 hash** + **prefix 12 karakter**; plaintext dicetak **tepat sekali** ke stdout (D-2), tidak pernah masuk log/error.
   - Validasi scope: setiap scope harus **permission `*.read` yang terdaftar** di tabel `permissions`; selain itu → tolak tanpa menerbitkan token (D-4).
   - Expiry default 365 hari; `--expires-in` mengubah; `--no-expiry` → warning di output (D-8).
2. `auth token list` — name, prefix, scopes, status (active/revoked/expired), expiry, `last_used_at`, `rate_limit_rpm`; tanpa plaintext.
3. `auth token show <name>` — detail satu token, tanpa plaintext.
4. `auth token rotate <name> [--grace <durasi>]` — terbit token baru + revoke lama (langsung, atau setelah grace); token baru dicetak sekali (D-10).
5. `auth token revoke <name>` — isi `revoked_at` (idempoten: token yang sudah di-revoke → pesan jelas) (D-9).

## Batasan

- Tidak ada endpoint API untuk operasi ini (D-3).
- Perbandingan/penyimpanan hash tidak menambah dependensi kripto baru bila stdlib cukup.
- Tidak memakai `APP_KEY` untuk keperluan lain selain yang sudah ada (pelajaran T-4 WO-05 federasi).

## Kriteria Terima

| # | AC |
|---|---|
| 1 | AC-1: token penuh `stb_…` hanya muncul sekali; `list`/`show` hanya prefix. |
| 2 | AC-2: `list` menampilkan semua kolom yang dijanjikan, tanpa plaintext. |
| 3 | AC-6: issuance dengan scope non-`*.read` (mis. `resident.write`, `*`, scope tak dikenal) ditolak — tidak ada baris token terbit. |
| 4 | AC-7: `--no-expiry` memunculkan warning; `--expires-in 90d` menghasilkan expiry benar. |
| 5 | `rotate` menghasilkan hash baru berbeda dan menandai token lama `revoked_at` (atau sesuai grace). |
| 6 | `revoke` pada token yang sudah di-revoke tidak error, memberi pesan status. |
| 7 | `go build` / `go vet` / `go test` / `gofmt` lulus. |
