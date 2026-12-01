---
title: 'WO-01: Skema, Model, Permission & Registrasi Plugin projects'
description: Migrasi versioned 6 tabel projects (+down), seed permission projects.read/write di plugin auth, model gorm UUID v7, skeleton plugin projects + registrasi di cmd/server & cmd/console, test tabel+model. Tanpa routes/handlers.
status: progress
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-01: Skema, Model, Permission & Registrasi Plugin `projects`

## Referensi

- SPEC `spec.md`: §3 ERD, §4 DDL (sumber kebenaran DDL — salin apa adanya), D-12 (lokasi kode), D-13 (UUID v7 app-generated), AC-1.
- Master index: `work-order.md` (peta source, peringatan, perintah verifikasi).

## Ruang Lingkup (DO)

1. **Migrasi core** — `plugins/projects/migrations/postgres/2026_12_01_090000_create_projects_core_tables.up.sql` + `.down.sql`:
   - Up = DDL §4 SPEC utuh (6 tabel `projects`, `project_tasks`, `project_quotations`, `project_quotation_items`, `project_budget_items`, `project_photos` + CHECK enum + FK `ON DELETE CASCADE` + partial unique `uq_project_quotation_selected` + 6 index).
   - Down (urutan balik): `DROP TABLE IF EXISTS project_photos; … project_budget_items; … project_quotation_items; … project_quotations; … project_tasks; … projects;`
2. **Seed permission** — `plugins/auth/migrations/postgres/2026_12_01_090100_add_projects_permissions.up.sql` + `.down.sql` (pola persis `2026_11_03_100100_add_visit_permissions.up.sql:8-28`):
   - `INSERT INTO permissions (key, name) VALUES ('projects.read','Lihat program kerja'), ('projects.write','Kelola program kerja') ON CONFLICT (key) DO NOTHING;`
   - `group_permissions`: group `admin` → kedua key; group `viewer` → `projects.read` saja (`ON CONFLICT DO NOTHING`).
   - Down: DELETE dari `group_permissions` lalu `permissions` untuk kedua key.
3. **Model** — `plugins/projects/model/models.go` (pola `plugins/visit/model/models.go:14-25`): plain struct, tag `column:`, nullable = pointer, semua `ID string` primaryKey, tanpa `gorm.Model`:
   - `Project` (Title, Category, ScopeType, `TargetDurationWeeks *int`, `StartDate *time.Time`, `TargetEndDate *time.Time`, Status, `Notes *string`, timestamps) + `TableName() "projects"`.
   - `ProjectTask` (ProjectID, Seq int, Title, `Detail *string`, Status, `TargetDate *time.Time`) → `project_tasks`.
   - `ProjectQuotation` (ProjectID, `VendorName *string`, `ReceivedDate *time.Time`, Status, `TotalAmount int64`, `Notes *string`) → `project_quotations`.
   - `ProjectQuotationItem` (QuotationID, Seq, Name, `Qty float64` tag `type:numeric(12,2)`, Unit, `UnitPrice int64`, `LineTotal int64`) → `project_quotation_items`.
   - `ProjectBudgetItem` (ProjectID, Seq, Name, Unit, `Volume float64` numeric(12,2), `UnitPrice int64`, `Subtotal int64`) → `project_budget_items`.
   - `ProjectPhoto` (EntityType, EntityID, FilePath, `Caption *string`, `TakenAt *time.Time`, `CreatedBy *string`) → `project_photos`.
4. **ID generator** — `plugins/projects/model/id.go`: salin pola `plugins/visit/model/id.go:8-12` (`uuid.NewString()`, komentar "ID dibuat aplikasi; DB tidak auto-generate").
5. **Skeleton plugin** — `plugins/projects/plugin.go` (pola `plugins/visit/plugin.go:26-70`):
   - `type Plugin struct { db *gorm.DB; store storage.Store }`; `New() plugins.Plugin`; `ID() "projects"`.
   - `RegisterServices`: `deps.DB == nil` → error `"projects plugin: database dependency not initialized"`; simpan `deps.Store` (**boleh nil** — foto fail-closed 503 di WO-02).
   - `RegisterMiddleware` → nil; `RegisterRoutes` → `return nil` (diisi WO-02, beri komentar `// TODO(WO-02)`); `Seed` → nil; `ConsoleCommands` → nil.
