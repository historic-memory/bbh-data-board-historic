---
title: 'WO-02: CLI console auth token (issue/list/show/rotate/revoke)'
description: "File baru plugins/auth/cli_token.go terdaftar di newAuthCommand(): issuance PAT 256-bit (SHA-256 hash + prefix 12 char, cetak sekali), list/show tanpa plaintext, rotate dengan grace opsional, revoke instan; whitelist scope *.read via tabel permissions; expiry default 365 hari."
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---

# WO-02: CLI Console `auth token`

## Referensi

- SPEC: `spec.md` D-3/D-4/D-8/D-9/D-10, §5 AC-1/2/6/7
- Peta source: `work-order.md` §"Peta Source"
- Template CLI: `plugins/endpoint/cli.go` (cobra parent + subcommands, `db.GetGormDB()`, output `tabwriter`)
- Titik pendaftaran: `plugins/auth/cli.go` `newAuthCommand()` (:49) — tambah `cmd.AddCommand(newTokenCommand())`

## File yang dibuat/diubah

| File | Aksi |
|---|---|
| `plugins/auth/cli_token.go` | **Baru** — parent `auth token` + 5 subcommands |
| `plugins/auth/cli.go` | Ubah 1 baris: daftarkan `newTokenCommand()` |
| `plugins/auth/services/service_token.go` | **Baru** — logika Issue/List/Show/Rotate/Revoke (dipakai CLI di WO ini dan guard di WO-03; **jangan taruh logika di file CLI agar testable**) |
| `plugins/auth/services/service_token_test.go` | **Baru** — unit test service layer (pola `plugin_test.go`) |

## Perilaku per perintah

1. `auth token issue --name <nama> --scope <key>... [--expires-in <durasi>] [--no-expiry] [--rate-limit <rpm>]`
   - Generate: `crypto/rand` 32 byte → base64url tanpa padding → token = `stb_` + 43 char (total entropy 256-bit).
   - Simpan: `token_hash` = SHA-256 hex dari token penuh; `prefix` = 12 karakter pertama; plaintext **hanya** `fmt.Println` ke stdout tepat sekali (D-2) — tidak ke log/error/return struct.
   - Validasi scope (D-4): tiap scope harus (a) ada di tabel `permissions`, (b) berakhiran `.read`, (c) bukan `*`. Gagal validasi → error + exit non-zero **tanpa** menerbitkan baris token.
   - Expiry: default 365 hari; `--expires-in` mengubah (parse durasi: `90d`, `720h`); `--no-expiry` → warning di stdout (D-8).
2. `auth token list` — tabwriter: NAME, PREFIX, SCOPES, STATUS (active/revoked/expired — turunan kolom, bukan kolom), EXPIRES, LAST_USED, RATE_RPM. Tanpa plaintext.
3. `auth token show <name>` — detail satu token, format sama.
4. `auth token rotate <name> [--grace <durasi>]` — dalam satu transaksi: terbit token baru (cetak sekali) + token lama `revoked_at = now()+grace` (tanpa `--grace` → langsung `now()`) (D-10).
5. `auth token revoke <name>` — set `revoked_at = now()` jika belum; sudah di-revoke → pesan status, exit 0 (idempoten) (D-9).

## Batasan

- Tidak ada endpoint API untuk operasi ini (D-3).
- Kripto hanya stdlib (`crypto/rand`, `crypto/sha256`) — tanpa dependensi baru.
- Jangan memakai `APP_KEY` untuk tujuan lain (pelajaran T-4 WO-05 federasi).
- Guard masih kosong di titik ini (WO-03) — WO-02 hanya service + CLI; audit `service_token_audit` belum ditulis di sini.

## Kriteria Terima

| # | AC |
|---|---|
| 1 | AC-1: token penuh `stb_…` hanya muncul sekali; `list`/`show` hanya prefix; grep semua output CLI kedua kali = 0 token. |
| 2 | AC-2: `list` menampilkan semua kolom yang dijanjikan tanpa plaintext. |
| 3 | AC-6: `--scope resident.write`, `--scope *`, `--scope tidak-ada` masing-masing ditolak; tabel `service_tokens` tetap kosong setelah percobaan gagal. |
| 4 | AC-7: `--no-expiry` memunculkan warning; `--expires-in 90d` menghasilkan `expires_at` = now+90 hari (cek DB). |
| 5 | `rotate` menghasilkan `token_hash` baru berbeda + lama terisi `revoked_at` (atau `now()+grace`); output mencetak token baru sekali. |
| 6 | `revoke` idempoten: panggil dua kali, kedua kali exit 0 dengan pesan berbeda. |
| 7 | Unit test service layer lulus (`go test ./plugins/auth/...`); `go build ./... && go vet ./...` lulus; `gofmt -l .` kosong. |
