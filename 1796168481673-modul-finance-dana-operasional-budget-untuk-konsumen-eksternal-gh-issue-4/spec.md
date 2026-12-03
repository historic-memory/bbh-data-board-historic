---
title: 'SPEC: Modul Finance — Ringkasan Dana Operasional Bulanan per Cabang (gh issue #4)'
description: 'Modul finance minimal untuk konsumen eksternal bbh-data-front (gh issue #4 v2): satu tabel finance_monthly_summary (branch_key, period, expense_total, collected_total), input manual admin, endpoint PAT GET-only dengan scope finance.read, envelope {items, total}.'
status: draft
created: "2026-12-03"
updated: "2026-12-03"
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
| **D-5** | Endpoint PAT: **GET-only** `/api/admin/finance/monthly-summary`, lewat `RequireServiceToken` + `RequireReadAccess` yang sudah ada (topic #3). Path PAT **tidak menerima** JWT admin. | Pemisahan jalur ketat (D-14 topic #3); tidak ada kode guard baru. |
| **D-6** | Respons pakai envelope **`{items, total}`** konsisten seluruh admin route; nilai **IDR integer tanpa desimal** (`bigint`). | Kontrak eksplisit konsumen (issuecomment v2). |
| **D-7** | `branch_key` **bukan** FK ketat ke tabel cabang — validasi cukup di layer service (wajib non-kosong, konsisten nilai yang dipakai residents/hsh/sec). | Konsumen tidak menyimpan mapping tambahan; konsistensi nilai adalah konvensi antar modul. |
| **D-8** | Lintas cabang: endpoint aggregate mengembalikan **semua cabang dalam satu respons** (kebutuhan eksplisit konsumen: satu render pass, hemat rate-limit). Per-branch view bisa via filter `branch_key` opsional. | issuecomment v2 blok "Cross-branch". |

## 3. Ruang Lingkup

### WO-01 — Skema & model
- Migrasi versioned `plugins/finance/migrations/postgres`: `finance_monthly_summary` + index unique `(branch_key, period)`.
- Model Go + serializer JSON; tanpa `CREATE TABLE` di kode.

### WO-02 — Admin CRUD (JWT)
- `GET/POST/PATCH/DELETE` admin untuk summary (upsert per `branch_key+period`), guard `finance.write`.
- CLI console `finance summary upsert/list` (opsional, mengikuti pola CLI per plugin).

### WO-03 — Endpoint PAT + seed scope
- Seed `finance.read`/`finance.write` via migrasi plugin `auth`.
- Route PAT `GET /api/admin/finance/monthly-summary` (filter opsional `branch_key`, `period`), envelope `{items, total}`, audit otomatis via guard existing.

### WO-04 — Dokumentasi & swagger
- `docs/finance.md` (kontrak, scope, contoh), swagger parity, rebuild console.

## 4. Out of Scope (eksplisit)

- Tabel ledger transaksional dan endpoint ledger (tunda sampai transaksi-level benar-benar dibutuhkan).
- Endpoint budgets (data RAB tetap di plugin `projects`; integrasi menyusul sebagai ask terpisah).
- Sumber data otomatis/import (`ingest`) — input manual dulu.
- Perubahan di repo `bbh-data-front` (topic pasangannya `1796171629076` di repo front).

## 5. Referensi

- Topic induk PAT: `1796036854060` (gh issue #3) — guard, audit, federasi, rate limit.
- Topic pasangan front: `1796171629076` (repo `bbh-data-front`).
- Issue: `AkasaTechDev/bbh-data-board/issues/4` — komentar v2 `issuecomment-7373170067`.
- Pola acuan plugin domain: `plugins/warehouse` (migrasi, CRUD, scope seeding).