6. **Registrasi entrypoint**:
   - `cmd/server/main.go`: import alias `projectsplugin "github.com/AkasaTechDev/bbh-data-board/plugins/projects"`; sisipkan `projectsplugin.New(),` di daftar `app.Config{Plugins: …}` — **sebelum `pagesplugin.New()`** (yang wajib terakhir).
   - `cmd/console/main.go:32`: tambahkan `projectsplugin.New()` di `RegisterAdditionalPlugins([]plugins.Plugin{…})`.
7. **Test**:
   - `plugins/projects/model/models_test.go` — table-driven `TableName()` 6 model.
   - `plugins/projects/migrate_db_test.go` — pola skip `plugins/visit/services/visit_db_test.go:17-27`: `db.GetGormDB()` error → `t.Skip`; `Migrator().HasTable("projects")` false → `t.Skip`; else assert 6 tabel ada + `HasIndex("project_quotations", "uq_project_quotation_selected")`.

## Di Luar Ruang Lingkup (DON'T)

- Services/handlers/routes/guard — WO-02. Frontend — WO-03/04. Data awal — WO-05.
- Mengubah plugin/plugin lain, guard auth, atau file di luar daftar di atas.

## Kriteria Penerimaan (subset SPEC)

| AC | Buktian |
|---|---|
| AC-1 | Migrasi up membuat 6 tabel + index; `.down.sql` bersih (apply → rollback → apply lagi tanpa error); `CREATE TABLE` nol di kode Go. |
| D-13 | Semua PK `TEXT`, id di-set dari `model.NewID()` di Go (tidak ada `BIGSERIAL`/default DB). |
| D-9 | `projects.read`/`projects.write` ada di tabel `permissions`; group `admin` punya keduanya, `viewer` hanya read. |
| Umum | `go build ./... && go vet ./... && go test ./...` lulus; `gofmt -l .` kosong; server & console boot tanpa panic (plugin terdaftar, ID `projects`). |

## Verifikasi

```sh
go build ./... && go vet ./... && go test ./plugins/projects/... ./plugins/auth/... && gofmt -l plugins/projects cmd
# jalankan server dev (lifecycle donisgo menerapkan migrasi), lalu:
#   cek tabel via psql/pgadmin: \dt projects*  → 6 tabel
bin/console --help   # console masih boot normal
```

## Catatan Implementasi (Dev)

Commit kode: `af5bb2f` (11 file, +443/−1). Semua lokal, tanpa push.

