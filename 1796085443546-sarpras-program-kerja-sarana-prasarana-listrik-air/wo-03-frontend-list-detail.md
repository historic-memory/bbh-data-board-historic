---
title: 'WO-03: Frontend Projects — Route, Menu, API Client, List & Detail (Read-Only)'
description: 'Route /projects + /projects/:id di App.tsx, NavGroup Program Kerja di menu.ts, api/projects.ts lengkap (semua fungsi sesuai kontrak WO-02), lib/projectFields.ts, ProjectListPage (tabel+kartu, filter, pagination) dan ProjectDetailPage Card ber-stack read-only + grid foto blob/ObjectURL. Tanpa form/mutasi (WO-04).'
status: planned
created: "2026-12-01"
updated: "2026-12-01"
---
# WO-03: Frontend `projects` — Route, Menu, API Client, List & Detail (Read-Only)

## Referensi

- SPEC `spec.md`: D-1 (nama & lokasi), D-5 (badge status), D-7 (notes wajib tampil), AC-9, AC-11, AC-13.
- Master index `work-order.md` → tabel Frontend; kontrak API dari **WO-02 (beku)**.

## Ruang Lingkup (DO)

1. **`src/api/projects.ts`** — SEMUA fungsi (WO-04 hanya konsumen), pola `api/visit.ts:13,83-98,120-156` (axios `apiLocal`, kontrak `{items,total}`, PATCH parsial):
   - Tipe: `Project`, `ProjectTask`, `ProjectQuotationItem`, `ProjectQuotation`, `ProjectBudgetItem`, `ProjectPhoto`, `ProjectProgress{done,total}`, `ProjectRow`, `ProjectDetail` (persis kontrak WO-02).
   - Fungsi: `listProjects(filter)`, `getProject(id)`, `createProject(input)`, `patchProject(id, input)`, `deleteProject(id)`, `createTask`, `patchTask`, `deleteTask`, `createQuotation`, `patchQuotation`, `selectQuotation(id)`, `createBudgetItem`, `patchBudgetItem`, `deleteBudgetItem`, `uploadPhoto(file, entityType, entityId, caption)`, `deletePhoto(id)`.
   - `export const PROJECT_PAGE_SIZE = 25`; query params dibangun kondisional (pola `visit.ts:120-136`).
   - `uploadPhoto`: `FormData` + **`{ headers: { 'Content-Type': 'multipart/form-data' } }` eksplisit** (jebakan boundary, `api/ingest.ts:331-347`).
2. **`src/lib/projectFields.ts`** — label + tone (pola `lib/visitFields.ts:33-42`):
   - `PROJECT_STATUS_LABELS`/`_TONES`: draft=neutral, menunggu_penawaran=info, disetujui=brand, berjalan=warning, selesai=success, ditunda=neutral, dibatalkan=danger (TONES dari `components/ui/Badge.tsx:4-13`).
   - `TASK_STATUS_*` (todo=neutral, berjalan=warning, selesai=success), `QUOTATION_STATUS_*` (masuk=info, dipilih=success, ditolak=danger), `CATEGORY_LABELS`.
3. **`src/pages/admin/projects/shared.tsx`** — `ProjectStatusBadge`, `TaskStatusBadge`, `QuotationStatusBadge` (pola `visits/shared.tsx:38-41`) + `NotesWarning` (render `notes` sebagai `<Alert tone="warning">` berjudul "Catatan eksklusi" — D-7/AC-9).
4. **`src/pages/admin/projects/photoUrl.ts`** — helper preview: `<img src>` tidak membawa Bearer → fetch blob via `apiLocal.get(url, {responseType:'blob'})`, cache `Map<photoId, objectURL>` modul-scope, ekspor `getPhotoObjectUrl(photo)` + `revokePhotoObjectUrls()`. (Alternatif `PublicURL` hanya bila kelak env `STORAGE_PUBLIC_URL` dikonfigurasi — tidak di v1.)
5. **`src/pages/admin/projects/ProjectListPage.tsx`** — pola `VisitListPage.tsx` (state `useState`, load `useCallback` + `useEffect`, `useDebouncedValue` untuk search, `reloadToken`, skeleton/empty/error, `Pagination`):
   - Bungkus halaman `<PermissionGate permission="projects.read">`.
   - Filter: search (judul), select Kategori, select Status. Kolom desktop (Table primitives): Program · Kategori · Status · Target (`X minggu` / tanggal `formatDate`) · Progres (`done/total` + bar Tailwind sederhana) · RAB (`formatRupiah` dari `lib/hshFields.ts:66`) · Penawaran Terpilih · Updated. Row → navigasi `/projects/:id`.
   - Mobile: kartu `<Card>` `md:hidden` dengan data sama (judul, badge, progres, nominal besar rata kanan) — AC-13.
