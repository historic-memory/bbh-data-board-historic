---
title: 'WO-01: Skema, Model, Permission & Registrasi Plugin projects'
description: 'Migrasi versioned 6 tabel projects (+down), seed permission projects.read/write di plugin auth, model gorm UUID v7, skeleton plugin projects + registrasi di cmd/server & cmd/console, test tabel+model. Tanpa routes/handlers.'
status: planned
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
