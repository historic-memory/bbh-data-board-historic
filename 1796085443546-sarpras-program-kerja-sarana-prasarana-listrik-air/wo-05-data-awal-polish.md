---
title: 'WO-05: Data Awal Program Listrik & Air + Smoke Test + Dokumentasi'
description: 'Konfirmasi angka ambigu ke owner, input data awal 2 program (Jaringan Listrik & Jaringan Air) via API/UI sesuai dokumen sumber + lampirkan foto dokumen, smoke test end-to-end & mobile, docs/projects.md singkat, verifikasi final build+swagger.'
status: planned
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-05: Data Awal Program Listrik & Air + Smoke Test + Dokumentasi

## Referensi

- SPEC `spec.md` §0 (data sumber lengkap), §8 (risiko angka ambigu), AC-9/AC-13 penutup.
- Prasyarat: WO-01..WO-04 selesai & terverifikasi di environment target.

## Ruang Lingkup (DO)

1. **Konfirmasi ke owner SEBELUM input** (jangan menebak — §8):
   - RAB air: "5,00 m × 2.500.000 = 12.500.000" — masukkan apa adanya (volume 5.00 × 2.500.000) + catatan sumber.
   - Status awal kedua program (default `draft`, atau `berjalan` karena kondisi lapangan?) — ikut jawaban owner.
   - Vendor penawaran (nama vendor tidak tercantum di dokumen — biarkan kosong atau tanya).
   - File foto dokumen listrik & air (kalau ada; kalau tidak ada, lewati lampiran).
2. **Input data awal via API/UI** (BUKAN SQL hardcode, BUKAN migrasi) — dua project:

   **A. "Jaringan Listrik"** — category `listrik`, scope `jangka_pendek`, target_duration_weeks `2`, notes: "Belum termasuk jasa atur ulang MCB & saklar".
   - Tasks (seq 1-4): Penambahan daya & migrasi ke tarif sosial; Pemindahan jaringan listrik rumah asuh dari meteran lama ke meteran migrasi; Atur ulang pembebanan MCB agar tidak drop; Atur ulang saklar toilet umum & teras (detail: rencana lampu teras solar cell).
   - Quotation 1 (status `masuk`): items — Kabel NYM 4x2 roll 50 m (1 roll × 2.000.000); Klem no.12 (1 box × 30.000); Isolasi 3M (1 × 10.000); Box skring isi 4 (1 × 50.000); MCB 35A (1 × 100.000); Ongkos (1 ok × 750.000) → total 2.950.000 (recalc server).
   - RAB: belum ada di dokumen → kosong (biarkan; UI sudah menangani empty state).
   - Foto: lampirkan foto koridor + foto dokumen (caption "Dokumen sumber — Jaringan Listrik").

   **B. "Jaringan Air"** — category `air`, scope `jangka_pendek`, target_duration_weeks `3`, notes: "Belum termasuk atur ulang pemipaan, biaya pasang & migrasi ke tarif sosial".
   - Tasks (seq 1-4): Pemasangan PDAM baru; Pembuatan groundtank fiber; Atur ulang jalur pemipaan mandi; Pembuatan uppertank (tandon atas).
   - Quotation 1 (status `masuk`): Pekerjaan rumah ground tank (1 ls × 1.700.000); Pompa air (1 unit × 3.070.000); Tandon air (1 unit × 2.165.000) → total 6.935.000.
   - RAB: Rangka & tandon air 1050 liter (unit `m`, volume 5.00 × 2.500.000) → subtotal 12.500.000.
   - Foto: denah/spesifikasi tandon + banner donasi (caption sesuai).

   - Verifikasi angka: bandingkan `total_amount` & `rab_total` di UI dengan dokumen (2.950.000 / 6.935.000 / 12.500.000).
3. **Smoke test end-to-end** (manual, catat hasil):
   - List → filter kategori/kolom nominal benar; detail kedua project lengkap.
   - Pilih salah satu penawaran pada program air → panel selisih (RAB 12.500.000 vs 6.935.000 = 5.565.000 over) tampil benar; batalkan pilihan kembali bila perlu (PATCH status kembali `masuk` bila owner mau dua-duanya `masuk`).
   - Upload 1 foto uji + hapus; lightbox; notes eksklusi tampil.
   - Mobile viewport (≈390px): list kartu, detail terbaca, dialog usable.
4. **Dokumentasi** — `docs/projects.md` singkat (pola `docs/service-token.md`): tujuan modul, permission (`projects.read/write`), daftar endpoint utama (kontrak WO-02), cara input program + penawaran + RAB, penjelasan panel perbandingan & eksklusi.
5. **Verifikasi final**: `go build ./... && go vet ./... && go test ./...`; `./build.sh` (swagger bersih); `cd sub_app/webapp && npm run build`; `gofmt -l .` kosong; laporkan hasil smoke + sisa keberatan angka ke owner.

## Di Luar Ruang Lingkup (DON'T)

- Perubahan kode kecuali `docs/projects.md` (bugfix yang ketemu saat smoke → catat, minta arahan Manager; perbaikan kecil UI boleh dengan alasan eksplisit di commit).
- Integrasi donasi/OCR; perubahan kontrak API.

## Kriteria Penerimaan (subset SPEC)

| AC | Buktian |
|---|---|
| Data awal | 2 project ter-input persis dokumen (judul, tasks, items, total, notes) + foto terlampir; angka cocok setelah recalc server. |
| AC-9/11 | Eksklusi tampil; semua nominal `Rp` id-ID di data nyata. |
| AC-13 | Smoke mobile lulus; entri menu "Program Kerja" berfungsi. |
| Umum | Semua verifikasi final lulus; `docs/projects.md` ada; hasil smoke dilaporkan ke Manager. |
