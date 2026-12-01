---
title: 'WO-06: Batalkan Pilihan Penawaran (Deselect) + Perbaikan Alert RAB Kosong'
description: 'Keputusan owner 2026-12-01: endpoint deselect atomik (dipilih→masuk; project kembali menunggu_penawaran bila sebelumnya disetujui), tombol "Batalkan pilihan" di UI, dan panel selisih netral saat RAB kosong (temuan WO-05 #2 & #3). Pemulihan data awal lewat endpoint baru — koreksi SQL hanya fallback.'
status: progress
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-06: Batalkan Pilihan Penawaran (Deselect) + Perbaikan Alert RAB Kosong

## Referensi

- **Keputusan owner (2026-12-01, via Manager)**: buat WO-06 kecil; izin koreksi SQL **diberikan sebagai fallback** — urutan utama: kode dulu, lalu data dipulihkan lewat endpoint baru (tanpa SQL).
- SPEC `spec.md`: D-5 (transisi), D-6 (select atomik — deselect adalah kebalikannya), D-8 (edit-lock).
- Temuan WO-05 (terverifikasi): #2 — tidak ada jalur membatalkan pilihan (PATCH project `disetujui→menunggu_penawaran` = 400; PATCH quotation `dipilih→masuk` = 400); #3 — Alert "Penawaran melebihi RAB" menyesatkan saat `rab_total = 0`.

## Kontrak Tambahan (satu-satunya perubahan kontrak yang DISETUJUI owner)

| Method + path | Guard | Perilaku |
|---|---|---|
| `POST /admin/project-quotations/:quotation_id/unselect` | write | tx atomik: (1) target wajib `status='dipilih'` (selain itu **400** "bukan penawaran terpilih"); (2) `UPDATE project_quotations SET status='masuk' WHERE id=?`; (3) project kembali ke `menunggu_penawaran` **hanya** bila statusnya `disetujui` — status lain (`berjalan` dst.) **tidak** disentuh; (4) edit-lock D-8: ditolak 400 bila project `selesai`/`dibatalkan`; (5) COMMIT — partial unique index tetap menjaga invariant. Respons: `{quotation, project}`. |

Dilarang membuka jalur PATCH quotation `dipilih→masuk` — deselect hanya lewat endpoint ini (konsisten dengan select).

## Ruang Lingkup (DO)

1. **Backend** (`plugins/projects`):
   - Service `UnselectQuotation` — pola transaksional `SelectQuotation` (`services/quotation.go`), sentinel error konsisten.
   - Handler + route + guard (pola plugin.go), godoc swagger + trick blank var, `./build.sh`.
   - Test `_db_test` (skip-pattern): select → unselect → quotation `masuk` + project `menunggu_penawaran`; unselect saat non-`dipilih` → 400; saat project `berjalan` → quotation `masuk` tapi status project **tetap** `berjalan`; saat project `selesai` → 400.
2. **Frontend** (`sub_app/webapp`):
   - `api/projects.ts`: tambah **satu** fungsi `unselectQuotation(id)` (satu-satunya tambahan kontrak; sisakan sisanya beku).
   - `QuotationSection.tsx`: tombol **"Batalkan pilihan"** pada kartu `dipilih` → `ConfirmDialog` → `unselectQuotation` → refresh detail; toast akurat (project kembali "Menunggu penawaran" bila sebelumnya disetujui).
   - **Temuan #3**: `ProjectDetailPage.tsx` `ComparisonPanel` — bila `rab_total === 0` (tidak ada item RAB): **jangan** tampilkan Alert over; tampilkan teks netral "Belum ada RAB — penilaian selisih belum tersedia". Kolom list cukup angka, tanpa penilaian.
3. **Pemulihan data awal (setelah B hidup, TANPA SQL)**:
   - Jalankan `POST .../unselect` pada penawaran program **Jaringan Air** → verifikasi: project `menunggu_penawaran`, quotation `masuk`, panel "Belum dipilih".
   - **Fallback SQL hanya bila endpoint gagal** (izin owner sudah ada): satu `BEGIN/COMMIT` — `UPDATE project_quotations SET status='masuk' WHERE status='dipilih' AND project_id='<id-air>'; UPDATE projects SET status='menunggu_penawaran' WHERE id='<id-air>';` — **wajib catat transkrip + hasil di log** (jejak audit).

## Di Luar Ruang Lingkup (DON'T)

- Perubahan kontrak lain; mengubah `SelectQuotation`; UI lain di luar tombol & panel; data selain program Air.

## Kriteria Penerimaan

| AC | Buktian |
|---|---|
| W6-1 | Unselect atomik: quotation → `masuk`, project → `menunggu_penawaran` (bila sebelumnya `disetujui`); invariant ≤1 `dipilih` tetap. |
| W6-2 | Unselect pada quotation non-`dipilih` → 400; project `selesai`/`dibatalkan` → 400 (D-8); project `berjalan` → quotation masuk, status project tak berubah. |
| W6-3 | UI: tombol "Batalkan pilihan" berfungsi + konfirmasi; panel selisih saat RAB=0 tanpa Alert over (teks netral). |
| W6-4 | `go build/vet/test` + `./build.sh` + `npm run build` + `gofmt` lulus; swagger ter-regen. |
| W6-5 | Data program Air kembali `menunggu_penawaran` **via endpoint baru** (tanpa SQL); bukti + (bila fallback SQL terpakai) transkrip tercatat di log. |
