---
title: WO-04 — Void (batalkan) satu batch import kunjungan (fase 3)
description: Endpoint POST /import-batches/:id/void untuk mengembalikan hasil satu batch commit + tombol "Batalkan batch" di detail riwayat; butuh kolom visit_id di visit_import_rows.
status: cancelled
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-04 — Void (batalkan) satu batch import kunjungan (fase 3)

> **DIBATALKAN (1 Des 2026, keputusan owner):** isi WO ini digabung ke
> **WO-03** (fase 2+3 dikerjakan sebagai satu paket). Lanjutkan pekerjaan
> dari WO-03 bagian Lingkup B. File ini dipertahankan sebagai catatan
> analisis; jangan dikerjakan.

## Konteks

Lanjutan fase 2 (WO-03): dengan riwayat batch tampil, audit saja belum cukup
— kalau file salah unggah, koreksi masih manual satu per satu. Owner
memutuskan (chat, 1 Des 2026) fase 3 dicatat sebagai WO berikutnya:
**batalkan (void) satu batch utuh** dari halaman riwayat.

Temuan analisis (Manager, 1 Des 2026) yang memengaruhi desain:

- `visit_import_rows` **belum menyimpan tautan ke kunjungan yang dibuat**
  (tidak ada kolom `visit_id` — lihat `plugins/visit/model/models.go:109`).
  Void yang presisi butuh **perubahan skema**: tambah kolom `visit_id` di
  `visit_import_rows`, diisi saat commit untuk baris ber-action `created`.
  Tanpa itu void hanya bisa menebak lewat dedup key — tidak aman.
- Baris ber-action `updated` **tidak bisa dikembalikan otomatis** (tidak ada
  snapshot nilai sebelum impor). Void harus jujur: baris updated ikut
  dilaporkan sebagai "tidak dapat dikembalikan otomatis", bukan di-revert
  diam-diam.

## Prasyarat

- WO-03 (riwayat batch) selesai — UI void diletakkan di detail riwayat.

## Lingkup

### Backend (plugin visit)

1. **Migrasi skema**: kolom `visit_id` (nullable string) di
   `visit_import_rows`; commitImport mengisi `visit_id` untuk setiap baris
   yang action-nya `created`.
2. **Service** `VoidImportBatch(id, recordedBy)`:
   - hanya batch ber-status **committed** dan `dry_run=false` yang boleh
     di-void; batch dry-run/staged/failed → ditolak dengan alasan;
   - dalam satu transaksi: hapus kunjungan yang tertaut (via `visit_id`)
     untuk baris `created`, set status batch → `voided` (nilai status baru),
     simpan `voided_by`/waktu void di batch;
   - baris `updated`/`skipped` tidak diubah, hanya dilaporkan;
   - idempoten: void pada batch yang sudah `voided` → no-op atau pesan jelas.
3. **Endpoint** `POST /api/admin/visit/import-batches/:id/void` — RBAC
   `visit.write` (aksi tulis); response = ringkasan void (dihapus N, tidak
   dapat dikembalikan M).
4. **Unit test**: void sukses, void batch dry-run ditolak, void ganda
   idempoten, baris updated dilaporkan tanpa diubah.

### Frontend (webapp)

5. **Detail riwayat batch** (lanjutan kartu riwayat WO-03): tombol
   **"Batalkan batch"** — hanya untuk batch committed, hanya untuk pengguna
   dengan `visit.write` (viewer → tersembunyi); modal konfirmasi menjelaskan
   konsekuensi (kunjungan yang dibuat batch ini akan dihapus).
6. Setelah void: badge/status batch berubah jadi **"Dibatalkan"** dan
   ringkasan void tampil; daftar riwayat ikut menyegarkan status.

## Di luar scope (jangan dikerjakan)

- Revert nilai lama untuk baris `updated` (butuh snapshot before-image —
  open item terpisah jika suatu saat dibutuhkan).
- Hapus baris staging/riwayat itu sendiri (riwayat tetap tersimpan untuk
  audit — void hanya mengembalikan data kunjungan).
- Modul lain & refactor shared.

## Acceptance Criteria

- AC-1: Commit impor mengisi `visit_id` pada setiap baris `created`
  (migrasi berjalan, data lama tetap aman dengan `visit_id` NULL).
- AC-2: Void batch committed menghapus kunjungan buatan batch tersebut dan
  menandai batch `voided` — dalam satu transaksi, tanpa sisa yatim.
- AC-3: Void pada batch dry-run/staged/failed ditolak; void ganda tidak
  menghapus dua kali.
- AC-4: Tombol "Batalkan batch" hanya muncul untuk batch committed dan
  pengguna `visit.write`; viewer tidak melihatnya; konfirmasi eksplisit
  sebelum eksekusi.
- AC-5: `go test` plugin visit hijau; `npm run build` hijau; Playwright:
  impor → void dari detail riwayat → kunjungan hilang dari daftar, batch
  bertanda Dibatalkan.

## Catatan

- Open item: revert baris `updated` (butuh before-image) — hanya jika
  dibutuhkan nyata.
- Open item penyeragaman riwayat batch ke modul lain tetap terpisah.
