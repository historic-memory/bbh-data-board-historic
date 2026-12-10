---
title: 'Work Order (Master Index): Modul Finance — Ringkasan Dana Operasional Bulanan per Cabang'
description: 'Master index WO modul finance (gh issue #4 v2): tabel finance_monthly_summary, admin CRUD manual, endpoint PAT GET-only scope finance.read, dokumentasi. Pola acuan: plugin warehouse + guard PAT dari topic 1796036854060.'
status: progress
created: "2026-12-03"
updated: "2026-12-10"
---
# Work Order (Master Index): Modul Finance

Sumber kontrak: `.historic/1796168481673-modul-finance-dana-operasional-budget-untuk-konsumen-eksternal-gh-issue-4/spec.md` (gh issue #4, komentar v2 `issuecomment-7373170067`).

## Peta WO

| WO | Judul | Status | Ringkas |
|---|---|---|---|
| [WO-01](wo-01-skema-model.md) | Skema `finance_monthly_summary` & model | complete | Migrasi versioned `plugins/finance`, unique `(branch_key, period)`, model Go JSON serializer. |
| [WO-02](wo-02-admin-crud.md) | Admin CRUD manual (JWT) | complete | GET/POST/PATCH/DELETE upsert per `branch_key+period`, guard `finance.write`, CLI console opsional. |
| [WO-03](wo-03-pat-endpoint-scope.md) | Endpoint PAT + seed scope `finance.read` | complete | Seed scope via migrasi `auth`, route PAT GET-only, envelope `{items, total}`, audit via guard existing. |
| [WO-04](wo-04-docs-swagger.md) | Dokumentasi & swagger | complete | `docs/finance.md` (force-add, `docs/` gitignored), swagger finance 2 path/4 ops + `{items,total}` (byte-identik), console rebuild **dilewati** (CLI ditunda). |

## Aturan untuk Dev Agent

- **Baca SPEC dulu** — kontrak & lampiran teknis (§6: DDL, struct, rute, payload, matriks error, seed SQL) **terikat implementasi**: salin, jangan improvasi.
- **Scope ketat**: setiap WO punya tabel "Working area (HANYA file ini)" + daftar "Dilarang". Menyentuh file di luar itu = peluang review ditolak.
- **Out of scope absolut** (SPEC §4): tabel ledger, tabel budgets, segmen ingest/importer, UI admin web, edit `plugins/auth/middleware/**`, endpoint kedua, push ke remote.
- **Pola acuan**: salin struktur dari `plugins/warehouse` (plugin.go, handler `ListResponse`, guard, CLI) — jangan menemukan pola baru.
- Guard PAT & JWT admin tidak saling menerima (topic `1796036854060` D-14); read = dispatcher `RequireReadAccess` (JWT **atau** PAT), mutasi = JWT-only.
- `CREATE TABLE` hanya di migrasi versioned; PK TEXT UUID v7 dibuat aplikasi tanpa DEFAULT DB.
- Urutan kerja: WO-01 → WO-02 → WO-03 → WO-04 (masing-masing satu commit terpisah, commit **tanpa push**).
- Menemui temuan di luar keputusan (mis. guard perlu perubahan) → **berhenti, laporkan ke Manager**, jangan patch sendiri.

## Definisi Selesai (DoD)

- `GET /api/admin/finance/monthly-summary` mengembalikan `{items, total}` berisi semua cabang, dengan JWT admin (scope `finance.read`) maupun PAT scope `finance.read` — satu route, dua jalur terpisah.
- Admin dapat meng-input/ubah data per `branch_key+period` via POST upsert (JWT `finance.write`).
- Scope `finance.read`/`finance.write` ter-seed via migrasi `auth`; grup admin/viewer terisi.
- PAT GET-only terbukti lewat test (mutasi ditolak); audit & rate limit dari guard existing menyala.
- Dokumentasi & swagger konsisten dengan implementasi.
