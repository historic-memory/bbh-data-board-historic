---
title: 'WO-04: Frontend Projects — Form, Penawaran, Keputusan, RAB & Upload Foto'
description: 'Semua mutasi UI module projects: dialog Program Baru/edit (draft), tombol transisi status, CRUD task inline, dialog Penawaran (repeater line item + live total), aksi Pilih/Tolak penawaran, CRUD RAB inline, panel perbandingan interaktif, upload foto multipart + lightbox, hapus project draft. Pola FacilityFormModal + IngestUploadPanel.'
status: complete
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

## Catatan Implementasi (Dev)

Seluruh berkas baru berada di `src/pages/admin/projects/`; tidak ada endpoint baru
(kontrak WO-02 beku) dan `src/api/projects.ts` tidak diubah.

### Berkas baru

1. `ConfirmDialog.tsx:17` — dialog konfirmasi generik (satu-satunya jalur konfirmasi
   untuk hapus/transisi). `onConfirm` yang melempar error menampilkan pesan DI DALAM
   dialog dan dialog tidak menutup, jadi penolakan server (mis. 409) tetap terlihat
   di konteks aksi.
2. `ConfirmDialog.tsx:24` (`describeError`) — pemeta pesan error per-aksi. `errorMessage`
   hanya tahu status (409 = "bentrok dengan data lain"), terlalu kabur untuk "hanya
   draft yang boleh dihapus"; pemanggil bisa memberi teks spesifik tanpa menduplikasi
   logika status.
3. `ProjectFormModal.tsx:37` — create + edit satu komponen (mode ditentukan prop
   `project`); dipakai dari list page (create/edit) dan detail page (edit draft).
   Validasi klien: `title` wajib, `target_duration_weeks` bilangan bulat > 0 (bila
   diisi), `target_end_date` ≥ `start_date`. Alasan tidak memakai dua komponen:
   field-nya identik, memisah hanya menggandakan kode validasi.
4. `ProjectFormModal.tsx` (`onCreated`) — create memanggil `createProject` lalu
   menyerahkan id ke pemanggil untuk navigasi `/projects/:id` (§5.1), sedangkan edit
   memanggil `patchProject` dan hanya refresh. Server menolak PATCH non-draft (409),
   jadi tombol "Ubah" hanya dirender saat status `draft`.
5. `QuotationDialog.tsx:79` — repeater line item; `Row` memakai `key` lokal (bukan id
   server) karena baris baru belum punya id sampai tersimpan.
6. `QuotationDialog.tsx:63` (`lineTotal`) — preview `Math.round(qty * unitPrice)`
   diberi label "server menghitung ulang": angka di UI TIDAK dipakai sebagai nilai
   final, `total_amount` selalu berasal dari respons server (AC-4).
7. `QuotationDialog.tsx` (item submit) — item dikirim sebagai daftar penuh (full
   replace) sesuai kontrak `PatchQuotationInput`; tidak ada endpoint tambah-item
   terpisah, jadi UI tidak boleh berpura-pura menyunting satu baris saja.
8. `QuotationDialog.tsx` (satuan) — memakai `Input` + `<datalist>` alih-alih `Select`
   karena satuan nyata sering di luar daftar umum ("meter", "batang"); `Select`
   memaksa pengguna memilih nilai yang salah. `UNIT_OPTIONS` tetap jadi saran.
9. `PhotoUploadDialog.tsx:26` (`validateFile`) — ekstensi jpg/jpeg/png/webp, berkas
   tidak kosong, ≤ 8 MiB (`PHOTO_MAX_BYTES`, `:8`, sama dengan batas server).
   Divalidasi di klien supaya pengguna tidak menunggu unggah 8 MiB hanya untuk
   ditolak 413.
10. `PhotoUploadDialog.tsx:42` (`photoErrorMessage`) — memetakan 413/415/400/404/503
    ke kalimat spesifik; status lain jatuh ke `errorMessage`.
11. `PhotoUploadDialog.tsx` (target) — satu dialog melayani tiga `entity_type`
    (project/task/quotation) lewat prop `entities`; `defaultEntityType` hanya nilai
    awal, pengguna tetap bisa memilih target lain.
12. `PhotoUploadDialog.tsx` (input) — input berkas disembunyikan + `inputRef`
    (pola `IngestUploadPanel`) agar tombol berlabel bisa dipakai; `accept` membatasi
    dialog OS, `validateFile` tetap jadi penjaga sebenarnya.
13. `ProjectHeaderActions.tsx:129` — peta transisi DISALIN dari
    `plugins/projects/services/status.go`; `menunggu_penawaran → disetujui` sengaja
    TIDAK ada karena status itu hanya dicapai lewat "Pilih" penawaran (D-6/AC-5).
    Menawarkan transisi yang tidak ada di server hanya menghasilkan 400.
14. `ProjectHeaderActions.tsx` (dialog) — menampilkan `projectStatusLabel` (bukan enum
    mentah) supaya konfirmasi terbaca pengguna; enum hanya dipakai di logika.
15. `TaskSection.tsx:34` — status task disiklus lewat badge (tombol), bukan dropdown:
    perubahan di lapangan hampir selalu maju satu langkah, dan siklus tetap
    menyediakan jalan kembali ke `todo`.
