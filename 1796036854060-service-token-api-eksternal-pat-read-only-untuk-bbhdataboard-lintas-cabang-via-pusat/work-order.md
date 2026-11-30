---
title: 'Work Order (Master Index): Service Token API Eksternal — PAT read-only untuk bbhdataboard'
description: 'Master index WO kontrak akses API eksternal (issue #3): tabel service_tokens (PAT hash + prefix), CLI issuance/rotate/revoke, guard API read-only + audit, rate limit + CORS + dokumentasi. Lintas cabang via gateway federasi. Memuat peta source (working area) untuk Dev Agent.'
status: complete
created: "2026-11-30"
updated: "2026-11-30"
---
# Work Order (Master Index): Service Token API Eksternal

## Referensi

- SPEC: `spec.md` di topic ini (D-1..D-14, AC-1..AC-15)
- Asal: GitHub issue `AkasaTechDev/bbh-data-board#3` (balasan kontrak sudah diposting owner: `issuecomment-7276820823`)
- SPEC terkait: Federated Branch Endpoints (`1793013271539`) — D-7 memakai gateway federasinya

## Peta Source (Working Area Dev Agent)

Kerjakan di pohon utama repo `bbh-data-board`. Framework = **`github.com/rolldone/donisgo v0.2.0`** (pure library; detail API lihat `DONISGO.md`).

| Area | Lokasi | Acuan untuk |
|---|---|---|
| Interface plugin | `donisgo/plugins` (`plugins.Plugin`: `ID/RegisterServices/RegisterMiddleware/RegisterRoutes/Seed/ConsoleCommands`) | Memahami siklus plugin (contoh nyata: `plugins/auth/plugin.go`) |
| Handle DB (CLI & service) | `donisgo/db` → `db.GetGormDB()` | `plugins/endpoint/cli.go:29` |
| JWT auth service | `donisgo/auth` — dibangun `buildTokenAuth()` di `plugins/auth/plugin.go:61` | Pemisahan jalur PAT vs JWT (D-14) |
| Guard RBAC (JANGAN diubah) | `plugins/auth/middleware/middleware.go` — `RequirePermission` (:68), `RequireAdmin` (:28), `RequireMember` (:46) | Pola guard yang diikuti guard PAT baru |
| Contoh route + guard | `plugins/dashboard/plugin.go:51-64` — `read := middleware.RequirePermission(authSvc, "dashboard.read")` lalu `api.GET("/admin/dashboard/summary", read, p.h.Summary)` | Tempat chain read-only 6 domain diganti `RequireReadAccess` |
| CLI pattern | `plugins/endpoint/cli.go` — cobra parent + subcommands, `db.GetGormDB()`, output `tabwriter` | Template `cli_token.go` |
| Auth CLI | `plugins/auth/cli.go` (parent `auth`, :49) + `cli_rbac.go` | Titik daftar subparent `auth token` |
| Model | `plugins/auth/model/` (`models.go`, `rbac.go`) | Tempat struct `ServiceToken`/`ServiceTokenAudit` |
| Migrasi | `plugins/auth/migrations/postgres/` — penamaan `YYYY_MM_DD_HHMMSS_slug.up.sql` + `.down.sql` (contoh: `2026_11_30_100100_add_importrefs_permissions.*`), dijalankan lifecycle donisgo | WO-01 |
| Proxy federasi | `plugins/federation/proxy.go` (:161-205 — strip header & swap kredensial; `HeaderPortalToken`; `secrets.DecryptBlob` untuk `ep.TokenEnc`), `routes.go` (`X-Branch-Endpoint`) | WO-03 forwarding + strip PAT |
| Secrets AES-GCM | `donisgo/secrets` (`DecryptBlob`) | Dipakai proxy untuk kredensial endpoint — PAT **tidak** memakai ini (D-2) |
| CORS | `.env.example:69-72` — `CORS_ALLOWED_ORIGINS` global, comma-separated (sudah memuat `http://localhost:4321`) | WO-04 dokumentasi + cek `Origin` |
| Entrypoint | `cmd/server/main.go`, `cmd/console/main.go` | Registrasi plugin (auth sudah terdaftar di keduanya) |
| Swagger | `docs/swagger` — regen via `build.sh` (swag; WARNING → exit 1) | Wajib regen bila ada route/handler baru |
| Test | in-package `_test.go` (pola `plugins/auth/plugin_test.go`, `plugins/federation/federation_test.go`) | WO-02/03/04 |

### Peringatan

1. **Abaikan `.kilo/worktrees/laced-surprise/`** — worktree basi (duplikat pohon lama). Jangan diedit; saat grep, batasi ke pohon utama agar tidak salah acuan.
2. **Jangan ubah semantik guard lama** (`RequirePermission` dipakai lintas plugin) — guard PAT ditambah sebagai fungsi terpisah; regresi = AC-14.
3. Driver DB = **pgx v5 + gorm postgres**; kolom `scopes` = **JSONB + `gorm:"serializer:json"`** (tidak perlu dependensi array baru).
4. Tidak ada infra rate limit/CORS baru di repo — keduanya ditambah di WO-04 sesuai SPEC.

### Perintah verifikasi (setiap WO)

```sh
go build ./... && go vet ./... && go test ./... && gofmt -l .
# bila route/handler berubah:
./build.sh           # regen docs/swagger, gagal bila WARNING
bin/console          # uji CLI: auth token --help
```

## Prinsip

