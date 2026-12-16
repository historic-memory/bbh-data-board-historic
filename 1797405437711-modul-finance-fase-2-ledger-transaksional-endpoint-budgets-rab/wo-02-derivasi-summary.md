---
title: 'WO-02 (fase 2): Derivasi monthly-summary dari ledger'
description: 'Recompute monthly-summary (derived) setiap ledger berubah; manual upsert monthly-summary 409 untuk periode yang sudah punya entri ledger; kontrak & shape monthly-summary Phase 1 tidak berubah; test regresi.'
status: pending
created: "2026-12-16"
updated: "2026-12-16"
---
# WO-02: Derivasi monthly-summary dari ledger

Sumber: SPEC §3.3, D1, Q3. Prasyarat: WO-01 selesai (tabel + service ledger ada).

## Working area (HANYA file ini)

| File | Aksi | Isi |
|---|---|---|
| `plugins/finance/services/*` | update | fungsi recompute derivasi + integrasi ke write ledger |
| `plugins/finance/handlers/handlers.go` | update | guard 409 pada manual upsert monthly-summary |
| test finance | baru | test derivasi + regresi |

## Ketentuan ketat

- `expense_total` = Σ `amount` OUT per `(branch_key, periode YYYY-MM dari date)`; `collected_total` = Σ IN.
- Trigger: setiap POST/PATCH/DELETE ledger sukses → recompute summary periode terkait dalam operasi yang sama (satu transaksi dengan write ledger). PATCH yang menggeser `date` lintas periode → recompute periode lama DAN baru.
- Bila periode belum punya baris summary → buat baris derived dengan values. Baris manual existing di periode itu → ditimpa nilai derived (ledger = sumber).
- Manual upsert (POST monthly-summary, `Upsert` di `services/summary.go`) untuk `(branch_key, period)` yang **sudah punya entri ledger** → **409 Conflict** (Q3; sentinel error di service → mapping handler). Periode tanpa ledger → perilaku sama seperti fase 1.
- Test regresi mengikuti pola `services/summary_db_test.go` (kontrak shape/envelope monthly-summary).
- Baris existing periode tanpa ledger tidak dihapus/diubah.
- **Kontrak & shape monthly-summary TIDAK berubah**: `{id, branch_key, period, expense_total, collected_total, created_at, updated_at}` + `{items,total}`.

## Dilarang

- Mengubah kontrak/rute/envelope monthly-summary atau read ledger (WO-01).
- Budgets (WO-03), docs (WO-04), plugin lain.

## Acceptance

- [ ] Ledger POST/PATCH/DELETE → summary periode ter-update (Σ OUT/IN).
- [ ] PATCH geser `date` lintas bulan → dua periode ter-recompute.
- [ ] Manual upsert periode ber-ledger → 409; periode tanpa ledger → normal.
- [ ] Baris existing periode tanpa ledger tetap utuh.
- [ ] Test regresi Phase 1 (kontrak shape/envelope) lolos.
- [ ] Satu commit `feat(finance): WO-02 fase 2 derivasi monthly-summary dari ledger` (tanpa push).

## Implementation log (WAJIB diisi selama eksekusi)

> Diisi Dev Agent selama pengerjaan — jangan menunggu selesai. Format bebas: tanggal, langkah, keputusan kecil, hasil test, kendala.

- (belum ada)
