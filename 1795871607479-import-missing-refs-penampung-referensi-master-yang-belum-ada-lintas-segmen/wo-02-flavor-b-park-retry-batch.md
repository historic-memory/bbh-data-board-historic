---
title: 'WO-02 — Flavor B: baris gagal parkir di batch + tombol Run ulang'
description: 'Retry batch: baris rejected (wh/hsh/sec) & resident facility-NULL diproses ulang setelah master dibuatkan — endpoint POST retry + tombol di panel; perilaku impor awal tidak berubah'
status: complete
created: "2026-11-30"
updated: "2026-11-30"
---
# WO-02 — Flavor B: baris gagal parkir di batch + tombol Run ulang

## Referensi

- `konteks.md` + `wo-01-impor-missing-refs.md` (topik ini) — Flavor A sudah
  live dan TIDAK boleh regresi.
- Keputusan owner (2026-11-30): baris yang gagal karena referensi belum ada
  harus bisa **di-run ulang dari batch** setelah master dibuatkan — tanpa
  upload ulang file.
- Fondasi yang membuat ini aman: importer **idempoten** (dedup per segmen —
  D-R1 resident, phone_then_time visit, unique index periode+item hsh/sec,
  gudang+produk+tanggal+jumlah warehouse) dan staging rows per batch sudah
  ada di 4 segmen (`*_import_rows`, termasuk `resident_import_rows`).

## Prinsip batas (HARD CONSTRAINT)

1. **Perilaku impor awal tidak berubah** — impor pertama tetap: baris
   wh/hsh/sec dengan referensi hilang = `rejected`; resident alias hilang =
   commit dengan facility NULL (Flavor A utuh). **TIDAK ada status baris
   baru** — "parkir" secara fungsional = baris rejected SUDAH ADA di staging
   batch, dan kini bisa di-run ulang.
2. **Tidak ada auto-create master** (O-2 & never-auto-create tetap).
3. Retry hanya satu endpoint mutasi baru; sisanya read-only seperti WO-01.
4. **Retry = satu transaksi**; hanya memproses baris unresolved milik batch
   itu; idempoten — retry berkali-kali aman (dedup keys menjamin).
5. Ikuti pola plugin existing; tanpa dependensi baru; semua build Go +
   swagger via `docker compose exec app bash build.sh`.
6. Migrasi auth v14 (seed permission baru) wajib + paritas `fields.yaml`.

## Desain (sudah diputuskan — jangan deviasi)

### Endpoint (plugin `importrefs`)

`POST /api/admin/import-refs/{plugin}/{batch_id}/retry`

- Guard: permission baru **`importrefs.retry`** — seed via **migrasi auth
  v14** (`INSERT ... ON CONFLICT DO NOTHING`, pola v13) → group `admin`
  (bukan viewer — ini mutasi). root tetap `*`.
- `plugin` ∈ {warehouse, hsh, sec, resident}; batch_id harus ada di tabel
  batch milik plugin tsb; batch lain → 404.

### Semantik retry (per batch, satu transaksi)

1. **Reset ledger batch**: `DELETE FROM import_missing_refs WHERE plugin=?
   AND batch_id=?` → occurrences selalu mencerminkan run TERAKHIR (tidak
   menumpuk antar-retry).
2. **Re-proses hanya baris unresolved** milik batch itu:
   - `warehouse` / `hsh` / `sec`: baris ber-status `rejected` di
     `*_import_rows` → jalankan ulang logika fasa-2 (validasi referensi +
     upsert idempoten). Yang kini resolvenya ada → committed; yang masih
     hilang → tetap rejected + ledger tercatat ulang (count fresh).
   - `resident`: baris **committed** yang alias fasilitasnya NULL (identifikasi:
     `resident_import_rows` batch tsb yang hasilnya committed dengan
     `facility_id` NULL dan fasilitasnya tercatat di ledger kind
     `alias_facility`) → re-resolve → **UPDATE** resident tersebut
     (dedup D-R1 menjamin tidak ada resident baru).
