---
title: 'WO-02: Push & Deploy Modul Projects ke 4 Cabang Non-Bali + Verifikasi Bali'
description: 'Deploy hasil WO-01..06 topic 1796085443546 (plugin projects) ke instance cabang: push origin/master dari repo utama, git pull per clone cabang, docker compose up -d --build, verifikasi (healthz, tabel projects*, permission seed, API & menu UI). Bali 8082 ikut diverifikasi. Izin push = keputusan owner 2026-12-01.'
status: progress
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-02 (topic Branch Instances): Push & Deploy Modul `projects` ke 4 Cabang

## Referensi

- Topic ini: `konteks.md` (arsitektur cabang) + `wo-01-branch-scaffold.md` (scaffold & keputusan user).
- Kode yang dideploy: topic `1796085443546` (Sarpras/Projects, WO-01..06 complete, commit terakhir `850c9a3`).
- **Izin push = keputusan owner (2026-12-01)**: "Dev push + deploy".

## Konteks

- `~/workspaces/bbh-branch/{jogja,semarang,lombok,java-children}` = clone repo + file lokal gitignored (`.env`, `docker-compose.override.yml`) — pull mengikuti keputusan user "pull repo tiap branch, gampang update".
- Port: jogja 8101, semarang 8102, lombok 8103, java-children 8104; Bali = repo utama (`~/workspaces/bbh-data-board`, `bin/server`, port 8082).
- Migrasi & seed permission jalan **otomatis** saat server start (lifecycle donisgo) — tabel `projects*`, partial unique index, dan permission `projects.read`/`projects.write` (group `admin` keduanya, `viewer` read) akan ter-seed sendiri di tiap instance.

## Ruang Lingkup (DO)

1. **Push (sekali, dari repo utama)**:
   - `cd ~/workspaces/bbh-data-board && git push origin master`
   - Verifikasi: `git log origin/master -1 --oneline` = `850c9a3` (atau di atasnya); tidak ada commit tertinggal.
   - Dilarang push dari folder clone cabang.
2. **Deploy per cabang** (loop `jogja, semarang, lombok, java-children`, port 8101-8104):
   - `cd ~/workspaces/bbh-branch/<key>`
   - `git pull --ff-only` → verifikasi `git log -1 --oneline` memuat `850c9a3`; `.env` & `docker-compose.override.yml` **tidak tersentuh** (gitignored).
   - `docker compose up -d --build` (compose **v2.32.4** user-level — v2.5.0 bawaan TIDAK mendukung).
   - Tunggu container `bbh-<key>-app` sehat.
3. **Verifikasi per cabang** (wajib per cabang, catat hasil):
   - `curl -s http://localhost:810X/healthz` → 200.
   - Tabel: `docker compose exec postgres psql -U $POSTGRES_USER -d bbh_<key> -c "\dt projects*"` → **6 tabel**; cek index parsial `\di uq_project_quotation_selected` (nama user DB lihat `.env` cabang).
   - Permission ter-seed: `SELECT key FROM permissions WHERE key LIKE 'projects.%'` → 2 baris; group `admin` memegang keduanya.
   - API hidup: `curl -s http://localhost:810X/api/admin/projects` → **401/403** (BUKAN 404 — artinya route terpasang); dengan login admin cabang → 200 `{items,total}`.
   - UI: login admin cabang → menu **"Program Kerja"** muncul (bila admin berizin); list terbuka `{items:[],total:0}`.
4. **Verifikasi Bali (8082)**: `bin/server` berjalan dengan build terbaru — bila belum, `./build.sh` + restart sesuai prosedur yang sudah tercatat (`kill <pid>` + `nohup ./bin/server`); verifikasi sama seperti poin 3 (port 8082).
5. **Laporan**: tabel hasil per cabang (5 verifikasi × 5 instance) + commit hash + sisa keberatan.

## Di Luar Ruang Lingkup (DON'T)

- Mengubah data cabang (dummy Jan–Des tetap); input program kerja nyata di cabang; perubahan kode; registrasi endpoint baru; menyentuh `.env`/override; push dari clone cabang.

## Pertanyaan terbuka (untuk owner, di luar WO ini)

- Data program kerja nyata (dokumen Sarpras) kini ada di instance **bali**. Apakah kelak perlu di-instance **lombok** juga? (Data per-instance, tidak tersinkron otomatis.)

## Kriteria Penerimaan

| AC | Buktian |
|---|---|
| D-1 | `origin/master` memuat semua commit WO (`850c9a3`); tidak ada push dari clone cabang. |
| D-2 | 4 cabang: `git log -1` = kode terbaru; container naik dengan override lokal utuh. |
| D-3 | 4 cabang: 6 tabel `projects*` + index parsial + 2 permission ter-seed otomatis. |
| D-4 | 4 cabang: `/healthz` 200; `GET /api/admin/projects` → 401/403 (bukan 404); dengan admin → 200. |
| D-5 | 4 cabang: menu "Program Kerja" tampil untuk admin berizin. |
| D-6 | Bali 8082: server build terbaru + verifikasi poin 3 lulus. |
