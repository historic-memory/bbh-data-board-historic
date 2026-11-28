---
title: konteks
description: 'Feature request owner: referensi master yang belum ada saat impor ditampung per batch agar bisa dilihat & di-DISTINCT — bukan sekadar baris gagal'
status: complete
created: "2026-11-28"
updated: "2026-11-28"
---
# konteks

## Feature request (owner, 2026-11-28)

> Table batch untuk tiap import — jika salah satu data (referensi master)
> belum ada, simpan di batch **alih-alih hanya gagalkan**, supaya bisa
> dilihat dan bisa di-`WHERE DISTINCT` untuk tahu data mana yang perlu
> dibuatkan.

Keputusan owner: **Flavor A** (observability) — perilaku baris TIDAK diubah;
yang hilang dibuat **terlihat**. Flavor B (parked rows + retry) menyusul
sebagai topik/WO terpisah bila diminta.

## Peta referensi master per segmen (terverifikasi dari kode, 2026-11-28)

| Segmen | Referensi | Perilaku saat belum ada | Lokasi |
|---|---|---|---|
| warehouse | Gudang | ❌ baris **ditolak** (O-2: tidak dibuat otomatis) | `plugins/warehouse/services/import.go:266-269` |
| hsh | Kategori | ❌ baris **ditolak** ("NEVER auto-created") | `plugins/hsh/services/import.go:25` |
| sec | Kategori | ❌ baris **ditolak** (sama) | `plugins/sec/services/import.go:25` |
| resident | Alias (ibu/fasilitas dkk.) | ⚠️ **NULL diam-diam** — baris lolos, referensi hilang tanpa jejak | `plugins/resident/services/import.go:704` |
| visit | Visitor (dedup E.164) | ✅ auto-create — tidak ada missing refs | `plugins/visit/services/import.go:436-451` |

Masalah hari ini: info "master apa yang kurang" **terkubur di pesan error
per baris** (atau tidak ada sama sekali — kasus resident). Tidak bisa
DISTINCT, tidak ada tampilan khusus.

## Solusi (Flavor A)

Tabel generik bersama **`import_missing_refs`** — diisi saat validasi impor
(upsert per `(plugin, batch_id, kind, value)` + penghitung occurrence), API
read-only (list + DISTINCT), panel kecil di UI impor per modul. Empat titik
integrasi: warehouse(gudang), hsh(kategori), sec(kategori),
resident(alias). Kebijakan keputusan owner yang ada **tidak tersentuh**
(O-2, never-auto-create, NULL-yield resident, auto-create visitor).

## Referensi topik terkait

- `1795415237015` Management Gudang (asal keputusan O-2) · `1793689085891`
  Data Kunjungan · `1793265053246` Kebutuhan Sekunder (pola importer 2 fasa)
- `1795507660845` Clean Data + dummy excel (impor massal yang memicu
  kebutuhan ini: gudang dummy harus didaftarkan manual dulu agar impor `wh`
  tidak fail-closed)
