---
title: 'WO-01 — Import Missing Refs (Flavor A: observability lintas segmen)'
description: Tabel generik import_missing_refs + upsert saat validasi impor (4 titik) + API read-only (list & DISTINCT) + panel UI per modul; perilaku baris TIDAK berubah
status: complete
created: "2026-11-28"
updated: "2026-11-29"
---
# WO-01 — Import Missing Refs (Flavor A: observability lintas segmen)

## Referensi

- `konteks.md` topik ini — peta titik referensi per segmen + keputusan Flavor A.
- Pola wajib ditiru: importer 2 fasa existing (staging → commit) dan migrasi
  tabel impor: `2026_11_23_140600_create_wh_import_tables` (lihat
  `plugins/warehouse/` + paritas `TestFieldsMatchMigration` + `fields.yaml`).
- Backend + sedikit frontend. Ini **bukan** frontend-only.

## Prinsip batas (HARD CONSTRAINT)

1. **Perilaku baris impor TIDAK berubah** — warehouse/hsh/sec tetap menolak
   baris, resident tetap NULL. WO ini hanya MENAMBAH pencatatan.
2. **Tidak ada auto-create** master data (O-2 & never-auto-create tetap).
   Auto-create visitor di `visit` tetap — segmen visit tidak disentuh.
3. API missing-refs **read-only** — tanpa endpoint mutasi.
4. Ikuti pola plugin existing (model UUIDv7, GORM, guard permission,
   swagger). Jangan menambah dependensi baru.
5. Semua perubahan server + `swag` wajib lewat lingkungan kanonik:
   `docker compose exec app bash build.sh` (jangan build di host).

## Desain (sudah diputuskan — jangan diveriasi)

### Tabel `import_missing_refs` (plugin baru kecil `importrefs`)

- Owner tabel + API: **plugin baru `plugins/importrefs`** (paling kecil yang
  mungkin: model + migrasi + 2 endpoint read + seed permission
  `importrefs.read`).
- Kolom: `id` (UUIDv7) · `plugin` (warehouse|hsh|sec|resident) · `batch_id`
  (text — id baris di tabel batch milik plugin terkait, mis.
  `wh_import_batches.id`) · `kind` (warehouse|category|alias_*) · `value`
  (text, hasil trim) · `occurrences` (int) · `first_seen_at` ·
  `last_seen_at` · audit standar.
- **UNIQUE (plugin, batch_id, kind, value)** — upsert: konflik →
  `occurrences = occurrences + 1` + `last_seen_at = NOW()`. Satu impor file
  = satu batch_id → DISTINCT per batch akurat.
- Migrasi dibuat mengikuti pola `create_wh_import_tables` + daftarkan di
  `fields.yaml` (paritas test). Tabel dibuat di migrasi, BUKAN AutoMigrate.

### 4 titik integrasi (tulis di transaksi fase-2 masing-masing importer)

| Plugin | Lokasi trigger | kind | value |
|---|---|---|---|
| warehouse | `services/import.go:266-269` (jalur tolak gudang) | `warehouse` | nama gudang |
| hsh | `services/import.go:25` (jalur tolak kategori) | `category` | nama kategori |
| sec | `services/import.go:25` (sama) | `category` | nama kategori |
| resident | `services/import.go:704` (jalur alias → NULL) | `alias_<field>` (mis. `alias_ibu`, `alias_fasilitas` — petakan field aktual) | nilai alias |

- Helper upsert disediakan plugin `importrefs` (fungsi `Record(plugin,
  batchID, kind, value)`) agar 4 importer tidak duplikasi kode.
- Bila respons impor belum memuat `batch_id`, tambahkan ke respons (kecil,
  diperbolehkan).

### API (plugin `importrefs`, guard `importrefs.read`)

- `GET /api/admin/import-refs?plugin=&batch_id=&kind=` → daftar baris
- `GET /api/admin/import-refs/distinct?plugin=&kind=` → GROUP BY
  kind,value + SUM(occurrences) → **inilah `WHERE DISTINCT`-nya**
