---
title: WO-01 — Halaman import kunjungan + unduh template
description: UI admin untuk unduh template, dry-run preview, dan commit import CSV/XLSX kunjungan di /visits; backend & API client sudah siap.
status: planned
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-01 — Halaman import kunjungan (UI)

## Konteks

Import kunjungan saat ini hanya bisa dilakukan via API — tidak ada halaman UI
(dipakai oleh WO-09 topic Data Kunjungan `1793689085891`, 3 Nov 2026). Klien
API frontend sudah disiapkan di `src/api/visit.ts` tapi belum dipakai komponen
UI manapun. Topic ini menambahkan halaman import + unduh template di admin SPA
(`sub_app/webapp`).

Endpoint backend yang sudah ada — **tidak perlu perubahan backend**:

| Endpoint | Fungsi |
|---|---|
| `GET /api/admin/visit-template?format=xlsx\|csv` | unduh template |
| `POST /api/admin/visit-template/validate` | validasi file |
| `POST /api/admin/visit-template/import?dry_run=1` | staging + laporan |
| `POST /api/admin/visit-template/import` | commit batch |

## Lingkup

1. Tombol "Import" di `VisitListPage` (`/visits`) → halaman `/visits/import`
   (atau modal — ikuti pola UI yang ada):
   - pilih file CSV/XLSX,
   - unduh template xlsx & csv dari halaman yang sama.
2. Alur **wajib dry-run dulu**: `dry_run=1` → tampilkan summary
   (total/created/skipped/rejected) + daftar baris bermasalah beserta
   alasannya SEBELUM commit; konfirmasi eksplisit user untuk commit.
3. Commit → tampilkan `ImportBatchReport` (batch_id, summary, hasil per baris).
4. RBAC: guard permission yang sama dengan backend (lihat WO-06 plugin visit
   — permission import); viewer tanpa permission → tombol tersembunyi + guard
   level halaman.
5. (Opsional / fase 2) Riwayat batch: daftar `visit_import_batches` + hasil
   per baris untuk audit ulang.

## Acceptance Criteria

- AC-1: Unduh template xlsx & csv berfungsi dari UI.
- AC-2: Dry-run menampilkan summary + alasan tolak per baris, tanpa mengubah data.
- AC-3: Import file yang sama 2× → created=0 (skipped), tidak ada duplikat
  untuk baris ber-HP (idempotensi sudah terbukti di WO-09).
- AC-4: `npm run build` hijau; Playwright alur utama (dry-run → commit →
  hasil terlihat di `/visits`); RBAC teruji.

## Catatan penting (dari bukti WO-09)

- **177 kunjungan (11%) tanpa HP ternormalisasi** → tidak punya kunci dedup
  `(phone_e164, scheduled_at)`; re-import baris-baris itu akan **membuat
  kunjungan baru** (bukan skip). UI wajib memperingatkan bila summary
  menunjukkan baris tanpa HP, dan menyarankan hapus master dulu untuk
  re-import total.
- Parser backend menangani BOM + CRLF dari ekspor Notion — file boleh
  diunggah apa adanya.
