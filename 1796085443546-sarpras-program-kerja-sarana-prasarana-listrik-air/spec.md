---
title: 'SPEC: Projects — Program Kerja Sarana & Prasarana (Listrik & Air)'
description: 'Modul projects (Program Kerja / sarpras) bbh-data-board: program kerja fisik rumah asuh (kategori listrik/air/dll), item pekerjaan, penawaran vendor + line item, RAB, dokumentasi foto, catatan eksklusi. Memuat ERD, DDL usulan, dan sequence design. WO menyusul setelah SPEC disetujui.'
status: complete
created: "2026-12-01"
updated: "2026-12-01"
---
# SPEC: Projects — Program Kerja Sarana & Prasarana

## 0. Asal Mula

- Permintaan owner via meeting Manager (2026-12-01): module baru untuk case **"Program Kerja Sarana & Prasarana"**.
- Sumber: foto 2 halaman dokumen operasional **"PROGRAM KERJA SARANA & PRASARANA JANGKA PENDEK — LOMBOK BABY HOME"**:
  - **Jaringan Listrik** (target 2 minggu) — 4 item pekerjaan (penambahan daya & migrasi ke tarif sosial, pindah meteran lama → meteran migrasi, atur ulang pembebanan MCB, atur ulang saklar toilet umum & teras), penawaran masuk total tercetak **Rp 2.950.000** (6 line item: kabel NYM 4×2, klem no.12, isolasi 3M, box skring, MCB 35A, ongkos), catatan "*belum termasuk jasa atur ulang MCB & saklar*", foto dokumentasi koridor. *(Klarifikasi 2026-12-01 saat WO-05: penjumlahan 6 item = **2.940.000**; total tercetak dokumen 2.950.000 tak terinci sumbernya — keputusan owner: angka item **2.940.000** yang dipakai.)*
  - **Jaringan Air** (target 3 minggu) — 4 item pekerjaan (pasang PDAM baru, groundtank fiber, atur ulang jalur pemipaan mandi, pembuatan uppertank), penawaran masuk total **Rp 6.935.000** (3 line item: ground tank, pompa air, tandon air), RAB tandon **Rp 12.500.000** (1050 L, 5,00 m × 2.500.000), banner "Menerima Donasi untuk Pembuatan Tandon Air", catatan "*belum termasuk atur ulang pemipaan, biaya pasang & migrasi ke tarif sosial*".
- Kebutuhan inti: pencatatan program kerja fisik **dari rencana → penawaran vendor → keputusan → eksekusi → dokumentasi**, dengan transparansi anggaran (ada aspek donasi).
- Analisa visual & draf desain tabel + UI/UX sudah dilakukan Manager (2026-12-01); SPEC ini merangkumnya dan menambahkan **ERD, DDL usulan, dan sequence design**.

## 1. Konteks & Keputusan Arah

Pemetaan isi dokumen sumber → entitas data:

| Isi dokumen | Entitas di modul |
|---|---|
| "Jaringan Listrik", "Jaringan Air", target 2/3 minggu | `projects` |
| Item pekerjaan a., b., c., d. | `project_tasks` |
| "Penawaran masuk" + rincian harga + total | `project_quotations` + `project_quotation_items` |
| Tabel RAB tandon (uraian, satuan, volume, harga, subtotal, grand total) | `project_budget_items` |
| Foto dokumentasi / foto penawaran / banner | `project_photos` (polymorphic) |
| "Belum termasuk …" | kolom `notes` — dirender sebagai kotak peringatan (D-7) |

Fakta kunci yang membentuk arah desain:

