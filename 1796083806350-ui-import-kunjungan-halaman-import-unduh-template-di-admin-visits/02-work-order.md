---
title: WO-02 — Seragamkan UI & menu import kunjungan dengan pola Template
description: Rename menu Import Kunjungan → Template (/visits/template) dan bangun ulang halaman mengikuti pola TemplatePage modul lain (kartu unduh + unggah dengan checkbox Uji kering); riwayat batch = fase 2.
status: planned
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-02 — Seragamkan UI & menu import kunjungan dengan pola "Template"

## Konteks

Feedback owner (via chat, 1 Des 2026): modul lain menaruh fungsi import di
menu **"Template"** milik modulnya; kunjungan satu-satunya yang memakai menu
terpisah "Import Kunjungan" dengan alur stepper berbeda. Permintaan owner:
**(1) nama menu diseragamkan, (2) tampilan UI import diseragamkan** dengan
pola halaman Template.

Pola acuan di repo ini — tiap modul punya `TemplatePage.tsx`:
`src/pages/admin/{secondary,residents,needs,warehouse}/TemplatePage.tsx`,
dan menu tiap grup diakhiri item `{ to: '/<mod>/template', label: 'Template',
icon: FileSpreadsheet }` (lihat `navigation/menu.ts` grup `needs` dan
`kebutuhan-sekunder`). Referensi terdekat: `secondary/TemplatePage.tsx`.

Catatan: screenshot acuan owner menampilkan section **"Riwayat batch
import"** yang belum ada di TemplatePage modul manapun di repo ini, dan
backend belum punya endpoint list batch (hanya `:id`). Bagian itu → **fase 2**
(lihat "Di luar scope").

## Lingkup (frontend-only — tanpa perubahan backend)

1. **Menu** (`navigation/menu.ts`, grup `kunjungan`):
   - ganti item `{ to: '/visits/import', label: 'Import Kunjungan',
     icon: UploadIcon }` → `{ to: '/visits/template', label: 'Template',
     icon: FileSpreadsheet, permission: 'visit.read' }`,
   - posisi item Template di **akhir grup** (konsisten dengan grup lain):
     Daftar Kunjungan, Pengunjung, Template.
2. **Route** (`App.tsx`): daftarkan `/visits/template`; tambahkan redirect
   dari `/visits/import` agar tautan/bookmark lama tidak mati.
3. **Halaman**: rename `ImportPage.tsx` → `TemplatePage.tsx` dan bangun ulang
   mengikuti pola kartu bernomor (referensi `secondary/TemplatePage.tsx`):
   - **Kartu 1 — "Simpan template"**: unduh XLSX & CSV
     (`GET /api/admin/visit-template?format=xlsx|csv`).
   - **Kartu 2 — "Unggah & simpan"**: file picker `.xlsx/.csv` +
     **checkbox "Uji kering"** + tombol **"Kirim & simpan"**.
     - Checkbox ON → `dry_run=1` (staging + laporan, TANPA commit) →
       tampilkan summary + baris bermasalah + tombol konfirmasi untuk lanjut
       commit.
     - Checkbox OFF → commit langsung (pola standar); laporan batch
       (`batch_id`, summary, hasil per baris) tampil setelah commit.
   - **Pertahankan dari WO-01**: peringatan baris tanpa HP (kebijakan
     `phone_then_time`), RBAC (lihat = `visit.read`; aksi = `visit.write` —
     viewer → tombol tersembunyi + guard level halaman), tanpa URL backend
     absolut di bundle, idempotensi (import file sama 2× → created=0).
4. Copy/label mengikuti pola standar: "Simpan template", "Unggah & simpan",
   "Uji kering", "Kirim & simpan".

## Di luar scope (jangan dikerjakan)

- Perubahan backend/Go/endpoint apa pun — termasuk endpoint list batch.
- **Section "Riwayat batch import" → fase 2**: butuh endpoint list baru
  (`GET /api/admin/visit/import-batches`) plus keputusan apakah diseragamkan
  ke semua modul (sec/hsh juga belum punya). Catat sebagai open item untuk
  diskusi, jangan implementasi.
- Sentuh halaman/komponen modul lain; ubah grup menu selain `kunjungan`.
- Refactor TemplatePage modul lain menjadi komponen shared.

## Acceptance Criteria

- AC-1: Grup menu "Kunjungan" menampilkan **Daftar Kunjungan, Pengunjung,
  Template** — label, route, dan icon identik pola grup lain; `/visits/import`
  redirect ke `/visits/template`.
- AC-2: Halaman Template kunjungan memuat kartu 1 (unduh XLSX & CSV) dan
  kartu 2 (file picker + checkbox "Uji kering" + "Kirim & simpan"), layout
  selaras dengan `secondary/TemplatePage.tsx`.
- AC-3: Checkbox "Uji kering" ON → dry-run: summary + baris bermasalah +
  peringatan tanpa HP + konfirmasi commit; DB tidak berubah sebelum commit.
  Checkbox OFF → commit langsung + laporan batch tampil.
- AC-4: RBAC: viewer tidak melihat tombol aksi; akun tanpa `visit.read` →
  403; `npm run build` hijau; Playwright alur utama teruji.
