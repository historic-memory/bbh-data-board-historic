---
title: 'WO-02: Data Dummy Projects di Repo bbh-dummy-data (file murni, deterministik)'
description: 'Perluasan repo bbh-dummy-data dengan data dummy modul projects POLA REPO (bukan API-seed): projects/<key>.yaml profil 5 cabang + generate_projects.py deterministik → data/projects/<key>.json (4 program per cabang: draft/menunggu_penawaran/disetujui/selesai; tasks, penawaran + line item, RAB, notes eksklusi) + verify_projects.py + README + push. Instance aplikasi TIDAK disentuh sama sekali.'
status: progress
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-02 (topic Dummy Data): Data Dummy `projects` di Repo — File Murni

## Referensi

- **Keputusan owner (2026-12-01)**: update **repo** `bbh-dummy-data` dengan data dummy projects — **bentuk file murni**, pola repo yang sama (profil YAML → generator deterministik → data → verify → push); **instance aplikasi tidak disentuh sama sekali**.
- Pola repo: `konteks.md` + `wo-01-repo-generator.md` di topic ini (prinsip deterministik, profil YAML, verify, push).
- Bentuk data mengikuti model & enum modul projects: SPEC topic `1796085443546` §3 (ERD) & §4 (DDL — CHECK enum); pola isi mengikuti contoh nyata dokumen Sarpras (penawaran, RAB, catatan eksklusi).

## Struktur Hasil (paritas dengan repo: 5 cabang, termasuk bali — file saja, aman)

```
bbh-dummy-data/
├── projects/
│   ├── bali.yaml            # seed projects 1001
│   ├── jogja.yaml           # 1101
│   ├── semarang.yaml        # 1202
│   ├── lombok.yaml          # 1303
│   └── java-children.yaml   # 1404
├── generate_projects.py     # deterministik: --branch <key> atau semua; regenerate = byte identik
├── data/projects/
│   ├── bali.json            # 4 program lengkap per cabang
│   ├── jogja.json
│   ├── semarang.json
│   ├── lombok.json
│   └── java-children.json
├── verify_projects.py       # validasi (berkas TERPISAH — verify.py xlsx lama tidak diubah)
└── README.md                # bagian "Data dummy projects"
```

## Bentuk Data (`data/projects/<key>.json`)

JSON per cabang: `{branch, seed, generated_at_note, programs: [4 program]}`. Tiap program = mirror model SPEC:

- `title` **`[DUMMY]` + nama fiktif deterministik**, `category` — **tepat 1 program per kategori** (`listrik`, `air`, `bangunan`, `lainnya`), `scope_type` `jangka_pendek`, `target_duration_weeks` 2-8, `status`, `notes` (eksklusi "belum termasuk …" + tag cabang), tanggal konsisten dengan durasi.
- **Mix status tepat 1:1:1:1 per cabang**: 1 `draft` · 1 `menunggu_penawaran` · 1 `disetujui` · 1 `selesai`.
- `tasks`: 3-5 per program (seq 1..n) — status konsisten: program `draft`/`menunggu_penawaran` → `todo`; `disetujui` → campur `todo`/`berjalan`; `selesai` → semua `selesai`.
- `quotations`: program `draft`/`menunggu_penawaran` → **2 penawaran `masuk`** (tidak ada `dipilih`); program `disetujui`/`selesai` → 2 penawaran (**1 `dipilih`**, 1 `masuk`). Line item 3-6: `name`, `qty` (bulat/0.5), `unit` dari enum nyata (`roll|box|buah|ok|ls|unit|m`), `unit_price` rupiah bulat jutaan, `vendor_name` fiktif (`CV …`), `received_date`, `notes` eksklusi vendor.
- `budget_items`: 2-4 (`volume` × `unit_price`; **boleh berbeda dari penawaran** — pola nyata dokumen: RAB 12,5 jt vs penawaran 6,9 jt).
- **Aritmetika WAJIB konsisten** (server-side rule dimirror ke data): `line_total = qty × unit_price`; `total_amount = Σ line_total`; `subtotal = volume × unit_price`.

## Ruang Lingkup (DO)

1. Profil YAML 5 cabang (paritas `branches/*.yaml`; seed **terpisah** dari generator xlsx).
2. `generate_projects.py` — deterministik, dukung `--branch <key>` / semua; pola & alasan di docstring.
3. Generate → 5 berkas `data/projects/*.json`.
4. `verify_projects.py` — validasi: determinisme (generate 2× → byte identik), aritmetika 3 rumus, enum sesuai CHECK DDL (kategori/unit/status), mix status 1:1:1:1 per cabang, `dipilih` hanya pada program `disetujui`/`selesai` (tepat satu), penanda `[DUMMY]` di semua title, JSON valid.
5. README: bagian "Data dummy projects" — cara generate, bentuk data, semantik status, dan catatan eksplisit: **file repo — bukan importer; penanaman ke instance (via API) = pekerjaan terpisah bila kelak diminta**.
6. Push repo `bbh-dummy-data` (izin owner berlaku sejak pembuatan repo); commit rapi bertahap (profil+generator → data → README).

## Di Luar Ruang Lingkup (DON'T)

- Menyentuh kelima instance aplikasi, repo `bbh-data-board`, data xlsx lama, `verify.py`/`validate-all.sh` lama; skrip seed/API; SQL.

## Kriteria Penerimaan

| AC | Buktian |
|---|---|
| D-1 | Struktur repo sesuai; `generate_projects.py` dijalankan 2× → **byte identik** (deterministik). |
| D-2 | 5 berkas `data/projects/*.json`; tiap cabang **4 program** dengan mix status 1:1:1:1 + 4 kategori lengkap. |
| D-3 | `verify_projects.py` lulus semua (aritmetika, enum, konsistensi status↔penawaran↔task, penanda). |
| D-4 | README + push GitHub; commit bertahap rapi. |
| D-5 | Data xlsx lama, `verify.py`, repo aplikasi, dan kelima instance: **tersentuh nol**. |
