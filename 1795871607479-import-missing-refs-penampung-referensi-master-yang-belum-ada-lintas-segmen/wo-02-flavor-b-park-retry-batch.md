---
title: 'WO-02 — Flavor B: baris gagal parkir di batch + tombol Run ulang'
description: 'Retry batch: baris rejected (wh/hsh/sec) & resident facility-NULL diproses ulang setelah master dibuatkan — endpoint POST retry + tombol di panel; perilaku impor awal tidak berubah'
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---
# WO-02 — Flavor B: baris gagal parkir di batch + tombol Run ulang

## Referensi

- `konteks.md` + `wo-01-impor-missing-refs.md` (topik ini) — Flavor A sudah
  live dan TIDAK boleh regresi.
- Keputusan owner (2026-11-30): baris yang gagal karena referensi belum ada
  harus bisa **di-run ulang dari batch** setelah master dibuatkan — tanpa
  upload ulang file.
- Fondasi yang membuat ini aman: importer **idempoten** (dedup per segmen —
  D-R1 resident, phone_then_time visit, unique index periode+item hsh/sec,
  gudang+produk+tanggal+jumlah warehouse) dan staging rows per batch sudah
  ada di 4 segmen (`*_import_rows`, termasuk `resident_import_rows`).

## Prinsip batas (HARD CONSTRAINT)

1. **Perilaku impor awal tidak berubah** — impor pertama tetap: baris
   wh/hsh/sec dengan referensi hilang = `rejected`; resident alias hilang =
   commit dengan facility NULL (Flavor A utuh). **TIDAK ada status baris
   baru** — "parkir" secara fungsional = baris rejected SUDAH ADA di staging
   batch, dan kini bisa di-run ulang.
2. **Tidak ada auto-create master** (O-2 & never-auto-create tetap).
3. Retry hanya satu endpoint mutasi baru; sisanya read-only seperti WO-01.
4. **Retry = satu transaksi**; hanya memproses baris unresolved milik batch
   itu; idempoten — retry berkali-kali aman (dedup keys menjamin).
5. Ikuti pola plugin existing; tanpa dependensi baru; semua build Go +
   swagger via `docker compose exec app bash build.sh`.
6. Migrasi auth v14 (seed permission baru) wajib + paritas `fields.yaml`.

## Desain (sudah diputuskan — jangan deviasi)

### Endpoint (plugin `importrefs`)

`POST /api/admin/import-refs/{plugin}/{batch_id}/retry`

- Guard: permission baru **`importrefs.retry`** — seed via **migrasi auth
  v14** (`INSERT ... ON CONFLICT DO NOTHING`, pola v13) → group `admin`
  (bukan viewer — ini mutasi). root tetap `*`.
- `plugin` ∈ {warehouse, hsh, sec, resident}; batch_id harus ada di tabel
  batch milik plugin tsb; batch lain → 404.

### Semantik retry (per batch, satu transaksi)

1. **Reset ledger batch**: `DELETE FROM import_missing_refs WHERE plugin=?
   AND batch_id=?` → occurrences selalu mencerminkan run TERAKHIR (tidak
   menumpuk antar-retry).
2. **Re-proses hanya baris unresolved** milik batch itu:
   - `warehouse` / `hsh` / `sec`: baris ber-status `rejected` di
     `*_import_rows` → jalankan ulang logika fasa-2 (validasi referensi +
     upsert idempoten). Yang kini resolvenya ada → committed; yang masih
     hilang → tetap rejected + ledger tercatat ulang (count fresh).
   - `resident`: baris **committed** yang alias fasilitasnya NULL (identifikasi:
     `resident_import_rows` batch tsb yang hasilnya committed dengan
     `facility_id` NULL dan fasilitasnya tercatat di ledger kind
     `alias_facility`) → re-resolve → **UPDATE** resident tersebut
     (dedup D-R1 menjamin tidak ada resident baru).
3. **Respons**: `{resolved, still_missing, missing_refs:[{kind,value,occurrences}]}`.
4. Audit: ikuti pola audit existing (tabel audit plugin bila ada).
5. Ledger hasil retry = kondisi terkini: referensi yang terpecahkan HILANG
   dari ledger; yang masih kurang tercatat dengan count run terakhir.

### UI (frontend)

- Tombol **"Run ulang batch"** di `MissingRefsPanel` — hanya tampil bila
  panel berisi referensi DAN user punya `importrefs.retry` (cek
  `hasPermission` pola existing).
- Klik → konfirmasi → panggil endpoint → tampilkan hasil: "N baris masuk, M
  masih menunggu" + daftar referensi yang masih kurang → refresh panel.
