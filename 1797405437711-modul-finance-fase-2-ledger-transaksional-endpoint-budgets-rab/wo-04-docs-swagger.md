---
title: 'WO-04 (fase 2): Dokumentasi & swagger ledger + budgets'
description: 'docs/finance.md fase 2 (endpoint ledger CRUD/read, budgets, aturan derivasi + 409, contoh curl, batas modul diperbarui), swagger parity rute baru, console skip note, satu commit docs tanpa push.'
status: pending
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
