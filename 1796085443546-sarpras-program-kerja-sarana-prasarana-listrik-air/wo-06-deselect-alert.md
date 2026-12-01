---
title: 'WO-06: Batalkan Pilihan Penawaran (Deselect) + Perbaikan Alert RAB Kosong'
description: 'Keputusan owner 2026-12-01: endpoint deselect atomik (dipilih→masuk; project kembali menunggu_penawaran bila sebelumnya disetujui), tombol "Batalkan pilihan" di UI, dan panel selisih netral saat RAB kosong (temuan WO-05 #2 & #3). Pemulihan data awal lewat endpoint baru — koreksi SQL hanya fallback.'
status: complete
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
| `POST /admin/projects/quotations/:quotation_id/unselect` | write | tx atomik: (1) target wajib `status='dipilih'` (selain itu **400** "bukan penawaran terpilih"); (2) `UPDATE project_quotations SET status='masuk' WHERE id=?`; (3) project kembali ke `menunggu_penawaran` **hanya** bila statusnya `disetujui` — status lain (`berjalan` dst.) **tidak** disentuh; (4) edit-lock D-8: ditolak 400 bila project `selesai`/`dibatalkan`; (5) COMMIT — partial unique index tetap menjaga invariant. Respons: `{quotation, project}`. *(Jalur diselaraskan ke grup route aktual — keputusan Manager 2026-12-01, mengikuti keberatan #1 WO-06.)* |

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

## Catatan Implementasi (Dev)

### Klarifikasi kontrak sebelum koding (dikonfirmasi ke Manager)

WO-06 menulis path `POST /admin/project-quotations/:quotation_id/unselect`, tetapi
seluruh route plugin `projects` berada di satu grup `api.Group("/admin/projects")`
(`plugins/projects/plugin.go:74`), sehingga pasangan `select` yang ada berbunyi
`POST /api/admin/projects/quotations/:id/select`. Dua opsi diajukan ke Manager
(kontrak permanen, tidak boleh ditebak): grup lama vs grup baru literal.

**Keputusan Manager (2026-12-01): pakai grup yang sudah ada** →
`POST /api/admin/projects/quotations/:quotation_id/unselect`.

Alasan teknis: guard `RequireWriteAccess(projects.write)` dan middleware sudah
terpasang pada grup tersebut; grup baru akan menduplikasi middleware dan membuat
`select`/`unselect` duduk di dua prefix berbeda. Penyimpangan dari teks literal
WO-06 dicatat di sini dan di komentar `plugin.go:91-96`.

### BAGIAN B — backend

- `plugins/projects/services/quotation.go` — `UnselectQuotation` (cermin
  `SelectQuotation`, transaksi tunggal):
  1. `quotationProjectID` → 404 bila penawaran tiada;
  2. `guardEditableProject` → 400 bila project `selesai`/`dibatalkan` (D-8);
  3. baca status target; selain `dipilih` → `ErrInvalid` 400
     `penawaran ini bukan penawaran terpilih (status "…")`;
  4. `UPDATE project_quotations SET status='masuk' WHERE id AND project_id AND status='dipilih'`
     — predikat status membuat dua permintaan bersamaan tidak bisa sama-sama
     berhasil; `RowsAffected == 0` → `ErrConflict` (409, race), bukan sukses palsu;
  5. `UPDATE projects SET status='menunggu_penawaran' WHERE id AND status='disetujui'`
     — **hanya** dari `disetujui`; `berjalan`/`ditunda`/`draft` sengaja tidak
     disentuh agar unselect tidak memundurkan eksekusi lapangan (D-5);
  6. `touchProject` + COMMIT; partial unique index tetap menjaga ≤1 `dipilih`.
  `SelectQuotation` TIDAK diubah (larangan WO-06).
- `plugins/projects/handlers/quotation.go` — `UnselectQuotation` + godoc swagger
  (`@Router … /unselect [post]`, `@Success 200 {object} UnselectQuotationResponse`,
  400/404/409).
- `plugins/projects/handlers/handlers.go` — `UnselectQuotationResponse`
  (`{quotation, project}`), sengaja nama domain sendiri walau bentuknya identik
  dengan `SelectQuotationResponse` supaya swagger terbaca jelas.
- `plugins/projects/plugin.go` — route `g.POST("/quotations/:quotation_id/unselect", write, …)`
  tepat di bawah `select`, dengan komentar alasan path.
- `plugins/projects/services/project_db_test.go` — 4 test skip-pattern
  (`newTestService`), semuanya **PASS** (bukan skip) di DB dev:

  ```
  --- PASS: TestUnselectQuotationRestoresPreviousState   (W6-1)
  --- PASS: TestUnselectQuotationRejectsNonSelected      (W6-2 non-dipilih)
  --- PASS: TestUnselectQuotationKeepsRunningProjectStatus (W6-2 berjalan)
  --- PASS: TestUnselectQuotationRejectsLockedProject    (W6-2 selesai/D-8)
  ```

  Test `KeepsRunningProjectStatus` mengikuti alur nyata: select saat
  `menunggu_penawaran`, lalu PATCH ke `berjalan`, lalu unselect → quotation
  `masuk`, project **tetap** `berjalan`.
  `RejectsLockedProject` memastikan penawaran **tetap** `dipilih` setelah 400
  (mutasi tidak setengah jalan).

Sengaja **tidak** membuka jalur `PATCH /quotations/:id` status `dipilih → masuk`;
endpoint itu tetap menolak (diverifikasi: `patch=400 "status penawaran terpilih
hanya lewat endpoint select"`). Deselect hanya lewat endpoint baru.

### BAGIAN C — frontend

- `src/api/projects.ts` — tambahan kontrak **satu-satunya**:
  `UnselectQuotationResult` (alias `SelectQuotationResult`) + `unselectQuotation(id)`.
  Tidak ada perubahan tipe/field lain.
- `src/pages/admin/projects/QuotationSection.tsx`:
  - tombol **"Batalkan pilihan"** (`RotateCcw`) pada kartu berstatus `dipilih`,
    hanya saat `mutable` (punya `projects.write` dan project belum terkunci);
  - `ConfirmDialog` menjelaskan konsekuensi: penawaran kembali `masuk`, program
    tanpa penawaran terpilih, **dan** status program turun ke *menunggu
    penawaran* **hanya bila** statusnya `disetujui` (bila bukan, dialog
    menampilkan "Status program saat ini X; status itu tidak diubah");
  - `doUnselect` memakai status project SEBELUM aksi untuk memilih toast:
    "Pilihan dibatalkan. Program kembali ke tahap menunggu penawaran." vs
    "Pilihan dibatalkan. Status program tetap berjalan.";
  - seluruh teks status memakai `projectStatusLabel` (bukan enum mentah).
- `src/pages/admin/projects/ProjectDetailPage.tsx` — `ComparisonPanel`
  (temuan WO-05 #3): `hasRab = detail.rab_total > 0`; bila tidak ada RAB maka
  (a) Alert "Penawaran melebihi RAB" **tidak** dirender, (b) kolom Selisih
  menampilkan `—` (bukan `-Rp …`), (c) muncul teks netral
  **"Belum ada RAB — penilaian selisih belum tersedia."**
  Penilaian over hanya mungkin bila ada pagu untuk dibandingkan.

### BAGIAN D — pemulihan data awal (lewat ENDPOINT, tanpa SQL)

Tidak ada SQL yang dijalankan. Seluruh pemulihan memakai endpoint baru:

```
POST /api/admin/projects/quotations/01a22fe9-a147-70a4-8ce3-a88759588efe/select     → 200
  quotation.status=dipilih  project.status=disetujui  selected_total=6935000  difference=5565000
POST /api/admin/projects/quotations/01a22fe9-a147-70a4-8ce3-a88759588efe/unselect   → 200
  quotation.status=masuk    project.status=menunggu_penawaran  selected_total=0  difference=12500000
```

Uji negatif (semua sesuai kontrak):

| Kasus | Hasil |
|---|---|
| unselect saat penawaran berstatus `masuk` | **400** `penawaran ini bukan penawaran terpilih (status "masuk")` |
| `PATCH /quotations/:id` `dipilih → masuk` (jalur lama) | **400** `status penawaran terpilih hanya lewat endpoint select` |
| unselect tanpa token | **401** |

Kondisi akhir kedua program (diverifikasi via API):

```
Jaringan Listrik  listrik  menunggu_penawaran  rab=0         sel=0  0/4
Jaringan Air      air      menunggu_penawaran  rab=12500000  sel=0  0/4
```

Detail Air: `project=menunggu_penawaran`, `quotation=masuk` (6.935.000),
`budget=Rangka & tandon air 1050 liter, 5 m, 12.500.000`, 4 task, 0 foto —
persis state STEP 0(b) WO-05.

### Smoke UI (`http://100.125.175.34:8082/app`)

1. Detail **Jaringan Listrik** dengan penawaran terpilih tapi RAB kosong:
   panel menampilkan `Total RAB Rp 0` / `Penawaran terpilih Rp 2.940.000` /
   `Selisih —` + teks netral; **Alert "Penawaran melebihi RAB" tidak muncul**
   (sebelum perbaikan: muncul).
2. Klik **"Batalkan pilihan"** pada kartu `dipilih` → dialog konfirmasi →
   `Ya, batalkan` → status program berubah `Disetujui` → **Menunggu penawaran**,
   panel "Penawaran terpilih: Belum dipilih", tombol kembali jadi
   `Tolak`/`Pilih`, toast "Pilihan dibatalkan. Program kembali ke tahap menunggu
   penawaran."
3. Siklus kedua: `Pilih` → `Disetujui` → `Batalkan pilihan` →
   `Menunggu penawaran` lagi. Dua kali berturut-turut, tanpa state nyangkut.
4. Kedua program kembali ke `menunggu_penawaran` (state STEP 0(b) WO-05).

### Verifikasi

```
gofmt -l plugins/projects                                  → kosong
go build ./...                                             → BUILD_OK
go vet ./...                                               → VET_OK
go test ./plugins/projects/...                             → ok (projects, model, services)
./build.sh                                                 → swagger byte-identik, biner dibuat
cd sub_app/webapp && npx tsc -b --noEmit                   → bersih
cd sub_app/webapp && npm run build                         → ✓ built
docs/swagger/swagger.json                                  → berisi /select DAN /unselect
```

Server container di-restart (`kill -9 <pid>` + `nohup ./bin/server`) agar endpoint
baru benar-benar aktif saat smoke — tanpa itu swagger sudah berubah tetapi route
belum hidup.

## Catatan Implementasi (Dev) — Wrap-up Dokumentasi (docs-only)

- `docs/projects.md:26` — judul bagian 2 ditambah "(18 endpoint)" supaya jumlah
  endpoint terbaca tanpa menghitung baris tabel; angka diverifikasi dengan
  `grep -cE '^\| (GET|POST|PATCH|DELETE) '` pada blok tabel (hasil: 18).
- `docs/projects.md:43` — baris endpoint `POST /quotations/:quotation_id/unselect`
  ditambahkan tepat SETELAH `select` agar pasangan pilihan/batal-pilihan terbaca
  berurutan; guard `write` dan tiga konsekuensi (kembali `masuk`; project
  `menunggu_penawaran` hanya dari `disetujui`; 400 bila bukan terpilih atau
  project `selesai`/`dibatalkan` per D-8) diringkas dalam satu sel.
- `docs/projects.md:82` — daftar endpoint yang mengembalikan **agregat** ditambah
  `unselect`; tanpa ini pembaca bisa mengira respons-nya baris tunggal lalu lupa
  me-refresh `GET /:id` (jebakan yang sudah tercatat untuk mutasi anak).
- `docs/projects.md:102` — langkah alur disisipkan sebagai **langkah 6
  "Batalkan pilihan" (opsional)** dan nomor 6–8 lama bergeser jadi 7–9; sifat
  opsional ditulis eksplisit agar alur utama (pilih → eksekusi) tidak terlihat
  wajib melewati deselect.
- `docs/projects.md:128` — peta transisi status diberi pasangan kebalikan:
  `disetujui → menunggu_penawaran` hanya lewat `unselect`, bukan `PATCH`
  (konsisten dengan larangan membuka jalur PATCH yang sudah ditegakkan kode).
- `docs/projects.md:155` — semantik selisih TIDAK diubah (positif = hemat,
  negatif = over, nol = pas); ditambah paragraf khusus `rab_total = 0`: Selisih
  tampil `—` + teks netral, tanpa Alert over (temuan WO-05 #3, kini perilaku nyata
  di `ProjectDetailPage.tsx`).
- `docs/projects.md:170` — catatan usang "tidak ada endpoint deselect / keputusan
  final" DIHAPUS dan diganti pernyataan bahwa pembatalan sah lewat `unselect`
  sementara `PATCH` ke/dari `dipilih` tetap 400; batasan "program tanpa RAB
  menampilkan Alert melebihi RAB" juga diganti karena sudah tidak berlaku.
- Commit: `git add docs/projects.md` (path eksplisit; `-a` dilarang karena ada sesi
  lain di working tree yang sama). Tanpa perubahan kode/API/UI pada wrap-up ini.