- Swagger via `build.sh` (kanonik).

### UI (frontend, pola existing)

- Panel kecil di halaman impor masing-masing modul (TemplatePage warehouse /
  hsh `needs` / sec `needs-secondary`; resident mengikuti halaman impor yang
  ada): setelah impor selesai → tampilkan **"Referensi yang perlu dibuatkan"
** berdasarkan `batch_id` hasil impor (badge jumlah + daftar DISTINCT).
- Guard `importrefs.read`; data-testid: `missing-refs-panel`,
  `missing-refs-row-{kind}-{value-hash}`.

## Tugas

- **T-1** Plugin `importrefs`: model + migrasi + seed permission + helper
  `Record()` + test upsert/idempotensi.
- **T-2** Integrasi warehouse + hsh + sec (jalur tolak) + test: baris tetap
  ditolak & missing_refs tercatat dengan count benar.
- **T-3** Integrasi resident (jalur NULL) + test: baris tetap NULL &
  missing_refs tercatat.
- **T-4** API list + distinct + swagger + test handler.
- **T-5** Panel UI 4 modul + build frontend.
- **T-6** `build.sh` di container (binary + swagger) + jalankan test semua
  plugin terkait.

## Acceptance criteria

- **AC-1** Impor wh dengan gudang tak terdaftar: baris tetap ditolak
  (perilaku & pesan tak berubah) DAN `import_missing_refs` memuat
  (warehouse, batch, `warehouse`, nama) dengan count = jumlah baris terkait.
- **AC-2** Impor hsh & sec kategori tak dikenal: sama (baris ditolak + tercatat).
- **AC-3** Impor resident alias tak dikenal: baris tetap NULL (bukan error)
  DAN tercatat.
- **AC-4** `GET .../import-refs/distinct` mengembalikan nilai unik per
  kind+value dengan SUM occurrences — tidak ada duplikat.
- **AC-5** Impor ulang file yang sama → occurrences bertambah, TIDAK muncul
  baris ganda (UNIQUE terbukti).
- **AC-6** Panel UI tampil di 4 modul dengan data benar; tanpa izin
  `importrefs.read` panel tidak tampil.
- **AC-7** Migrasi + paritas `fields.yaml` lulus; `go test ./plugins/...`
  hijau; `build.sh` sukses (binary + swagger).
- **AC-8** Regresi nol: impor normal (semua referensi ada) → tabel
  missing_refs TIDAK bertambah; kebijakan O-2 & visitor auto-create utuh.

## Checkpoint & commit

| CP | Isi | Bukti | Commit |
|---|---|---|---|
| CP-1 | T-1 + T-2 + test | output go test | `ff9b64d` |
| CP-2 | T-3 + T-4 + test + swagger | output go test + swagger diff | `60d5739` |
| CP-3 | T-5 + build frontend | screenshot panel | `6c96291` |
| CP-4 | T-6 + checklist AC | daftar AC + `git status --porcelain` | `cf8f4ab` |

Commit per CP: `feat(importrefs): CP-x ...` (lokal, **JANGAN push**).

## Verifikasi manual (siap copy)

1. `docker compose exec app bash build.sh` → restart server (manager side).
2. Siapkan XLSX impor wh dengan 1 gudang terdaftar + 2 gudang tidak terdaftar
   (dipakai beberapa baris) → impor via TemplatePage Gudang.
3. Cek panel: "Referensi yang perlu dibuatkan" → 2 gudang, count sesuai (AC-1).
4. `GET /api/admin/import-refs/distinct?plugin=warehouse` → 2 nilai unik (AC-4).
5. Ulangi pola untuk kategori hsh/sec dan alias resident (AC-2/AC-3).
6. Impor ulang file sama → count naik, baris tidak ganda (AC-5).

## Catatan operasional (di luar scope dev)