- **RAB ≠ penawaran**: pada program air, penawaran Rp 6.935.000 vs RAB Rp 12.500.000 — modul **wajib** bisa membandingkan keduanya (selisih), bukan menyatukannya.
- **Nama module = `projects`** (keputusan owner 2026-12-01, revisi dari draf awal `sarpras`): repo konsisten memakai **English single-word** untuk module (`visits`, `needs`, `secondary`, `warehouse`, `residents`, `facilities`); `facilities` sudah terpakai untuk master Fasilitas (domain resident, menu `/facilities` — `FacilityListPage.tsx`) dan `maintenance` sudah terpakai untuk plugin tooling CLI (tanpa HTTP). Opsi `rab` **ditolak**: RAB hanya 1 dari 6 entitas (D-2) — menamai seluruh modul `rab` menyempitkan cakupan ke penawaran, item pekerjaan, dan dokumentasi. Label UI tetap Indonesia: **"Program Kerja"** (kode English, label Indonesia). Nama topic Historic tetap memakai kata "Sarpras" karena itu nama case-nya.
- **Tanpa `branch_id`**: cabang = instance federasi terpisah (data Lombok hidup di instance Lombok) — konsisten SPEC Federasi (`1793013271539`).
- Konvensi guard & permission yang sudah ada: `RequireReadAccess`/`RequireWriteAccess` dengan key `<domain>.read`/`<domain>.write` (`plugins/visit/plugin.go:68-69`) → dipakai `projects.read` + `projects.write`.

```mermaid
graph TD
  U["👷 Admin/Pengasuh cabang<br/>(SPA webapp)"] -- "Bearer JWT admin<br/>projects.read / projects.write" --> A["🏛 API /admin/projects/*<br/>plugin projects (instance cabang)"]
  A --> DB[("Postgres instance cabang")]
  A -- simpan file foto --> ST[("storage lokal instance")]
```

## 2. Keputusan (D-1..D-13)

| # | Keputusan | Alasan |
|---|---|---|
| **D-1** | Nama plugin/module = **`projects`** (Program Kerja). Frontend: `sub_app/webapp/src/pages/admin/projects/` + `api/projects.ts` + entri menu berlabel "Program Kerja"; Backend: plugin `plugins/projects`, route `/admin/projects/*`. | Konvensi repo English single-word; `facilities` dan `maintenance` sudah terpakai (lihat §1); `rab` ditolak karena hanya mencakup satu entitas — RAB adalah sub-entitas modul ini (D-2), bukan seluruh modulnya. |
| **D-2** | **RAB dipisah dari penawaran**: `project_budget_items` (rencana anggaran) vs `project_quotations` + `project_quotation_items` (tawaran vendor). UI menyediakan panel **perbandingan RAB vs penawaran terpilih** (selisih, hijau=hemat / merah=over). | Angka nyata beda (air: 6,9 jt vs 12,5 jt); transparansi rencana vs realisasi penting untuk donatur. |
| **D-3** | Satuan uang = **`BIGINT` Rupiah bulat** (IDR, tanpa desimal). UI memformat locale `id-ID` (`Rp 2.950.000`). | Semua nilai dokumen bulat; tidak ada floating point di jalur uang. |
| **D-4** | Lampiran foto = tabel **polymorphic** `project_photos` (`entity_type` = project/task/quotation + `entity_id`). | Satu mekanisme foto untuk program, task, dan penawaran; tidak menyalin kolom foto di banyak tabel; tidak ada FK melingkar. |
| **D-5** | Siklus status: project `draft → menunggu_penawaran → disetujui → berjalan → selesai` (+ `ditunda`, `dibatalkan`); task `todo / berjalan / selesai`; quotation `masuk / dipilih / ditolak`. | Mencerminkan alur kerja nyata di dokumen; sumber badge warna di UI. |
| **D-6** | Satu project boleh punya **banyak penawaran**; tepat satu boleh `dipilih`. Aksi pilih = **transaksi atomik** dan ditegakkan DB dengan **partial unique index** `(project_id) WHERE status='dipilih'`. | Pola perbandingan vendor; keadaan ganda mustahil bahkan saat race. |
| **D-7** | **Catatan eksklusi wajib tampil**: kolom `notes` di quotation & project dirender UI sebagai kotak peringatan (ringkasan program + kartu penawaran), tidak disembunyikan. | Dokumen sumber memuat "*belum termasuk …*" — krusial untuk transparansi donatur. |
| **D-8** | Hapus project **hanya saat status `draft`** (API menolak 409 selain itu); project non-draft diakhiri lewat `dibatalkan`/`selesai` (arsip, tidak dihapus). Task/penawaran/item bebas diedit selama project belum `selesai`. | Mencegah hilangnya riwayat anggaran; tanpa kolom soft-delete baru. |
| **D-9** | Akses: permission baru **`projects.read`** (lihat) & **`projects.write`** (kelola), di-seed migrasi auth mengikuti pola permission lintas domain; guard `RequireReadAccess`/`RequireWriteAccess`. | Konsisten `plugins/visit/plugin.go:68-69`. |
| **D-10** | **Tanpa kolom `branch_id`** — data projects per instance cabang. | Arsitektur federasi: instance cabang punya DB sendiri (SPEC `1793013271539`). |
| **D-11** | **Tidak ada OCR/impor cerdas di v1**: dokumen foto dilampirkan sebagai foto; angka diinput manual via form. | Akurasi angka lebih penting daripada kenyamanan; OCR bisa menyusul. |
| **D-12** | Kode backend di `plugins/projects` (`model/`, `services/`, `handlers/`, `migrations/postgres/`); **`CREATE TABLE` nol di kode Go**; frontend memakai pola existing (list page, modal form, `api/*.ts`, `navigation/menu.ts`). | Aturan repo: fitur di `plugins/`, migrasi versioned dijalankan lifecycle donisgo. |
| **D-13** | Primary key semua tabel = **`TEXT` UUID v7 yang dibuat aplikasi** (`model.NewID()`); DB **tidak** auto-generate id; referensi lintas tabel `TEXT REFERENCES`; `created_by` = `TEXT` tanpa FK lintas-plugin. | Konvensi seluruh plugin repo (migrasi visit "id dibuat aplikasi (R-9); DB MUST NOT auto-generate ids", `plugins/visit/model/id.go:8-12`); terungkap saat riset teknis WO (2026-12-01), merevisi draf BIGSERIAL. |

