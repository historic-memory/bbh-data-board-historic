---
title: 'SPEC: Service Token API Eksternal — PAT read-only untuk bbhdataboard (lintas cabang via pusat)'
description: 'Kontrak akses API untuk frontend eksternal bbhdataboard (SSR/Node): service token statis (PAT) terpisah dari admins, scope read-only = permission RBAC yang sudah ada, verifikasi di pusat, lintas cabang via gateway federasi, audit + rate limit.'
status: draft
created: "2026-11-30"
updated: "2026-11-30"
revision: 1
---

# SPEC: Service Token API Eksternal (PAT read-only untuk bbhdataboard)

## 0. Asal Mula

- **GitHub issue #3** (`AkasaTechDev/bbh-data-board/issues/3`): "[Frontend Integration] API access contract for bbh-data-front: static service token + cross-branch access".
- Consumer: repo terpisah `AkasaTechDev/bbhdataboard` — frontend **SSR dengan runtime Node** (keputusan 2026-11-30), jadi token disimpan di **server mereka (server-side)**, bukan di halaman statis yang dibaca browser.
- Keputusan Manager + owner (2026-11-30): **Path B** — tabel service token khusus mesin (bukan meminjam akun admin), **lintas cabang via pusat** (gateway federasi), scope **read-only** memakai permission RBAC yang sudah ada.

## 1. Konteks & Keputusan Arah

**Consumer baru (non-SPA):** `bbhdataboard` adalah aplikasi **SSR** (Node backend milik mereka). Backend Node mereka memanggil API kita server-to-server, lalu menyajikan hasil ke browser pengguna. Konsekuensi arsitektural:

| Aspek | Konsekuensi |
|---|---|
| Token tidak pernah sampai ke browser | Risiko "token terlihat di halaman statis" **hilang** — tidak perlu thin proxy dari sisi kita; backend Node mereka adalah proxy-nya |
| **CORS kebanyakan tidak relevan** | Browser ↔ Node mereka ↔ API kita = server-to-server, tidak dikenakan CORS. CORS hanya perlu bila front juga memanggil API langsung dari browser (opsional, default ditolak) |
| Verifikasi cukup di pusat | PAT diverifikasi **hanya di instance pusat**; pusat memakai **kredensial endpoint terdaftar** (pola `endpoints.token_enc`) untuk melayani data cabang. PAT tidak pernah dikirim ke cabang |

**Yang diminta issue:** token statis jangka panjang (gaya service account), read-only, `Authorization: Bearer`, plus kepastian soal **issuance / rotation / revocation / expiry**, **jalur lintas cabang**, **CORS**, dan **hardening**. Urutan rollout data mereka: dashboard → residents/visits → hsh+sec → warehouse.

```mermaid
graph TD
  BB["🟦 bbhdataboard (SSR, Node)<br/>repo terpisah"] -- "Bearer stb_… (PAT)<br/>server-to-server" --> HQ["🏛 PUSAT bbh-data-board<br/>verifikasi PAT + RBAC per request"]
  BB -. "browser user (tanpa token API)" .- BB
  HQ -- "kredensial endpoint terdaftar<br/>(endpoints.token_enc)" --> BR1["🏪 Cabang jogja"]
  HQ --> BR2["🏪 Cabang semarang"]
  HQ --> BR3["🏪 Cabang lombok"]
  HQ --> BR4["🏪 Cabang java-children"]
```

## 2. Keputusan (D-1..D-14)

