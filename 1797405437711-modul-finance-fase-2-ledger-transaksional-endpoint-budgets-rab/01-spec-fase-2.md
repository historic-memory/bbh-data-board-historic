---
title: 'SPEC Fase 2 Finance — Ledger Transaksional + Endpoint Budgets (RAB projects)'
description: 'Kontrak fase 2 modul finance (board) atas keputusan thread chat 01a264da-2904-7388-a182-66f9de627d71: ledger finance_ledger_entries (store terpisah, CRUD admin JWT, read PAT finance.read), derivasi monthly-summary otomatis dengan kontrak tetap, endpoint read budgets di plugin finance (target RAB + raised + progress + is_active). Draft — sejumlah pertanyaan terbuka ditandai Q.'
status: draft
created: "2026-12-16"
updated: "2026-12-16"
---
# SPEC Fase 2 Finance — Ledger Transaksional + Endpoint Budgets

Sumber keputusan:
1. Thread chat `01a264da-2904-7388-a182-66f9de627d71` (body permintaan + komentar "Jawaban Manager (sisi front)" 2026-12-11 18:09 UTC).
2. Kontrak v2: gh issue #4 + `docs/finance.md` (board) — fase 1 sudah live di front (funding bars + snapshot foundation).
3. Referensi front: topic `1796170473323` (finance schema breakdown, workspace front).

Status dokumen: **draft** — semua `Qn` di §5 harus diputuskan sebelum WO diturunkan.

## 1. Keputusan final (dari thread — mengikat)

- **D1 — Ledger = sumber; monthly-summary jadi turunan otomatis.**
  Syarat aman: (a) kontrak endpoint & shape monthly-summary **TIDAK berubah** — Phase 1 front nol perubahan; (b) upsert manual tetap tersedia sebagai override/koreksi untuk periode yang belum ada di ledger; (c) baris existing jangan dihapus saat derivasi aktif.
- **D2 — Tabel `finance_ledger_entries` dan kontrak konsumsinya disetujui.**
  GET-only via PAT `finance.read`; envelope `{items,total}`; `limit/offset`; sort default `date DESC`; filter `branch_key` + `direction` (date range opsional); nominal **IDR integer positif** + `direction` (IN/OUT) terpisah; field `sumber` OK (audit — tidak dikonsumsi front); `id` UUIDv7 seperti monthly-summary. Front konsumsi latest-N saja (records page, tanpa pagination UI).
- **D3 — Endpoint budgets ada di plugin `finance`** (bukan di projects).
  Shape tetap proposal #4: `target_budget`, `funds_raised`, `progress` (0–100, field independen), `is_active`. `funds_raised` = Σ ledger IN untuk branch (`java-children`) — atau input admin sampai ledger jalan. GET-only via PAT `finance.read`.
- **D4 — Front (bukan scope SPEC ini):** records page akan merender IN juga (+ CSS `.amount-in`); kartu budget Java Children memakai endpoint budgets.

## 2. Data model — `finance_ledger_entries` (migrasi versioned plugin `finance`)

Kolom (usulan Q1 untuk tipe `date`):

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | TEXT PK | UUIDv7 dibuat aplikasi (tanpa DEFAULT DB) |
| `branch_key` | TEXT NOT NULL | konvensi yang sama dengan monthly-summary (mis. `java-children`, `bali`, ...) — bukan FK ketat |
| `date` | DATE NOT NULL | tanggal transaksi |
| `description` | TEXT NOT NULL | keterangan |
| `amount` | BIGINT NOT NULL, `>= 0` | IDR bulat positif |
| `direction` | TEXT NOT NULL CHECK (`IN`/`OUT`) | arah transaksi |
| `sumber` | TEXT NULL | audit internal, tidak dikonsumsi front |
| `created_at` / `updated_at` | TIMESTAMPTZ | sama seperti tabel finance lain |

Index: `(branch_key, date DESC)` dan `(date DESC)`.

## 3. API board (plugin `finance`)

### 3.1 Admin CRUD ledger — JWT `finance.write` (pola sama WO-02 monthly-summary)
- `POST /api/admin/finance/ledger` — buat entri
- `PATCH /api/admin/finance/ledger/:id` — koreksi
- `DELETE /api/admin/finance/ledger/:id` — hapus
- (Q2: perlu `GET /:id` detail? usul: ya, konsisten.)