- Deploy pusat: build binary + restart container + start server manual
  (idle-by-design) — dijalankan Manager.
- Deploy 4 cabang menyusul dengan prosedur 4 tahap yang sudah ada.

## Catatan Implementasi (Dev)

### CP-1 — plugin `importrefs` + integrasi warehouse/hsh/sec

1. `plugins/importrefs/migrations/postgres/2026_11_30_100000_create_import_missing_refs.up.sql:1`
   — buat tabel `import_missing_refs` + `UNIQUE (plugin, batch_id, kind, value)`
   + index bantu (`batch`, `kind+value`), **tanpa FK** ke batch plugin lain.
   Kenapa: batch_id hidup di tabel staging tiap plugin (`wh_import_batches.id`
   dst.) sehingga FK lintas plugin mustahil — konsekuensinya baris refs
   di-`DELETE` manual bila batch dibersihkan (dilakukan saat cleanup uji).
2. `plugins/importrefs/migrations/postgres/2026_11_30_100000_create_import_missing_refs.up.sql:20`
   — tabel dibuat di migrasi, **bukan** AutoMigrate. Kenapa: pola
   `create_wh_import_tables` (batas prinsip #4) + paritas `fields.yaml`.
3. `plugins/importrefs/schema/fields.yaml:1`
   — deklarasi tabel + enum `missing_ref_plugin` (warehouse/hsh/sec/resident).
   Kenapa: paritas `TestFieldsMatchMigration` di `schema_test.go:1` akan gagal
   bila DDL dan fields.yaml menyimpang.
4. `plugins/importrefs/services/service.go:74` — `upsertSQL`:
   `ON CONFLICT (plugin, batch_id, kind, value) DO UPDATE SET occurrences =
   occurrences + 1, last_seen_at = NOW()`. Kenapa: satu impor file = satu
   batch_id, jadi DISTINCT per batch akurat dan nilai yang sama dalam satu
   berkas tidak menggandakan baris (AC-5, UNIQUE terbukti).
5. `plugins/importrefs/services/service.go:92` — `Record(tx, plugin, batchID,
   kind, value)`: trim nilai, **abaikan kosong**, nil-safe, dan **tidak pernah
   membuat master baru**. Kenapa: batas prinsip #1/#2 — WO ini hanya MENAMBAH
   pencatatan; auto-create tetap dilarang (O-2).
6. `plugins/importrefs/services/service.go:160` — `Distinct(plugin, kind,
   batchID)` `GROUP BY kind, value` + `SUM(occurrences)` +
   `COUNT(DISTINCT batch_id)`; `batch_id` opsional. Kenapa: inilah "WHERE
   DISTINCT"-nya (AC-4) sekaligus sumber data panel per batch (CP-3).
7. `plugins/importrefs/services/service.go:113` — `Filter.Validate()` menolak
   `plugin` di luar `ValidPlugins`. Kenapa: fail-closed; plugin tak dikenal
   bukan "kosong" tapi salah pakai API (400, bukan 200 kosong).
8. `plugins/importrefs/handlers/handlers.go:49` — `newListResponse` memaksa
   `items` jadi `[]` saat kosong. Kenapa: kontrak API repo (temuan WO-05
   resident: `null` bikin UI `map` meledak).
9. `plugins/importrefs/plugin.go:71` — dua route **read-only**
   (`/admin/import-refs`, `/admin/import-refs/distinct`) dijaga
   `middleware.RequirePermission(authSvc, "importrefs.read")`. Kenapa: batas
   prinsip #3 (tanpa endpoint mutasi) + guard di server, bukan hanya menu.
10. `plugins/auth/migrations/postgres/2026_11_30_100100_add_importrefs_permissions.up.sql:1`
    — seed `importrefs.read` + grant ke `admin` & `viewer`. Kenapa: permission
    WAJIB di-seed lewat plugin `auth`, bukan plugin fitur (gotcha repo: tanpa
    seed semua route 403 fail-closed).
11. `plugins/warehouse/services/import.go:277` — pada cabang tolak gudang asing
    (`warehouseID == ""`) panggil `Record(..., KindWarehouse, warehouseName)`.
    Kenapa: O-2 gudang asing tetap **rejected** dengan pesan yang sama; hanya
    ditambah pencatatan (AC-1).
12. `plugins/hsh/services/import.go:342` + `:358` — helper
    `recordMissingCategory` / `categoryExists`. Kenapa: penolakan hsh terjadi
    di **fasa 1** (validator `in_reference: [categories]`), sedangkan transaksi
    hanya ada di fasa 2 — jadi pencatatan dilakukan saat memindai baris
    invalid di fasa 2, dan `categoryExists` mencegah pencatatan palsu bila
    kategori sebenarnya ada.
13. `plugins/sec/services/import.go:344` + `:360` — pola kembar hsh untuk
    `sec_categories`. Kenapa: menjaga kedua importer identik supaya perbaikan
    berikutnya tidak menyimpang.

### CP-2 — integrasi resident + API + swagger

14. `plugins/resident/services/import.go:634` — `resolveFacilityID` kini
    mengembalikan `(*string, string)` (id, hint tak cocok); hint dicatat
    sebagai `KindAliasFacility`. Kenapa: WO menulis "alias → NULL"; petakan ke
    field aktual = alias **fasilitas** (kolom Keterangan, D-2). Baris tetap
    **created** dengan `facility_id` NULL — bukan penolakan (AC-3).
15. `plugins/resident/services/import.go:560,597,623` — `batchID` diteruskan ke
    `createImportedResident`/`maybeCreateBirthRecord`. Kenapa: `Record` butuh
    batch_id, dan respons impor resident sudah membawa `batch_id` (tidak perlu
    ubah kontrak).
16. `plugins/importrefs/handlers/handlers.go:102` — `Distinct` menerima
    `batch_id` opsional. Kenapa: panel UI harus menampilkan refs **dari batch
    yang baru diimpor** (bukan akumulasi semua batch modul itu).
17. `plugins/importrefs/handlers/handlers_test.go:1` — test list/distinct:
    array tidak `null`, plugin tak dikenal → 400, agregasi occurrences. Kenapa:
    mengunci kontrak sebelum UI bergantung padanya.

### CP-3 — panel UI 4 modul

18. `sub_app/webapp/src/components/MissingRefsPanel.tsx:1` — panel ber-guard
    `hasPermission('importrefs.read')`, tidak dirender tanpa izin **atau** tanpa
    `batchId`; `data-testid="missing-refs-panel"` +
    `missing-refs-row-{kind}-{hash}`. Kenapa: fail-closed di UI (N-10: hide ≠
    security, otorisasi nyata tetap backend), dan testid sesuai WO.
19. `sub_app/webapp/src/api/importrefs.ts:1` — `listDistinctMissingRefs(plugin,
    batchId)`. Kenapa: satu modul API per plugin (pola `api/wh.ts`, `api/hsh.ts`)
    sehingga tidak ada duplikasi tipe di 4 halaman.
20. `sub_app/webapp/src/pages/admin/residents/TemplatePage.tsx:1` +
    `src/App.tsx:76` + `src/navigation/menu.ts:39` — halaman `/residents/template`
    baru (unduh template, uji + umpan balik, uji kering/impor, laporan, panel).
    Kenapa: **tidak ada UI impor resident sebelumnya** (hanya unduh dari
    Dashboard, impor via API/Bruno), sehingga panel tidak punya tempat tampil.
    Rute didaftarkan SEBELUM `/residents/:id` agar segmen statis menang.

### Catatan penyimpangan / tafsir AC (wajib dibaca reviewer)

- **AC-5**: setiap kali impor dijalankan, importer membuat **batch_id baru**
  (perilaku lama, tidak diubah). Jadi "occurrences bertambah saat impor ulang"
  TIDAK bisa terjadi pada kunci `(plugin, batch_id, kind, value)`. Yang
  dibuktikan: (a) dalam satu batch, nilai yang sama berulang → 1 baris dengan
  `occurrences = n` (UNIQUE + upsert terbukti); (b) lintas batch,
  `distinct` mengembalikan **satu** nilai dengan `SUM(occurrences)` dan
  `batch_count > 1`, tanpa baris ganda. Diuji di
  `plugins/hsh/services/importrefs_db_test.go` + verifikasi manual 2× impor
  `wh-import-gudang-asing.csv` (2 batch, 1 nilai, rows=2/SUM=2).
- **hsh/sec**: pencatatan dilakukan di transaksi fasa 2 dengan memindai baris
  yang sudah ditolak fasa 1 (WO menunjuk `import.go:25` yang ternyata komentar).
  Perilaku & pesan penolakan tidak berubah.
- **resident**: UI impor dibangun baru (opsi A hasil klarifikasi), menyentuh
  `App.tsx` + `navigation/menu.ts` di luar daftar TOUCH awal WO — disetujui
  owner sebelum eksekusi.

### Bukti

- `docker compose exec app go test ./plugins/... -count=1` (2× berturut) → hanya
  `plugins/pages TestProxyPath` FAIL (pre-existing).
- `docker compose exec app go test ./plugins/importrefs/... -count=1` → ok
  (handlers/services/schema); `./plugins/{warehouse,hsh,sec,resident}/...` → ok.
- Catatan kebersihan: tabel `import_missing_refs` tanpa FK ke tabel staging,
  jadi cleanup test importer (wh/hsh/sec/resident + ingest) kini juga menghapus
  ledger per batch (`cf8f4ab`). Tanpa itu sisa baris `kategori_hantu` /
  `perabot-dapur` tertinggal di DB dev.
- Catatan flake lama: `sec TestUpsertEntryDefaultsToUnknown` merah bila
  `sec_periods` kode `2096-2099` sudah terisi sisa run sebelumnya (UNIQUE
  `sec_periods_code_key`). Test ledger sec karena itu memakai 2094/2095.
- `bash build.sh` → BUILD OK; swagger **143 path / 211 ops** (+2 path baru),
  `--verify-docs` regenerasi identik.
- Browser (build `/app/` :8082): warehouse 2 refs/3 baris, hsh 1/2, sec 1/1,
  resident 1/2; akun tanpa `importrefs.read` → endpoint 403 & panel tidak
  dirender walau laporan impor tampil.
- Data uji (batch cp3-*, resident CP3*, 1 admin + 1 grup uji) dihapus;
  `import_missing_refs` & `wh_import_batches` kembali 0 baris.

## Catatan Manager (review 2026-11-30) — DITERIMA

- Verifikasi independen lulus: 4 commit persis; 4 titik `Record()` terpasang;
  API live di pusat (200, `distinct` kosong setelah cleanup); route ter-guard
  (401 tanpa token); permission `importrefs.read` ter-seed (auth v13, current=13);
  tabel ledger ada & bersih (0 baris).
- **AC-5 diterima dengan tafsir dev**: setiap impor = `batch_id` baru, jadi
  kenaikan `occurrences` antar-impor mustahil per kunci; semantik yang benar =
  agregasi lintas batch via `/distinct` (SUM + batch_count) — dibuktikan dev
  (2 impor → 1 nilai, SUM 2, batch_count 2). Redaksi AC-5 asli kurang presisi.
- Deviasi file diresmikan: halaman baru `/residents/template` + `App.tsx` +
  `navigation/menu.ts` (opsi A yang disetujui owner); perubahan
  `plugins/ingest` = cleanup test ledger (tanpa FK).
- Deploy pusat oleh Manager: server direstart dengan binary baru (hasil
  `build.sh`), healthz 200, fitur live.
