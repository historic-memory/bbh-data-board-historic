---
title: 'WO-03 (infra): Resilience container app — auto-start pasca reboot (bali + 4 cabang)'
description: 'Bikin kelima container app hidup sendiri setelah host restart: restart policy + auto-start server di dalam container (bali: docker-compose.yml repo, wajib commit; cabang: docker-compose.override.yml lokal gitignored, tanpa commit). Uji via docker compose restart app per instance, bukan reboot host. Terinspirasi insiden 2026-12-11: kelima app Exited(137), recovery manual.'
status: complete
created: "2026-12-11"
updated: "2026-12-16"
---
# WO-03 (infra): Resilience container app — auto-start pasca reboot

## Latar belakang (insiden 2026-12-11)

- Host restart → kelima container `app` (bali `bbb-data-board-app-1` + 4 cabang `bbh-<key>-app-1`) mati **Exited (137)**.
- Postgres/KeyDB punya restart policy → bangun sendiri (healthy). Container `app` tidak punya policy → tetap mati.
- Server di dalam container juga tidak auto-start (pola README: `nohup ./bin/server` manual) → recovery manual 5 instance.
- Tujuan: **setelah host reboot, kelima instance hidup sendiri tanpa intervensi.**

## Working area (HANYA file ini)

| Lokasi | File | Aksi | Commit? |
|---|---|---|---|
| bali | `~/workspaces/bbh-data-board/docker-compose.yml` | service `app`: `restart: unless-stopped` + auto-start server | **WAJIB commit** (file repo), tanpa push |
| jogja/semarang/lombok/java-children | `~/workspaces/bbh-branch/<key>/docker-compose.override.yml` | idem, per cabang | TANPA commit (file lokal gitignored) |

## Langkah

1. **Bali**: service `app` — tambah `restart: unless-stopped`; ganti pola `sleep infinity` menjadi auto-start: build binary bila `bin/server` belum ada, lalu exec `./bin/server`. Catat trade-off di commit message.
2. **4 cabang**: perawakan sama di `docker-compose.override.yml` masing-masing (override, bukan ubah file repo cabang).
3. **Uji simulasi (TANPA reboot host sungguhan)**: per instance `docker compose restart app` → server hidup kembali otomatis → `healthz 200` tanpa `exec` manual.
   - Verifikasi via Tailscale IP: bali `http://100.125.175.34:8082/healthz`, cabang `8101–8104`.
4. **Waktu eksekusi**: restart `app` membuat request sesaat menjadi gagal — **production berjalan**; pilih jam sepi atau sepakati waktu dengan owner dulu.

## Dilarang

- Mengubah file lain di luar compose/command yang disebut di atas.
- Push ke remote.
- Menyentuh `pgadmin`/`ingest-runtime`.
- **Bila pola auto-start menuntut ubah Dockerfile → STOP, laporkan ke Manager dulu** (dampak ke image runtime perlu keputusan).

## Acceptance

- [x] `docker compose restart app` per instance → server hidup otomatis, `healthz 200` tanpa intervensi manual
- [x] 1 commit di repo board (compose bali), tanpa push
- [x] Override 4 cabang terpasang, tanpa commit
- [x] Laporan balik ke Manager per instance + hasil simulasi

## Catatan Implementasi (Dev) — 2026-12-16

Konteks: saat eksekusi kelima container `app` masih `Exited (137)` sejak
insiden (postgres/keydb hidup) → `docker compose up -d app` sekaligus memulihkan
kelima instance.

### Perubahan

- Bali `docker-compose.yml` (commit `a237311`, tanpa push):
  - `app.restart: unless-stopped` (dari `"no"`).
  - `app.command`: `umask 002 && cd /src && if [ ! -x bin/server ]; then mkdir
    -p bin && go build -o bin/server ./cmd/server || exit 1; fi && exec
    ./bin/server` (menggantikan `exec sleep infinity`; server = PID 1).
  - Komentar header/quick-start disesuaikan (tidak ada lagi klaim IDLE).
  - Dockerfile TIDAK diubah.
- 4 cabang `docker-compose.override.yml` (lokal, gitignored — nol perubahan
  `git status` clone): tambah `restart: unless-stopped` + `command` identik
  di service `app` (base `docker-compose.yml` clone masih pola IDLE).
- Tidak menyentuh `pgadmin`/`ingest-runtime`/file lain.

### Bukti

- `docker compose up -d app` per instance (5×) → container di-recreate dengan
  `restart=unless-stopped` + command baru; `/healthz` 200 semua.
- Simulasi `docker compose restart app` per instance → semua `/healthz` 200
  dalam ≤2 detik tanpa `exec` manual: bali 8082, jogja 8101, semarang 8102,
  lombok 8103, java-children 8104.
- Jalur build otomatis diuji di jogja: `bin/server` dipindah → restart →
  dibangun ulang (26 detik), healthz 200, sha256 binari baru = lama
  (`b53479fd…`).
- `git check-ignore -v` keempat override = `.git/info/exclude:7`.

### Trade-off (tercatat di commit message)

- `bin/server` yang ada dipakai apa adanya (tidak rebuild otomatis setiap
  start); rebuild manual via `docker compose exec app go build -o bin/server
  ./cmd/server`.
- Bila binary belum ada, start pertama lebih lambat (go build ±26 detik,
  modul dari volume `go-mod-cache`).
- `docker compose exec app ...` (test/console) tetap didukung.