- `data-testid`: `missing-refs-retry`, `missing-refs-retry-result`.

## Tugas

- **T-1** Migrasi auth v14 (seed `importrefs.retry` → admin) + paritas.
- **T-2** Endpoint retry + service: validasi batch, reset ledger, re-proses
  baris rejected **warehouse** (panggil ulang fasa-2 — refactor kecil agar
  fasa-2 bisa dipanggil per subset baris) + test.
- **T-3** Perluas ke hsh & sec (pola sama) + test.
- **T-4** Resident: re-resolve facility untuk baris committed facility-NULL
  (UPDATE, bukan insert) + test.
- **T-5** UI tombol + hasil + refresh; guard izin; test e2e ringan.
- **T-6** `build.sh` (binary + swagger) + `go test ./plugins/...` +
  checklist AC.

## Acceptance criteria

- **AC-1** Impor wh dengan gudang hilang: baris tetap rejected, panel +
  tombol Run ulang tampil (punya izin).
- **AC-2** Buatkan gudang → Run ulang → baris tadi **committed** (data masuk
  via upsert idempoten), ledger ref itu hilang, panel kosong; respons
  `resolved=N, still_missing=0`.
- **AC-3** Retry dengan referensi masih kurang sebagian → sebagian masuk,
  sisanya tetap rejected; ledger mencerminkan run terakhir (occurrences
  tidak menumpuk — cek angka).
- **AC-4** Resident: baris committed facility NULL → buatkan fasilitas →
  Run ulang → `facility_id` terisi via UPDATE; **jumlah resident tidak
  bertambah** (dedup D-R1).
- **AC-5** Tanpa izin `importrefs.retry` → tombol tak tampil + API 403;
  tanpa token → 401.
- **AC-6** Idempotensi: Run ulang 2× berturut-turut → tidak ada duplikat
  (dedup keys terbukti; batch gudang sama "diabaikan/dilengkapi").
- **AC-7** Perilaku impor PERTAMA tidak berubah sama sekali (uji ulang AC-1
  WO-01: file pertama → hasil identik dengan sebelumnya).
- **AC-8** `build.sh` sukses (binary + swagger); `go test ./plugins/...`
  hijau (hanya failure pre-existing yang dikenal); `git status` hanya file
  whitelist.

## File scope

| Aksi | Path |
|---|---|
| TOUCH | `plugins/importrefs/*` (handler+service retry) |
| TOUCH | `plugins/auth/migrations/postgres/…v14…` (seed) + fields.yaml |
| TOUCH | `plugins/{warehouse,hsh,sec,resident}/services/import.go` (ekspor helper re-run fasa-2 per subset baris — refactor kecil, logika tidak berubah) |
| TOUCH | `sub_app/webapp/src/components/MissingRefsPanel.tsx` + `api/importrefs.ts` + 4 halaman template (tombol) |
| DILARANG | client.ts, halaman lain, seluruh perilaku impor fasa-1 |

## Checkpoint & commit

| CP | Isi | Bukti |
|---|---|---|
| CP-1 | T-1 + T-2 + test | go test output |
| CP-2 | T-3 + T-4 + test | go test output |
| CP-3 | T-5 UI | screenshot panel sebelum/sesudah retry |
| CP-4 | T-6 + checklist AC | AC list + `git status --porcelain` |

Commit per CP: `feat(importrefs): CP-x ...` (lokal, **JANGAN push**).

## Verifikasi manual (siap copy)

1. `docker compose exec app bash build.sh` → Manager restart server.
2. Impor wh: file berisi gudang terdaftar + gudang "Gudang Baru A" (3 baris) →
   3 baris rejected, panel muncul (AC-1).
3. Buatkan "Gudang Baru A" via menu Gudang → klik **Run ulang batch** →
   respons resolved=3; cek daftar → data masuk; ledger/panel kosong (AC-2).
4. Ulangi skenario dengan 2 gudang, buatkan salah satu → retry → resolved
   sebagian; cek ledger occurrences = run terakhir (AC-3).
5. Skenario resident facility NULL → buatkan fasilitas → retry → facility
   terisi, total resident tetap (AC-4).
6. Run ulang sekali lagi → "nothing to resolve" / resolved=0, tanpa
   duplikat (AC-6).

## Catatan operasional (di luar scope dev)

- Deploy pusat: build.sh + restart + start server manual (Manager).
- Deploy 4 cabang: prosedur 4 tahap — dan **migrasi wajib
  `migrate up --plugin all`** (lesson 2026-11-30: `--plugin` default `core`,
  migrasi plugin TIDAK ikut perintah polos).
