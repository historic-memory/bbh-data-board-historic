---
title: 'WO-04: Dokumentasi & swagger modul finance'
description: 'docs/finance.md (kontrak endpoint admin + PAT, scope, contoh respons), swagger parity dengan route implementasi, rebuild console, sinkron .env.example bila ada config baru.'
status: pending
created: "2026-12-03"
updated: "2026-12-03"
---
# WO-04: Dokumentasi & swagger

## Tujuan
Menutup topic: kontrak terdokumentasi dan konsisten dengan implementasi.

## Working area

| File | Aksi | Catatan |
|---|---|---|
| `docs/finance.md` | baru | Kontrak: tabel, endpoint admin (JWT) & PAT (GET-only), scope `finance.read`/`finance.write`, contoh `{items, total}`, nilai `branch_key` harus konsisten residents/hsh/sec. |
| `docs/swagger/*` (parity) | update | Tambah route finance sesuai anotasi implementasi. |
| console | rebuild | Rebuild console bila CLI tersedia (WO-02). |
| `.env.example` | update (bila perlu) | Hanya bila ada config baru; default: tidak ada config tambahan. |

## Ketentuan

- Dokumentasi menyebut status "ledger itemized & budgets ditunda" (gh issue #4 v2) supaya konsumen paham boundary.
- Contoh respons pakai data ilustratif `branch_key` yang dipakai modul lain (jangan nilai fiktif berbeda).

## Acceptance

- `docs/finance.md` review siap; swagger parity lulus (pola WO-07 federasi: "swagger parity rebuild console").
- Rebuild console sukses.