### 3.2 Read ledger — dispatcher `RequireReadAccess finance.read` (JWT **atau** PAT)
- `GET /api/admin/finance/ledger` — envelope `{items, total}`, query:
  `branch_key`, `direction`, `limit`, `offset`, opsional `from`/`to` (date); default sort `date DESC`.
- **GET-only bagi PAT**; mutasi tetap JWT-only (aturan topic `1796036854060`: PAT `stb_…` hanya `*.read`).

### 3.3 Derivasi monthly-summary
- `expense_total` = Σ `amount` OUT per `(branch_key, periode YYYY-MM dari date)`; `collected_total` = Σ IN.
- Saat ledger berubah (POST/PATCH/DELETE), summary terpengaruh di-recompute dalam operasi yang sama (minimal dua periode bila `date` bergeser).
- Kontrak monthly-summary **tidak berubah**: `{id, branch_key, period, expense_total, collected_total, created_at, updated_at}` + `{items,total}` — Phase 1 nol perubahan.
- **Manual upsert** tetap ada (WO-02): tujuannya override/koreksi untuk periode yang belum ada di ledger. Aturan konflik manual vs ledger → Q3.
- Baris existing tidak dihapus derivasi.

### 3.4 Endpoint budgets — GET-only, `finance.read` (JWT atau PAT)
- `GET /api/admin/finance/budgets` — (Q5: response single object untuk 1 project/card atau list?)
- Shape: `target_budget` (Σ RAB = `rab_total` dari `plugins/projects` — agregat `project_budget_items.subtotal`), `funds_raised` (Σ ledger IN branch terkait; fallback input admin — Q6), `progress` (0–100, field independen — Q7 sumbernya), `is_active` (Q8 definisi — enum status project: draft/menunggu_penawaran/disetujui/berjalan/selesai/ditunda/dibatalkan).
- Sumber RAB: tabel `project_budget_items` + agregat `rab_total` (plugin `projects`, sudah ada) — dibaca **read-only** oleh endpoint finance (Q9: via service/interface projects atau query lintas plugin?).

## 4. Kontrak yang HARUS dijaga (regresi Phase 1)
- Shape + envelope monthly-summary tidak berubah; bentuk error, guard, rute lama tidak berubah.
- Front Phase 1 nol perubahan (funding bars + foundation snapshot).

## 5. Pertanyaan terbuka (perlu keputusan Manager → harus dijawab sebelum WO)

- **Q1 — Tipe kolom `date`:** `DATE` native (konsisten `projects.start_date`) vs TEXT `YYYY-MM-DD`? (period monthly-summary TEXT `YYYY-MM`).
- **Q2 — Endpoint `GET /:id` ledger** perlu? (usul: ya, konsisten dengan monthly-summary).
- **Q3 — Konflik manual upsert vs ledger:** usul **manual upsert ditolak (409) untuk periode yang sudah punya entri ledger** (karena periode itu derived), manual hanya untuk periode tanpa ledger. Alternatif: manual menjadi override yang menang sampai ada tulisan ledger berikutnya. Pilih satu.
- **Q4 — Nama path:** `finance/ledger`, `finance/budgets` — konfirmasi tidak bentrok rute existing.
- **Q5 — Bentuk response budgets:** satu objek (khusus kartu Java Children) vs list per project? Input query: `?branch_key=` atau `?project_id=`?
- **Q6 — Sumber `funds_raised` saat ledger belum ada isinya:** input admin disimpan di mana (field/table baru)? atau 0 sampai ledger jalan?
- **Q7 — Sumber `progress`:** field independen — dari mana (tasks done/total projects? field manual?). "Independen" = tidak dihitung dari raised/target.
- **Q8 — Definisi `is_active`:** status project mana saja yang dianggap active (mis. disetujui+berjalan)?
- **Q9 — Akses lintas plugin:** finance membaca tabel projects — lewat layer service projects (kontrak internal) atau query langsung? (rekomendasi: service projects, tanpa join SQL lintas plugin).

## 6. Acceptance ringkas (untuk WO turunan, setelah Q closed)
- Ledger CRUD admin + read ledger (JWT/PAT) berjalan; filter/sort/pagination sesuai D2.
- Derivasi: ledger berubah → monthly-summary periode terkait ter-update; kontrak Phase 1 identik (test regresi).
- Budgets endpoint mengembalikan {target_budget, funds_raised, progress, is_active} dari data RAB projects + ledger.
- Test: unit/integrasi; dokumen `docs/finance.md` diperbarui (fase 2) + swagger parity.