| Berkas:baris | Yang dilakukan | Kenapa |
|---|---|---|
| `plugins/projects/migrations/postgres/2026_12_01_090000_create_projects_core_tables.up.sql:19-109` | DDL §4 SPEC disalin utuh: 6 tabel, 3 CHECK `projects`, 1 CHECK `project_tasks`, 1 CHECK `project_quotations`, 1 CHECK `project_photos`, FK `ON DELETE CASCADE` ×4, partial unique `uq_project_quotation_selected`, 6 index | SPEC §4 = sumber kebenaran DDL (AC-1); D-12 larang `CREATE TABLE` di kode Go |
| `...up.sql:25` | `id TEXT PRIMARY KEY` tanpa DEFAULT di semua tabel | D-13: id dibuat aplikasi; DB tidak auto-generate |
| `...up.sql:102-103` | `CREATE UNIQUE INDEX ... WHERE status = 'dipilih'` | D-6: keadaan dua penawaran `dipilih` mustahil bahkan saat race |
| `...up.sql:76,90` | `line_total`/`subtotal` BIGINT dengan komentar "dihitung server via SQL numerik" | D-3 (uang BIGINT) + peringatan WO `visits:2.5`: recalc lewat SQL, bukan float Go |
| `...up.sql:112-117` | `project_photos` polymorphic TANPA FK balik ke entity | D-4: satu mekanisme foto untuk project/task/quotation |
| `...down.sql:8-13` | DROP 6 tabel urutan balik | AC-1: rollback bersih |
| `plugins/auth/migrations/postgres/2026_12_01_090100_add_projects_permissions.up.sql:9-11` | INSERT `permissions` (`projects.read`, `projects.write`) + `ON CONFLICT (key) DO NOTHING` | D-9 + pola `2026_11_03_100100_add_visit_permissions.up.sql:8-12` (idempoten) |
| `...up.sql:14-28` | `group_permissions`: admin = read+write, viewer = read saja | Pola visit:21-31; RBAC fail-closed (D-9) |
| `...down.sql:5` | `DELETE FROM permissions WHERE key IN (...)` | `group_permissions` ikut terhapus lewat FK CASCADE (`2026_10_27_100000_create_rbac_tables.up.sql:31`) |
| `plugins/projects/model/models.go:30-42` | `Project` + `TableName() "projects"`, nullable = pointer, `default:` di tag untuk kolom ber-default DB | Pola `plugins/visit/model/models.go:14-25`; kolom NOT NULL yang punya default DB ditandai agar GORM tidak mengirim zero value |
| `models.go:51-63` | `ProjectQuotation.TotalAmount int64`, `project_quotation_items.Qty float64 numeric(12,2)`, `UnitPrice/LineTotal int64` | D-3: tidak ada float di jalur uang; qty boleh pecahan |
| `models.go:107-120` | `ProjectPhoto` polymorphic (`EntityType`+`EntityID`), `CreatedBy *string` | D-4 + D-13 (`created_by` TEXT tanpa FK lintas-plugin) |
| `plugins/projects/model/id.go:12` | `func NewID() string { return uuid.NewString() }` | D-13; pola `plugins/visit/model/id.go:8-12` |
| `plugins/projects/plugin.go:28-33` | `Plugin{db *gorm.DB; store storage.Store}` + `New()` | Skeleton pola `plugins/visit/plugin.go:26-32`; `store` disimpan untuk WO-02 |
| `plugin.go:35` | `ID() string { return "projects" }` | ID = target migrasi + prefix permission (D-1) |
| `plugin.go:41-52` | `RegisterServices`: `deps.DB == nil` → error; simpan `deps.Store` **boleh nil** | Peringatan WO: foto fail-closed 503, bukan panic (pola `plugins/ingest/plugin.go:51-57`) |
| `plugin.go:58-63` | `RegisterRoutes` return nil + komentar `TODO(WO-02)` | Scope WO-01: tanpa services/handlers/routes |
| `cmd/server/main.go:40` + `:83-86` | import `projectsplugin` + `projectsplugin.New()` **sebelum** `pagesplugin.New()` | Peringatan WO #3: `pages` pemegang `NoRoute` WAJIB terakhir |
| `cmd/console/main.go:19,37` | `projectsplugin.New()` di `RegisterAdditionalPlugins` | Agar `migrate --plugin projects` dikenali (`collectTargets` di `donisgo@v0.2.0/console/migrate.go:253`) |
| `plugins/projects/model/models_test.go:17-34` | Table-driven `TableName()` 6 model | AC WO-01 test wajib |
| `plugins/projects/model/models_test.go:37-45` | `NewID()` cocok pola UUID v7 + tidak duplikat | D-13 dapat dibuktikan tanpa DB |
| `plugins/projects/migrate_db_test.go:16-40` | `db.GetGormDB()` error → skip; `HasTable("projects")` false → skip; else 6 tabel + `HasIndex("project_quotations","uq_project_quotation_selected")` | Pola skip `plugins/visit/services/visit_db_test.go:17-27` — suite tetap hijau di CI tanpa Postgres |

### Bukti verifikasi

- `go build ./... && go vet ./...` → exit 0.
- `gofmt -l plugins/projects cmd` → kosong.
- `go test ./plugins/projects/...` → PASS (di container: `TestProjectsSchemaApplied` RUN dan PASS, bukan skip).
- `migrate --plugin projects up` → 6 tabel + 6 index + `uq_project_quotation_selected`; `down` → 0 tabel; `up` ulang → 6 tabel (idempoten).
- Constraint DB terverifikasi: `projects_category_check`, `projects_scope_type_check`, `projects_status_check`, `project_tasks_status_check`, `project_quotations_status_check`, `project_photos_entity_type_check`, 4 FK `ON DELETE CASCADE`.
- `migrate --plugin auth up` → versi 16 `2026_12_01_090100_add_projects_permissions`; query: `projects.read` → admin,viewer; `projects.write` → admin.
- Server dev boot: DB connected, `/healthz` 200, `/api/admin/projects` 404 (belum ada route — sesuai WO-01).
- `bin/console --help` → boot normal, semua command grup tampil.

### Kegagalan suite yang PRE-EXISTING (bukan regresi WO-01)

1. `plugins/pages TestProxyPath` — `/` sekarang dilayani homepage statis `//go:embed` (commit lama `bbe6376`), test masih mengharapkan proxy landing. Tidak menyentuh `plugins/pages`.
2. `plugins/resident TestGenerateResidentCodeSequenceAndGaps` — sisa data dev `residents.resident_code='BBH-26-P-001'` (tercatat di memori repo sebagai data uji lama). Bukan tabel projects.

### Keberatan/ambiguitas

- Tidak ada. Satu catatan: `docs/` & swagger tidak diregenerasi karena WO-01 tidak menambah route (swagger baru relevan di WO-02).
