---
title: 'WO-02FIX: Hapus baris project_photos saat DELETE project (perbaikan yatim)'
description: 'Bug AC-10 ditemukan pasca WO-03: DELETE /projects/:id membersihkan objek storage foto tapi meninggalkan baris metadata project_photos yatim (tabel polymorphic tanpa FK, D-4). Perbaikan kecil di DeleteProject: hapus baris foto dalam transaksi yang sama dengan predikat identik projectPhotoKeys (project + task + quotation) + test regresi.'
status: progress
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-02FIX: Hapus baris `project_photos` saat DELETE project (perbaikan yatim)

## Referensi

- SPEC `spec.md`: AC-10 (delete draft = bersih total), D-4 (photo polymorphic — tidak ada cascade FK), D-8.
- Bukti bug (laporan WO-03): project + 1 foto → `DELETE` 200 → `SELECT count(*) FROM project_photos WHERE entity_id=<pid>` = **1 (yatim)**; storage 0 file.
- Analisa kode: `plugins/projects/services/project.go:473-495` (`DeleteProject`) + `plugins/projects/services/photo.go:278-291` (`projectPhotoKeys` — predikat SQL sudah mencakup project + task + quotation; **cleanup storage sudah benar**).

## Ruang Lingkup (DO)

1. **`plugins/projects/services/project.go` — `DeleteProject`**: di dalam `s.db.Transaction(...)` yang sama (sebelum/sesudah `tx.Delete(&model.Project{})`), hapus baris metadata foto:
   ```sql
   DELETE FROM project_photos
    WHERE (entity_type = 'project'   AND entity_id = ?)
       OR (entity_type = 'task'      AND entity_id IN (SELECT id FROM project_tasks      WHERE project_id = ?))
       OR (entity_type = 'quotation' AND entity_id IN (SELECT id FROM project_quotations WHERE project_id = ?));
   ```
   - Predikat **wajib identik** dengan `projectPhotoKeys` — disarankan ekstrak SQL predikat jadi satu konstanta/shared helper di services (mis. `photoEntityPredicateSQL`) supaya tidak dobel pemeliharaan; `projectPhotoKeys` tinggal ganti jadi `SELECT file_path FROM project_photos WHERE ` + predikat.
   - Cleanup storage (`deleteStoredObjects` pasca-tx) **tidak diubah** — sudah benar & best-effort.
2. **Test regresi** di `plugins/projects/services/project_db_test.go` (skip-pattern tetap):
   - Setup: project `draft` + 1 task + 1 quotation (+items) + foto terpasang di **ketiga entity_type** (project, task, quotation) via `svc.CreatePhoto`/insert metadata.
   - `DeleteProject` → assert count `project_photos` dengan predikat di atas = **0**; bila store aktif, objek storage juga hilang; GET foto per id → 404.
   - Kasus negatif tetap: delete project non-draft → 409 dan TIDAK ada baris foto yang hilang.
3. **Verifikasi**:
   ```sh
   go build ./... && go vet ./... && go test ./plugins/projects/... && gofmt -l plugins/projects
   ```
   Smoke manual: buat project + foto → DELETE 200 → `count(project_photos)` untuk entitas terkait = 0 (AC-10 penuh).

## Di Luar Ruang Lingkup (DON'T)

- Perubahan kontrak API/handler (respons tetap sama); frontend; UI; handler photo lain; refactor di luar `DeleteProject` + helper predikat bersama.

## Kriteria Penerimaan

| AC | Buktian |
|---|---|
| AC-10 penuh | DELETE project draft = 0 baris `project_photos` sisa (project/task/quotation) + 0 objek storage + task/penawaran/item/RAB cascade. |
| Regresi | Delete project non-draft (409) tidak menghapus foto apa pun; test DB baru RUN (bukan skip). |
| Umum | `go build/vet/test/gofmt` lulus; log implementasi ditulis di file ini (format `berkas:baris` + alasan). |