3. **Respons**: `{resolved, still_missing, missing_refs:[{kind,value,occurrences}]}`.
4. Audit: ikuti pola audit existing (tabel audit plugin bila ada).
5. Ledger hasil retry = kondisi terkini: referensi yang terpecahkan HILANG
   dari ledger; yang masih kurang tercatat dengan count run terakhir.

### UI (frontend)

- Tombol **"Run ulang batch"** di `MissingRefsPanel` — hanya tampil bila
  panel berisi referensi DAN user punya `importrefs.retry` (cek
  `hasPermission` pola existing).
- Klik → konfirmasi → panggil endpoint → tampilkan hasil: "N baris masuk, M
  masih menunggu" + daftar referensi yang masih kurang → refresh panel.
- `data-testid`: `missing-refs-retry`, `missing-refs-retry-result`.

## Tugas

- **T-1** Migrasi auth v14 (seed `importrefs.retry` → admin) + paritas.
- **T-2** Endpoint retry + service: validasi batch, reset ledger, re-proses
  baris rejected **warehouse** (panggil ulang fasa-2 — refactor kecil agar
  fasa-2 bisa dipanggil per subset baris) + test.
- **T-3** Perluas ke hsh & sec (pola sama) + test.
- **T-4** Resident: re-resolve facility untuk baris committed facility-NULL
  (UPDATE, bukan insert) + test.
- **T-5** UI tombol + hasil + refresh; guard izin; test e2e ringan.
- **T-6** `build.sh` (binary + swagger) + `go test ./plugins/...` +
  checklist AC.

## Acceptance criteria

- **AC-1** Impor wh dengan gudang hilang: baris tetap rejected, panel +
  tombol Run ulang tampil (punya izin).
- **AC-2** Buatkan gudang → Run ulang → baris tadi **committed** (data masuk
  via upsert idempoten), ledger ref itu hilang, panel kosong; respons
  `resolved=N, still_missing=0`.
- **AC-3** Retry dengan referensi masih kurang sebagian → sebagian masuk,
  sisanya tetap rejected; ledger mencerminkan run terakhir (occurrences
  tidak menumpuk — cek angka).
- **AC-4** Resident: baris committed facility NULL → buatkan fasilitas →
  Run ulang → `facility_id` terisi via UPDATE; **jumlah resident tidak
  bertambah** (dedup D-R1).
- **AC-5** Tanpa izin `importrefs.retry` → tombol tak tampil + API 403;
  tanpa token → 401.
- **AC-6** Idempotensi: Run ulang 2× berturut-turut → tidak ada duplikat
  (dedup keys terbukti; batch gudang sama "diabaikan/dilengkapi").
- **AC-7** Perilaku impor PERTAMA tidak berubah sama sekali (uji ulang AC-1
  WO-01: file pertama → hasil identik dengan sebelumnya).
- **AC-8** `build.sh` sukses (binary + swagger); `go test ./plugins/...`
  hijau (hanya failure pre-existing yang dikenal); `git status` hanya file
  whitelist.

## File scope

| Aksi | Path |
|---|---|
| TOUCH | `plugins/importrefs/*` (handler+service retry) |
| TOUCH | `plugins/auth/migrations/postgres/…v14…` (seed) + fields.yaml |
| TOUCH | `plugins/{warehouse,hsh,sec,resident}/services/import.go` (ekspor helper re-run fasa-2 per subset baris — refactor kecil, logika tidak berubah) |
| TOUCH | `sub_app/webapp/src/components/MissingRefsPanel.tsx` + `api/importrefs.ts` + 4 halaman template (tombol) |
| DILARANG | client.ts, halaman lain, seluruh perilaku impor fasa-1 |

## Checkpoint & commit

| CP | Isi | Bukti |
|---|---|---|
| CP-1 | T-1 + T-2 + test | go test output |
| CP-2 | T-3 + T-4 + test | go test output |
| CP-3 | T-5 UI | screenshot panel sebelum/sesudah retry |
| CP-4 | T-6 + checklist AC | AC list + `git status --porcelain` |

Commit per CP: `feat(importrefs): CP-x ...` (lokal, **JANGAN push**).

