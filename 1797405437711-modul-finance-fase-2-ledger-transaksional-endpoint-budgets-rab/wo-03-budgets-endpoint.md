---
title: 'WO-03 (fase 2): Endpoint budgets — RAB projects + ledger IN'
description: 'GET /api/admin/finance/budgets?project_id&branch_key (finance.read JWT/PAT, GET-only): {target_budget, funds_raised, progress, is_active} dari data RAB projects (via service layer) + Σ ledger IN; tests.'
status: pending
created: "2026-12-16"
updated: "2026-12-16"
---
# WO-03: Endpoint budgets — RAB projects + ledger IN

Sumber: SPEC §3.4, D3, Q5–Q9.

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `plugins/finance/services/*`, `handlers/handlers.go`, `plugin.go` | update | service + handler + rute budgets |
| `plugins/projects/**` | update (minimal, additive) | HANYA bila belum ada service export untuk baca project (`rab_total`, tasks progress, status) — tambah fungsi baca, jangan ubah perilaku |
| test finance | baru | test budgets |

## Ketentuan ketat

- `GET /api/admin/finance/budgets?project_id=<id>&branch_key=<key>` — `RequireReadAccess finance.read` (JWT atau PAT), GET-only.
- Response SATU objek: `{target_budget, funds_raised, progress, is_active}`.
  - `target_budget` = `rab_total` project (Σ `project_budget_items.subtotal`).
  - `funds_raised` = Σ ledger IN untuk `branch_key` (0 bila ledger kosong).
  - `progress` = tasks done/total × 100 rounded (0 bila total 0); independen dari raised/target.
  - `is_active` = `project.status` ∈ {`disetujui`, `berjalan`}.
- Akses data projects **via layer service plugin projects** (Q9) — jangan join SQL langsung ke tabel projects.
- `project_id` tidak ada → 404; param kosong/invalid → 400.

## Dilarang

- Mengubah perilaku/endpoint projects existing (penambahan baca additive boleh).
- Mengubah monthly-summary/derivasi (WO-02), ledger CRUD (WO-01), docs (WO-04).

## Acceptance

- [ ] Response shape tepat; nilai sesuai data projects + ledger.
- [ ] `funds_raised` 0 saat ledger kosong; mengikuti ledger IN saat ada.
- [ ] `is_active` true untuk status disetujui/berjalan; false lainnya.
- [ ] PAT read 200; tanpa scope 403; mutasi ditolak 403/405.
- [ ] 404 project tidak ada; 400 param invalid.
- [ ] Test lolos; satu commit `feat(finance): WO-03 fase 2 endpoint budgets` (tanpa push).
