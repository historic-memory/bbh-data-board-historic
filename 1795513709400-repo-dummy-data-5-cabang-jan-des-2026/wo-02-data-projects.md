---
title: 'WO-02: Data Dummy Projects di Repo bbh-dummy-data (file murni, deterministik)'
description: 'Perluasan repo bbh-dummy-data dengan data dummy modul projects POLA REPO (bukan API-seed): projects/<key>.yaml profil 5 cabang + generate_projects.py deterministik → data/projects/<key>.json (4 program per cabang: draft/menunggu_penawaran/disetujui/selesai; tasks, penawaran + line item, RAB, notes eksklusi) + verify_projects.py + README + push. Instance aplikasi TIDAK disentuh sama sekali.'
status: complete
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

## Catatan Implementasi (Dev)

Repo kerja: `~/workspaces/bbh-dummy-data` → `AkasaTechDev/bbh-dummy-data`
(branch `main`). Repo `bbh-data-board` hanya dibaca; kelima instance tidak
disentuh.

### Berkas

| Berkas | Isi |
|---|---|
| `projects/{bali,jogja,semarang,lombok,java-children}.yaml` | profil cabang; seed projects **terpisah** 1001/1101/1202/1303/1404, `status_rotation` 0..3, 6 vendor fiktif, 3 kandidat judul per kategori, catatan eksklusi per kategori |
| `generate_projects.py` | generator deterministik (`--branch` berulang / semua, `--out`); katalog harga & RAB mengikuti angka dokumen Sarpras |
| `data/projects/*.json` | 5 berkas, 4 program per cabang (20 program) |
| `verify_projects.py` | verifikasi offline, berkas **terpisah** dari `verify.py` xlsx |
| `README.md` | bagian "Data dummy projects" (+ struktur repo diperbarui) |

### Keputusan implementasi

1. **Seed terpisah & unik.** Seed projects (1001…1404) berbeda dari seed xlsx
   (101…505) dan divalidasi unik antar cabang di `load_profiles()`, jadi
   mengubah salah satu dataset tidak menggeser yang lain.
2. **Determinisme tanpa jam.** Semua acak dari
   `random.Random(seed*1000 + index*37)`; tidak ada `time.time()`,
   `os.urandom`, atau hash bergantung `PYTHONHASHSEED`. Dibuktikan
   `sha256sum` dua kali generate → identik.
3. **Mix 1:1:1:1 tanpa cabang kembar.** Status = `(index + status_rotation) % 4`
   atas urutan kategori tetap, jadi mix selalu tepat 1:1:1:1 tetapi kategori
   mana yang `draft` berbeda tiap cabang (bali & java-children sama karena
   rotasi 0; jogja 1, semarang 2, lombok 3).
4. **Tanggal masuk akal per status.** `START_WINDOWS` menempatkan program
   `selesai` paling awal (Feb–Apr) dan `draft` paling akhir (Sep–Okt);
   `target_end_date = start + weeks×7 − 1`. Verifier memeriksa konsistensi
   ini, bukan sekadar urutan.
5. **Aritmetika dihitung saat generate**, persis aturan server
   (`ROUND(qty × unit_price)`, Σ line_total, `ROUND(volume × unit_price)`),
   sehingga berkas sudah final dan tidak butuh recalculation saat diimpor.
6. **RAB sengaja ≠ penawaran** (pola dokumen: RAB tandon 12,5 jt vs penawaran
   6,9 jt). `budget_items` punya `unit` terbatas `m|unit` mengikuti ERD/DDL
   `project_budget_items`; line item penawaran memakai 7 satuan penuh.
7. **Qty realistis per satuan** (`pick_qty`): pecahan hanya untuk `m`
   (`2,5 m`), satuan diskret selalu bulat, `ok` selalu 1 — mencegah
   `0,5 buah` yang terbaca seperti salah input.
8. **`ref` program** (`<key>-p1`…`p4`) dipakai sebagai pengenal stabil untuk
   diff; **bukan** UUID, karena berkas ini bukan hasil insert API.
9. **`notes` dua bagian**: eksklusi kategori + tag `[Dummy <Cabang>]`,
   keduanya diperiksa verifier (`belum termasuk` dan tag cabang).

### Perbaikan yang muncul saat verifikasi

- `VENDOR_EXCLUSIONS` semula memuat "Harga berlaku 14 hari sejak tanggal
  penawaran." tanpa frasa "belum termasuk" → 8 pemeriksaan gagal. Diganti
  "Belum termasuk biaya survei ulang & penyesuaian lokasi." agar seluruh notes
  penawaran konsisten memuat eksklusi.
