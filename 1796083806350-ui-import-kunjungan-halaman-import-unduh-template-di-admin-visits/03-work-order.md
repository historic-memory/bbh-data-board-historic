---
title: WO-03 — Riwayat batch import di Template kunjungan (fase 2)
description: Endpoint list batch (GET /api/admin/visit/import-batches) + kartu "Riwayat batch import" di TemplatePage kunjungan dengan detail laporan per batch.
status: complete
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-03 — Riwayat batch import di Template kunjungan (fase 2)

## Konteks

Lanjutan WO-02 di topic yang sama. WO-02 sengaja menunda section
**"Riwayat batch import"** ke fase 2 dengan dua alasannya: (1) backend belum
punya endpoint list batch — hanya `GET /api/admin/visit/import-batches/:id`
(lihat `plugins/visit/plugin.go:104`), dan (2) belum ada keputusan scope.

Owner memutuskan (chat, 1 Des 2026): buat lengkap untuk modul kunjungan dulu,
dengan dua keputusan berikut:

- **Batch dry-run ikut tampil** di riwayat, diberi badge "Uji kering"
  (dry-run juga membuat baris staging — berguna untuk audit).
- **Viewer (read-only) boleh melihat riwayat** — ini data bacaan, konsisten
  dengan RBAC `visit.read` pada endpoint `:id` yang sudah ada.

Data batch **sudah lengkap tersimpan** di `visit_import_batches`
(`plugins/visit/model/models.go:88`): id, filename, format, template_version,
status, dry_run, counters (total/created/updated/skipped/rejected), error,
created_by, created_at. Yang belum ada hanya endpoint list + UI-nya.

## Lingkup

### Backend (plugin visit)

1. **Service** `ListImportBatches` (`plugins/visit/services/import.go`):
   daftar `ImportBatch` terbaru-dulu (`created_at DESC`), dengan pagination
   (limit/offset; default & maksimal mengikuti pola list yang sudah ada di
   repo). Response menyertakan total untuk kebutuhan UI.
2. **Handler + route** (`plugins/visit/handlers/import.go`,
   `plugins/visit/plugin.go`):
   `GET /api/admin/visit/import-batches` — RBAC `visit.read` (middleware
   `read`, sama seperti endpoint `:id`).
3. **Unit test**: service + handler, pola `import_db_test.go` /
   `import_retry_db_test.go`.

### Frontend (webapp)

4. **API client** (`src/api/visit.ts`): fungsi `listImportBatches()` + tipe
   respons, mengikuti pola client yang ada.
5. **TemplatePage kunjungan** (`src/pages/admin/visits/TemplatePage.tsx`):
   kartu baru **"Riwayat batch import"** di bawah kartu laporan:
   - tabel: waktu, nama file, badge "Uji kering" (dry-run) / "Commit",
     status batch, ringkasan counter (dibuat/diperbarui/dilewati/ditolak),
     oleh siapa;
   - klik baris → **detail laporan batch** reuse endpoint `:id` + view
     laporan yang sudah ada (komponen/kartu laporan WO-01);
   - pagination/load-more mengikuti pola list di repo;
   - viewer tetap bisa melihat riwayat (aksi yang disembunyikan hanya aksi
     tulis — riwayat tidak punya aksi tulis di WO ini).
6. **RBAC**: akun tanpa `visit.read` → 403 dari endpoint; UI tetap pola
   standar (tanpa URL backend absolut di bundle).

## Di luar scope (jangan dikerjakan)

- Rollback/void batch → **WO-04** (terpisah, fase 3).
- Section riwayat di TemplatePage modul lain (secondary, residents, needs,
  warehouse, sec, hsh) — belum diputuskan penyeragamannya.
- Refactor TemplatePage menjadi komponen shared.
- Perubahan di plugin selain `visit`.

## Acceptance Criteria

- AC-1: `GET /api/admin/visit/import-batches` mengembalikan daftar batch
  terbaru-dulu + total; mendukung pagination; RBAC `visit.read`; akun tanpa
  hak → 403.
- AC-2: TemplatePage kunjungan menampilkan kartu "Riwayat batch import"
  berisi waktu, nama file, badge Uji kering/Commit, status, counter, dan
  pembuat — termasuk batch dry-run.
- AC-3: Klik baris riwayat membuka detail laporan batch (batch + barisnya)
  via endpoint `:id`, tampilan konsisten dengan laporan WO-01.
- AC-4: Batch dry-run tidak tampil di daftar → gagal; batch commit tampil
  dengan counter yang cocok dengan laporan sesi impornya.
- AC-5: `go test` plugin visit hijau; `npm run build` hijau; Playwright:
  impor file → batch muncul di riwayat → buka detail riwayat.

## Catatan

- Status: **planned** — dikerjakan bersama WO-04 sebagai satu paket
  (keputusan owner, 1 Des 2026).
- Open item fase 3 lanjutan: revert baris `updated` (butuh before-image).
- Open item penyeragaman: riwayat batch untuk modul lain — bahas terpisah.

## Laporan Dev

Dikerjakan bersama WO-04 sebagai satu paket.

- `services.ListImportBatches(limit, offset)` → `ORDER BY created_at DESC, id
  DESC`, memakai `normalizePaging` (default 25, maks 200) yang sama dengan list
  visitor/visit; mengembalikan `(rows, total)`.
- `GET /api/admin/visit/import-batches` — guard `read` (`visit.read`), respons
  `{items,total}` lewat `newListResponse`.
- Frontend: `listImportBatches()` di `api/visit.ts`; kartu **"Riwayat batch
  import"** di `TemplatePage.tsx` (`ImportHistoryCard`) berisi waktu, berkas,
  badge Uji kering/Commit, badge status, counter (dibuat/diperbarui/dilewati/
  ditolak), pembuat (8 karakter awal id, `title` = id lengkap), tombol Detail,
  dan `Pagination` limit/offset 10.
- Klik **Detail** membuka `Modal` berisi ringkasan + tabel laporan yang sama
  dengan laporan impor (`ReportTable`), datanya dari `GetImportBatch(:id)`.
- Batch uji kering tampil dengan badge "Uji kering"; viewer melihat riwayat
  penuh (hanya aksi tulis yang digating).

Bukti: `go test ./plugins/visit/...` ok; `npm run build` ok; Playwright di
`/visits/template` menampilkan 3 batch (2 commit + 1 dry-run) dan detail batch
terbuka dengan baris laporan lengkap (HP ternormalisasi tampil). Smoke API:
`api-tests/visit/27-List-import-batches.bru` hijau.

**Status: complete.**
