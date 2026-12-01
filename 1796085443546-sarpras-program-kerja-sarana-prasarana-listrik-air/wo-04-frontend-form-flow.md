---
title: 'WO-04: Frontend Projects — Form, Penawaran, Keputusan, RAB & Upload Foto'
description: 'Semua mutasi UI module projects: dialog Program Baru/edit (draft), tombol transisi status, CRUD task inline, dialog Penawaran (repeater line item + live total), aksi Pilih/Tolak penawaran, CRUD RAB inline, panel perbandingan interaktif, upload foto multipart + lightbox, hapus project draft. Pola FacilityFormModal + IngestUploadPanel.'
status: planned
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-04: Frontend `projects` — Form, Penawaran, Keputusan, RAB & Upload Foto

## Referensi

- SPEC `spec.md`: §5.1-5.4 (sequence = alur UI), D-5 (transisi), D-6 (select), D-7 (notes), D-8 (hapus draft); AC-3, AC-4, AC-5, AC-8 (UI), plus AC-9/11 lanjutan.
- Master index `work-order.md` → peta Frontend; API = `src/api/projects.ts` dari **WO-03** (tidak ada endpoint baru; bila butuh → balik ke Manager).

## Ruang Lingkup (DO)

Semua komponen baru di `src/pages/admin/projects/`; pola state manual + `Modal/Field/Input/Select/Alert` + `toast.push` + `statusOf(err)` 409/400 (pola `FacilityFormModal.tsx:21-34,49-87,89-126`).

1. **`ProjectFormModal.tsx`** (create + edit, mode dipilih via props + `key` remount):
   - Field: `title*` (Input), `category*` (Select listrik/air/bangunan/lainnya), `scope_type` (Select jangka_pendek/jangka_panjang), `target_duration_weeks` (Input number), `start_date`/`target_end_date` (Input date), `notes` (Textarea + hint "belum termasuk…").
   - Validasi manual (title & category wajib) → `createProject` / `patchProject`; sukses → toast + `onSaved()` + close; create → navigasi ke `/projects/:id` (§5.1).
2. **List page (WO-03) ditambah aksi** (bila `projects.write` — cek via `PermissionGate` permission="projects.write"):
   - Tombol **`+ Program Baru`** → `ProjectFormModal`.
   - Menu aksi per baris (draft): Edit, Hapus (confirm → `deleteProject` → toast → refresh; 409 dari API ditampilkan via `errorMessage`).
3. **Detail page — Ringkasan**: tombol **Edit** (draft saja) + tombol **transisi status** sesuai peta WO-02:
   `draft→menunggu_penawaran` ("Ajukan ke vendor"), `disetujui→berjalan` ("Mulai kerja"), `berjalan→selesai` ("Selesaikan"), `→ditunda`, `→dibatalkan` (semua confirm dialog; PATCH `status`; invalid → tampilkan pesan API).
4. **Item Pekerjaan**: form inline tambah task (title*, target_date) → `createTask`; toggle status task (klik badge → PATCH `status` cycle todo→berjalan→selesai) → `patchTask`; hapus task (confirm). Terkunci bila project `selesai`/`dibatalkan` (tampilkan hint, tombol disabled).
5. **`QuotationDialog.tsx`** (+ tombol **`+ Penawaran`** di seksi Penawaran):
   - Field: `vendor_name`, `received_date` (date), `notes` (Textarea berjudul "Catatan eksklusi (belum termasuk…)" — D-7).
   - **Repeater line item**: baris = name*, qty (number step 0.01), unit (Select: buah/roll/box/ok/ls/unit/m + opsi lain), unit_price (number rupiah) + tombol hapus baris; preview `line_total` & **Total** live (`formatRupiah`; hanya preview — recalc final tetap server, AC-4).
   - Submit `createQuotation` / `patchQuotation` (items full-replace); sukses → toast + refresh detail (§5.2).
6. **Keputusan penawaran (§5.3)**:
   - Tombol **`Pilih`** pada kartu quotation → Modal konfirmasi menampilkan RAB total vs total quotation ini → `selectQuotation` → refresh; kartu terpilih diberi highlight + `QuotationStatusBadge dipilih`.
   - Tombol **`Tolak`** (status `masuk` saja) → confirm → `patchQuotation({status:'ditolak'})`.
   - Kartu `dipilih`: tombol Pilih/Tolak disembunyikan.
7. **RAB (Anggaran)**: baris form inline tambah (name*, unit, volume, unit_price) → `createBudgetItem`; edit per baris (PATCH); hapus (confirm); footer Grand Total; kartu perbandingan RAB vs penawaran terpilih + selisih berwarna (success/danger, `formatRupiah`).
8. **Dokumentasi**:
   - Tombol **`+ Tambah Foto`**: hidden input `accept="image/jpeg,image/png,image/webp"` + ref (pola `IngestUploadPanel.tsx:184-190`); pilih `entity_type` target (project/task/quotation tergantung seksi — default `project` di seksi Dokumentasi); caption Input; validasi klien ext + ≤8 MiB (pola `validateFile` :26-41); upload `uploadPhoto` (FormData + header multipart eksplisit) → toast + refresh grid; error 413/415/503 dipetakan jelas (`toApiFailure`).
   - Tombol hapus per foto (confirm → `deletePhoto`).
   - **Lightbox**: klik thumbnail → `Modal` besar (img objectURL dari `photoUrl.ts` WO-03) + caption + tombol tutup.
9. **Busy state**: semua tombol submit `loading={saving}` + disabled ganda-klik; refresh via `onSaved`/`reloadToken` (pola existing).

## Di Luar Ruang Lingkup (DON'T)

- Endpoint/API baru (kontrak WO-02 beku); input data awal nyata (WO-05); perubahan `api/projects.ts` kontrak (hanya boleh bugfix kecil dengan alasan di commit); menyentuh halaman modul lain.

## Kriteria Penerimaan (subset SPEC)

| AC | Buktian |
|---|---|
| AC-3 (UI) | Form Program Baru menolak title/category kosong; payload sesuai kontrak. |
| AC-4 (UI) | Dialog Penawaran: tambah/hapus baris me-update preview total; setelah simpan, total di kartu = recalc server. |
| AC-5 (UI) | Pilih penawaran: kartu lain otomatis kembali `masuk`, tepat satu `dipilih`, project maju ke `disetujui` bila sebelumnya `menunggu_penawaran`. |
| AC-8 (UI) | Upload foto jpg/png/webp sukses & muncul di grid; pdf/txt ditolak (415 tampil jelas); >8 MiB ditolak. |
| AC-9/11 lanjutan | Notes eksklusi tampil di dialog & kartu; semua nominal `formatRupiah`. |
| D-8 (UI) | Hapus project hanya ditawarkan saat draft; task/quotation/RAB terkunci saat `selesai`/`dibatalkan`. |

## Verifikasi

```sh
cd sub_app/webapp && npm run build
# smoke manual end-to-end (backend WO-02):
#   + Program Baru → detail → tambah 2 penawaran → Pilih B → panel selisih update
#   → upload foto → lightbox → edit draft → ajukan → mulai → selesai → mutasi terkunci
#   → buat project baru draft → hapus draft sukses; hapus project berjalan → 409 tampil
```