## 3. ERD

```mermaid
erDiagram
    projects ||--o{ project_tasks : "memiliki item pekerjaan"
    projects ||--o{ project_quotations : "dikumpulkan dari vendor"
    project_quotations ||--o{ project_quotation_items : "rincian harga"
    projects ||--o{ project_budget_items : "RAB (rencana)"
    projects ||--o{ project_photos : "dokumentasi"
    project_tasks ||--o{ project_photos : "foto lapangan"
    project_quotations ||--o{ project_photos : "foto penawaran/kwitansi"

    projects {
        text id PK "UUID v7 dibuat aplikasi (D-13)"
        text title "mis. Jaringan Listrik"
        text category "listrik|air|bangunan|lainnya"
        text scope_type "jangka_pendek|jangka_panjang"
        int target_duration_weeks
        date start_date "nullable"
        date target_end_date "nullable"
        text status "draft..selesai (D-5)"
        text notes "catatan/eksklusi (D-7)"
    }
    project_tasks {
        text id PK "UUID v7 (D-13)"
        text project_id FK
        int seq "urutan a.,b.,c.,d."
        text title
        text detail
        text status "todo|berjalan|selesai"
        date target_date "nullable"
    }
    project_quotations {
        text id PK "UUID v7 (D-13)"
        text project_id FK
        text vendor_name
        date received_date
        text status "masuk|dipilih|ditolak"
        bigint total_amount "denormalisasi = SUM(line_total)"
        text notes "exklusi vendor"
    }
    project_quotation_items {
        text id PK "UUID v7 (D-13)"
        text quotation_id FK
        int seq
        text name "mis. Kabel NYM 4x2 roll 50m"
        numeric qty
        text unit "roll|box|buah|ok|ls"
        bigint unit_price
        bigint line_total "qty * unit_price (server)"
    }
    project_budget_items {
        text id PK "UUID v7 (D-13)"
        text project_id FK
        int seq
        text name "mis. Rangka & tandon air 1050 L"
        text unit "m|unit"
        numeric volume
        bigint unit_price
        bigint subtotal "volume * unit_price (server)"
    }
    project_photos {
        text id PK "UUID v7 (D-13)"
        text entity_type "project|task|quotation"
        text entity_id
        text file_path
        text caption
        date taken_at
        text created_by "admins.id, nullable, tanpa FK"
    }
```

