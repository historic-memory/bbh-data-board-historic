---
title: WO-02 — Seragamkan UI & menu import kunjungan dengan pola Template
description: Rename menu Import Kunjungan → Template (/visits/template) dan bangun ulang halaman mengikuti pola TemplatePage modul lain (kartu unduh + unggah dengan checkbox Uji kering); riwayat batch = fase 2.
status: complete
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

## Catatan Implementasi (Dev)

Status: **review** — penyelarasan UI & menu selesai, build & E2E hijau.

### File yang diubah

| File | Perubahan |
|---|---|
| `sub_app/webapp/src/pages/admin/visits/TemplatePage.tsx` | **baru** (hasil rename `ImportPage.tsx`) — pola kartu bernomor: 1. Simpan template, 2. Unggah & simpan (file picker + checkbox Uji kering + Kirim & simpan), 3. Laporan impor |
| `sub_app/webapp/src/pages/admin/visits/ImportPage.tsx` | **dihapus** (diganti `TemplatePage.tsx`) |
| `sub_app/webapp/src/App.tsx` | rute `/visits/template`; `/visits/import` → `<Navigate replace>` ke `/visits/template` |
| `sub_app/webapp/src/navigation/menu.ts` | item `Template` (`/visits/template`, `FileSpreadsheet`, `visit.read`) di **akhir** grup `kunjungan`; import `UploadIcon` dihapus |
| `sub_app/webapp/src/pages/admin/visits/VisitListPage.tsx` | tombol header "Import" → "Template" (`/visits/template`, `FileSpreadsheet`, `data-testid="visit-template-link"`) |

`src/api/visit.ts` **tidak berubah** pada WO ini (tipe & fix multipart dari
WO-01 dipakai apa adanya). Tanpa perubahan backend/endpoint.

### Perilaku checkbox "Uji kering"

- **ON** (default) → `importTemplate(file, { dryRun: true })`; ringkasan mode
  `dry` (Total / Siap diimpor / Ditolak), baris bermasalah, peringatan tanpa
  HP, tombol "Simpan sekarang" + modal konfirmasi. `visit_visits` dan
  `visit_visitors` tidak berubah (hanya baris staging batch yang dibuat).
- **OFF** → `importTemplate(file, { dryRun: false })` langsung; ringkasan mode
  `commit` (Total/Dibuat/Diperbarui/Dilewati/Ditolak) + `batch_id` tampil.

Mengubah berkas atau checkbox membatalkan laporan sebelumnya, sehingga uji
kering tidak bisa "dipakai ulang" untuk commit berkas lain.

### Deviasi dari WO (dan alasannya)

1. **Tombol konfirmasi tetap ada pada mode ON** meski WO menyebut "commit
   langsung (pola standar)" untuk OFF. Ini bukan tambahan alur baru: modal
   konfirmasi adalah syarat WO-01 yang wajib dipertahankan ("konfirmasi
   eksplisit user untuk commit"), dan hanya muncul di jalur ON→Simpan.
2. **Tombol unduh di kartu 1 diberi label "Unduh XLSX" / "Unduh CSV"**
   (meniru `secondary/TemplatePage.tsx`), bukan satu tombol gabungan —
   label kartu tetap "Simpan template" sesuai WO.
3. Ringkasan uji kering menampilkan **"Siap diimpor N"** (`total - rejected`)
   karena backend hanya staging pada `dry_run=1`; "Dibuat" hanya bermakna
   setelah commit.
4. Item menu tidak memakai label "Template Kunjungan" — memakai "Template"
   persis seperti grup `kebutuhan`, `kebutuhan-sekunder`, dan `gudang`
   (AC-1: "label, route, dan icon identik pola grup lain").

### Bukti pengujian (Playwright, SPA ter-deploy via Tailscale)

39 asersi PASS, 0 FAIL:

- **AC-1**: menu grup Kunjungan = `Daftar Kunjungan | Pengunjung | Template`
  (`/app/visits/template`, icon `lucide-file-spreadsheet`); item "Import
  Kunjungan" hilang; `/app/visits/import` redirect ke `/app/visits/template`;
  `document.title` = "Template · BBH Data Board — Admin".
- **AC-2**: kartu "1. Simpan template" (Unduh XLSX & CSV, keduanya
  menghasilkan berkas `template_kunjungan.xlsx`/`.csv`), kartu "2. Unggah &
  simpan" (file picker, checkbox Uji kering default ON, tombol "Kirim &
  simpan").
- **AC-3**: checkbox ON → badge "Uji kering (staging)", ringkasan Siap
  diimpor 2 / Ditolak 1, peringatan 1 baris tanpa HP, peringatan baris
  ditolak, tombol konfirmasi; `visit_visits|visit_visitors` tetap `30|30`
  sebelum/sesudah. Checkbox OFF → badge "Tersimpan", `batch_id` tampil,
  DB `30|30 → 32|32`. Impor ulang berkas sama → `created=0` (idempoten).
- **AC-4**: viewer tidak melihat tombol Template di `/visits`, seksi unggah
  diganti pesan 403 `visit.write`, masih bisa unduh template, checkbox tidak
  ada; akun tanpa `visit.read` → guard 403 `visit.read` + menu Template
  tersembunyi. Bundle `dist` tanpa URL backend absolut; tanpa console error.

Data uji dan akun uji dihapus kembali; 30 baris kunjungan milik sesi lain
tidak disentuh.

### Open item (fase 2 — belum dikerjakan)

Section "Riwayat batch import" dari screenshot acuan owner butuh endpoint
list baru (`GET /api/admin/visit/import-batches`) dan keputusan apakah
diseragamkan ke semua modul (sec/hsh juga belum punya).

### Review Manager

Commit `b1e7f4e` terverifikasi (5 file, semua frontend; tidak di-push).
4 deviasi diterima dengan alasan sah; AC-1..4 teruji sesuai bukti Dev dan
spot-check Manager (rename file bersih, tanpa sisa `tmp`). **Status:
complete.**