16. `TaskSection.tsx` (`locked`) — saat project `selesai`/`dibatalkan` form, tombol
    hapus, dan tombol siklus TIDAK dirender (bukan hanya disabled) + `Alert` D-8;
    aksi yang pasti ditolak server tidak boleh ditawarkan.
17. `QuotationSection.tsx:42` — kartu terpilih diberi highlight (`border-2` +
    `bg-emerald-50/40`) dan tombol Pilih/Tolak disembunyikan pada kartu `dipilih`,
    supaya tepat satu pilihan terlihat dan tidak ada aksi ganda.
18. `QuotationSection.tsx` (`doSelect`) — toast menyebut "maju ke disetujui" HANYA bila
    status sebelumnya `menunggu_penawaran`; backend memakai `WHERE status = ?` sehingga
    project draft tetap draft. Teks yang selalu berbunyi "maju ke disetujui" akan
    menyesatkan (ditemukan saat smoke: project draft tetap draft setelah Pilih).
19. `QuotationSection.tsx` (selisih) — `rab_total − total` bertanda NEGATIF berarti
    penawaran MELEBIHI RAB (merah); positif berarti masih di dalam pagu (hijau).
    Arah ini mengikuti `difference = rab_total − selected_total` di backend
    (`services/project.go`), bukan intuisi "selisih positif = bahaya".
20. `BudgetSection.tsx:54` — form tambah/edit RAB dibuat inline (bukan dialog per
    baris) karena RAB biasanya diisi berurutan; dialog per baris menambah dua klik
    untuk setiap baris.
21. `BudgetSection.tsx` (subtotal) — sel kolom subtotal menampilkan "dihitung server"
    saat mode edit; nilai tidak dihitung ulang di klien agar angka di layar tidak
    pernah berbeda dari hasil recalc server (AC-4).
22. `PhotoSection.tsx:21` — hanya menampilkan foto `entity_type === 'project'`;
    foto milik task/penawaran tampil di kartunya masing-masing supaya tidak muncul
    ganda di dua tempat.
23. `PhotoSection.tsx`/`QuotationSection.tsx` (`PhotoThumb`) — thumbnail memakai
    `photoUrl.ts` (unduh via axios + objectURL) karena endpoint foto butuh Bearer;
    `<img src>` langsung akan 401. Komponen dipindah ke `shared.tsx:101` agar dipakai
    dua seksi tanpa duplikasi.
24. `ProjectDetailPage.tsx` — dipecah menjadi lima seksi (`TaskSection`,
    `QuotationSection`, `BudgetSection`, `PhotoSection`, `ComparisonPanel`) supaya
    halaman tidak lagi memuat markup mutasi inline; `reload()` sengaja TIDAK
    mengosongkan layar (`state` tetap `ready`) agar seksi tidak berkedip skeleton
    setiap satu item ditambahkan.
25. `ProjectDetailPage.tsx` (dialog foto dari kartu penawaran) — entri penawaran yang
    dituju diletakkan paling depan di `entities`; `PhotoUploadDialog` memilih entri
    pertama yang tipenya cocok, sehingga klik "Foto" pada kartu langsung menargetkan
    penawaran itu tanpa menambah prop baru.
26. `ProjectListPage.tsx` (`openEdit`) — mode edit mengambil detail lewat `getProject`
    alih-alih membentuk objek dari `ProjectRow` (yang sudah di-flatten); field
    opsional (tanggal, notes) harus persis seperti server.
27. `ProjectListPage.tsx` (`describeDeleteError`) — 409 pada hapus SELALU berarti
    status bukan draft lagi, jadi pesannya dibuat spesifik + saran muat ulang.
28. `ProjectListPage.tsx` (kolom Aksi) — Ubah/Hapus dirender `disabled` untuk status
    non-draft (bukan disembunyikan) agar pengguna tahu aksi itu ada tetapi tidak
    tersedia; `columnCount` ikut menyesuaikan `canWrite` supaya `colSpan` state kosong
    tetap benar.

### Verifikasi

- `cd sub_app/webapp && npx tsc -b --noEmit` → bersih.
- `cd sub_app/webapp && npm run build` → sukses (hanya peringatan chunk > 500 kB
  yang sudah ada sebelumnya).
- Smoke end-to-end di `http://100.125.175.34:8082/app` (backend WO-02 di container
  `app`): Program Baru (validasi judul wajib) → detail draft → tambah 3 task (siklus
  badge `todo→berjalan`) → tambah 2 item RAB + edit harga inline (Grand Total ikut
  berubah) → 2 penawaran (preview total benar, kartu = recalc server) → Pilih
  penawaran (kartu lain kembali `masuk`, tepat satu `dipilih`, toast akurat) → upload
  foto + lightbox → Ajukan ke vendor (`menunggu_penawaran`) → Pilih (project jadi
  `disetujui`) → Mulai kerjakan (`berjalan`) → Selesaikan (`selesai`) → keempat seksi
  terkunci & semua tombol/hapus hilang → hapus project draft sukses → hapus project
  yang statusnya sudah berubah dari draft → 409 tampil jelas di dalam dialog.
- Viewport ~390 px: tabel RAB/penawaran scroll di dalam wrapper-nya sendiri; tidak ada
  elemen modul projects yang memaksa halaman melebar.
- Data uji (4 project, 1 foto, storage) dihapus kembali setelah smoke; DB dev kembali
  ke kondisi awal.
