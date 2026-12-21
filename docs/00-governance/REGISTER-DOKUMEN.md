# Register Induk Dokumen HMS

**Pemilik metodologi:** Gugun Gunara  
**Status register:** Draft — baseline repository  
**Versi:** 0.2.0-draft

Register ini dipakai untuk mencegah dokumen terlupa, duplikasi kode, dan klaim penyelesaian yang tidak didukung bukti.

## A. Dokumen metodologi inti

| Kode | Judul | Status awal | Dependensi utama | Tindakan |
|---|---|---|---|---|
| HMS-001 | Foundational Doctrine | Draft v1.0.0 — baseline konsolidasi tersedia; menunggu tinjauan konseptual | — | Tinjau definisi, prinsip, ruang lingkup, dan batas klaim |
| HMS-002 | Universal Functional Architecture | Draft v1.0.0 — baseline konsolidasi tersedia; menunggu tinjauan konseptual | HMS-001 | Tinjau peta domain, daftar fungsi, FFI, profil penerapan, dan batas klaim |
| HMS-003 | Assessment & Measurement Framework | Draft v1.0; naskah perlu dikonsolidasikan | HMS-001, 002 | Review konstruk dan metode ukur |
| HMS-004 | Pilot Testing, Validation & Independent Review Protocol | Draft v1.0; naskah perlu dikonsolidasikan | HMS-001–003 | Review protokol dan etika |
| HMS-005 | Methodology Governance, Intellectual Property & Version Control Framework | Draft v1.0; naskah perlu dikonsolidasikan | HMS-001–004 | Review tata kelola dan IP |
| HMS-006 | Universal Organizational Assessment Instrument & Fieldwork Toolkit | Draft v1.0; naskah perlu dikonsolidasikan | HMS-001–005 | Uji keterpakaian instrumen |
| HMS-007 | Organizational Diagnosis & Improvement Roadmap Framework | Direncanakan | HMS-003, 006 | Susun dokumen |
| HMS-008 | Organizational Design & Role Architecture | Direncanakan | HMS-002, 007 | Susun dokumen |
| HMS-009 | Document & SOP Architecture | Direncanakan | HMS-002, 007, 008 | Susun dokumen |
| HMS-010 | KPI & Performance Management Architecture | Direncanakan | HMS-003, 007, 009 | Susun dokumen |

## B. Arsitektur cakupan dokumentasi

| Paket | Nama kerja | Status |
|---|---|---|
| D-10 | Minimum Launch | Arsitektur rencana |
| D-21 | Professional Foundation | Arsitektur rencana |
| D-39 | International Scale | Arsitektur rencana |
| D-75 | Enterprise Architecture | Arsitektur rencana |
| D-165 | Institutional / Ecosystem Architecture | Arsitektur rencana |

Angka paket adalah klasifikasi cakupan dokumentasi dalam rancangan metodologi, bukan ketentuan hukum atau jumlah dokumen yang telah selesai.

## C. Metadata dan bukti penyelesaian

Sebuah dokumen hanya boleh ditandai “selesai” bila:
- naskah lengkap berada di lokasi repository yang benar;
- metadata wajib terisi;
- referensi dan dependensi diperiksa;
- pemeriksaan editorial dan substansi tercatat;
- status persetujuan jelas;
- klasifikasi publik/terbatas ditetapkan;
- changelog diperbarui.

## D. Register perubahan

| Tanggal | Kode | Versi | Ringkasan | Penanggung jawab | Bukti |
|---|---|---|---|---|---|
| 2026-12-22 | REPOSITORY | 0.1.0-draft | Baseline repository dan register awal dibuat | Pengelola repository | Commit GitHub |
| 2026-12-22 | HMS-001 | 1.0.0-draft | Doktrin fondasional dikonsolidasikan dan ditambahkan ke repository; menunggu tinjauan konseptual | Pengelola Metodologi HMS | Commit GitHub |
| 2026-12-22 | HMS-002 | 1.0.0-draft | Arsitektur fungsi universal (12 domain, 131 fungsi, FFI, profil penerapan) dikonsolidasikan dan ditambahkan ke repository; menunggu tinjauan konseptual | Pengelola Metodologi HMS | Commit GitHub |
| 2026-12-22 | REPOSITORY | 0.2.0-draft | Perbaikan format register dan changelog; pembaruan README, status, dan register untuk HMS-002 | Pengelola repository | Commit GitHub |

## E. Item yang belum boleh diasumsikan selesai

- Konsolidasi naskah penuh HMS-001 sampai HMS-006 (HMS-001 dan HMS-002 tersedia sebagai draft; HMS-003 sampai HMS-006 menunggu konsolidasi).
- Penetapan daftar final seluruh dokumen dalam paket D-10 sampai D-165.
- Validasi lapangan dan tinjauan independen.
- Penetapan formula, bobot, ambang, dan kalibrasi (materi rahasia).
- Pengujian kesesuaian dengan regulasi untuk sektor dan yurisdiksi tertentu.
