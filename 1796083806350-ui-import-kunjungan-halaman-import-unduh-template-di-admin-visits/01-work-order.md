---
title: WO-01 — Halaman import kunjungan + unduh template
description: UI admin untuk unduh template, dry-run preview, dan commit import CSV/XLSX kunjungan di /visits; backend & API client sudah siap.
status: complete
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-01 — Halaman import kunjungan (UI)

## Konteks

Import kunjungan saat ini hanya bisa dilakukan via API — tidak ada halaman UI
(dipakai oleh WO-09 topic Data Kunjungan `1793689085891`, 3 Nov 2026). Klien
API frontend sudah disiapkan di `src/api/visit.ts` tapi belum dipakai komponen
UI manapun. Topic ini menambahkan halaman import + unduh template di admin SPA
(`sub_app/webapp`).

Endpoint backend yang sudah ada — **tidak perlu perubahan backend**:

| Endpoint | Fungsi |
|---|---|
| `GET /api/admin/visit-template?format=xlsx\|csv` | unduh template |
| `POST /api/admin/visit-template/validate` | validasi file |
| `POST /api/admin/visit-template/import?dry_run=1` | staging + laporan |
| `POST /api/admin/visit-template/import` | commit batch |

## Lingkup

1. Tombol "Import" di `VisitListPage` (`/visits`) → halaman `/visits/import`
   (atau modal — ikuti pola UI yang ada):
   - pilih file CSV/XLSX,
   - unduh template xlsx & csv dari halaman yang sama.
2. Alur **wajib dry-run dulu**: `dry_run=1` → tampilkan summary
   (total/created/skipped/rejected) + daftar baris bermasalah beserta
   alasannya SEBELUM commit; konfirmasi eksplisit user untuk commit.
3. Commit → tampilkan `ImportBatchReport` (batch_id, summary, hasil per baris).
4. RBAC: guard permission yang sama dengan backend (lihat WO-06 plugin visit
   — permission import); viewer tanpa permission → tombol tersembunyi + guard
   level halaman.
5. (Opsional / fase 2) Riwayat batch: daftar `visit_import_batches` + hasil
   per baris untuk audit ulang.

## Acceptance Criteria

- AC-1: Unduh template xlsx & csv berfungsi dari UI.
- AC-2: Dry-run menampilkan summary + alasan tolak per baris, tanpa mengubah data.
- AC-3: Import file yang sama 2× → created=0 (skipped), tidak ada duplikat
  untuk baris ber-HP (idempotensi sudah terbukti di WO-09).
- AC-4: `npm run build` hijau; Playwright alur utama (dry-run → commit →
  hasil terlihat di `/visits`); RBAC teruji.

## Catatan penting (dari bukti WO-09)

- **177 kunjungan (11%) tanpa HP ternormalisasi** → kebijakan dedup backend
  saat ini `phone_then_time` (`plugins/visit/services/import.go:39-57`):
  baris ber-HP didedup dengan kunci `(phone_e164, scheduled_at)`; baris
  **tanpa HP hanya dilewati bila nama dan waktu kunjungan sama persis**,
  sisanya dibuat kunjungan baru. UI memperingatkan bila summary menunjukkan
  baris tanpa HP, dan menyarankan hapus master dulu untuk re-import total.
- Parser backend menangani BOM + CRLF dari ekspor Notion — file boleh
  diunggah apa adanya.

## Catatan Implementasi (Dev)

Status: **review** — implementasi frontend selesai, build & E2E hijau.

### File yang diubah

| File | Perubahan |
|---|---|
| `sub_app/webapp/src/pages/admin/visits/ImportPage.tsx` | **baru** — halaman `/visits/import` (unduh template, uji kering, konfirmasi, laporan batch) |
| `sub_app/webapp/src/App.tsx` | route `/visits/import` (sebelum `/visits/:id`) |
| `sub_app/webapp/src/navigation/menu.ts` | item nav "Import Kunjungan" di grup `kunjungan` |
| `sub_app/webapp/src/pages/admin/visits/VisitListPage.tsx` | tombol "Import" di header (hanya `visit.write`) |
| `sub_app/webapp/src/api/visit.ts` | tipe `ImportBatchRow`, `ImportBatchReport.rows` bertipe, fix `Content-Type: multipart/form-data` |

Tanpa perubahan backend/Go/migrasi.

### Deviasi dari WO (dan alasannya)

1. **Fix multipart di `api/visit.ts`** — axios instance default memakai
   `Content-Type: application/json`, sehingga upload multipart terkirim sebagai
   JSON dan backend jatuh ke fallback body mentah ⇒ semua baris ditolak
   (`kolom wajib "Nama" tidak ditemukan`). Tanpa fix ini fitur tidak bisa
   dipakai sama sekali. Pola sama dengan `api/wh.ts` dan `api/hsh.ts`.
2. **Tipe `ImportBatchRow` + pembacaan `GET /visit/import-batches/:id`**
   setelah uji kering. Respons `import?dry_run=1` tidak membawa field nomor HP
   per baris dan selalu melaporkan `created=0`, sedangkan WO mewajibkan
   peringatan baris tanpa HP. Endpoint batch report sudah ada (read-only,
   guard `visit.read`) — tidak ada endpoint baru.
3. **Summary uji kering menampilkan "Siap diimpor N"** (`total - rejected`),
   bukan "Dibuat 0", karena dry-run hanya staging. Label commit tetap memakai
   `created/skipped/rejected` asli dari backend.
4. **Koreksi teks peringatan tanpa HP** — kebijakan dedup backend saat ini
   `phone_then_time`, bukan "selalu buat baru": baris tanpa HP hanya dilewati
   bila nama dan waktu kunjungan sama persis. Teks UI disesuaikan agar tidak
   menyesatkan (verifikasi Manager: `services/import.go:39-57,436`).

### Review Manager

Commit `92682c9` terverifikasi (5 file, semua frontend; tidak di-push).
4 deviasi diterima dengan alasan sah; AC-1..4 + RBAC teruji sesuai bukti
Dev dan spot-check Manager. **Status: complete.**

### Bukti pengujian

- `npx tsc -b` bersih; `npm run build` hijau.
- Playwright (SPA ter-deploy via Tailscale): AC-1 unduh xlsx & csv, AC-2
  dry-run (Total 3 / Siap diimpor 2 / Ditolak 1) + peringatan tanpa HP +
  konfirmasi eksplisit, AC-3 import dua kali → `created=0, skipped=2`,
  AC-4 baris baru tampil di `/visits`.
- RBAC: viewer → tombol Import & tombol uji kering tidak ada, seksi impor
  diganti pesan izin; akun tanpa `visit.read` → guard 403.
- Dry-run tidak menulis: jumlah baris visit tetap sebelum/sesudah.
- Data uji & akun uji dibersihkan kembali ke baseline.