## Verifikasi manual (siap copy)

1. `docker compose exec app bash build.sh` → Manager restart server.
2. Impor wh: file berisi gudang terdaftar + gudang "Gudang Baru A" (3 baris) →
   3 baris rejected, panel muncul (AC-1).
3. Buatkan "Gudang Baru A" via menu Gudang → klik **Run ulang batch** →
   respons resolved=3; cek daftar → data masuk; ledger/panel kosong (AC-2).
4. Ulangi skenario dengan 2 gudang, buatkan salah satu → retry → resolved
   sebagian; cek ledger occurrences = run terakhir (AC-3).
5. Skenario resident facility NULL → buatkan fasilitas → retry → facility
   terisi, total resident tetap (AC-4).
6. Run ulang sekali lagi → "nothing to resolve" / resolved=0, tanpa
   duplikat (AC-6).

## Catatan operasional (di luar scope dev)

- Deploy pusat: build.sh + restart + start server manual (Manager).
- Deploy 4 cabang: prosedur 4 tahap — dan **migrasi wajib
  `migrate up --plugin all`** (lesson 2026-11-30: `--plugin` default `core`,
  migrasi plugin TIDAK ikut perintah polos).

---

## Catatan Implementasi (Dev)

Status: **selesai** — 4 commit lokal (`cd5ef67`, `a36bd1c`, `7b41021`, `0306553`), belum di-push.

### Deviasi yang disengaja (1 buah)

**hsh/sec memilih baris retry berdasarkan `action='rejected'`, bukan
`action='rejected' AND valid=true`.**

WO-02 §Semantik retry menyebut "baris ber-status `rejected`". Untuk hsh/sec,
kategori yang tidak dikenal ditolak di **FASA 1** oleh validator
`in_reference: [categories]`, sehingga barisnya `valid=false` + `action=rejected`.
Kalau retry dibatasi `valid=true`, tidak ada satu pun baris kategori-hilang yang
bisa diproses ulang — inti AC-2/AC-3 hsh/sec tidak mungkin tercapai. Karena itu
seleksi memakai `action='rejected'` saja, dan sebelum baris diproses ulang
kolom non-master (periode/satuan/status/nama item) divalidasi ulang dari data
staging; BUKAN dari berkas (berkas sudah tidak disimpan). Kategori adalah
satu-satunya referensi yang bisa "berubah" antara impor dan retry.

### File yang diubah/ditambah per CP

**CP-1 (`cd5ef67`)** — dispatcher + endpoint + warehouse

| Berkas | Isi |
|---|---|
| `plugins/importrefs/services/retry.go` (baru) | `ErrBatchNotFound`, `ErrRetryUnsupported`, `RetryOutcome`, `RetryFunc`, `RegisterRetryer` (registry RWMutex), `ResetBatch`, `(*Service) RetryBatch` (satu transaksi: snapshot → reset → retryer → aggregate), `ledgerSnapshot`, `retryRefs` |
| `plugins/importrefs/handlers/handlers.go` | `RetryResponse` (`resolved`/`still_missing`/`missing_refs`) + `(*Handler) Retry` + swagger godoc; `writeError` memetakan `ErrBatchNotFound`→404, `ErrInvalid`/`ErrRetryUnsupported`→400 |
| `plugins/importrefs/plugin.go` | `retry := RequirePermission(authSvc,"importrefs.retry")`; `POST /admin/import-refs/:plugin/:batch_id/retry` |
| `plugins/auth/migrations/postgres/2026_11_30_110000_add_importrefs_retry_permission.{up,down}.sql` | seed `importrefs.retry` → group `admin` (`ON CONFLICT DO NOTHING`) |
| `plugins/warehouse/services/import.go` | `commitImport` dipecah: loop → `commitRowTx` + `tallyAction` (fasa 2 satu sumber kebenaran) |
| `plugins/warehouse/services/import_retry.go` (baru) | `RetryImportBatch`, `persistRetryRow`, `mergeNewMastersTx`, `refreshBatchCountersTx` |
| `plugins/warehouse/plugin.go` | `importrefs.RegisterRetryer(PluginWarehouse, svc.RetryImportBatch)` |
| `plugins/warehouse/services/import_retry_db_test.go` (baru) | 4 test (AC-2, AC-3, AC-6, batch tak dikenal) |
| `plugins/importrefs/handlers/handlers_retry_test.go` (baru) | 3 test (400 plugin, 404 batch, bentuk respons) |