## 4. DDL Usulan (WO-01)

Migrasi versioned di `plugins/projects/migrations/postgres` (penamaan `YYYY_MM_DD_HHMMSS_slug.up.sql` + `.down.sql`, contoh acuan: `2026_11_30_100100_add_importrefs_permissions.*`).

```sql
CREATE TABLE projects (
    id                    TEXT PRIMARY KEY,        -- UUID v7 dibuat aplikasi (D-13)
    title                 TEXT NOT NULL,
    category              TEXT NOT NULL DEFAULT 'lainnya'
                          CHECK (category IN ('listrik','air','bangunan','lainnya')),
    scope_type            TEXT NOT NULL DEFAULT 'jangka_pendek'
                          CHECK (scope_type IN ('jangka_pendek','jangka_panjang')),
    target_duration_weeks INT,
    start_date            DATE,
    target_end_date       DATE,
    status                TEXT NOT NULL DEFAULT 'draft'
                          CHECK (status IN ('draft','menunggu_penawaran','disetujui','berjalan','selesai','ditunda','dibatalkan')),
    notes                 TEXT,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE project_tasks (
    id          TEXT PRIMARY KEY,
    project_id  TEXT NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    seq         INT NOT NULL DEFAULT 0,
    title       TEXT NOT NULL,
    detail      TEXT,
    status      TEXT NOT NULL DEFAULT 'todo' CHECK (status IN ('todo','berjalan','selesai')),
    target_date DATE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE project_quotations (
    id            TEXT PRIMARY KEY,
    project_id    TEXT NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    vendor_name   TEXT,
    received_date DATE,
    status        TEXT NOT NULL DEFAULT 'masuk' CHECK (status IN ('masuk','dipilih','ditolak')),
    total_amount  BIGINT NOT NULL DEFAULT 0,   -- denormalisasi = SUM(line_total), dihitung server
    notes         TEXT,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE project_quotation_items (
    id           TEXT PRIMARY KEY,
    quotation_id TEXT NOT NULL REFERENCES project_quotations(id) ON DELETE CASCADE,
    seq          INT NOT NULL DEFAULT 0,
    name         TEXT NOT NULL,
    qty          NUMERIC(12,2) NOT NULL DEFAULT 1,
    unit         TEXT NOT NULL DEFAULT 'buah',
    unit_price   BIGINT NOT NULL DEFAULT 0,
    line_total   BIGINT NOT NULL DEFAULT 0,   -- ROUND(qty * unit_price), dihitung server via SQL numerik
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE project_budget_items (
    id         TEXT PRIMARY KEY,
    project_id TEXT NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    seq        INT NOT NULL DEFAULT 0,
    name       TEXT NOT NULL,
    unit       TEXT NOT NULL DEFAULT 'unit',
    volume     NUMERIC(12,2) NOT NULL DEFAULT 1,
    unit_price BIGINT NOT NULL DEFAULT 0,
    subtotal   BIGINT NOT NULL DEFAULT 0,   -- ROUND(volume * unit_price), dihitung server via SQL numerik
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE project_photos (
    id          TEXT PRIMARY KEY,
    entity_type TEXT NOT NULL CHECK (entity_type IN ('project','task','quotation')),
    entity_id   TEXT NOT NULL,
    file_path   TEXT NOT NULL,
    caption     TEXT,
    taken_at    DATE,
    created_by  TEXT,                         -- admins.id (opsional; tanpa FK lintas-plugin)
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- D-6: tepat satu penawaran dipilih per project
CREATE UNIQUE INDEX uq_project_quotation_selected
    ON project_quotations (project_id) WHERE status = 'dipilih';

CREATE INDEX idx_projects_status         ON projects (status);
CREATE INDEX idx_project_tasks_project   ON project_tasks (project_id, seq);
CREATE INDEX idx_project_quotations_pj   ON project_quotations (project_id);
CREATE INDEX idx_project_qitems_quote    ON project_quotation_items (quotation_id, seq);
CREATE INDEX idx_project_budget_project  ON project_budget_items (project_id, seq);
CREATE INDEX idx_project_photos_entity   ON project_photos (entity_type, entity_id);
```