- Satuan RAB semula memakai `ls` (tidak ada di DDL `project_budget_items`) →
  diganti `unit`. Satuan `ls` tetap dipakai di line item penawaran (sesuai
  `project_quotation_items`).
- Jendela tanggal semula `month = 2 + ((index*2 + seed) % 10)` yang bisa
  melewati Desember untuk durasi 8 minggu; diganti `START_WINDOWS` per status.
- **Pasca push pertama (`70e5aff`)**: tinjauan contoh program menemukan
  `qty = 5` pada satuan `ls` (ground tank). Lump sum adalah harga borongan
  sekali bayar, jadi `5 ls` tidak punya arti. `pick_qty()` sekarang
  mengembalikan 1 untuk `ok` **dan** `ls`, dan verifier memeriksa aturan itu
  (`qty 'ok'/'ls' (borongan) = 1`). Data 5 berkas diregenerasi; jumlah
  pemeriksaan naik 922 → **962**.

### Verifikasi (output)

```
$ python3 generate_projects.py && python3 generate_projects.py
$ sha256sum data/projects/*.json  (dua kali)  ->  diff KOSONG (byte identik)

$ python3 verify_projects.py
962/962 pemeriksaan lulus

$ ls -l data/projects/
18115 bali.json      19235 java-children.json   18993 jogja.json
18264 lombok.json    18043 semarang.json        (total 92.650 byte)

$ git -C ~/workspaces/bbh-dummy-data status --short   -> kosong
$ git -C ~/workspaces/bbh-data-board status --short   -> kosong
$ curl -s http://localhost:8082/healthz               -> {"status":"ok"} (HTTP 200)
```

Per cabang: 4 program, 1 per kategori, mix `draft/menunggu_penawaran/
disetujui/selesai` tepat satu masing-masing; task 3-5; penawaran tepat 2
dengan `dipilih` hanya di `disetujui`/`selesai`; RAB 2-4 item. Berkas lama
(`generate.py`, `verify.py`, `validate-all.sh`, 300 xlsx) **tidak berubah**
(`git diff` hanya README).

### Commit & push

- `75e460a` feat(projects): profil 5 cabang + generator & verifikasi data projects
- `9988e2b` data(projects): 5 berkas JSON, 4 program per cabang
- `70e5aff` docs: bagian "Data dummy projects" — generate, bentuk, semantik status, aritmetika
- `c275573` fix(projects): qty satuan borongan 'ok'/'ls' selalu 1 + pemeriksaan verifier
- Remote `main` = `c275573668e49dbe85bc65840928f3569a0e440b` (tracking bersih).

### Keberatan / catatan

1. `status_rotation: 0` untuk bali **dan** java-children membuat pemetaan
   kategori→status dua cabang itu identik. Mix status tetap sah dan isi
   (judul, vendor, angka, tanggal) berbeda; kalau dianggap mengganggu, ubah
   rotasi java-children ke 4 (tetap ≡ 0) tidak menolong — perlu kategori
   urutan berbeda atau rotasi pecahan. Tidak diubah karena WO hanya meminta
   mix 1:1:1:1.
2. Berkas tidak memuat foto (tidak ada berkas gambar di repo dan tidak
   dikarang), sesuai temuan WO-05 #(d) di topic sarpras.
3. Status WO dibiarkan `progress` — penutupan & rekap dilakukan Manager.

### Penutupan (2026-12-01)

Owner menyatakan pekerjaan selesai dan meminta WO diset `complete`.
Seluruh AC terpenuhi dan terbukti (D-1..D-5):

- D-1 determinisme — generate 2× → `sha256sum` identik, `diff` kosong.
- D-2 5 berkas `data/projects/*.json`, 4 program per cabang, 1 per kategori,
  mix status 1:1:1:1.
- D-3 `verify_projects.py` **962/962 lulus**.
- D-4 README bagian "Data dummy projects" + push GitHub (`c275573`),
  commit bertahap 4 buah.
- D-5 nol sentuhan — `git -C ~/workspaces/bbh-data-board status` bersih,
  `/healthz` :8082 `{"status":"ok"}`, berkas xlsx lama & `verify.py` tidak
  berubah.

Catatan terbuka yang tidak menghambat (bukan blocker): item #1 (rotasi status
bali = java-children) dan #2 (tanpa foto) di atas; keduanya bisa ditindak
lanjuti lewat WO baru bila diinginkan.