**CP-2 (`a36bd1c`)** — hsh, sec, resident

| Berkas | Isi |
|---|---|
| `plugins/hsh/services/import.go` | `commitImport` → `commitRowTx` + `tallyAction` |
| `plugins/hsh/services/import_retry.go` (baru) | `RetryImportBatch`, `retryRowTx` (kategori → `retryFieldProblem` → `commitRowTx`), `unitKnown`, `committedSeenTx`, `persistRetryRow`, `refreshBatchCountersTx` |
| `plugins/hsh/plugin.go` | `RegisterRetryer(PluginHSH, …)` |
| `plugins/hsh/services/import_retry_db_test.go` (baru) | 2 test (AC-2, AC-3) |
| `plugins/sec/services/import.go` | mirror refactor hsh |
| `plugins/sec/services/import_retry.go` (baru) | mirror hsh (`sec_categories`, `PluginSec`) |
| `plugins/sec/plugin.go` | `RegisterRetryer(PluginSec, …)` |
| `plugins/sec/services/import_retry_db_test.go` (baru) | 2 test (AC-2, AC-3) |
| `plugins/resident/services/import_retry.go` (baru) | `RetryImportBatch` (facility-only), `fillFacilityTx` (`UPDATE birth_records … WHERE facility_id IS NULL`), `rowReferencesValue` (cocokkan sel `raw`), `facilityIDByHintTx`, `derefTime` |
| `plugins/resident/plugin.go` | `RegisterRetryer(PluginResident, …)` |
| `plugins/resident/services/import_retry_db_test.go` (baru) | 2 test (AC-4 + AC-3) |
| `plugins/importrefs/services/retry.go` | `RetryFunc` + parameter `previous []model.MissingRef` (snapshot ledger sebelum reset) — **dibutuhkan resident** karena `resident_import_rows` tidak menyimpan kolom fasilitas |
| `plugins/importrefs/handlers/handlers_retry_test.go`, `plugins/warehouse/services/import_retry.go` | menyesuaikan signature baru |

**CP-3 (`7b41021`)** — UI

| Berkas | Isi |
|---|---|
| `sub_app/webapp/src/api/importrefs.ts` | `retryBatch(plugin, batchId)`, `RetryMissingRef`, `RetryBatchResult` |
| `sub_app/webapp/src/components/MissingRefsPanel.tsx` | tombol `missing-refs-retry` (hanya bila `hasPermission('importrefs.retry')`), konfirmasi → panggil → tampilkan `missing-refs-retry-result` ("N baris masuk, M masih menunggu" + daftar) → `load()` ulang; error terpisah di `missing-refs-retry-error` |

Tidak ada halaman template yang perlu disentuh: keempatnya sudah memount panel,
dan tombol hidup dari izin.

**CP-4 (`0306553`)** — build + bug yang ketemu saat verifikasi live

| Berkas | Isi |
|---|---|
| `plugins/{warehouse,hsh,sec}/services/import_retry.go` | kosongkan `row.Reason`/`row.Message` sebelum baris diproses ulang — baris yang berhasil tidak lagi membawa alasan penolakan lama (panel/ekspor membaca `reason` sebagai "masih menunggu") |
| `plugins/warehouse/services/import_retry_db_test.go` | assertion: baris resolved wajib ber-`reason` kosong |

### Keputusan desain penting

1. **Arah dependensi dibalik.** Importer sudah mengimpor `importrefs`, jadi
   `importrefs` tidak boleh mengimpor importer. Solusinya registry
   `RegisterRetryer(plugin, fn)` yang diisi tiap importer saat
   `RegisterServices` (boot), mengikuti pola `services.SetTokenAuth` di auth.
