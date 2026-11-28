---
title: 'WO-01 — Import Missing Refs (Flavor A: observability lintas segmen)'
description: Tabel generik import_missing_refs + upsert saat validasi impor (4 titik) + API read-only (list & DISTINCT) + panel UI per modul; perilaku baris TIDAK berubah
status: planned
created: "2026-11-28"
updated: "2026-11-28"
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

| CP | Isi | Bukti |
|---|---|---|
| CP-1 | T-1 + T-2 + test | output go test |
| CP-2 | T-3 + T-4 + test + swagger | output go test + swagger diff |
| CP-3 | T-5 + build frontend | screenshot panel |
| CP-4 | T-6 + checklist AC | daftar AC + `git status --porcelain` |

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