6. **`src/pages/admin/projects/ProjectDetailPage.tsx`** — fetch `getProject(id)`; **Card ber-stack** (pola `VisitDetailPage.tsx:225-277` — repo tidak punya Tabs):
   - **Ringkasan**: info (kategori/scope/target/tanggal), `ProjectStatusBadge`, progres, `NotesWarning`, panel perbandingan read-only: RAB total vs Penawaran terpilih → Selisih (tone `success` bila ≤0, `danger` bila >0, `formatRupiah`).
   - **Item Pekerjaan**: list `seq.` + title + `TaskStatusBadge` (read-only).
   - **Penawaran**: kartu per quotation — vendor, tanggal, `QuotationStatusBadge`, tabel kecil items (name, qty `formatQty`, unit, harga, line_total), Total `formatRupiah`, `NotesWarning` bila ada.
   - **RAB (Anggaran)**: tabel uraian/satuan/volume/harga/subtotal + baris Grand Total.
   - **Dokumentasi**: grid thumbnail (objectURL, `loading="lazy"`), klik → `<Modal>` preview besar + caption.
   - Back link ke `/projects`; empty/error states konsisten (`Alert`, `TableStateRow`-style).
7. **`src/App.tsx`** — import statis kedua page; di dalam grup ter-guard (`App.tsx:109-117`), tambahkan **`<Route path="/projects" …/>` SEBELUM `<Route path="/projects/:id" …/>`** (konvensi statis-dulu).
8. **`src/navigation/menu.ts`** — tambah `NavGroup` baru di `NAV_GROUPS` setelah group `kunjungan` (menu.ts:99-107): `{ id: 'projects', label: 'Program Kerja', items: [{ to: '/projects', label: 'Daftar Program Kerja', permission: 'projects.read', icon: Hammer }] }` (lucide-react; bila build gagal karena dependency, tambahkan `lucide-react` ke `package.json` — Peringatan 9 master index).

## Di Luar Ruang Lingkup (DON'T)

- Semua tombol mutasi/form (`+ Program Baru`, dialog, select/reject, add task/RAB, upload) — **WO-04**. Data awal — WO-05. Mengubah halaman/plugin lain.

## Kriteria Penerimaan (subset SPEC)

| AC | Buktian |
|---|---|
| AC-9 | `notes` project & quotation tampil sebagai kotak peringatan di Ringkasan & kartu Penawaran. |
| AC-11 | Semua nominal `formatRupiah` (id-ID, tanpa desimal); tanggal `formatDate`; kosong → `orDash`. |
| AC-13 | Route+menu hidup; menu hilang bila tanpa `projects.read` (403 tetap dijaga guard); tabel desktop + kartu mobile. |
| AC-7 (UI) | Progres `done/total` tampil di list & Ringkasan; badge status sesuai tone map. |
| AC-6 (UI) | Panel perbandingan RAB vs terpilih + selisih muncul di detail. |

## Verifikasi

```sh
cd sub_app/webapp && npm run build
# smoke manual (backend WO-02 hidup + admin berizin):
#   menu "Program Kerja" muncul → /projects list terender → klik row → detail Card lengkap;
#   thumbnail foto terlihat (objectURL), klik → modal preview;
#   user tanpa projects.read: menu tak ada, /projects 403/di-gate.
```