Catatan: foto tidak punya FK balik ke entity (polymorphic, D-4); integritas `entity_id` dijaga di service layer; menghapus induk = menghapus foto terkait (service + cleanup file storage).

## 5. Sequence Design

### 5.1 Membuat project + item pekerjaan

```mermaid
sequenceDiagram
    actor U as Admin (SPA)
    participant FE as webapp pages/admin/projects
    participant API as plugins/projects /admin/projects
    participant DB as Postgres

    U->>FE: klik "+ Program Baru"
    FE->>FE: dialog form (judul, kategori, scope, target, catatan)
    FE->>API: POST /admin/projects (Bearer admin JWT)
    API->>API: RequireWriteAccess("projects.write")
    API->>DB: BEGIN
    API->>DB: INSERT projects (status=draft)
    API->>DB: INSERT project_tasks (seq, title...) — item pekerjaan awal
    API->>DB: COMMIT
    API-->>FE: 201 {project, tasks}
    FE-->>U: toast sukses → navigasi ke halaman detail
```

### 5.2 Menambah penawaran + line item

```mermaid
sequenceDiagram
    actor U as Admin (SPA)
    participant FE as webapp (dialog Penawaran)
    participant API as plugins/projects
    participant DB as Postgres

    U->>FE: "+ Penawaran" (vendor, tanggal, line items, catatan eksklusi)
    FE->>API: POST /admin/projects/:id/quotations {vendor_name, received_date, items[], notes}
    API->>API: RequireWriteAccess("projects.write")
    API->>DB: BEGIN
    API->>DB: INSERT project_quotations (status=masuk)
    API->>DB: INSERT project_quotation_items (qty, unit, unit_price)
    API->>DB: UPDATE quotations.total_amount = SUM(line_total)
    API->>DB: COMMIT
    API-->>FE: 201 {quotation + items}
    opt lampiran foto
        FE->>API: POST /admin/projects/photos (multipart, entity_type=quotation)
        API-->>FE: 201 {photo}
    end
    FE-->>U: kartu penawaran baru muncul di tab Penawaran
```

### 5.3 Memilih penawaran (keputusan)

```mermaid
sequenceDiagram
    actor U as Admin (SPA)
    participant FE as webapp (tab Penawaran)
    participant API as plugins/projects
    participant DB as Postgres

    U->>FE: tombol "Pilih" pada kartu penawaran
    FE->>API: POST /admin/projects/quotations/:id/select
    API->>DB: BEGIN
    API->>DB: UPDATE quotations SET status='masuk' WHERE project_id=? AND status='dipilih' (0..1 baris)
    API->>DB: UPDATE quotations SET status='dipilih' WHERE id=?
    API->>DB: UPDATE projects SET status='disetujui' WHERE status='menunggu_penawaran' (opsional)
    API->>DB: COMMIT -- partial unique index menjamin ≤1 dipilih (D-6)
    API-->>FE: 200 {quotation, project}
    FE-->>U: panel perbandingan RAB vs penawaran terpilih (selisih) tampil
```

*(WO-06: kebalikannya `POST /admin/projects/quotations/:id/unselect` — atomik; quotation kembali `masuk`, project kembali `menunggu_penawaran` hanya bila sebelumnya `disetujui` — jalur diselaraskan dengan grup route aktual.)*

### 5.4 Upload foto dokumentasi

