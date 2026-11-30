---
title: 'WO-01: Skema service token (migrasi versioned)'
description: "Migrasi versioned tabel service_tokens + service_token_audit di plugins/auth/migrations/postgres, index token_hash unique & audit, struct model (scopes JSONB serializer:json), tanpa CREATE TABLE di kode Go."
status: planned
created: "2026-11-30"
updated: "2026-11-30"
---

# WO-01: Skema Service Token (Migrasi Versioned)

## Referensi

- SPEC: `spec.md` §4 (model data), D-1/D-2/D-13, AC-13
- Peta source: `work-order.md` §"Peta Source" (migrasi, model, peringatan pgx/gorm)
- Pola migrasi: `plugins/auth/migrations/postgres/` (contoh `2026_11_30_100100_add_importrefs_permissions.up.sql`)

## File yang dibuat

1. `plugins/auth/migrations/postgres/<YYYY_MM_DD_HHMMSS>_create_service_tokens.up.sql` — tanggal UTC hari pengerjaan.
2. `plugins/auth/migrations/postgres/<YYYY_MM_DD_HHMMSS>_create_service_tokens.down.sql`
3. `plugins/auth/model/service_token.go` — struct GORM + konstanta status.

## SQL (up)

```sql
CREATE TABLE service_tokens (
    id             BIGSERIAL PRIMARY KEY,
    name           TEXT UNIQUE NOT NULL,        -- "bbhdataboard-front"
    prefix         TEXT NOT NULL,               -- 12 karakter pertama token, untuk tampilan
    token_hash     TEXT UNIQUE NOT NULL,        -- SHA-256 hex token penuh (plaintext TIDAK disimpan)
    scopes         JSONB NOT NULL DEFAULT '[]'::jsonb, -- permission keys; hanya *.read (ditegakkan CLI)
    rate_limit_rpm INT NOT NULL DEFAULT 300,
    is_active      BOOLEAN NOT NULL DEFAULT TRUE,
    expires_at     TIMESTAMPTZ,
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

## SQL (down)

Drop `service_token_audit` dulu, lalu `service_tokens`.

## Struct GORM (model/service_token.go)

- `ServiceToken`: tag `scopes` → `gorm:"type:jsonb;serializer:json"` (`[]string`) — pgx v5 + gorm postgres sudah ada, **tanpa dependensi baru**.
- `ServiceTokenAudit`: tanpa kolom token/body (D-14).
- Konstanta: tidak perlu status enum — status diturunkan dari `is_active`/`revoked_at`/`expires_at` (fungsi kecil `Status()` di model boleh, dipakai CLI list).

## Batasan

- `CREATE TABLE` **nol** di kode Go — skema hanya lewat migrasi (D-13).
- Plaintext token **tidak punya kolom** (D-2: hanya `token_hash` + `prefix`).
- Jangan menyentuh tabel/route yang ada; migrasi lama tidak boleh diedit.
- Tabel dipakai WO-02/03/04 — jangan tambah logika bisnis di WO ini.

## Kriteria Terima

| # | AC |
|---|---|
| 1 | Migrasi up jalan di DB bersih; kedua tabel + index sesuai SQL di atas. |
| 2 | Migrasi down menghapus keduanya bersih; up→down→up idempoten. |
| 3 | Struct GORM dapat insert/read baris uji (scopes JSONB round-trip `[]string`). |
| 4 | `go build ./... && go vet ./... && go test ./...` lulus; `gofmt -l .` kosong. |
| 5 | Diff hanya menambah file baru (tidak ada perubahan file lama selain model index bila pola repo mengharuskan). |
