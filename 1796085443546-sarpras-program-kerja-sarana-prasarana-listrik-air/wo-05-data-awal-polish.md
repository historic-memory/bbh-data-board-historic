---
title: 'WO-05: Data Awal Program Listrik & Air + Smoke Test + Dokumentasi'
description: 'Konfirmasi angka ambigu ke owner, input data awal 2 program (Jaringan Listrik & Jaringan Air) via API/UI sesuai dokumen sumber + lampirkan foto dokumen, smoke test end-to-end & mobile, docs/projects.md singkat, verifikasi final build+swagger.'
status: complete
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

## Catatan Implementasi (Dev)

### STEP 0 — konfirmasi owner (2026-12-01, sebelum input)

| Pertanyaan | Jawaban owner | Konsekuensi |
|---|---|---|
| (a) RAB air "5,00 m × 2.500.000" | **Ya, apa adanya** — unit `m`, volume `5.00`, harga `2.500.000` | `subtotal` server = `12.500.000` |
| (b) Status awal kedua program | **`menunggu_penawaran`** | Alur "Pilih penawaran → disetujui" bisa diuji tanpa ubah status manual |
| (c) Nama vendor penawaran | **Dikosongkan** | `vendor_name = null`; UI menampilkan "—" |
| (d) Foto dokumen sumber | **Dilewati** | Tidak ada berkas foto dokumen di repo (hanya `public/logo-bali-baby-home.png`); tidak ada placeholder yang dikarang |

### Temuan angka (dilaporkan, diputuskan owner)

Jumlah 6 line item dokumen Jaringan Listrik:

```
2.000.000 + 30.000 + 10.000 + 50.000 + 100.000 + 750.000 = 2.940.000
```

Dokumen/SPEC menulis **2.950.000** → selisih **Rp 10.000**, tidak terinci di
sumber. Owner memutuskan: **biarkan 2.940.000** (jumlah item apa adanya, tanpa
mengarang baris tambahan). Nilai yang tersimpan dan tampil di UI = **2.940.000**.

Rincian per item (server recalc, cocok dokumen):

| # | Item | Qty | Satuan | Harga | Jumlah |
|---|---|---|---|---|---|
| 0 | Kabel NYM 4x2 roll 50 m | 1 | roll | 2.000.000 | 2.000.000 |
| 1 | Klem no.12 | 1 | box | 30.000 | 30.000 |
| 2 | Isolasi 3M | 1 | buah | 10.000 | 10.000 |
| 3 | Box skring isi 4 | 1 | buah | 50.000 | 50.000 |
| 4 | MCB 35A | 1 | buah | 100.000 | 100.000 |
| 5 | Ongkos | 1 | ok | 750.000 | 750.000 |
| | **Total** | | | | **2.940.000** |

Jaringan Air (3 item) — cocok dokumen tanpa selisih:

| # | Item | Qty | Satuan | Harga | Jumlah |
|---|---|---|---|---|---|
| 0 | Pekerjaan rumah ground tank | 1 | ls | 1.700.000 | 1.700.000 |
| 1 | Pompa air | 1 | unit | 3.070.000 | 3.070.000 |
| 2 | Tandon air | 1 | unit | 2.165.000 | 2.165.000 |
| | **Total** | | | | **6.935.000** |

RAB Air: `Rangka & tandon air 1050 liter`, unit `m`, volume `5`, harga
`2.500.000` → **subtotal 12.500.000** (`rab_total` = 12.500.000).

### Metode input

Input lewat **API `/api/admin/projects` (curl, JWT admin)**, bukan SQL dan bukan
migrasi — sesuai larangan WO-05. SQL hanya dipakai SEKALI di akhir untuk
mengembalikan status setelah smoke (lihat "Restore" di bawah, sudah diizinkan
owner).

1. `POST /projects` ×2 (Jaringan Listrik & Jaringan Air) menyertakan `tasks[]`
   sekaligus (seq 1-4) dan `notes` eksklusi persis dokumen; task ke-4 Listrik
   memakai `detail` = "Rencana lampu teras solar cell".
2. `POST /projects/{id}/quotations` ×2 (Listrik 6 item, Air 3 item),
   `vendor_name` tidak dikirim, `received_date` = 2026-12-01, status awal `masuk`.
3. `POST /projects/{id}/budget-items` ×1 (Air).
4. `PATCH /projects/{id}` dengan `{"status":"menunggu_penawaran"}` ×2.

Hasil (diambil dari `GET /projects`):

```
Jaringan Air     | air     | menunggu_penawaran | rab 12500000 | sel 0 | progress 0/4
Jaringan Listrik | listrik | menunggu_penawaran | rab        0 | sel 0 | progress 0/4
```

### Smoke end-to-end

- **List**: dua baris tampil; kolom RAB Air `Rp 12.500.000`, Listrik `Rp 0`;
  kolom "Penawaran terpilih" `—` (belum ada keputusan); notes eksklusi tampil
  sebagai `⚠ …` di bawah judul; filter kategori `listrik` menyisakan hanya
  Jaringan Listrik (Air hilang dari hasil) lalu dikembalikan ke "Semua kategori".
- **Detail Air**: 4 item pekerjaan, penawaran 3 baris total `Rp 6.935.000`,
  RAB 1 baris + Grand Total `Rp 12.500.000`, panel perbandingan
  "Total RAB Rp 12.500.000 / Belum dipilih / —".
