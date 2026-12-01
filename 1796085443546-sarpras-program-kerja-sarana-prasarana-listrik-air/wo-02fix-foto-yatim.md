---
title: 'WO-02FIX: Hapus baris project_photos saat DELETE project (perbaikan yatim)'
description: 'Bug AC-10 ditemukan pasca WO-03: DELETE /projects/:id membersihkan objek storage foto tapi meninggalkan baris metadata project_photos yatim (tabel polymorphic tanpa FK, D-4). Perbaikan kecil di DeleteProject: hapus baris foto dalam transaksi yang sama dengan predikat identik projectPhotoKeys (project + task + quotation) + test regresi.'
status: complete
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

---

## Catatan Implementasi (Dev)

Diisi bertahap hari ini (2026-12-01). Format: `berkas:baris` — apa yang dilakukan — **kenapa**.

1. `plugins/projects/services/photo.go:41` — konstanta baru `photoEntityPredicateSQL`
   berisi predikat `project_photos` untuk project + task + quotation, dengan
   dokumentasi "tiga bind param identik" — **kenapa**: akar bug adalah predikat
   yang sama ditulis ulang di dua tempat (`projectPhotoKeys` + `listPhotosForProject`)
   sehingga jalur hapus tidak pernah punya salinan yang menyeleksi baris; satu
   konstanta membuat "predikat identik" jadi properti struktural, bukan disiplin
   manual (WO-02FIX SCOPE §1).
2. `plugins/projects/services/photo.go:255` — `listPhotosForProject` kini memakai
   `+ photoEntityPredicateSQL` (bukan SQL inline) — **kenapa**: satu sumber
   kebenaran; perubahan cakupan entity (mis. kelak `budget_item`) cukup diubah di
   satu konstanta sehingga galeri & penghapusan tidak bisa menyimpang.
3. `plugins/projects/services/photo.go:271` — `projectPhotoKeys` juga diganti ke
   `+ photoEntityPredicateSQL` — **kenapa**: fungsi ini dipakai untuk mengumpulkan
   key storage SEBELUM delete; bila predikatnya menyimpang (mis. lupa task), file
   di storage akan yatim walau baris DB bersih.
4. `plugins/projects/services/project.go:487` — di dalam `db.Transaction`, tambah
   `DELETE FROM project_photos WHERE ` + `photoEntityPredicateSQL` (bind pid 3×)
   **sebelum** `tx.Delete(&model.Project{}, "id = ?")` — **kenapa**: (a)
   `project_photos` polimorfik TANPA FK (SPEC D-4) sehingga tidak ada cascade DB —
   tanpa langkah eksplisit baris metadata tertinggal yatim (bug yang dilaporkan);
   (b) urutan hapus-foto-dulu penting karena subquery `project_tasks` /
   `project_quotations` di dalam predikat harus masih menemukan anak-anak project;
   (c) dikerjakan dalam transaksi yang sama agar kegagalan salah satu langkah
   membatalkan semuanya (tidak ada keadaan "project hilang tapi foto tersisa"
   atau sebaliknya).
5. `plugins/projects/services/project.go:503` — `s.deleteStoredObjects(photoKeys)`
   tetap dipanggil SETELAH transaksi sukses, tanpa perubahan — **kenapa**: cleanup
   storage bersifat best-effort (baris DB sudah hilang, objek sisa = sampah) dan
   tidak boleh menggagalkan respons API (perilaku lama dipertahankan sesuai SCOPE
   "cleanup storage pasca-tx TIDAK diubah").
6. `plugins/projects/services/project_db_test.go:415` — test
   `TestDeleteProjectRemovesOrphanPhotoRows`: project draft + 1 task + 1 quotation +
   **1 baris foto per entity_type** (insert langsung via GORM, tanpa storage) —
   **kenapa**: menguji jalur yang paling mudah salah (baris metadata), bukan
   unggahan berkas; menambah `t.Cleanup` untuk setiap foto agar test idempoten saat
   gagal di tengah.
7. `plugins/projects/services/project_db_test.go:443` — sebelum delete, test
   meng-assert `countPhotos() == 3` dengan predikat bersama — **kenapa**: prasyarat
   ini membuktikan predikat benar-benar mengenali ketiga tipe; tanpa itu, test bisa
   lulus secara palsu (0 sebelum & 0 sesudah) bila predikatnya salah tulis.
8. `plugins/projects/services/project_db_test.go:452` — setelah `DeleteProject`,
   assert count = 0 **dan** per-ID `SELECT COUNT(*)` = 0 — **kenapa**: count agregat
   saja tidak menangkap kebocoran parsial (mis. 2 dari 3 terhapus) maupun baris
   yang lolos predikat tapi masih ada.
9. `plugins/projects/services/project_db_test.go:463` — assert task + quotation
   milik project juga 0 pasca delete — **kenapa**: regresi: perbaikan tidak boleh
   merusak cascade FK anak yang sudah benar sejak WO-01.
10. `plugins/projects/services/project_db_test.go:470` — test negatif
    `TestDeleteProjectNonDraftKeepsPhotos`: project non-draft + 1 foto → `DELETE`
    harus `ErrConflict` (409) dan baris foto **tetap 1** — **kenapa**: hapus baris
    foto hanya boleh terjadi pada jalur sukses; tanpa test ini, pemindahan DELETE
    foto ke luar blok validasi status bisa lolos review tanpa ketahuan.
11. `plugins/projects/services/project_db_test.go:14` — tambah import paket
    `plugins/projects/model` — **kenapa**: test menyisipkan `model.ProjectPhoto`
    langsung (tanpa storage) untuk menguji baris metadata secara terisolasi.
12. **Smoke manual (bukan kode, dicatat sebagai bukti)**: project + foto di
    `project`/`task`/`quotation` → `DELETE /api/admin/projects/:id` 200 →
    `SELECT count(*) FROM project_photos` = **0** (sebelumnya 3) dan direktori
    `storage/projects/photos` kosong; `GET /photos/:id` sebelum delete 200,
    sesudah delete **404** — **kenapa**: AC-10 menuntut "hapus draft = bersih
    total" di tiga lapis (baris metadata, objek storage, keterjangkauan HTTP).