```mermaid
sequenceDiagram
    actor U as Admin (SPA)
    participant FE as webapp (tab Dokumentasi)
    participant API as plugins/projects
    participant ST as storage lokal
    participant DB as Postgres

    U->>FE: pilih foto + caption
    FE->>API: POST /admin/projects/photos (multipart: file, entity_type, entity_id, caption)
    API->>API: validasi tipe (jpg/png/webp) dan ukuran
    API->>ST: simpan file (nama unik)
    API->>DB: INSERT project_photos (file_path, caption, taken_at, created_by)
    API-->>FE: 201 {photo, url}
    FE-->>U: grid thumbnail diperbarui, klik → lightbox
```

## 6. Ruang Lingkup (draft WO — file WO dibuat setelah SPEC disetujui)

- **WO-01 — Skema & model**: migrasi versioned `plugins/projects/migrations/postgres` (+ `.down.sql`), model gorm, partial unique index (D-6), seed permission `projects.read`/`projects.write`.
- **WO-02 — API backend**: CRUD projects/tasks/quotations(+items)/budget-items/photos; transaksi (§5.2, §5.3); recalc `total_amount`/`subtotal`/`line_total` di server; endpoint `select` penawaran; endpoint perbandingan RAB vs penawaran terpilih; guard `RequireReadAccess`/`RequireWriteAccess`; regen swagger via `build.sh`.
- **WO-03 — Frontend list & detail**: halaman list (tabel desktop/kartu mobile, filter kategori & status, badge, progress task), halaman detail berseksi Card (Ringkasan, Item Pekerjaan, Penawaran, RAB, Dokumentasi — repo belum punya primitif Tabs), entri menu "Program Kerja" di `navigation/menu.ts`, `api/projects.ts`.
- **WO-04 — Frontend form & alur keputusan**: dialog program baru; dialog penawaran (repeater line item + catatan eksklusi + upload foto); aksi "Pilih" penawaran; panel perbandingan RAB; toggle status task; format uang `id-ID`; lightbox foto.
- **WO-05 — Data awal & polish**: input data awal 2 program dari dokumen (listrik & air) + foto dokumen sebagai lampiran (**angka ambigu dikonfirmasi owner dulu**), empty state, responsive mobile, dokumentasi singkat `docs/`.
- **WO-06 — Deselect penawaran + alert RAB kosong** (keputusan owner 2026-12-01, pasca-WO-05): endpoint `POST /projects/quotations/:id/unselect` atomik (dipilih→masuk; project kembali `menunggu_penawaran` bila sebelumnya `disetujui`), tombol "Batalkan pilihan" di UI, panel selisih netral saat `rab_total=0` (temuan WO-05 #2 & #3). Detail: `wo-06-deselect-alert.md`.

### Di luar ruang lingkup (v1)

- Integrasi modul donasi / pendanaan (banner tandon air) — fase 2, keputusan tersendiri.
- OCR impor dokumen otomatis (D-11).
- Approval workflow multi-level & notifikasi.
- Dashboard agregat lintas program (projects summary).
- Kolom `branch_id` / multi-tenancy (D-10).

## 7. Kriteria Penerimaan

| # | AC |
|---|---|
| AC-1 | Migrasi versioned `plugins/projects/migrations/postgres` + `.down.sql`; `CREATE TABLE` nol di kode Go; downgrade bersih. |
| AC-2 | Permission `projects.read`/`projects.write` ter-seed; route tanpa izin → **403**; admin berizin → 200. |
| AC-3 | POST projects membuat project status `draft`; `target_duration_weeks` & kategori tervalidasi (nilai di luar enum → 400). |
| AC-4 | POST quotations dengan items → `total_amount` = Σ `qty × unit_price` dihitung **server-side**; perubahan item me-recalc total. |
| AC-5 | Select penawaran: atomik; hanya satu `dipilih` per project (partial unique index — percobaan double-select tidak pernah menghasilkan 2 baris `dipilih`). |
| AC-6 | RAB: `subtotal = volume × unit_price` dihitung server; grand total tersedia; endpoint perbandingan mengembalikan RAB total, penawaran terpilih, dan selisih. |
| AC-7 | Toggle status task bekerja; progres project = `count(selesai)/count(task)` tersedia via API list & detail. |
| AC-8 | Upload foto multipart → file tersimpan di storage, metadata di `project_photos`; non-gambar ditolak; list/detail mengembalikan URL yang bisa dirender. |
| AC-9 | Catatan eksklusi (`notes` project & quotation) dirender sebagai kotak peringatan di UI ringkasan dan kartu penawaran. |
| AC-10 | DELETE project ber-status non-draft → **409** dengan pesan jelas; draft → terhapus beserta task/penawaran/item/RAB (cascade) + file fotonya dibersihkan. |
| AC-11 | Semua nominal di UI berformat `Rp …` locale `id-ID`; tidak ada float di jalur uang. |
| AC-12 | `go build ./... && go vet ./... && go test ./...` lulus; route baru ter-regen di `docs/swagger` (`./build.sh` gagal bila WARNING). |
| AC-13 | UI responsive (list mobile memakai kartu) dan konsisten pola list+modal existing; entri menu muncul sesuai permission. |

## 8. Risiko & Mitigasi

| Risiko | Mitigasi |
|---|---|
| Angka dokumen foto ambigu (mis. "5,00 m × 2.500.000" = 12,5 jt; RAB vs penawaran berbeda) | Input data awal (WO-05) dikonfirmasi dulu ke owner sebelum dianggap final; foto dokumen dilampirkan sebagai rujukan. |
| Foto berukuran besar membebani list page | Batas ukuran + tipe file (AC-8), thumbnail + lazy load, foto full hanya di lightbox. |
| Scope creep ke modul donasi/keuangan | Eksklusi eksplisit "di luar ruang lingkup v1"; integrasi donasi = keputusan fase 2. |
| Dipakai dari HP di lapangan | Desain mobile-first: list → kartu, aksi utama satu tombol (AC-13). |
| Status enum kurang untuk kebutuhan baru (mis. "menunggu donasi") | Enum v1 diambil dari alur nyata dokumen; penambahan status = migrasi kecil `ALTER ... CHECK`, bukan perubahan model besar. |
| Nama `projects` dianggap terlalu generik di kemudian hari | Cakupan v1 tetap program kerja fisik; kalau kelak ada program kerja non-fisik, `projects` justru tetap memuat — lebih fleksibel daripada `rab`. |

## 9. Hubungan dengan Kode yang Ada

| Komponen | Status |
|---|---|
| `sub_app/webapp/src/pages/admin/facilities/` + menu `/facilities` (master Fasilitas, domain resident) | **Tidak diubah**; bukti nama `facilities` terpakai → module baru bernama `projects` (D-1). |
| `plugins/visit/plugin.go:68-69` (`RequireReadAccess`/`RequireWriteAccess`) | Pola guard yang diikuti plugin projects (D-9). |
| Seed permission lintas domain di migrasi plugin `auth` | Acuan pola seed `projects.read`/`projects.write` (WO-01). |
| Handler multipart existing (`plugins/visit/handlers/import.go` dkk.) | Acuan pola upload foto (WO-02). |
| Migrasi lifecycle donisgo `plugins/*/migrations/postgres` | Rumah migrasi versioned projects (D-12). |
| `navigation/menu.ts`, `api/visit.ts`, `pages/admin/visits/VisitListPage.tsx` | Pola frontend: entri menu, api client, list page. |
| SPEC Federasi (`1793013271539`) | Dasar D-10 (per-instance cabang, tanpa `branch_id`). |
| `plugins/maintenance` (tooling CLI, tanpa HTTP) | Tidak berhubungan; hanya bukti nama `maintenance` terpakai. |
| `storage.Store` donisgo (driver via env `STORAGE_*`, default lokal `./storage`) | Penyimpanan objek foto via `deps.Store`; cleanup saat hapus lampiran (AC-10). |
