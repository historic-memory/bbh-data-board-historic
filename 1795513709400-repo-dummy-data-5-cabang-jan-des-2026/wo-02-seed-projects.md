---
title: 'WO-02: Seed Data Dummy Projects ke 4 Cabang (via API — deterministik & idempoten)'
description: 'Perluasan repo bbh-dummy-data untuk modul projects (TIDAK punya import xlsx — D-11): skrip seed_projects.py + profil projects/*.yaml, buat 4 program/cabang via API dengan mix status (draft/menunggu_penawaran/disetujui/selesai), penanda [DUMMY], deterministik & idempoten. Prasyarat: WO-02 deploy (topic 1795514642792) selesai. Push repo dummy diizinkan owner. Bali TIDAK di-seed.'
status: progress
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-02 (topic Dummy Data): Seed Data Dummy `projects` ke 4 Cabang

## Referensi

- Konteks + pola: `konteks.md` & `wo-01-repo-generator.md` di topic ini (prinsip deterministik, profil YAML per cabang, verifikasi).
- Kontrak API: SPEC topic `1796085443546` (plugin projects) — `POST /api/admin/projects` (tasks awal), `POST /:id/quotations` (+items), `POST /:id/budget-items`, `POST /quotations/:id/select`, `PATCH /:id` (transisi status), `POST /quotations/:id/unselect`.
- Prasyarat: WO-02 deploy (topic `1795514642792`) complete — 4 instance hidup dengan kode `850c9a3` (jogja 8101, semarang 8102, lombok 8103, java-children 8104). **Bali (8082) TIDAK di-seed** — sudah ada data nyata Sarpras.

## Keputusan owner (2026-12-01)

- Update repo dummy dengan **data dummy projects**, ditanam **via API** (projects tanpa endpoint import xlsx — D-11).
- Parameter terkunci (usulan Manager, tanpa keberatan owner): 4 program/cabang (1 per kategori listrik/air/bangunan/lainnya), mix status 1 draft + 1 menunggu_penawaran + 1 disetujui + 1 selesai, penanda `[DUMMY]`, deterministik per cabang.

## Ruang Lingkup (DO)

1. **`projects/<key>.yaml`** (4 berkas) — profil dummy per cabang: seed khusus projects (usulan: 1101/1202/1303/1404 — beda ruang seed dari generator xlsx), nama program fiktif deterministik per kategori (mis. `[DUMMY] Penataan Jaringan Listrik`), vendor fiktif (`CV …`), nilai rupiah realistis (jutaan), notes eksklusi realistis ("belum termasuk …").
2. **`seed_projects.py`** — skrip seed via API:
   - CLI: `--base-url http://localhost:810X`, `--branch <key>`, `--email/--password` admin instance (admin local sudah dibuat saat scaffold WO-01 branch).
   - Login → Bearer JWT → **idempoten guard**: `GET /api/admin/projects` dulu; bila sudah ada ≥1 program ber-prefix `[DUMMY]` di instance → `skip` (jangan duplikasi) + laporan.
   - Buat per program: `POST /api/admin/projects` (tasks awal) → tambah task (status bervariasi) → `POST /:id/quotations` (1-2 penawaran, 3-6 line item, recalc server) → RAB 2-4 item (bila relevan) → transisi status sesuai mix:
     - program-1: tetap `draft`;
     - program-2: `PATCH status menunggu_penawaran` (2 penawaran `masuk`, TIDAK dipilih);
     - program-3: 2 penawaran → `select` satu (auto `disetujui`) → beberapa task `berjalan`;
     - program-4: pilih penawaran → task semua `selesai` → `PATCH status selesai` (arsip; **terkunci** D-8 — catat di README bahwa pembersihan non-draft hanya via SQL berizin owner).
   - Output: ringkasan per cabang (id program, status, total).
   - Deterministik: urutan & isi identik antar run (seed per cabang) — regenerate profil = data sama.
3. **README** — tambah bagian "Seed modul projects": prasyarat (deploy kode `850c9a3`+, admin per instance), cara jalankan, catatan idempoten, **catatan cleanup** (draft bisa dihapus via API; non-draft terkunci D-8 → hanya SQL berizin owner).
4. **Push repo** `bbh-dummy-data` (izin owner sudah ada sejak pembuatan repo).
5. **Eksekusi seed ke 4 cabang** + verifikasi per cabang:
   - `GET /api/admin/projects` → `total: 4` dengan mix status (1 draft, 1 menunggu_penawaran, 1 disetujui, 1 selesai).
   - Detail program-3: penawaran terpilih ada, panel selisih tampil; program-4: seksi terkunci.
   - UI admin cabang: list 4 kartu program, badge status benar.
   - Bali 8082: **tidak berubah** (`total: 2`, data nyata).

## Di Luar Ruang Lingkup (DON'T)

- Menyentuh instance bali; mengubah kode aplikasi/kontrak; mengubah file dummy xlsx lama; SQL apa pun (cleanup non-dummy = keputusan owner terpisah).

## Kriteria Penerimaan

| AC | Buktian |
|---|---|
| D-1 | Repo ter-push: skrip + 4 profil YAML + README update. |
| D-2 | 4 cabang: 4 program `[DUMMY]` dengan mix status persis (draft/menunggu_penawaran/disetujui/selesai). |
| D-3 | Idempoten: menjalankan seed ulang → `skip`, tidak ada duplikasi. |
| D-4 | Deterministik: seed ulang dari profil sama → isi program identik. |
| D-5 | UI: list & detail per cabang benar (badge, panel selisih, lock D-8 pada program selesai). |
| D-6 | Bali tersentuh nol (`total: 2` tetap). |
