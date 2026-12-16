---
title: 'WO-04 (fase 2): Dokumentasi & swagger ledger + budgets'
description: 'docs/finance.md fase 2 (endpoint ledger CRUD/read, budgets, aturan derivasi + 409, contoh curl, batas modul diperbarui), swagger parity rute baru, console skip note, satu commit docs tanpa push.'
status: complete
created: "2026-12-16"
updated: "2026-12-16"
---
# WO-04: Dokumentasi & swagger

Sumber: SPEC fase 2 (seluruh); `docs/finance.md` fase 1 sebagai pola. Prasyarat: WO-01..WO-03 selesai.

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `docs/finance.md` | update | Bagian fase 2: endpoint ledger (CRUD admin JWT + read PAT: list/detail, envelope, filter, sort, pagination), aturan derivasi monthly-summary + 409 manual upsert, endpoint budgets + shape, contoh payload/curl, batas modul diperbarui (ledger & budgets tidak lagi ditunda) |
| `docs/swagger/**` | update | Anotasi/definisi rute baru — parity 1:1 dengan implementasi (rute ledger + budgets + schema) |
| console | — | CLI tetap ditunda; jangan dokumentasikan perintah console finance |

## Ketentuan ketat

- Contoh payload pakai `branch_key` riil (`java-children`, `bali`, ...) — jangan nilai fiktif baru; angka ilustratif boleh, beri label.
- `docs/` gitignored → force-add pola repo (seperti commit WO-04 fase 1).
- Swagger verify byte-identik (kanonik container app) seperti WO-04 fase 1: `bash build.sh --verify-docs` → BUILD OK, manifest sama.

## Dilarang

- Mengubah logika kode Go apa pun (dok-only; komentar swagger boleh).
- Dokumentasi fitur yang belum ada.

## Acceptance

- [ ] `docs/finance.md` konsisten dengan implementasi (rute, guard, envelope, error, 409).
- [ ] Swagger menampilkan rute ledger + budgets parity dengan schema.
- [ ] Console rebuild: lewati + catat (CLI ditunda).
- [ ] Satu commit `docs(finance): WO-04 fase 2 ledger + budgets` (tanpa push).

## Implementation log (WAJIB diisi selama eksekusi)

> Diisi Dev Agent selama pengerjaan — jangan menunggu selesai. Format bebas: tanggal, langkah, keputusan kecil, hasil test, kendala.

- (belum ada)

### 2026-12-16 — Eksekusi WO-04
- `docs/finance.md:23` (§1 Permission): tabel permission diperluas — `finance.read` untuk semua GET (monthly-summary/ledger/budgets, JWT atau PAT), `finance.write` untuk mutasi ledger + monthly-summary (JWT-only, PAT 403).
- `docs/finance.md:42` (§2 Endpoint): §2.1 monthly-summary fase 1 kontrak tetap + catatan 409; §2.2 ledger 5 rute (GET/POST list, GET/PATCH/DELETE `:id`), query/filter/sort/pagination limit default 50 maks 200 offset 0; §2.3 budgets GET-only satu objek + makna field + 405 untuk non-GET.
- `docs/finance.md:100` (§3 Bentuk data): shape `finance_monthly_summary` tak berubah + shape `finance_ledger_entries` (`date` DATE `YYYY-MM-DD`, `amount>=0`, `direction` IN/OUT, `sumber` nullable, index, tanpa unique).
- `docs/finance.md:153` (§4 Aturan derivasi): expense=Σ OUT, collected=Σ IN per (branch, YYYY-MM); recompute satu transaksi tiap POST/PATCH/DELETE; PATCH geser bulan → dua periode; baris manual ditimpa derived; baris tidak dihapus (jadi 0/0); manual upsert periode ber-ledger → 409; kontrak Phase 1 tidak berubah.
- `docs/finance.md:181` (§5 Contoh pemakaian): contoh curl ledger create/patch/delete/read PAT, monthly-summary manual + read PAT, budgets — semua `branch_key` riil (`java-children`), angka berlabel ilustratif.
- `docs/finance.md:278` (§6 Matriks error) dan `docs/finance.md:298` (§7 Batas modul): tambah 409 manual upsert, 405 budgets, 400/404 budgets; batas modul diperbarui — ledger & budgets TIDAK lagi ditunda; CLI tetap ditunda (tanpa perintah `console finance`); §8 pemeliharaan menyebut migrasi fase 1+2 plugin finance.
- Anotasi swagger (sudah ada dari WO-01..WO-03, tanpa perubahan kode Go di WO ini): `GET/POST /api/admin/finance/ledger`, `GET/PATCH/DELETE /api/admin/finance/ledger/{id}`, `GET /api/admin/finance/budgets`; definisi `FinanceLedgerEntry`, `LedgerListResponse`, `handlers.BudgetsResponse`.
- Swagger diregenerasi kanonik di container `app` (`docker compose exec -T app sh -c 'cd /src && bash build.sh --verify-docs'`): finance **5 path / 10 operasi** (monthly-summary 2/4 + ledger 2/5 + budgets 1/1), total repo **163 path / 242 operasi / 286 definisi**, manifest docs.go `218c8005…`, swagger.json `48296917…`, swagger.yaml `dc5c4b3a…`; run kedua **byte-identik** ("Swagger docs: tidak ada perubahan isi").
- Console: **dilewati / CLI tetap ditunda** (`ConsoleCommands()` plugin finance kosong, tidak ada `console finance …`) — dicatat di commit message.
- `docs/` gitignored → `docs/finance.md` di-force-add (`git add -f docs/finance.md`); `docs/swagger/**` tetap artefak lokal tidak di-commit (pola WO-04 fase 1). Logika kode Go TIDAK diubah di WO ini.