2. **`previous` snapshot.** Resident butuh isi ledger run sebelumnya untuk tahu
   nilai fasilitas mana yang harus di-resolve (tidak ada kolom fasilitas di
   staging). Snapshot diambil di dalam transaksi retry, SEBELUM `ResetBatch`.
3. **Resident tidak pernah INSERT.** Hanya `UPDATE birth_records SET
   facility_id` untuk baris yang masih NULL, ditautkan lewat `dedupKeyResident`
   (NIK atau nama+tanggal lahir). Kunci yang sama dengan impor → mustahil
   menambah resident (AC-4).
4. **Batch dry-run ditolak (400).** Dry run tidak pernah menulis master;
   retry-nya akan menulis data yang secara eksplisit tidak diminta operator.
5. **Counter batch dihitung ulang dari staging** (`COUNT(*) FILTER`), bukan dari
   report subset — supaya angka batch tetap benar walau hanya sebagian baris
   yang diproses.

### Bukti verifikasi

- `docker compose exec app bash build.sh` → `BUILD OK`; swagger **144 path /
  212 operasi**, `POST /api/admin/import-refs/{plugin}/{batch_id}/retry` ada.
- `go test ./plugins/...` → hijau kecuali 2 kegagalan **pre-existing** yang
  terbukti gagal juga tanpa perubahan WO-02:
  `plugins/pages TestProxyPath` dan
  `plugins/resident/services TestGenerateResidentCodeSequenceAndGaps`
  (constraint `residents_resident_code_key` dari data seed lama).
- Live (server lokal, `root@admin.local`):
  - tanpa token → **401**; viewer-only (`wo02viewer@test.local`, grup `viewer`)
    → **403** `izin ditolak: butuh importrefs.retry`; plugin tak dikenal →
    **400**; batch tak dikenal → **404** (AC-5).
  - wh: impor dengan gudang hantu → `rejected 1` (perilaku lama utuh, AC-1/AC-7)
    → buat gudang → retry → `resolved 1, still_missing 0`, panel
    `{"items":[],"total":0}`, batch `created 1 / rejected 0`, `reason` NULL
    (AC-2).
  - retry kedua → `resolved 0` tanpa duplikat (AC-6).
  - wh 3 baris / 2 gudang hantu, buat 1 → retry → `resolved 2, still_missing 1,
    occurrences 1`; retry lagi → occurrences **tetap 1** (tidak menumpuk,
    AC-3).
- `git status --porcelain` bersih; `bin/` dan `docs/swagger/` memang ignored
  (`.gitignore:30`, `:25`) sehingga tidak masuk commit (AC-8).

### Catatan untuk Manager

- Migrasi auth **v14 sudah diterapkan di DB dev**; deploy cabang tetap wajib
  `migrate up --plugin all`.
- Belum di-push sesuai instruksi.

---

## Lampiran Teknis (Source Map — verified 2026-11-30, commit `cf8f4ab`)

> Semua baris/signature di bawah SUDAH diverifikasi di source. Dev tinggal
> mengikuti — tidak perlu eksplorasi ulang.

### A. Peta backend

