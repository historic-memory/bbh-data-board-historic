---
title: WO-03 — Riwayat batch import + void batch di Template kunjungan (fase 2+3, digabung)
description: Endpoint list batch, kartu "Riwayat batch import", plus void satu batch (migrasi visit_id, POST /:id/void, tombol Batalkan batch) — satu paket kerja.
status: planned
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-03 — Riwayat batch import + void batch di Template kunjungan (fase 2+3, digabung)

## Keputusan owner (chat, 1 Des 2026)

- Buat lengkap untuk **modul kunjungan dulu**.
- Batch dry-run **ikut tampil** di riwayat dengan badge "Uji kering".
- Viewer (read-only) **boleh melihat** riwayat (konsisten RBAC `visit.read`).
- WO-04 (void) **digabung ke WO ini** — dikerjakan sebagai satu paket;
  WO-04 asli dibatalkan (lihat catatan di akhir file).

## Latar

- WO-02 menunda "Riwayat batch import" karena backend hanya punya endpoint
  per batch (`GET /api/admin/visit/import-batches/:id`,
  `plugins/visit/plugin.go:104`) — belum ada endpoint list.
- Data batch sudah lengkap di `visit_import_batches`
  (`plugins/visit/model/models.go:88`): id, filename, format, status,
  dry_run, counters, created_by, created_at.
- `visit_import_rows` **belum menyimpan tautan ke kunjungan yang dibuat**
  (tanpa kolom `visit_id`, `plugins/visit/model/models.go:109`) — void yang
  presisi butuh migrasi skema. Void menebak lewat dedup key = tidak aman.
- Baris `updated` tidak bisa di-revert otomatis (tidak ada snapshot nilai
  lama) — void melaporkannya "tidak dapat dikembalikan otomatis".

## Lingkup

### A. Riwayat batch (fase 2)

1. **Backend**: service `ListImportBatches` — `visit_import_batches`
   terbaru-dulu, pagination (limit/offset) + total; endpoint
   `GET /api/admin/visit/import-batches`, RBAC `visit.read`.
2. **Frontend**: API client `listImportBatches()` di `src/api/visit.ts`;
   kartu **"Riwayat batch import"** di
   `src/pages/admin/visits/TemplatePage.tsx` — tabel waktu, nama file,
   badge Uji kering/Commit, status, counter (dibuat/diperbarui/dilewati/
   ditolak), pembuat; klik baris → **detail laporan batch** (reuse endpoint
   `:id` + view laporan WO-01); pagination mengikuti pola list repo.

### B. Void batch (fase 3)

3. **Migrasi skema**: kolom `visit_id` (nullable string) di
   `visit_import_rows`; commitImport mengisinya untuk baris action
   `created`.
4. **Backend**: service `VoidImportBatch(id, recordedBy)` — hanya batch
   committed & non-dry-run; satu transaksi: hapus kunjungan via `visit_id`,
   status batch → `voided` (+ `voided_by`/waktu); baris `updated`/`skipped`
   tidak diubah, hanya dilaporkan; idempoten. Endpoint
   `POST /api/admin/visit/import-batches/:id/void`, RBAC `visit.write`;
   response = ringkasan (dihapus N, tidak dapat dikembalikan M).
5. **Frontend**: tombol **"Batalkan batch"** di detail riwayat — hanya batch
   committed & pengguna `visit.write` (viewer → tersembunyi); modal
   konfirmasi dengan penjelasan konsekuensi; setelah void: badge
   **"Dibatalkan"** + ringkasan void, daftar ikut menyegarkan.

### Penjagaan kualitas

6. Unit test backend (list, void sukses, void dry-run ditolak, void ganda
   idempoten, baris updated dilaporkan) — pola `import_db_test.go`.
7. `go test` plugin visit hijau; `npm run build` hijau; Playwright: impor →
   batch muncul di riwayat → buka detail → void → kunjungan hilang dari
   daftar, batch bertanda Dibatalkan. Update docs modul kunjungan.

## Di luar scope

- Revert nilai lama baris `updated` (butuh before-image — open item).
- Hapus baris staging/riwayat itu sendiri (riwayat tersimpan untuk audit).
- Riwayat/void untuk modul lain (secondary, residents, needs, warehouse,
  sec, hsh) — keputusan penyeragaman terpisah.
- Refactor TemplatePage jadi komponen shared; plugin selain `visit`.

## Acceptance Criteria

- AC-1: `GET /api/admin/visit/import-batches` — daftar terbaru-dulu + total,
  pagination, RBAC `visit.read`, tanpa hak → 403.
- AC-2: Kartu "Riwayat batch import" tampil lengkap (termasuk batch
  dry-run); klik baris membuka detail laporan konsisten dengan laporan
  WO-01.
- AC-3: Commit mengisi `visit_id` pada baris `created`; migrasi aman untuk
  data lama (NULL).
- AC-4: Void batch committed menghapus kunjungan buatan batch & menandai
  `voided` dalam satu transaksi tanpa sisa yatim; void batch dry-run/
  staged/failed ditolak; void ganda tidak menghapus dua kali.
- AC-5: Tombol "Batalkan batch" hanya untuk batch committed + `visit.write`;
  konfirmasi eksplisit sebelum eksekusi; setelah void badge "Dibatalkan".
- AC-6: Semua test & build hijau (AC penjagaan kualitas poin 7).

## Catatan

- Open item: revert baris `updated` (before-image) — hanya jika dibutuhkan.
- Open item penyeragaman riwayat batch ke modul lain — bahas terpisah.
- WO-04 lama (void) dibatalkan karena digabung ke WO ini.