- **Pilih penawaran Air** (dialog konfirmasi): Total RAB `Rp 12.500.000`,
  Total penawaran `Rp 6.935.000`, "Selisih bila dipilih **Rp 5.565.000 (di dalam
  RAB)**". Setelah dikonfirmasi: status program → `Disetujui`, panel Ringkasan
  menampilkan selisih **Rp 5.565.000** berwarna hijau dan **tanpa** Alert
  "Penawaran melebihi RAB". Ini membuktikan semantik baru (positif = hemat)
  bekerja, bukan terbalik seperti WO-03.
- **Detail Listrik**: 6 baris penawaran total `Rp 2.940.000`, RAB kosong dengan
  empty state "Belum ada item RAB." (bukan tabel rusak).
- **Foto**: unggah 1 PNG uji (`Tambah Foto` → caption → `Unggah`) → grid
  "Dokumentasi (1)" → klik thumbnail membuka lightbox dengan `<img>` termuat →
  hapus via `Hapus` + konfirmasi → "Dokumentasi (0)". Selesai itu tidak ada
  sisa baris `project_photos` maupun objek di storage.
- **Mobile ±390px**: list berubah jadi kartu bertumpuk (judul, badge kategori +
  durasi, badge status, progres, RAB/Terpilih, notes, tombol Ubah/Hapus/Detail);
  detail tetap terbaca; dialog penawaran & konfirmasi usable. Satu-satunya elemen
  yang melebar melewati viewport adalah tombol `EndpointSwitcher` di header
  (`max-w-[15rem]`, pre-existing, di luar modul projects).

### Temuan (TIDAK diperbaiki — sesuai larangan WO-05)

1. **Total listrik 2.940.000 vs dokumen 2.950.000** — keputusan owner: biarkan.
2. **Pilihan penawaran tidak bisa dibatalkan.** Instruksi WO-05 §3 menyebut
   "batalkan pilihan kembali bila perlu (PATCH status kembali `masuk`)"; ternyata
   tidak ada jalurnya di API:
   - `PATCH /projects/{id}` status `disetujui → menunggu_penawaran` → **400**
     `transisi status "disetujui" -> "menunggu_penawaran" tidak diizinkan`
     (peta di `plugins/projects/services/status.go` memang tidak memuatnya);
   - `PATCH /projects/quotations/{id}` status `dipilih → masuk` → **400**
     `status penawaran terpilih hanya lewat endpoint select`;
   - route plugin hanya punya `POST …/select` — **tidak ada** endpoint deselect.
   Konsekuensi: sekali "Pilih" ditekan, keputusan bersifat final. Dokumentasi
   `docs/projects.md` §6 mencatat batasan ini.
3. **Program tanpa RAB + penawaran terpilih → Alert "melebihi RAB".** Setelah
   smoke memilih penawaran Listrik (RAB 0), panel menampilkan
   `Selisih = -Rp 2.940.000` dengan Alert "Penawaran melebihi RAB". Secara
   aritmetika benar (`0 − 2.940.000`), tetapi bisa menyesatkan karena programnya
   memang belum dianggarkan. Dicatat sebagai temuan, kode tidak diubah.

### Restore setelah smoke (diizinkan owner)

Karena temuan #2, status tidak bisa dikembalikan lewat API. Owner menyetujui
**satu** koreksi SQL terkontrol agar data awal kembali ke keputusan STEP 0 (b):

```sql
BEGIN;
UPDATE project_quotations SET status = 'masuk', updated_at = NOW() WHERE status = 'dipilih';
UPDATE projects            SET status = 'menunggu_penawaran', updated_at = NOW() WHERE status = 'disetujui';
COMMIT;
```

Verifikasi setelah restore (API): kedua program `menunggu_penawaran`, penawaran
`masuk`, `rab_total` 12.500.000 / 0, `progress` 0/4, `project_photos` 0 baris.

### Dokumentasi

`docs/projects.md` (baru, 7,4 KB) mengikuti pola `docs/service-token.md`:
tujuan modul, tabel permission `projects.read`/`projects.write`, 17 endpoint
utama, bentuk agregat `GET /:id`, alur pemakaian 8 langkah, peta transisi
status, penjelasan panel perbandingan + semantik selisih (**positif = hemat**),
catatan eksklusi, dan batasan v1 (termasuk temuan #2 dan #3 di atas).

Catatan: `docs/` ada di `.gitignore` karena berisi artefak swagger, sehingga
berkas ini di-`git add -f` secara eksplisit — sama seperti `docs/service-token.md`
yang sudah tracked sebelumnya.

### Verifikasi final

```
gofmt -l .                        → kosong (selain .kilo/ yang diabaikan)
go build ./...                    → BUILD_OK
go vet ./...                       → VET_OK
go test ./...                      → plugins/projects ok (semua paket projects)
                                     FAIL: plugins/pages TestProxyPath,
                                           plugins/resident TestGenerateResidentCodeSequenceAndGaps
                                     (dua kegagalan ini pre-existing, bukan regresi WO-05)
./build.sh (container app)         → BUILD OK: biner + swagger byte-identik
cd sub_app/webapp && npm run build → ✓ built
```
