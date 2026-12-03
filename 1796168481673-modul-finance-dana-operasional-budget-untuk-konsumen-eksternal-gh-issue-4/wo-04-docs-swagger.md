---
title: 'WO-04: Dokumentasi & swagger modul finance'
description: 'docs/finance.md (kontrak endpoint admin+PAT, scope, contoh payload, catatan out-of-scope v2), swagger parity untuk rute finance, rebuild console bila CLI ada, verifikasi anotasi; WO penutup topic.'
status: pending
created: "2026-12-03"
updated: "2026-12-03"
---
# WO-04: Dokumentasi & swagger

Sumber kebenaran: contoh payload & rute = SPEC §6.3–6.5. Prasyarat: WO-01..03 selesai.

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `docs/finance.md` | baru | Struktur mengikuti `docs/projects.md`: peran scope (tabel `finance.read`/`finance.write`), tabel rute (admin JWT + PAT), contoh payload (§6.4), matriks error ringkas, dan bagian "Batas modul" (ledger & budgets ditunda — gh issue #4 v2). |
| `docs/swagger/**` | update | Tambah anotasi/definisi untuk 4 rute finance — swagger **harus** 1:1 dengan rute implementasi (pola "swagger parity", lihat WO-07 topic federasi). |
| console | rebuild | Hanya bila CLI WO-02 diimplementasikan; lewati bila CLI ditunda (catat di commit). |
| `.env.example` | — | **Tidak berubah** (modul ini tanpa config baru; tulis itu di commit message bila file ada perubahan lain). |

## Ketentuan ketat

- Contoh payload memakai `branch_key` nilai yang benar-benar dipakai modul lain (lihat data seed `resident`/`hsh`/`sec` — mis. `java-children`) — **jangan** nilai fiktif baru.
- Dokumentasi menyebut eksplisit: satu-satunya endpoint read = `GET /api/admin/finance/monthly-summary`; tidak ada ledger/budgets.
- Angka ilustratif boleh (payload contoh), tapi beri label ilustratif.

## Dilarang (di luar scope WO ini)

- Mengubah kode Go mana pun (dok-only; bila anotasi swagger menuntut komentar kode, itu tetap bagian WO ini tapi hanya komentar — **jangan** ubah logika).
- Dokumentasi fitur yang belum ada (ledger/budgets/UI).

## Acceptance

1. `docs/finance.md` konsisten dengan implementasi (nama rute, guard, envelope, error) — dicek silang manual.
2. Swagger menampilkan 4 rute finance dengan schema `{items, total}`.
3. Console rebuild sukses (atau catatan "CLI ditunda").
4. Satu commit `docs(finance): WO-04 dokumentasi + swagger monthly-summary` (tanpa push).