| Fungsi/objek | Lokasi | Peran dalam retry |
|---|---|---|
| `(s *Service) ImportTemplate(name string, data []byte, opts ImportOptions)` | `plugins/warehouse/services/import.go:109` | entry impor (fasa 1+2) — TIDAK diubah |
| `(s *Service) commitImport(batch *model.ImportBatch, staged []*model.ImportRow, report *ImportResult) (string, error)` | warehouse `:246`, hsh `:208`, sec `:210` | **fasa 2, satu transaksi** — refactor: pecah loop per-baris jadi fungsi reusable `commitRow(tx, batch, row, line, report) bool` agar bisa dipanggil ulang untuk subset |
| `(s *Service) finishImport(batch, report, status, failure)` wh `:389`; `finishBatch` hsh `:299` sec `:301`; `finishImportBatch` resident `:421` | finalisasi summary batch — panggil ulang setelah retry |
| `resolveWarehouse(tx, name) (string, string, error)` | wh `:438` | returns `warehouseID==""` saat tak ada → titik tolak O-2 (`:266-269`) + `Record()` (`:277`) |
| `recordMissingCategory(tx, batchID, row)` | hsh `:342`, sec `:344` | pemanggil ledger kategori |
| `(s *Service) commitImport(sch, batch, staged []*stagedResident, report, opts)` | resident `:289` | signature BERBEDA (schema + stagedResident) — retry resident ikuti bentuk ini |
| `dedupKeyResident(nik, name, birthDate)` | resident `:479` | kunci aman UPDATE (tanpa insert baru) |
| `(s *Service) GetImportBatch(id)` | wh `:617` | pola membaca ulang batch+report — model untuk `RetryBatch` |
| `Record(tx, plugin, batchID, kind, value string) error` | `plugins/importrefs/services/service.go:92` | helper upsert ledger — dipanggil ulang saat retry |
| `(s *Service) List(f Filter)` `:133`, `(s *Service) Distinct(plugin, kind, batchID)` `:160` | importrefs service | existing read API |
| Model baris | `model.ImportRow` (`action`, `valid`, `reason`, `raw` kolom) | seleksi unresolved: `action='rejected' AND valid=true` |
| Konstanta action | wh `services/import.go:33-37`: `pending/created/updated/skipped/rejected` | pakai `ImportActionRejected` saat still-missing |

**Seleksi baris unresolved (SQL mental):**

```sql
-- wh/hsh/sec: baris fasa-2 yang ditolak O-2/kategori (valid=TRUE — error
-- fasa-1 valid=false adalah kesalahan struktural, BUKAN retryable!)
SELECT * FROM <plugin>_import_rows
 WHERE batch_id = :batch AND action = 'rejected' AND valid = true;
-- resident: baris committed yang facility-nya NULL (join/detail via kolom
-- fasilitas di resident_import_rows — verifikasi kolom saat implementasi)
```

### B. Skeleton endpoint (Go)

```go
// plugins/importrefs/services/retry.go (baru)
type RetryResult struct {
    Resolved      int                     `json:"resolved"`
    StillMissing  int                     `json:"still_missing"`
    MissingRefs   []model.MissingRef      `json:"missing_refs"`
}

// RetryBatch dipanggil handler; dispatch per plugin.
func (s *Service) RetryBatch(plugin, batchID string) (*RetryResult, error) {
    if !isKnownPlugin(plugin) { return nil, ErrUnknownPlugin }
    // 1. reset ledger batch (occurrences = run terakhir)
    if err := s.db.Exec(`DELETE FROM import_missing_refs WHERE plugin = ? AND batch_id = ?`,
        plugin, batchID).Error; err != nil { return nil, err }
    // 2. dispatch ke re-run fasa-2 milik plugin (injeksi via RegisterServices
    //    atau func-field yang di-set server boot — ikuti pola wiring existing)
    ...
}

// handler — ikuti gaya List/Distinct di plugins/importrefs/handlers/handlers.go
// POST /api/admin/import-refs/:plugin/:batch_id/retry
// guard: middleware.RequirePermission(authSvc, "importrefs.retry")
```

**Wiring:** `Retryer` interface kecil di `importrefs` (`RegisterRetryer(plugin string, fn func(batchID string) (*RetryResult, error))`) — 4 importer mendaftarkan diri di `RegisterServices`-nya (pola mirip `services.SetTokenAuth` di auth plugin). JANGAN import silang antar plugin.

### C. Migrasi auth v14 — file lengkap (pola v13)

`plugins/auth/migrations/postgres/2026_11_30_110000_add_importrefs_retry_permission.up.sql`

```sql
INSERT INTO permissions (key, name) VALUES
    ('importrefs.retry', 'Run ulang batch impor yang referensinya belum lengkap')
ON CONFLICT (key) DO NOTHING;

INSERT INTO group_permissions (group_id, permission_key)
SELECT g.id, p.key FROM groups g JOIN permissions p ON p.key = 'importrefs.retry'
 WHERE g.key = 'admin' ON CONFLICT DO NOTHING;
```

