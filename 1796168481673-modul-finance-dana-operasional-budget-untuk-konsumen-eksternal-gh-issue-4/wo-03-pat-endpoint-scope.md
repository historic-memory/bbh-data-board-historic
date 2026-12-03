---
title: 'WO-03: Endpoint PAT monthly-summary + seed scope finance.read'
description: 'Seed permission finance.read/finance.write via migrasi plugins/auth (pola warehouse.read); route PAT GET /api/admin/finance/monthly-summary di plugins/finance, RequireServiceToken + RequireReadAccess existing, GET-only, envelope {items, total}.'
status: pending
created: "2026-12-03"
updated: "2026-12-03"
---
# WO-03: Endpoint PAT + seed scope `finance.read`

## Tujuan
Menyalakan konsumen eksternal: satu endpoint read untuk `bbh-data-front` (gh issue #4 v2) di atas infrastruktur PAT topic `1796036854060`.

## Working area

| File | Aksi | Catatan |
|---|---|---|
| `plugins/auth/migrations/postgres/<ts>_seed_finance_permissions.up.sql` | baru | Seed permission `finance.read` + `finance.write` (pola `warehouse.read`). |
| `plugins/auth/migrations/postgres/<ts>_seed_finance_permissions.down.sql` | baru | Hapus seed. |
| `plugins/finance/routes.go` (atau di `plugin.go`) | baru | Route read dijalankan **dua jalur terpisah**: admin JWT (dari WO-02) dan PAT. |

## Ketentuan

- **Jalur PAT**: `GET /api/admin/finance/monthly-summary` di belakang `RequireServiceToken` + dispatcher `RequireReadAccess` (middleware `plugins/auth/middleware/service_token.go` — sudah ada, jangan buat guard baru). PAT **tidak pernah** diterima di jalur JWT admin dan sebaliknya (topic #3 D-14).
- **GET-only via PAT** — tidak ada handler mutasi di jalur PAT (aturan issuance scope `*.read`, topic #3 D-4).
- Respons: `{items, total}`, sort default `period DESC, branch_key ASC`; filter opsional `branch_key`, `period`.
- Audit PAT otomatis via guard existing — jangan log body/token.
- Cross-branch: endpoint aggregate = semua cabang dalam satu respons (SPEC D-8).

## Acceptance

- PAT dengan scope `finance.read` menerima 200 `{items, total}`; PAT tanpa scope → 403; token invalid/expired → 401 (tercatat di `service_token_audit`).
- Permintaan mutasi via PAT → 405/403 (fail-closed).
- `go build ./...`, `go test ./...` hijau; test guard PAT jalur finance tersedia.
