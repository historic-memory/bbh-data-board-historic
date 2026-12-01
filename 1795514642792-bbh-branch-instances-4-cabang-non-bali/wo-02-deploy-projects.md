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

## Catatan Implementasi (Dev) — 2026-12-01

Ringkas alur: push (no-op) → pull 4 clone → recreate container → **rebuild binari Go di container** → rebuild SPA di host → **migrasi manual per target** → verifikasi 5 cek × 5 instance.

### 1. Push

- `~/workspaces/bbh-data-board: git push origin master` → `Everything up-to-date` (tidak ada commit tertinggal).
- Bukti: `git log origin/master -1 --oneline` = `850c9a3`; `git ls-remote origin refs/heads/master` = `850c9a34485b77bdbf639aade0430ed7e79c3b4c`.
- Tidak ada push dari clone cabang.

### 2. Deploy per cabang (jogja 8101, semarang 8102, lombok 8103, java-children 8104)

- `git pull --ff-only` → keempat clone kini `850c9a3` (sebelumnya `92682c9`; ancestor terverifikasi).
- `docker compose up -d --build` (compose **v2.32.4** user-level, terverifikasi `docker compose version`) → image `bbh-branch-app:03bf716` di-rebuild, container app di-recreate. `.env`, `docker-compose.override.yml`, `.credentials/` TIDAK tersentuh (terdaftar di `.git/info/exclude`, terbukti masih ada & dipakai).
- **PENYIMPANGAN PROSEDUR 1 (bukan perubahan kode): binari Go dibangun ulang di dalam container** — `docker compose exec -T app sh -c 'cd /src && go build -o bin/server ./cmd/server && go build -o bin/console ./cmd/console'`. Alasan: `bin/` di-gitignore & `Dockerfile` dev IDLE (`sleep infinity`), jadi `up -d --build` TIDAK menghasilkan `bin/server` baru; tanpa rebuild, container tetap melayani binari lama (`92682c9`).
- **PENYIMPANGAN PROSEDUR 2: migrasi dijalankan MANUAL, bukan otomatis saat start.** Bukti empiris: server baru dijalankan dengan binari `850c9a3`, 18 route `/api/admin/projects` terdaftar di log, tetapi `\dt projects*` → `Did not find any relation`. Penyebab: `plugins.Plugin` (donisgo v0.2.0) hanya punya `RegisterServices/RegisterMiddleware/RegisterRoutes/Seed/ConsoleCommands` — **tidak ada hook migration**, `Seed()` di semua plugin = no-op by design, dan `app.Run()` hanya `router.Run()`. Project ini tidak punya kode auto-migrate. Maka dipakai jalur standar branch README: `./bin/console migrate up --plugin projects` lalu `./bin/console migrate up --plugin auth` (auth v16 = seed permission).
- Restart: `kill <pid>` (PID dicari `ps -eo pid,args | grep bin/server`) + `nohup ./bin/server > /tmp/server.log 2>&1 &` di dalam container; `/healthz` 200 setelah restart.
- **PENYIMPANGAN PROSEDUR 3: SPA di-build di HOST** (`cd sub_app/webapp && npm run build`) di tiap clone, karena `app` image Go-only dan `dist/` di-gitignore. Menu "Program Kerja" hanya muncul setelah rebuild ini (bundle `index-BoZEhoLC.js` memuat string "Program Kerja").

### 3. Verifikasi per cabang (hasil aktual)

| Cek | jogja 8101 | semarang 8102 | lombok 8103 | java-children 8104 | bali 8082 |
|---|---|---|---|---|---|
| a. `/healthz` | 200 | 200 | 200 | 200 | 200 |
| b. 6 tabel `projects*` + `uq_project_quotation_selected` | 6 + index ✅ | 6 + index ✅ | 6 + index ✅ | 6 + index ✅ | 6 + index ✅ |
| c. `permissions` `projects.%` = 2 baris; group `admin` pegang keduanya | read+write; admin: read+write, viewer: read | idem | idem | idem | idem |
| d. tanpa token → 401/403 (bukan 404); admin → 200 | 401 / `{"items":[],"total":0}` | 401 / `{"items":[],"total":0}` | 401 / `{"items":[],"total":0}` | 401 / `{"items":[],"total":0}` | 401 / 200 `total:2` (data lama) |
| e. menu "Program Kerja" + list terbuka | ✅ menu tampil, list empty-state | ✅ | ✅ | ✅ | ✅ 2 baris (Jaringan Air/Listrik) |

- Login cabang terverifikasi: `admin@<key>.local`; `/api/admin/me` → `groups: [root, viewer]`, permission efektif memuat `*` + `projects.read`.
- Bali: `bin/server` di-rebuild via `docker compose exec -T app sh -c 'cd /src && bash build.sh'` → `go version -m` = `850c9a34485b` (sebelumnya `a06224d9a7c6`); restart by PID (7078); swagger byte-identik (tidak ada perubahan docs). SPA Bali juga di-rebuild karena `dist/index.html` (13:46) lebih tua dari perubahan WO-06 (`QuotationSection.tsx` 13:56) — setelah rebuild, string "Batalkan pilihan" ada di bundle.
- Bali tanpa input program kerja baru: data 2 project lama tetap, `total:2`.

### 4. Catatan / keberatan

- **[Utama] Premis "migrasi & seed jalan OTOMATIS saat server start" TIDAK benar di repo ini.** Migrasi dilakukan manual (`console migrate up --plugin <id>`). Bila Manager ingin otomatis, itu **perubahan kode baru** (di luar larangan WO-02) — perlu WO terpisah.
- `docker-compose.override.yml` masih mengunci `image: bbh-branch-app:03bf716` (tag per-commit). Tag sengaja TIDAK diubah agar nol perubahan file lokal; image di-rebuild dengan tag sama sehingga keempat cabang tetap konsisten. Konsekuensi: tag tidak lagi mencerminkan commit (`03bf716` ≠ `850c9a3`) — kosmetik, perlu diperbaiki saat deploy berikutnya bila owner mau tag = commit.
- `sub_app/package-lock.json` muncul `M` di keempat clone (sisa `npm install` lokal sebelumnya, isinya hanya penanda `peer: true`). **Tidak diubah/di-commit oleh WO ini**; `npm run build` tidak memerlukannya.
- Tidak ada container lama menggantung: `docker compose up -d --build` recreate app; postgres/keydb tetap (data tidak hilang, dummy Jan–Des utuh).
- RAM: `pgadmin` + `ingest-runtime` tetap nonaktif via profile `tools` di override cabang (tidak diubah).