| # | Keputusan | Alasan |
|---|---|---|
| **D-1** | Service token = **entitas mesin terpisah**, tabel `service_tokens`, **bukan** akun `admins` dan bukan JWT admin. | Identitas manusia ≠ identitas mesin; tidak mewarisi model login/password; bisa di-revoke tanpa menyentuh admins; tidak membuka jalur eskalasi ke menu admin. |
| **D-2** | Format token: `stb_` + **256-bit random (base64url)**. Disimpan sebagai **SHA-256 hash + prefix 12 karakter**; plaintext **hanya dicetak sekali** saat issuance dan tidak pernah disimpan. | Untuk use-case **verifikasi-only**, hash lebih aman daripada segel AES-GCM: kebocoran DB tidak menghasilkan token yang bisa dipakai. Berbeda sengaja dari `endpoints.token_enc` (itu perlu dikirim ulang ke cabang, jadi harus bisa dibaca; PAT kita tidak pernah dikirim ke mana-mana). |
| **D-3** | Issuance hanya via **CLI console**: `auth token issue`. **Tidak ada** endpoint API untuk issuance/rotasi/revoke (fasilitas admin API menyusul bila benar-benar dibutuhkan). | Permukaan serangan minimal; mengikuti pola CLI yang sudah ada; siapa pun yang bisa menjalankan console = pemegang akses level root secara operasional. |
| **D-4** | **Scope = permission key RBAC yang sudah ada** (`dashboard.read`, `resident.read`, `visit.read`, `hsh.read`, `sec.read`, `warehouse.read`, dst.). CLI **menolak** issuance dengan scope apa pun yang bukan `*.read`. | Read-only ditegakkan di pintu penerbitan (fail-closed, D-22 federasi); nol migrasi permission baru; kontrak 1:1 dengan RBAC sehingga guard route tak berubah. |
| **D-5** | Izin efektif di-resolve **per request dari DB** (analog D-23 federasi), lookup by `token_hash` (indexed) — **tanpa cache** di v1. | Revoke/expiry berlaku **seketika**; satu query ber-index per request murah; konsisten dengan "izin tidak pernah di dalam token". |
| **D-6** | Header: **`Authorization: Bearer <token>`** (sesuai usulan issue). | Standar; client HTTP Node tidak butuh header khusus. |
| **D-7** | **Lintas cabang via pusat** (gateway federasi): request boleh membawa `X-Branch-Endpoint: <key>`; pusat memverifikasi PAT, lalu memanggil cabang memakai **kredensial endpoint terdaftar**. PAT tidak pernah diteruskan ke cabang. Anti-loop `X-Forwarded-Instance` tetap berlaku. | Konsisten SPEC Federasi D-1..D-12 (satu token, satu base URL); cabang tidak perlu tahu konsep PAT; N token langsung ke cabang = N permukaan serangan. |
| **D-8** | **Expiry default 365 hari** (`--expires-in` untuk mengubah; `--no-expiry` diperbolehkan dengan warning). Token kedaluwarsa → 401. | Pemenuhan "expiry policy" issue; jangka panjang sesuai kebutuhan service account, tetap ada batas. |
| **D-9** | **Revocation**: `auth token revoke` → `revoked_at` terisi → request berikutnya **401 seketika** (D-5: tanpa cache). | Rotasi darurat harus instan. |
| **D-10** | **Rotation**: `auth token rotate <name>` = terbit token baru **+ revoke lama** dalam satu langkah (opsi `--grace <durasi>` menunda revoke lama). Token baru dicetak sekali. | Rotasi aman tanpa downtime: penerbit, distribusi ke Node mereka, lalu lama mati (atau setelah grace). |
| **D-11** | **Rate limit per token**: kolom `rate_limit_rpm` (default 300 req/menit), melewati batas → **429 + `Retry-After`**. Juga dihitung untuk kegagalan auth (401) agar brute force tidak gratis. | Pertahanan lapis kedua: scope membatasi *apa*, rate limit membatasi *seberapa cepat*. |
| **D-12** | **CORS default deny untuk consumer PAT.** Bila front juga memanggil langsung dari browser, whitelist origin eksplisit via config (`localhost:4321`, `100.125.175.34:4321`) — tidak ada wildcard. | SSR membuat CORS hampir tidak tersentuh; mengikuti prinsip CORS per-origin federasi. |
| **D-13** | Kode di **plugin `auth`** (modul service token), migrasi versioned di `plugins/auth/migrations/postgres`. `CREATE TABLE` nol di kode Go. | Domain identitas/otorisasi memang milik `auth` (RBAC, SSO, permission lintas domain sudah di sini); konsisten aturan "fitur di `plugins/`, bukan `internal/`". |
| **D-14** | **Pemisahan jalur ketat:** guard PAT dan guard admin JWT **tidak saling menerima**. PAT tidak pernah diproses sebagai sesi admin; JWT admin tidak pernah diterima di jalur PAT. Request PAT **selalu** tercatat di `service_token_audit` (tanpa body/token). | Mencegah eskalasi lintas jalur; ketertelusuran penuh (analog D-9 federasi). |

## 3. Ruang Lingkup

### WO-01 — Skema (migrasi versioned)

- Tabel `service_tokens` + `service_token_audit` di `plugins/auth/migrations/postgres` (+ `.down.sql`).
- Index: `token_hash` (unique), audit `(token_id, created_at DESC)`.

### WO-02 — CLI console

- `auth token issue --name <nama> --scope <key>... [--expires-in <durasi>] [--no-expiry] [--rate-limit <rpm>]`
- `auth token list` (name, prefix, scopes, status, expiry, `last_used_at` — **tanpa** token penuh)
- `auth token show <name>`, `auth token rotate <name> [--grace <durasi>]`, `auth token revoke <name>`
- Validasi scope: hanya permission `*.read` yang terdaftar; token dicetak sekali (`stb_…`).

