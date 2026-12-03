---
title: 'Work Order (Master Index): Modul Finance — Ringkasan Dana Operasional Bulanan per Cabang'
description: 'Master index WO modul finance (gh issue #4 v2): tabel finance_monthly_summary, admin CRUD manual, endpoint PAT GET-only scope finance.read, dokumentasi. Pola acuan: plugin warehouse + guard PAT dari topic 1796036854060.'
status: progress
created: "2026-12-03"
updated: "2026-12-03"
---
# Work Order (Master Index): Modul Finance

Sumber kontrak: `.historic/1796168481673-modul-finance-dana-operasional-budget-untuk-konsumen-eksternal-gh-issue-4/spec.md` (gh issue #4, komentar v2 `issuecomment-7373170067`).

## Peta WO

| WO | Judul | Status | Ringkas |
|---|---|---|---|
| [WO-01](wo-01-skema-model.md) | Skema `finance_monthly_summary` & model | pending | Migrasi versioned `plugins/finance`, unique `(branch_key, period)`, model Go JSON serializer. |
| [WO-02](wo-02-admin-crud.md) | Admin CRUD manual (JWT) | pending | GET/POST/PATCH/DELETE upsert per `branch_key+period`, guard `finance.write`, CLI console opsional. |
| [WO-03](wo-03-pat-endpoint-scope.md) | Endpoint PAT + seed scope `finance.read` | pending | Seed scope via migrasi `auth`, route PAT GET-only, envelope `{items, total}`, audit via guard existing. |
| [WO-04](wo-04-docs-swagger.md) | Dokumentasi & swagger | pending | `docs/finance.md`, swagger parity, rebuild console. |

## Aturan untuk Dev Agent

- **Baca SPEC dulu** — semua keputusan (D-1..D-8) final; jangan mengubah kontrak `{items, total}`, granularitas bulanan, atau nama scope tanpa keputusan owner.
- **Pola acuan**: salin struktur dari `plugins/warehouse` (migrasi, handler, service, scope) — jangan menemukan pola baru.
- **Jangan buat** tabel ledger/budget; itu out of scope eksplisit (SPEC §4).
- Guard PAT & JWT admin **tidak saling menerima** (topic `1796036854060` D-14); endpoint PAT GET-only.
- `CREATE TABLE` hanya di migrasi versioned, nol di kode Go.
- Urutan kerja: WO-01 → WO-02 → WO-03 → WO-04 (masing-masing satu commit terpisah, commit **tanpa push**).

## Definisi Selesai (DoD)

- `GET /api/admin/finance/monthly-summary` mengembalikan `{items, total}` berisi semua cabang, dengan JWT admin maupun PAT scope `finance.read` (dua jalur terpisah).
- Admin dapat meng-input/ubah data per `branch_key+period` dari endpoint admin.
- Scope `finance.read`/`finance.write` ter-seed di tabel permissions via migrasi.
- Dokumentasi & swagger konsisten dengan implementasi.
