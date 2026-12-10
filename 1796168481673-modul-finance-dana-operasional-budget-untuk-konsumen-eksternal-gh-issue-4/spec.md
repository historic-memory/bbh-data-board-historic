---
title: 'SPEC: Modul Finance — Ringkasan Dana Operasional Bulanan per Cabang (gh issue #4)'
description: 'Modul finance minimal untuk konsumen eksternal bbh-data-front (gh issue #4 v2): satu tabel finance_monthly_summary (branch_key, period, expense_total, collected_total), input manual admin, endpoint PAT GET-only dengan scope finance.read, envelope {items, total}. Termasuk lampiran teknis: DDL, struct Go, rute, matriks error.'
status: complete
created: "2026-12-03"
updated: "2026-12-10"
---
# SPEC: Modul Finance — Ringkasan Dana Operasional Bulanan per Cabang

## 0. Asal Mula

- **GitHub issue #4** (`AkasaTechDev/bbh-data-board/issues/4`): "[Feature Request] Finance / operational-funds module for external consumers (bbh-data-front)".
- Konsumen: `bbh-data-front` (Astro SSR, PAT read-only — infrastruktur PAT sudah live dari **gh issue #3**, topic induk `1796036854060`).
- Timeline keputusan:
  - 2026-12-02 — klarifikasi detail data diposting ke issue (pertanyaan 4 blok); konsumen menjawab lengkap dengan usulan skema 3 endpoint (monthly-summary, ledger, budgets).
  - 2026-12-03 — konsumen mempublikasikan **v2** (`issuecomment-7373170067`): menyederhanakan menjadi **satu endpoint** `monthly-summary`; ledger itemized dan budgets **ditunda**.
  - 2026-12-03 — keputusan owner: **bangun modul finance saja karena sederhana** (satu tabel, input manual, satu endpoint PAT).

## 1. Kontrak Konsumen (v2, terkunci)

```ts
GET /api/admin/finance/monthly-summary        // scope finance.read, GET-only via PAT
→ ListResponse<FinanceMonthlySummary>
FinanceMonthlySummary {
  branch_key: string;       // harus sama dengan nilai yang dipakai residents/hsh/sec
  period: string;           // 'YYYY-MM'
  expense_total: number;    // IDR integer, >= 0
  collected_total: number;  // IDR integer, >= 0
}
```

Yang dicakup saat landing: funding bars index page ("X% funded", dihitung sisi front sebagai collected/expense) dan snapshot bulanan foundation page (network total = jumlah sisi front).

**Yang ditunda konsumen (tidak dibangun di topic ini):**

| Permintaan awal | Status | Catatan |
|---|---|---|
| Ledger itemized (IN/OUT per transaksi) | ditunda | Tabel records-page front tetap "ILLUSTRATIVE LEDGER". **One-way door**: total harian/bulanan tidak bisa direkonstruksi jadi transaksi — bila suatu saat dibangun, itu store terpisah. |
| Budgets proyek (target/raised/progress) | ditunda | Front tetap dummy; bisa masuk kembali sebagai ask kecil belakangan (data RAB sudah ada di plugin `projects`). |

**Non-negotiable konsumen:** data yang disimpan harus membawa **`branch_key`** — tanpa itu funding bar per cabang mati. Bentuk internal bebas; front hanya mengonsumsi view bulanan.

## 2. Keputusan (D-1..D-8)

| # | Keputusan | Alasan |
|---|---|---|
| **D-1** | Satu tabel `finance_monthly_summary`: `branch_key`, `period` (YYYY-MM), `expense_total`, `collected_total`, unique `(branch_key, period)`. **Tidak ada** tabel ledger/budget di topic ini. | Ikuti kontrak v2 yang terkunci; granularitas bulanan adalah yang dipakai seluruh UI front; agregasi tahunan trivial bila perlu. |
| **D-2** | Modul = **plugin baru `plugins/finance`** (migrasi versioned di `plugins/finance/migrations/postgres`, `CREATE TABLE` nol di kode Go). | Satu domain data = satu plugin, pola `warehouse` (plugin domain "tambahan" dengan scope `.read` sendiri). Keputusan owner 2026-12-03: "bikin modul finance aja dah karena sederhana". |
| **D-3** | Input data = **manual via admin** (CRUD JWT admin): upsert per `(branch_key, period)` dari UI/CLI admin. | Volume kecil (~5 cabang × 12 periode/tahun), tidak ada sumber otomatis; menghindari duplikasi jalur `ingest`. |
| **D-4** | Scope baru **`finance.read`** (read) dan **`finance.write`** (mutasi) di-seed via migrasi plugin `auth` — pola `warehouse.read`. | Fail-closed RBAC; PAT hanya pernah mendapat scope `*.read` (aturan issuance topic #3). |
| **D-5** | Route read `/api/admin/finance/monthly-summary` di belakang **`middleware.RequireReadAccess(authSvc, "finance.read")`** — dispatcher topic #3 memilih jalur PAT/JWT by bentuk token (satu route, dua jalur, tidak saling memproses token lawan). Mutasi **JWT-only** via `RequireWriteAccess`. | Identik dengan pola `plugins/warehouse/plugin.go` read/write. Tidak ada kode guard baru. |
| **D-6** | Respons pakai envelope **`{items, total}`** konsisten seluruh admin route; nilai **IDR integer tanpa desimal** (`bigint`). | Kontrak eksplisit konsumen (issuecomment v2). |
| **D-7** | `branch_key` **bukan** FK ketat ke tabel cabang — validasi layer service: non-kosong, dan (upsert) warn error bila tidak mengikuti konvensi nilai cabang yang dipakai modul lain. | Konsumen tidak menyimpan mapping tambahan; konsistensi nilai adalah konvensi antar modul. **Catatan: ini penyimpangan sadar dari konvensi `warehouse`** (yang tidak membawa dimensi cabang, batas data = INSTANCE_KEY) — finance justru butuh baris per cabang karena diinput terpusat. |
| **D-8** | Endpoint aggregate mengembalikan **semua cabang dalam satu respons** (kebutuhan konsumen: satu render pass, hemat rate-limit). Filter opsional `branch_key`/`period` untuk view per-branch. | issuecomment v2 blok "Cross-branch". |

## 3. Ruang Lingkup (4 WO)

| WO | Cakupan | Boleh menyentuh |
|---|---|---|
| WO-01 | Skeleton plugin + migrasi tabel + model Go | `plugins/finance/**`, registrasi bootstrap |
| WO-02 | CRUD admin JWT + service + (opsional) CLI | `plugins/finance/**`, bootstrap |
| WO-03 | Seed permission via migrasi `auth` + wiring guard read | `plugins/finance/**`, `plugins/auth/migrations/**` |
| WO-04 | Docs + swagger parity + rebuild console | `docs/**`, `docs/swagger/**`, console |

Detail per WO: lihat file WO masing-masing (berisi SQL, struct, JSON, matriks error, daftar test, dan daftar **dilarang**).

## 4. Out of Scope (eksplisit — pelanggaran = WO ditolak)

1. **Tabel ledger transaksional** (`finance_ledger` atau apa pun namanya) dan endpoint ledger.
2. **Tabel/endpoint budgets** (`finance_budget`) — data RAB tetap milik plugin `projects`.
3. **Sumber otomatis/import**: tidak ada segmen `ingest`, tidak ada Excel importer, tidak ada job/scheduler.
4. **UI admin web** — hanya API + CLI; UI menyusul di topic lain bila diminta.
5. **Perubahan middleware auth** (`plugins/auth/middleware/**` tidak boleh diedit) — guard existing dipakai apa adanya.
6. **Perubahan di repo `bbh-data-front`** — itu topic `1796171629076` di repo front.
7. **Agregasi lintas-tahun, cache, atau endpoint kedua** — satu endpoint read saja.
8. **Push ke remote** — commit per WO, tanpa push.

## 5. Referensi

- Topic induk PAT: `1796036854060` (gh issue #3) — guard, audit, federasi, rate limit.
- Topic pasangan front: `1796171629076` (repo `bbh-data-front`).
- Issue: `AkasaTechDev/bbh-data-board/issues/4` — komentar v2 `issuecomment-7373170067`.
- Pola acuan plugin domain: `plugins/warehouse` (migrasi, handler `ListResponse`, guard, seed permission).

---

## 6. Lampiran Teknis (terikat implementasi)

### 6.1 DDL `finance_monthly_summary`

```sql
CREATE TABLE finance_monthly_summary (
    id              TEXT PRIMARY KEY,                       -- UUID v7 dari aplikasi, TANPA DEFAULT DB (konvensi repo)
    branch_key      TEXT NOT NULL,
    period          TEXT NOT NULL,                          -- 'YYYY-MM', CHECK
    expense_total   BIGINT NOT NULL DEFAULT 0 CHECK (expense_total >= 0),
    collected_total BIGINT NOT NULL DEFAULT 0 CHECK (collected_total >= 0),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
ALTER TABLE finance_monthly_summary
    ADD CONSTRAINT ck_finance_period_format CHECK (period ~ '^[0-9]{4}-(0[1-9]|1[0-2])$');
CREATE UNIQUE INDEX uq_finance_monthly_branch_period
    ON finance_monthly_summary (branch_key, period);
CREATE INDEX idx_finance_monthly_branch ON finance_monthly_summary (branch_key);
```

### 6.2 Struct Go

```go
type FinanceMonthlySummary struct {
    ID             string    `db:"id"              json:"id"`
    BranchKey      string    `db:"branch_key"      json:"branch_key"`
    Period         string    `db:"period"          json:"period"`
    ExpenseTotal   int64     `db:"expense_total"   json:"expense_total"`
    CollectedTotal int64     `db:"collected_total" json:"collected_total"`
    CreatedAt      time.Time `db:"created_at"      json:"created_at"`
    UpdatedAt      time.Time `db:"updated_at"      json:"updated_at"`
}

type ListResponse struct {
    Items []FinanceMonthlySummary `json:"items"`
    Total int64                   `json:"total"`
}
```

### 6.3 Rute (relative terhadap grup `api`, prefix `/api`)

| Method | Path | Guard | Catatan |
|---|---|---|---|
| GET | `/api/admin/finance/monthly-summary` | `RequireReadAccess(authSvc, "finance.read")` | Query opsional: `branch_key`, `period` (exact match). Default sort `period DESC, branch_key ASC`. |
| GET | `/api/admin/finance/monthly-summary/:id` | `RequireReadAccess(authSvc, "finance.read")` | Detail satu baris. |
| POST | `/api/admin/finance/monthly-summary` | `RequireWriteAccess(authSvc, "finance.write")` | **Upsert** by `(branch_key, period)`: sudah ada → timpa nilai (200), belum → insert (201). |
| DELETE | `/api/admin/finance/monthly-summary/:id` | `RequireWriteAccess(authSvc, "finance.write")` | Hapus baris. |

Satu route-set saja: read menerima JWT admin **atau** PAT (dispatcher topic #3), mutasi JWT-only. **Tidak ada** path `/api/pat/*` baru.

### 6.4 Contoh payload

```json
// POST /api/admin/finance/monthly-summary
{ "branch_key": "java-children", "period": "2026-11", "expense_total": 42500000, "collected_total": 34000000 }

// GET /api/admin/finance/monthly-summary
{ "items": [
    { "id": "0194...v7", "branch_key": "java-children", "period": "2026-11",
      "expense_total": 42500000, "collected_total": 34000000,
      "created_at": "2026-12-03T13:00:00Z", "updated_at": "2026-12-03T13:00:00Z" }
  ],
  "total": 1 }
```

### 6.5 Matriks error

| Kasus | HTTP | Body |
|---|---|---|
| Token tidak ada / invalid / expired (PAT) | 401 | semantik guard existing |
| Tanpa permission (JWT) / PAT tanpa scope | 403 | fail-closed |
| `period` format salah, `branch_key` kosong, nilai negatif | 400 | pesan field-level |
| `:id` tidak ada (detail/delete) | 404 | — |
| Rate limit PAT terlampaui | 429 + `Retry-After` | limiter topic #3 |
| Semua request PAT | audit otomatis | `service_token_audit`, tanpa body/token |

### 6.6 Seed permission (migrasi `auth`, idempoten — pola `resident_permissions`)

```sql
INSERT INTO permissions (key, name) VALUES
    ('finance.read',  'Lihat ringkasan dana operasional'),
    ('finance.write', 'Ubah ringkasan dana operasional')
ON CONFLICT (key) DO NOTHING;

INSERT INTO group_permissions (group_id, permission_key)
SELECT g.id, p.key FROM groups g JOIN permissions p
  ON p.key IN ('finance.read', 'finance.write') WHERE g.key = 'admin'
ON CONFLICT DO NOTHING;

INSERT INTO group_permissions (group_id, permission_key)
SELECT g.id, p.key FROM groups g JOIN permissions p
  ON p.key = 'finance.read' WHERE g.key = 'viewer'
ON CONFLICT DO NOTHING;
```

Grup `root` tidak disentuh (memegang `*`). CLI issuance PAT tetap menolak scope non-`*.read` — `finance.write` tidak pernah bisa jadi scope PAT.