### WO-03 — Guard API + audit + forwarding lintas cabang

- Middleware Bearer PAT: verifikasi hash, cek `is_active`/`revoked_at`/`expires_at`, resolve scope per request, cek permission per route.
- Semantik error: token tidak sah/kadaluarsa/di-revoke → **401**; sah tapi scope kurang → **403** dengan pesan jelas; token rusak → 401 (bukan 500).
- Integrasi forwarding: `X-Branch-Endpoint` → proxy federasi memakai kredensial endpoint terdaftar; anti-loop tetap.
- Audit `service_token_audit` untuk setiap request PAT.

### WO-04 — Rate limit, CORS, dokumentasi & balasan issue

- Middleware rate limit per token (429 + `Retry-After`), termasuk hitungan kegagalan auth.
- CORS: default deny untuk jalur PAT; whitelist eksplisit via config bila akses browser langsung dibutuhkan.
- Dokumentasi kontrak (endpoint read yang tersedia, contoh header) di `docs/` + `.env.example`.
- **Draft balasan issue #3** (dikirim manual oleh owner setelah review).

### Di luar ruang lingkup (v1)

- Admin API untuk kelola service token (UI console) — menyusul bila dibutuhkan.
- Scope tulis (`*.write`) untuk PAT — hanya setelah kebutuhan terkonfirmasi; issuance read-only ditegakkan sekarang.
- Token per-cabang / direct-to-branch dari consumer eksternal.
- IP allowlist — tidak perlu selama token di sisi server + rate limit; dibuka kembali bila muncul pola penyalahgunaan.

## 4. Model Data Usulan (WO-01)

```sql
CREATE TABLE service_tokens (
    id             BIGSERIAL PRIMARY KEY,
    name           TEXT UNIQUE NOT NULL,        -- "bbhdataboard-front"
    prefix         TEXT NOT NULL,               -- 12 karakter pertama, untuk tampilan di list/log
    token_hash     TEXT UNIQUE NOT NULL,        -- SHA-256 hex dari token penuh (plaintext tidak disimpan)
    scopes         JSONB NOT NULL DEFAULT '[]'::jsonb, -- permission keys; hanya *.read (ditegakkan CLI); gorm `serializer:json`
    rate_limit_rpm INT NOT NULL DEFAULT 300,    -- batas permintaan per menit per token
    is_active      BOOLEAN NOT NULL DEFAULT TRUE,
    expires_at     TIMESTAMPTZ,                 -- NULL = tanpa expiry (diberi warning saat issuance)
    last_used_at   TIMESTAMPTZ,
    revoked_at     TIMESTAMPTZ,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE service_token_audit (
    id           BIGSERIAL PRIMARY KEY,
    token_id     BIGINT NOT NULL,
    token_name   TEXT NOT NULL,
    request_id   TEXT NOT NULL,
    method       TEXT NOT NULL,
    path         TEXT NOT NULL,
    status_code  INT,
    duration_ms  INT,
    forwarded_to TEXT,                         -- key endpoint cabang bila diforward (X-Branch-Endpoint)
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_service_token_audit_token_time ON service_token_audit (token_id, created_at DESC);
```

Catatan: plaintext token **tidak pernah** disimpan di DB maupun log (D-2); audit **tidak pernah** menyimpan body atau token (D-14).

## 5. Kriteria Penerimaan