(+ `.down.sql` DELETE kebalikannya; daftarkan di `fields.yaml` schema plugin auth
— paritas `TestFieldsMatchMigration`; NAIKKAN versi: auth v13 → v14.)

### D. Frontend (file verified)

```ts
// sub_app/webapp/src/api/importrefs.ts — tambah:
export async function retryBatch(plugin: MissingRefPlugin, batchId: string) {
  const res = await apiLocal.post(
    `/api/admin/import-refs/${plugin}/${batchId}/retry`)
  return res.data as { resolved: number; still_missing: number }
}
```

```tsx
// components/MissingRefsPanel.tsx — props existing:
//   MissingRefsPanelProps { plugin, batchId, title }  (baris :28, :46)
// tombol (hanya bila hasPermission('importrefs.retry') — pola useAuth existing):
<button data-testid="missing-refs-retry" onClick={onRetry}
        disabled={busy || items.length === 0}>Run ulang batch</button>
<div data-testid="missing-refs-retry-result">{resultText}</div>
```

### E. Test plan (nama + lokasi, pola existing)

| Test | File | Pola acuan |
|---|---|---|
| `TestRetryWarehouseResolvesRejectedRows` | `plugins/warehouse/services/import_retry_db_test.go` | tiru setup `service_db_test.go` importrefs (`newTestService`/`cleanupBatch`) |
| `TestRetryKeepsStillMissingRowsRejected` | idem | ledger occurrences = run terakhir |
| `TestRetryIdempotentNoDuplicates` | idem | run 2× → count stabil |
| `TestRetryHshSecCategories` | `plugins/{hsh,sec}/services/...` | tiru `TestImportLedgerUnknownCategoryRecorded` |
| `TestRetryResidentFillsNullFacility` | `plugins/resident/services/...` | tiru `TestResidentImportUnknownFacilityRecorded` |
| `TestRetryRequiresPermission` | `plugins/importrefs/handlers/handlers_test.go` | tiru `setup(t, query)` + `TestListRejectsUnknownPlugin` |

### F. Gotchas (baca sebelum koding!)

1. `commitImport` me-mutasi `report.Rows` via `lineOf` map — retry butuh
   **report baru** untuk subset baris (jangan reuse report impor awal).
2. Baris `valid=false` (tolak fasa-1: baris rusak/kolom wajib kosong) **BUKAN
   retryable** — selamanya rejected; retry hanya `action='rejected' AND valid=true`.
3. `finishImport/finishBatch` menghitung ulang summary — panggil setelah retry
   agar counter batch akurat.
4. Ledger: reset dulu (`DELETE ... plugin+batch_id`) sebelum re-scan — kalau
   tidak, occurrences menumpuk antar-retry (AC-3).
5. `visit` TIDAK ikut (visitor auto-create — tidak ada missing refs).
6. Route baru menambah path GIN — jalankan `build.sh` agar swagger +2 op.
7. Deploi cabang: `migrate up --plugin all` (lesson 2026-11-30).

## Catatan Manager (review 2026-11-30) — DITERIMA

- Verifikasi independen lulus: 4 commit persis; route retry live (401 tanpa
  token); permission `importrefs.retry` ter-seed (auth v14, current=14);
  deviasi seleksi baris hsh/sec (`action='rejected'` tanpa `valid=true`)
  DITERIMA — kategori hsh/sec memang ditolak di fasa 1, kompensasi keamanan
  (re-validasi kolom non-master dari staging) sudah dibangun + terdokumentasi
  di kode (`import_retry.go:20-21,55`).
- Temuan dev (reason basi dibersihkan di CP-4) = perbaikan kualitas yang tepat.
- Leftover dev (urutan import) di-commit Manager sebagai `f28cd08` (style only).
- Master di-rebase ke origin (PR #2 `update-ui-2026-11-30`, 16 commit UI) —
  TANPA konflik; hash commit WO-02 berpas baru (756f3ef dst.); build frontend
  gabungan hijau (26s).
- Fleet: bali live dengan retry + UI baru (bind mount); deploy 4 cabang
  menyusul oleh Manager (prosedur 4 tahap, `migrate up --plugin all`).