1. **Read-only ditegakkan di pintu penerbitan** — CLI menolak scope non-`*.read` (D-4).
2. **Plaintext token hanya ada sekali** — saat issuance; DB menyimpan hash + prefix (D-2).
3. **Izin per request dari DB** — revoke/expiry berlaku seketika, tanpa cache (D-5).
4. **PAT tidak pernah keluar dari pusat** — forwarding ke cabang memakai kredensial endpoint terdaftar (D-7).
5. **Jalur PAT dan jalur admin JWT tidak saling menerima** (D-14).
6. **Setiap request PAT teraudit** — tanpa body/token (D-14).
7. Migrasi versioned di `plugins/auth/migrations/postgres`; `CREATE TABLE` nol di kode Go (D-13).

## Daftar WO

| # | File | Scope | Status |
|---|---|---|---|
| 1 | [`wo-01-service-token-schema.md`](rev 2) | **Skema** — migrasi versioned `service_tokens` + `service_token_audit` (+ down), index `token_hash` unique & audit, struct model (scopes JSONB `serializer:json`), tanpa `CREATE TABLE` di Go | planned |
| 2 | [`wo-02-service-token-cli.md`](rev 2) | **CLI console** — file baru `cli_token.go`; `auth token issue/list/show/rotate/revoke`; generate 256-bit (`crypto/rand`), SHA-256 hash + prefix 12 char, cetak sekali; whitelist scope `*.read` via tabel `permissions`; expiry default 365 hari (`--expires-in`/`--no-expiry` warning) | planned |
| 3 | [`wo-03-service-token-guard-audit.md`](rev 2) | **Guard API + audit + forwarding** — file baru `middleware/service_token.go` (`RequireServiceToken` + dispatcher `RequireReadAccess`); chain read-only 6 domain diganti; 401/403 semantik; audit `service_token_audit` tanpa body/token; `last_used_at`; forwarding `X-Branch-Endpoint` via kredensial endpoint terdaftar + strip `Authorization` outbound; anti-loop tetap | planned |
| 4 | [`wo-04-rate-limit-cors-docs.md`](rev 2) | **Rate limit + CORS + docs** — limiter in-memory per token (429 + `Retry-After`, hitung kegagalan 401); tolak request PAT ber-`Origin` di luar `CORS_ALLOWED_ORIGINS` (default deny browser-direct); `.env.example` + `docs/`; balasan issue #3 sudah diposting — jaga konsistensi saja | planned |

## Urutan Eksekusi

WO-01 → WO-02 → WO-03 → WO-04 (masing-masing satu commit; WO-02 bergantung WO-01, WO-03 bergantung WO-01+02, WO-04 bergantung WO-03).

## Kriteria Selesai Topic

- Semua AC-1..AC-15 SPEC terbukti oleh Manager (bukan hanya diklaim Dev Agent).
- `go build` / `go vet` / `go test` / `gofmt` lulus; swagger regenerasi lulus `build.sh` bila ada route/handler baru.
- Regresi AC-14: alur admin JWT/SSO tidak berubah.
- Balasan issue #3 sudah diposting (selesai 2026-11-30); dokumen kontrak untuk tim bbhdataboard tersedia di `docs/`.

**Hasil: semua kriteria terpenuhi** — lihat Status Akhir di bawah.

## Status Akhir (diverifikasi Manager, 2026-11-30)

| Klaim Dev Agent | Hasil verifikasi Manager |
|---|---|
| 4 commit (`e7e992d`/`8c10df4`/`cc46634`/`de79307`) sesuai whitelist file per WO | ✅ `git show --stat` — nol file di luar daftar; format commit konvensional |
| `go build` / `go vet` / `gofmt` | ✅ bersih |
| `go test` auth + middleware + model + services + federation | ✅ semua `ok` |
| `pages TestProxyPath` pre-existing | ✅ terkonfirmasi masih merah (baseline, bukan regresi) |
| `resident TestGenerateResidentCodeSequenceAndGaps` | ⚠️ lulus di lingkungan verifikasi; gagal hanya pada data dev (duplicate `BBH-26-P-001`) — bukan regresi kode |
| Tabel bersih pasca-uji | ✅ `service_tokens=0`, `service_token_audit=0` (psql via container) |
| Migrasi auth v15 `create_service_tokens` applied | ✅ tercatat di tabel `migrations` |
| `build.sh` + swagger byte-identik | ✅ dijalankan di container `app` (kanonik): `BUILD OK` + "byte-identik"; tree bersih |
| Tidak ada push | ✅ `master...origin/master [ahead 4]` |
| Token uji tidak bocor di repo | ✅ grep token uji = 0; `docs/` hanya berisi `service-token.md` |

### Keputusan penyimpangan (Manager)

1. **`RequireWriteAccess`** — **DITERIMA**: tanpa itu, PAT di route mutasi jatuh ke guard JWT → 401; dengan itu, PAT selalu 403 dan JWT diteruskan ke `RequirePermission` apa adanya (nol perubahan semantik admin). Diterapkan konsisten di 6 domain (diverifikasi di diff `resident/plugin.go`).
2. **`docs/service-token.md` di-track dengan `git add -f`** — **DITERIMA**: `docs/` di-ignore karena artefak swagger; hanya file kontrak yang di-track.
3. **Anti-loop (409) di guard PAT** — **DITERIMA**: route admin read ber-PAT tidak melewati guard federasi (`/api/business` saja), jadi proteksi loop memang harus ada di guard PAT.
4. **Pre-existing failures** — **DITERIMA** sebagai baseline.

**Verdict: topic COMPLETE.** Siap: terbitkan token pertama `bbhdataboard-front` + ping issue #3 (menunggu keputusan owner).