| # | AC |
|---|---|
| AC-1 | `auth token issue --name bbhdataboard-front --scope dashboard.read --scope resident.read …` mencetak token penuh `stb_…` **tepat sekali**; eksekusi berikutnya (`list`/`show`) hanya menampilkan prefix. |
| AC-2 | `auth token list` menampilkan name, prefix, scopes, status (active/revoked/expired), expiry, `last_used_at`, `rate_limit_rpm` — **tanpa** token penuh, di stdout maupun log. |
| AC-3 | Request `Authorization: Bearer stb_…` ke route read ber-scope → **200**; izin di-resolve dari DB per request (dibuktikan: mengubah scopes langsung mengubah akses tanpa terbit token baru). |
| AC-4 | Token ber-scope `dashboard.read` mengakses route yang butuh `hsh.read` → **403** dengan pesan jelas. |
| AC-5 | `auth token revoke` → request berikutnya **401 seketika** (tidak ada cache). |
| AC-6 | CLI **menolak** issuance dengan scope non-`*.read` (mis. `resident.write`, `*`) — tidak ada token yang terbit. |
| AC-7 | Token dengan `expires_at` terlewat → **401**; `--no-expiry` menghasilkan warning di output issuance. |
| AC-8 | Setiap request PAT tercatat di `service_token_audit` (request_id, method, path, status, durasi, `forwarded_to`) **tanpa body maupun token**; grep log wajib nol kebocoran token. |
| AC-9 | Melewati `rate_limit_rpm` → **429** dengan header `Retry-After`; kegagalan auth beruntun juga dikenai limit. |
| AC-10 | Token salah format/tidak dikenal → **401** (bukan 500), tanpa membuka informasi internal. |
| AC-11 | Request PAT dengan `X-Branch-Endpoint: jogja` di-forward ke cabang memakai **kredensial endpoint terdaftar**; PAT tidak muncul di request keluar (dibuktikan via log/audit cabang). |
| AC-12 | Request PAT yang sudah membawa `X-Forwarded-Instance` ditolak (anti-loop D-12 federasi tetap berlaku). |
| AC-13 | Migrasi versioned di `plugins/auth/migrations/postgres` + `.down.sql`; `CREATE TABLE` nol di kode Go; downgrade bersih. |
| AC-14 | Alur admin JWT & SSO **tidak terpengaruh** (regresi: login admin, guard RBAC, portal token tetap berperilaku sama; jalur PAT dan jalur admin tidak saling menerima — D-14). |
| AC-15 | CORS default deny untuk jalur PAT; whitelist eksplisit bekerja per origin, wildcard ditolak. |

## 6. Risiko & Mitigasi

| Risiko | Mitigasi |
|---|---|
| Token bocor ke log/output | Plaintext hanya dicetak sekali saat issuance; audit & log hanya menyimpan `token_id`/prefix/`token_name`; grep log adalah AC-8. |
| Brute force / token lemah | Entropy 256-bit; perbandingan hash constant-time; rate limit menghitung juga kegagalan 401 (D-11). |
| Scope salah saat issuance | CLI whitelist `*.read` saja (D-4); tidak ada izin implisit — token tanpa scope = tanpa akses. |
| Lookup DB per request membebani | Satu query ber-index by `token_hash`; tanpa cache di v1 disengaja demi revoke instan (D-5); cache bermasalah untuk keamanan baru dipertimbangkan bila ada data beban nyata. |
| Consumer menyalahgunakan akses lintas cabang | PAT diverifikasi di pusat saja; kredensial cabang tetap milik registry endpoint; audit mencatat `forwarded_to` per request. |
| Kebutuhan menulis muncul nanti | Di luar scope v1 secara eksplisit; D-4 membuat penambahan scope tulis = keputusan tersendiri, bukan insiden. |

## 7. Hubungan dengan Kode yang Ada

| Komponen | Status |
|---|---|
| Plugin `auth` (JWT, RBAC, SSO) | Rumah modul service token (D-13); guard route berbasis permission tidak berubah — PAT hanya menyediakan **sumber izin baru** yang di-resolve per request. |
| Migrasi permission lintas domain (`dashboard/visit/hsh/sec/warehouse/resident.read`) | **Sudah ada** — scope PAT 1:1 dengan permission key ini; nol migrasi permission baru. |
| `donisgo/secrets` (AES-GCM) | Tidak dipakai untuk PAT (D-2: hash, bukan segel); tetap dipakai untuk `endpoints.token_enc` yang dipakai pusat memanggil cabang (`secrets.DecryptBlob` di `plugins/federation/proxy.go`). |
| Plugin `federation` (proxy, `X-Branch-Endpoint`, anti-loop) | Dipakai ulang apa adanya untuk D-7 (`plugins/federation/proxy.go` — strip header + swap kredensial; `routes.go` membaca `X-Branch-Endpoint`). PAT tidak pernah diteruskan. |
| `plugins/auth/cli.go` (cobra `auth` parent) | Tempat subparent `auth token` baru (`cli_token.go`), mengikuti pola `plugins/endpoint/cli.go` (cobra + `db.GetGormDB()` + tabwriter). |
| `plugins/auth/migrations/postgres` + lifecycle migrasi donisgo | Rumah migrasi versioned `service_tokens` + `service_token_audit` (penamaan `YYYY_MM_DD_HHMMSS_slug.up/.down.sql`). |
| CORS existing (`.env.example` `CORS_ALLOWED_ORIGINS`, per-origin, tanpa wildcard) | Dipakai ulang; jalur PAT default deny via cek header `Origin` pada request PAT (D-12). |
