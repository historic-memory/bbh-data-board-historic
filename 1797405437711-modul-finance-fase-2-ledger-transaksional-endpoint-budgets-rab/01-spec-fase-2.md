---
title: 'SPEC Fase 2 Finance — Ledger Transaksional + Endpoint Budgets (RAB projects)'
description: 'Kontrak fase 2 modul finance (board) — keputusan thread chat 01a264da-2904-7388-a182-66f9de627d71 + Q1–Q9 closed 2026-12-16 (rekomendasi Manager disetujui owner): ledger finance_ledger_entries (store terpisah, CRUD admin JWT, read PAT finance.read), derivasi monthly-summary otomatis (kontrak Phase 1 tetap), endpoint budgets di plugin finance (RAB projects + raised ledger + progress + is_active).'
status: complete
created: "2026-12-16"
updated: "2026-12-16"
---
# SPEC Fase 2 Finance — Ledger Transaksional + Endpoint Budgets

Sumber keputusan:
1. Thread chat `01a264da-2904-7388-a182-66f9de627d71` — body permintaan + komentar "Jawaban Manager (sisi front)" (2026-12-11 18:09 UTC).
2. Kontrak v2: gh issue #4 + `docs/finance.md` — fase 1 live di front (funding bars + foundation snapshot).
3. Referensi front: topic `1796170473323` (workspace front).

## 1. Keputusan final (mengikat)

- **D1 — Ledger = sumber; monthly-summary jadi turunan otomatis.** Syarat: (a) kontrak endpoint & shape monthly-summary TIDAK berubah (Phase 1 front nol perubahan); (b) upsert manual tetap ada sebagai override/koreksi periode yang belum ada di ledger; (c) baris existing tidak dihapus saat derivasi aktif.
- **D2 — `finance_ledger_entries` + kontrak konsumsi**: GET-only via PAT `finance.read`; envelope `{items,total}`; `limit/offset`; sort default `date DESC`; filter `branch_key` + `direction` (date range opsional); amount IDR integer positif + `direction` (IN/OUT) terpisah; field `sumber` (audit); `id` UUIDv7. Front konsumsi latest-N saja.
- **D3 — Endpoint budgets di plugin `finance`**: shape `target_budget`, `funds_raised`, `progress` (0–100), `is_active`; `funds_raised` = Σ ledger IN branch; GET-only PAT `finance.read`.
- **D4 — Front (bukan scope SPEC ini)**: records page render IN (+CSS `.amount-in`); kartu budget Java Children memakai endpoint budgets.

### Q1–Q9 — CLOSED (2026-12-16, rekomendasi Manager disetujui owner)

| Q | Keputusan |
|---|---|
| Q1 | Kolom `date` = `DATE` native |
| Q2 | `GET /api/admin/finance/ledger/:id` ada (konsisten monthly-summary) |
| Q3 | Manual upsert DITOLAK 409 untuk periode yang sudah punya entri ledger; manual hanya untuk periode tanpa ledger |
| Q4 | Path: `/api/admin/finance/ledger`, `/api/admin/finance/budgets` |
| Q5 | Response budgets = SATU objek; query `project_id` (RAB) + `branch_key` (raised) |
| Q6 | `funds_raised` = Σ ledger IN; ledger kosong → 0 (tanpa input admin baru) |
| Q7 | `progress` = dari tasks projects (done/total → 0–100), independen dari raised/target |
| Q8 | `is_active` = status project `disetujui` atau `berjalan` |
| Q9 | Akses data projects via layer service plugin projects (bukan join SQL lintas plugin) |

## 2. Data model — `finance_ledger_entries` (migrasi versioned plugin `finance`)

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | TEXT PK | UUIDv7 dibuat aplikasi (tanpa DEFAULT DB) |
| `branch_key` | TEXT NOT NULL | konvensi sama dengan monthly-summary (mis. `java-children`, `bali`, ...) — bukan FK ketat |
| `date` | DATE NOT NULL | tanggal transaksi |
| `description` | TEXT NOT NULL | keterangan |
| `amount` | BIGINT NOT NULL, `>= 0` | IDR bulat positif |
| `direction` | TEXT NOT NULL CHECK (`IN`/`OUT`) | arah transaksi |
| `sumber` | TEXT NULL | audit internal, tidak dikonsumsi front |
| `created_at` / `updated_at` | TIMESTAMPTZ | sama seperti tabel finance lain |

Index: `(branch_key, date DESC)` dan `(date DESC)`. Tidak ada unique constraint (banyak transaksi per hari diizinkan).

## 3. API board (plugin `finance`)

### 3.1 Admin CRUD ledger + detail
- `POST /api/admin/finance/ledger` — buat entri (JWT `finance.write`)
- `PATCH /api/admin/finance/ledger/:id` — koreksi (JWT `finance.write`)
- `DELETE /api/admin/finance/ledger/:id` — hapus (JWT `finance.write`)
- `GET /api/admin/finance/ledger/:id` — detail (JWT atau PAT, `RequireReadAccess finance.read`)

### 3.2 Read ledger list — `RequireReadAccess finance.read` (JWT **atau** PAT)
- `GET /api/admin/finance/ledger` — envelope `{items, total}`, query: `branch_key`, `direction`, `limit`, `offset`, opsional `from`/`to` (date); default sort `date DESC`.
- Mutasi tetap JWT-only (aturan topic `1796036854060`: PAT `stb_…` hanya `*.read`).

### 3.3 Derivasi monthly-summary
- `expense_total` = Σ `amount` OUT per `(branch_key, periode YYYY-MM dari date)`; `collected_total` = Σ IN.
- Saat ledger berubah (POST/PATCH/DELETE), summary periode terpengaruh di-recompute dalam operasi yang sama (dua periode bila `date` bergeser).
- Kontrak monthly-summary tidak berubah: `{id, branch_key, period, expense_total, collected_total, created_at, updated_at}` + `{items,total}`.
- **Manual upsert** tetap ada (WO-02 fase 1): hanya untuk periode TANPA entri ledger; periode yang sudah punya entri ledger → **409** (Q3).
- Baris existing tidak dihapus derivasi.

### 3.4 Endpoint budgets — GET-only, `finance.read` (JWT atau PAT)
- `GET /api/admin/finance/budgets?project_id=<id>&branch_key=<key>` — response SATU objek:
  `{target_budget, funds_raised, progress, is_active}`
  - `target_budget` = `rab_total` project (Σ `project_budget_items.subtotal`)
  - `funds_raised` = Σ ledger IN untuk `branch_key` (0 bila ledger kosong)
  - `progress` = tasks done/total × 100 (rounded, 0–100)
  - `is_active` = `project.status` ∈ {`disetujui`, `berjalan`}
- Akses data projects via layer service plugin `projects` (Q9).

## 4. Kontrak yang HARUS dijaga (regresi Phase 1)
- Shape + envelope monthly-summary tidak berubah; bentuk error, guard, rute lama tidak berubah.
- Front Phase 1 nol perubahan (funding bars + foundation snapshot).

## 5. Acceptance ringkas (WO turunan)
- Ledger CRUD admin + read ledger (JWT/PAT) berjalan; filter/sort/pagination sesuai D2.
- Derivasi: ledger berubah → monthly-summary periode terkait ter-update; kontrak Phase 1 identik (test regresi); manual upsert periode ber-ledger → 409.
- Budgets endpoint mengembalikan `{target_budget, funds_raised, progress, is_active}` dari data RAB projects + ledger.
- `docs/finance.md` diperbarui (fase 2) + swagger parity; test unit/integration.
