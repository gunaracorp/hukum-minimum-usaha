<!--
HUKUM MINIMUM USAHA™ — HMS-002
Dokumen publik (draft). Jangan menaruh formula penilaian, bobot, ambang keputusan,
data kalibrasi, prompt internal, atau rahasia dagang di repository publik.
-->

# HMS-002 — Universal Functional Architecture
## Arsitektur Fungsi Universal — Hukum Minimum Usaha™

---

## A. Kendali Dokumen

| Elemen | Keterangan |
|---|---|
| Kode dokumen | HMS-002 |
| Judul resmi | Universal Functional Architecture — Arsitektur Fungsi Universal Hukum Minimum Usaha |
| Nama metodologi | Hukum Minimum Usaha™ (HMS) |
| Deskripsi bahasa Inggris | Universal Minimum Business Architecture (UMBA) |
| Pemilik metodologi | Gugun Gunara |
| Pemilik dokumen | Pengelola Metodologi HMS |
| Penyusun | Pengelola Metodologi HMS — disusun melalui telaah lintas disiplin (hukum, strategi, keuangan, manajemen, operasi, teknologi, mutu) |
| Peninjau | Belum ditetapkan; menunggu penjadwalan tinjauan konseptual |
| Pemberi persetujuan | Belum ditetapkan |
| Versi | 1.0.0-draft |
| Status | Draft untuk tinjauan konseptual |
| Tanggal dibuat | 2026-12-22 |
| Tanggal diterbitkan | Belum terbit; naskah baseline dipublikasikan untuk tinjauan |
| Tanggal tinjau berikutnya | Ditentukan setelah tinjauan internal |
| Bahasa utama | Bahasa Indonesia |
| Klasifikasi | Internal R&D — controlled; bagian yang dipublikasikan harus melalui pemeriksaan publikasi |
| Tujuan | Menerjemahkan doktrin HMS-001 menjadi peta domain dan fungsi organisasi yang dapat diinventarisasi, dimiliki, dievaluasi, dan diproporsionalkan |
| Ruang lingkup | Peta 12 domain dan 131 fungsi, dua belas Fungsi Fondasi Inti, profil penerapan proporsional, aturan kombinasi peran dan kontrol kompensasi, antarmuka antar-domain |
| Di luar ruang lingkup | Sub-fungsi dan prosedur operasional (HMS-008, HMS-009); kriteria dan skala pengukuran (HMS-003); formula, bobot, dan ambang keputusan (materi terkendali non-publik) |
| Audiens | Pengembang metodologi, konsultan, penilai, pemilik usaha, peninjau independen |
| Kata kunci | arsitektur fungsi, domain fungsi, fungsi fondasi inti, proporsionalitas, kontrol kompensasi, kepemilikan fungsi |
| Ringkasan | HMS-002 menyediakan peta kelengkapan fungsi organisasi sebagai terjemahan operasional dari doktrin HMS-001. Peta terdiri atas 12 domain yang dikelompokkan dalam empat kelompok kawal, dengan 131 fungsi yang masing-masing memiliki hasil utama dan bukti minimum. Dokumen ini menetapkan dua belas Fungsi Fondasi Inti sebagai lantai minimum yang wajib diperiksa pada setiap usaha, lima profil penerapan proporsional, aturan kombinasi peran beserta kontrol kompensasinya, serta antarmuka kritis antar-domain. Peta fungsi bersifat rancangan konseptual: keberadaan fungsi pada peta tidak menciptakan kewajiban hukum, dan pemetaan kewajiban hukum harus diverifikasi terhadap sumber resmi per yurisdiksi dan sektor. |
| Dokumen induk | Register Induk Dokumen HMS; HMS-001 Foundational Doctrine v1.0.0-draft |
| Dokumen turunan | HMS-003 dan seterusnya |
| Dependensi | HMS-001 (definisi, prinsip, proporsionalitas, kontrol kompensasi) |
| Referensi normatif | Tidak ada; seluruh referensi bersifat informatif |
| Referensi informatif | Daftar pada bagian Q dokumen ini |
| Pemilik rekaman | Pengelola Metodologi HMS |
| Lokasi rekaman | Repository publik (naskah baseline); rekaman penyusunan pada repositori privat terkendali |
| Persetujuan | Belum disetujui sebagai dokumen metodologi final |
| Status validasi | Belum divalidasi secara empiris |

> **Peringatan status:** Dokumen ini merupakan rancangan kerja metodologi yang sedang dikembangkan. Dokumen ini bukan standar internasional resmi, peraturan perundang-undangan, sertifikasi, akreditasi, atau bukti bahwa metodologi HMS telah tervalidasi. Peta fungsi dalam dokumen ini adalah alat bantu pemeriksaan kelengkapan, bukan daftar kewajiban hukum universal.

### Penjelasan sederhana

Jika HMS-001 adalah pondasi rumah, HMS-002 adalah denah ruangan. Denah ini mendaftar ruangan-ruangan (domain) dan pekerjaan yang biasanya harus ada di dalamnya (fungsi). Rumah kecil dan rumah besar tidak memiliki jumlah ruangan yang sama, tetapi pekerjaan penting — masak, mandi, tidur, buang air — tidak boleh lupa disiapkan tempatnya. HMS-002 membantu memastikan tidak ada pekerjaan penting yang terlupa, tanpa memaksa setiap usaha membangun rumah yang sama besar.

---

## B. Tujuan Dokumen

Dokumen ini menetapkan arsitektur fungsi HMS agar penilaian, diagnosis, dan perancangan organisasi dapat dilakukan secara sistematis dan konsisten.

Secara khusus, dokumen ini:
1. menyediakan peta lengkap domain dan fungsi organisasi sebagai bahasa bersama antara konsultan, penilai, dan organisasi;
2. menerjemahkan setiap prinsip HMS-001 ke dalam struktur fungsi yang dapat diperiksa;
3. menetapkan hasil utama dan bukti minimum untuk setiap fungsi agar penilaian berbasis bukti, bukan berbasis kesan;
4. mengoperasionalkan prinsip "minimum" melalui dua belas Fungsi Fondasi Inti dan lima profil penerapan proporsional;
5. menetapkan aturan kombinasi peran dan kontrol kompensasi untuk organisasi kecil;
6. memetakan antarmuka kritis antar-domain agar tidak ada pekerjaan yang hilang di sambungan antar-bagian;
7. menjadi basis penyusunan HMS-003 (pengukuran), HMS-006 (instrumen lapangan), HMS-008 (desain peran), HMS-009 (dokumentasi), dan HMS-010 (KPI);
8. menjaga batas klaim: peta fungsi bukan kewajiban hukum, bukan standar, dan bukan hasil validasi.

### Penjelasan sederhana

Dokumen ini menjawab pertanyaan: "pekerjaan penting apa saja yang biasanya harus ada di sebuah usaha, siapa yang sebaiknya memastikannya berjalan, dan apa bukti bahwa pekerjaan itu benar-benar berjalan?" Jawabannya disesuaikan ukurannya dengan organisasi yang diperiksa.

---

## C. Latar Belakang dan Masalah yang Dihadapi

Banyak organisasi tidak kekurangan semangat, produk, atau pelanggan. Yang sering tidak terlihat adalah lubang pada pekerjaan dasar: transaksi tidak tercatat, risiko tidak dikenali, kewajiban hukum tidak dipetakan, pengetahuan hanya ada di kepala satu orang, dan keputusan penting tidak meninggalkan jejak. Lubang seperti ini jarang terasa ketika usaha kecil, tetapi cepat menjadi krisis ketika usaha bertumbuh, mengambil pendanaan, memasuki sektor terregulasi, atau menghadapi sengketa.

Masalah yang hendak dibantu oleh arsitektur fungsi dapat muncul dalam bentuk:
- pekerjaan penting tidak pernah dinisbahkan ke siapa pun karena "tidak ada bagian yang mengurusnya";
- struktur organisasi ditiru dari perusahaan besar sehingga muncul jabatan tanpa fungsi, atau fungsi tanpa jabatan;
- fungsi dibangun penuh padahal konteksnya belum membutuhkan, sehingga membebani organisasi kecil;
- fungsi kritis diabaikan padahal konteksnya menuntut, misalnya keselamatan kerja atau pelindungan data pelanggan;
- pekerjaan berpindah-pindah pemilik tanpa serah terima, sehingga putus di antara dua bagian;
- penggabungan peran dilakukan diam-diam tanpa mengenali konflik kepentingannya.

Arsitektur fungsi HMS menyelesaikan masalah ini dengan cara yang proporsional: fungsi dikenali terlebih dahulu, baru diputuskan siapa yang menjalankannya, seberapa dalam, dan dengan kontrol pengganti apa bila digabungkan. Pendekatan ini sejalan dengan praktik yang diinformasikan oleh berbagai kerangka internasional — pendekatan proses dan struktur mutu (ISO 9001), tata kelola organisasi (ISO 37000), pengelolaan risiko (ISO 31000), dan pengendalian internal (COSO) — sebagaimana dijelaskan pada bagian Q; penyebutan kerangka tersebut bukan klaim kesesuaian atau sertifikasi.

### Analogi

Arsitektur fungsi seperti daftar periksa keselamatan penerbangan. Daftar itu tidak peduli pesawatnya kecil atau besar; ia memastikan pekerjaan penting tidak terlupa. Pilot tunggal pada pesawat kecil melakukan banyak pekerjaan sekaligus dengan urutan yang disiplin, sementara pesawat besar membaginya kepada banyak kru. Yang tidak boleh terjadi: pekerjaan keselamatan tidak dilakukan karena "pesawatnya kecil".

---

## D. Definisi dan Terminologi

Definisi berikut meneruskan dan merinci definisi HMS-001 bagian D. Istilah yang sudah didefinisikan di HMS-001 tidak diulang isinya, hanya dirujuk.

### D.1 Arsitektur Fungsi Universal

Peta kelengkapan fungsi organisasi yang disusun HMS sebagai kerangka pemeriksaan. "Universal" berarti diarahkan untuk dapat dipakai lintas konteks sebagai titik pemeriksaan, bukan berarti seluruh fungsi berlaku identik untuk semua organisasi.

### D.2 Domain Fungsi

Kelompok fungsi besar yang berbagi tujuan dan jenis pekerjaan yang sama. HMS-002 menetapkan 12 domain: GOV, LEG, RSK, FIN, TAX, MKT, PRD, OPS, HRM, TEC, QSE, dan ADM.

### D.3 Fungsi

Kelompok pekerjaan atau tanggung jawab yang diperlukan untuk menghasilkan, mengendalikan, mendukung, atau mengevaluasi hasil organisasi (meneruskan HMS-001 D.4). Pada HMS-002, setiap fungsi diberi kode, nama, hasil utama, dan bukti minimum.

### D.4 Sub-fungsi dan aktivitas

Pecahan fungsi menjadi pekerjaan yang lebih rinci dan prosedural. HMS-002 berhenti pada level fungsi. Pecahan sub-fungsi, prosedur, dan formulir ditetapkan pada HMS-008 dan HMS-009 agar dokumen tidak tumpang tindih.

### D.5 Fungsi kritis

Fungsi yang ketiadaan atau kegagalannya dapat mengganggu tujuan, keselamatan, kepatuhan hukum, atau keberlangsungan organisasi secara langsung. Kekritisan ditetapkan berdasarkan konteks organisasi, bukan berdasarkan nama fungsinya. Setiap domain punya sedikit sekali fungsi kritis; hampir semua fungsi bersifat penting namun tidak selalu kritis.

### D.6 Pemilik fungsi

Orang atau peran yang bertanggung jawab secara akuntabel atas hasil sebuah fungsi, termasuk memastikan fungsi berjalan, dilaporkan, dan diperbaiki. Pemilik fungsi dapat berbeda dari pelaksana: pemilik usaha dapat menjadi pemilik fungsi pajak sementara pelaksananya konsultan pajak eksternal.

### D.7 Kombinasi peran

Pemegangan lebih dari satu fungsi oleh satu orang atau satu peran pada organisasi kecil. Kombinasi diperbolehkan selama konflik kepentingannya dikenali dan dikendalikan sesuai HMS-001 bagian J dan bagian H dokumen ini.

### D.8 Kontrol kompensasi

Pengendalian pengganti yang diterapkan bila pemisahan tugas penuh tidak memungkinkan, misalnya persetujuan pihak kedua, rekonsiliasi berkala, pembatasan akses, peninjauan sampel, atau catatan keputusan. Kontrol kompensasi harus dicatat sebagai keputusan yang disengaja, bukan keadaan yang terjadi begitu saja.

### D.9 Profil penerapan

Tingkatan kedalaman penerapan arsitektur fungsi yang disesuaikan dengan konteks organisasi: ukuran, kompleksitas, sektor, kewajiban hukum, dan sumber daya. HMS-002 menetapkan lima profil kerja (P-0 sampai P-4) sebagai alat diskusi proporsionalitas, bukan kewajiban. Profil diuraikan pada bagian G.

### D.10 Antarmuka fungsi

Titik serah terima antara dua domain atau dua pemilik fungsi, beserta objek yang diserahterimakan. Kegagalan antarmuka adalah sumber kegagalan organisasi yang paling sering luput karena tidak dimiliki siapa pun.

### D.11 Fungsi internal, ditugaskan, dan dialihdayakan

Fungsi dapat dijalankan oleh pegawai internal, ditugaskan kepada orang tertentu secara eksplisit, atau dialihdayakan kepada penyedia eksternal. Alihdaya mengubah pelaksana, bukan menghilangkan tanggung jawab: pemilik fungsi tetap wajib memastikan hasilnya dan mengawasi penyedia. Kewajiban hukum yang melekat pada organisasi tidak berpindah kepada penyedia eksternal hanya karena pekerjaannya dialihdayakan.

### D.12 Bukti minimum

Bukti paling sederhana yang memadai untuk memeriksa bahwa sebuah fungsi berjalan, misalnya rekaman transaksi, catatan keputusan, atau bukti pemenuhan kewajiban. Bukti minimum pada HMS-002 adalah jenis bukti yang wajar dicari, bukan daftar wajib seragam; bentuk dan kedalamannya mengikuti konteks.

### D.13 Status fungsi dalam penilaian

Pada pemeriksaan, setiap fungsi wajib memiliki salah satu status berikut dengan alasannya:

| Status | Makna | Persyaratan |
|---|---|---|
| Aktif | Berjalan dan dapat dibuktikan | Bukti minimum tersedia |
| Direncanakan | Disengaja, dijadwalkan, belum berjalan | Rencana dan pemilik tercatat |
| Ditunda | Tidak dijalankan untuk sementara karena kapasitas atau prioritas | Alasan, dampak, dan tanggal tinjau ulang dicatat |
| Tidak relevan | Memang tidak dibutuhkan dalam konteks organisasi | Justifikasi konteks dicatat |
| Absen (kesenjangan) | Seharusnya ada pada profil penerapan, tetapi tidak ada | Dicatat sebagai temuan; diteruskan ke diagnosis HMS-007 |

Lima status ini mencegah dua kekeliruan sekaligus: fungsi yang lupa dianggap "tidak relevan", dan fungsi yang memang tidak relevan dipaksakan.

### D.14 Matriks domain–fungsi

Tabel domain dan fungsi pada bagian F dokumen ini. Matriks adalah isi inti HMS-002 dan menjadi acuan penyusunan instrumen HMS-006.

---
## E. Prinsip Penyusunan Arsitektur Fungsi

Sepuluh prinsip berikut mengikat cara peta fungsi dibaca, digunakan, dan dikembangkan. Setiap prinsip meneruskan prinsip doktrinal HMS-001 bagian H.

| No. | Prinsip | Ketentuan | Terusan dari HMS-001 |
|---:|---|---|---|
| 1 | Tujuan memilih fungsi | Fungsi yang dibangun dipilih berdasar tujuan dan risiko organisasi, bukan berdasar imitasi struktur perusahaan lain. | Prinsip 1 |
| 2 | Kelengkapan fungsi bukan jumlah orang | Peta menilai keberadaan dan keberjalanan fungsi, bukan banyaknya pegawai. Satu orang boleh memegang banyak fungsi dengan pengendalian yang layak. | Prinsip 2 |
| 3 | Satu pemilik akuntabel per fungsi | Setiap fungsi yang aktif harus memiliki satu pemilik akuntabel yang jelas, meski pelaksananya banyak. | Prinsip 3 |
| 4 | Kekritisan mengikuti konteks | Fungsi kritis ditetapkan dari analisis konteks dan risiko, bukan dari daftar nama. | Prinsip 4 |
| 5 | Kombinasi boleh, konflik dikendalikan | Penggabungan peran boleh dilakukan asalkan konflik kepentingannya dikenali dan kontrol kompensasinya diterapkan serta dicatat. | Prinsip 5 |
| 6 | Bukti minimum per fungsi | Setiap fungsi menetapkan bukti minimum. Klaim "fungsi berjalan" tanpa bukti tidak diterima dalam penilaian. | Prinsip 6 |
| 7 | Antarmuka dikelola | Serahterima antar-domain dipetakan dan dipantau, karena kegagalan sering terjadi di sambungan, bukan di bagian. | Prinsip 7 |
| 8 | Proporsionalitas melalui profil | Kedalaman penerapan ditetapkan lewat profil P-0 sampai P-4 sesuai konteks, dan profil bukan kewajiban. | Prinsip 4 dan 7 |
| 9 | Arsitektur hidup | Peta fungsi ditinjau saat tujuan, skala, risiko, teknologi, atau kewajiban hukum berubah. | Prinsip 10 |
| 10 | Ketidakhadiran harus eksplisit | Fungsi yang tidak dijalankan harus memiliki status "ditunda" atau "tidak relevan" dengan justifikasi; tidak ada fungsi yang absen diam-diam. | Prinsip 6 dan 10 |

---

## F. Peta Domain Fungsi

### F.0 Ikhtisar

Peta HMS-002 terdiri atas **12 domain** dan **131 fungsi**, dikelompokkan dalam **empat kelompok kawal**:

<div align="center">
<img src="../../assets/hms-functions.svg" alt="Peta 12 domain fungsi Hukum Minimum Usaha" width="100%">
</div>

| Kelompok kawal | Domain | Jumlah fungsi | Inti pengawasan |
|---|---|---:|---|
| A — Kawal Tata Kelola | GOV, LEG, RSK | 34 | Arah, ketaatan, dan pengendalian |
| B — Kawal Nilai Inti | MKT, PRD, OPS | 33 | Penghasilan pendapatan dan pengiriman nilai |
| C — Kawal Sumber Daya | FIN, TAX, HRM | 32 | Uang, kewajiban fiskal, dan manusia |
| D — Kawal Sistem dan Jaminan | TEC, QSE, ADM | 32 | Sistem, mutu–keselamatan–lingkungan, dan rekaman |
| **Total** | **12 domain** | **131** | |

Tiga cara membaca peta:

1. **Membaca per domain** untuk memeriksa keutuhan satu bidang, misalnya saat menilai fungsi keuangan.
2. **Membaca per profil penerapan** (bagian G) untuk memeriksa kecukupan minimum sesuai ukuran organisasi.
3. **Membaca per antarmuka** (bagian I) untuk memeriksa sambungan antar-bagian yang sering putus.

Peta ini disusun untuk usaha/bisnis dan dapat diperluas ke organisasi non-bisnis melalui penyesuaian konteks, sesuai isu terbuka HMS-001 bagian T butir 1.

### F.1 Domain GOV — Tata Kelola dan Strategi

**Kelompok:** A — Kawal Tata Kelola · **Fungsi:** 12

Domain ini memastikan organisasi punya arah, struktur keputusan, dan pengawasan. Domain GOV adalah domain yang menentukan apakah domain lain dikerjakan dengan sadar atau hanya mengikuti kebiasaan.

**Pertanyaan kunci domain:**
1. Apakah arah organisasi tertulis dan benar-benar dipakai saat mengambil keputusan?
2. Siapa memutuskan apa, sampai batas nominal dan risiko berapa?
3. Seberapa sering pemilik meninjau kemajuan, risiko, dan angka?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| GOV-01 | Penetapan visi, misi, nilai, dan tujuan | Pernyataan arah yang menjadi dasar keputusan | Dokumen tujuan dan rekaman kesepakatan pemilik |
| GOV-02 | Analisis konteks dan lingkungan usaha | Pemahaman pasar, pesaing, regulasi, dan teknologi | Catatan analisis berkala |
| GOV-03 | Perumusan strategi dan rencana usaha | Rencana berisi target, langkah, dan sumber daya | Rencana tertulis dan catatan tinjauan |
| GOV-04 | Perancangan dan penyesuaian struktur organisasi | Struktur dan peran sesuai kebutuhan saat ini | Bagan atau daftar peran dan catatan perubahannya |
| GOV-05 | Pengaturan kewenangan dan delegasi keputusan | Matriks siapa memutuskan apa dan sampai batas berapa | Matriks kewenangan dan contoh penerapannya |
| GOV-06 | Pengawasan kinerja organisasi | Tinjauan berkala atas kemajuan, angka, dan risiko | Catatan tinjauan dan keputusan tindak lanjut |
| GOV-07 | Pengelolaan pemangku kepentingan | Peta pemangku kepentingan dan rencana keterlibatan | Peta pemangku kepentingan dan catatan komunikasi |
| GOV-08 | Arah pengelolaan risiko korporat | Keputusan penerimaan dan perlakuan risiko besar | Rekaman keputusan risiko utama |
| GOV-09 | Etika organisasi dan kode etik | Standar perilaku yang berlaku bagi semua pihak dalam | Kode etik dan bukti sosialisasi |
| GOV-10 | Manajemen perubahan | Perubahan yang terencana dengan pemilik dan penilaian dampak | Rencana perubahan dan evaluasinya |
| GOV-11 | Reputasi dan komunikasi korporat | Suara resmi organisasi dan kesiapan menghadapi isu publik | Pedoman komunikasi dan rekaman penanganan isu |
| GOV-12 | Keberlanjutan dan rencana jangka panjang | Arah keberlanjutan ekonomi, sosial, dan lingkungan | Catatan arah keberlanjutan dan indikator utama |

**Catatan proporsionalitas (usaha mikro):** Pemilik usaha biasanya memegang seluruh domain GOV sendirian. HMS tidak menuntut dokumen manajemen strategis yang tebal; yang wajib diperiksa adalah tujuan tertulis sederhana, kebiasaan meninjau usaha secara berkala, dan catatan keputusan besar.

**Antarmuka penting:** GOV memberi arah dan kewenangan kepada semua domain; GOV menerima laporan risiko dari RSK dan laporan kinerja dari FIN, OPS, dan MKT.

**Risiko umum bila domain absen:** keputusan berubah-ubah mengikuti suasana, pertumbuhan tanpa arah, dan konflik kewenangan saat organisasi bertambah orangnya.

### F.2 Domain LEG — Hukum dan Kepatuhan

**Kelompok:** A — Kawal Tata Kelola · **Fungsi:** 12

Domain ini memastikan organisasi berdiri dan beroperasi secara sah, serta mengetahui kewajiban hukumnya. Domain LEG tidak menggantikan nasihat hukum profesional; ia memastikan pekerjaan kepatuhan tidak hilang.

**Pertanyaan kunci domain:**
1. Apakah badan usaha dan perizinan dasar serta sektoral sah dan masih berlaku?
2. Apakah kewajiban hukum organisasi telah dipetakan dari sumber resmi?
3. Apakah kontrak penting ditinjau dan disimpan sehingga dapat dipertahankan saat sengketa?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| LEG-01 | Legalisasi pendirian dan perizinan dasar | Badan usaha dan perizinan dasar yang sah | Dokumen pendirian/registrasi dan bukti perizinan |
| LEG-02 | Pemetaan kewajiban hukum | Register kewajiban per yurisdiksi dan sektor | Register kewajiban dengan rujukan sumber resmi |
| LEG-03 | Pemutakhiran perizinan sektoral | Izin tetap berlaku saat usaha berubah skala atau jenis | Catatan pemeriksaan berkala dan bukti pembaruan |
| LEG-04 | Manajemen kontrak | Kontrak ditinjau, disimpan, dan dipantau pelaksanaannya | Register kontrak dan bukti peninjauan |
| LEG-05 | Kepatuhan ketenagakerjaan | Hubungan kerja sesuai aturan dan program wajib terpenuhi | Dokumen kepegawaian dan bukti program wajib |
| LEG-06 | Pengelolaan kekayaan intelektual | Aset tidakwujud dilindungi dan tidak melanggar hak pihak lain | Catatan pendaftaran dan pemeriksaan penggunaan |
| LEG-07 | Privasi dan pelindungan data pribadi | Pemrosesan data pribadi sesuai kewajiban yang berlaku | Catatan dasar pemrosesan dan kebijakan privasi |
| LEG-08 | Penanganan sengketa | Sengketa ditangani terkendali dan terdokumentasi | Catatan kasus dan keputusan penanganan |
| LEG-09 | Perlindungan konsumen dan kepatuhan promosi | Klaim produk jujur dan sesuai aturan perlindungan konsumen | Catatan peninjauan materi promosi dan penanganan keluhan |
| LEG-10 | Anti-penyuapan dan integritas | Transaksi bersih dan larangan gratifikasi dipahami | Kebijakan integritas dan rekaman keputusan sensitif |
| LEG-11 | Pemenuhan pelaporan rutin kepada regulator | Laporan wajib terkirim tepat waktu | Kalender kewajiban dan bukti pelaporan |
| LEG-12 | Program pengelolaan kepatuhan | Kepatuhan dipantau, dievaluasi, dan diperbaiki | Rencana kepatuhan dan bukti pemeriksaan berkala |

**Catatan proporsionalitas (usaha mikro):** Usaha mikro tetap punya kewajiban hukum meski sederhana: legalitas dasar, pajak, dan aturan sektor yang relevan. HMS tidak meminta usaha mikro membangun "bagian hukum"; yang diperiksa adalah pemetaan kewajiban yang jujur dan penggunaan tenaga profesional pada saat yang tepat (pendirian, kontrak besar, sengketa).

**Antarmuka penting:** LEG menerima perubahan usaha dari GOV dan perubahan sektoral dari OPS/PRD; LEG mengalirkan register kewajiban ke semua domain; LEG bekerja erat dengan TAX (fiskal) dan HRM (ketenagakerjaan).

**Risiko umum bila domain absen:** izin mati saat usaha berubah, kontrak merugikan yang baru diketahui saat sengketa, sanksi administratif yang menumpuk tanpa disadari.

### F.3 Domain RSK — Risiko dan Pengendalian

**Kelompok:** A — Kawal Tata Kelola · **Fungsi:** 10

Domain ini memastikan risiko dikenali, diurutkan, dan dikendalikan, termasuk mengatur pemisahan tugas dan respons insiden. Domain RSK adalah tempat prinsip proporsionalitas paling terasa: kontrol berlebihan pada usaha kecil juga merupakan risiko.

**Pertanyaan kunci domain:**
1. Apa risiko lima teratas organisasi saat ini, dan siapa yang memegangnya?
2. Apakah ada kombinasi peran yang berbahaya dan belum dikompensasi?
3. Apa yang dilakukan organisasi ketika insiden terjadi — dan apakah pelajarannya dicatat?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| RSK-01 | Identifikasi dan register risiko | Risiko utama tercatat dengan pemiliknya | Register risiko |
| RSK-02 | Analisis dan penilaian risiko | Prioritas risiko berdasar dampak dan kemungkinan | Catatan penilaian risiko |
| RSK-03 | Perlakuan risiko dan kontrol | Kontrol dipilih, dijalankan, dan dipantau | Rencana perlakuan dan bukti kontrol |
| RSK-04 | Pemantauan dan pelaporan risiko | Perubahan risiko diketahui pengambil keputusan | Laporan risiko berkala |
| RSK-05 | Desain pemisahan tugas | Konflik kepentingan dikenali, dipisahkan, atau dikompensasi | Matriks peran dan catatan pengecualian |
| RSK-06 | Pengendalian internal proses kritis | Proses kritis memiliki titik kendali yang bekerja | Daftar kontrol dan bukti penerapan |
| RSK-07 | Penanganan insiden | Insiden ditangani cepat dan dipelajari | Log insiden dan tindak lanjutnya |
| RSK-08 | Respons terhadap kecurangan | Kecurangan dideteksi, ditangani, dan ditindaklanjuti | Prosedur respons dan catatan kasus |
| RSK-09 | Alih risiko dan asuransi | Risiko tertentu dialihkan bila layak dan terjangkau | Polis asuransi dan catatan evaluasi kebutuhan |
| RSK-10 | Evaluasi efektivitas pengendalian | Diketahui kontrol mana yang efektif dan mana yang hiasan | Hasil evaluasi dan perbaikan kontrol |

**Catatan proporsionalitas (usaha mikro):** Register risiko mikro boleh sederhana: satu halaman, lima risiko terbesar, satu pemilik per risiko, satu tindakan per risiko. Yang tidak boleh: tidak ada satu pun risiko yang ditulis, atau kontrol yang hanya ada di kepala pemilik.

**Antarmuka penting:** RSK melayani semua domain dengan register risiko dan kontrol; RSK menerima konteks bisnis dari GOV dan data insiden dari OPS, TEC, dan QSE.

**Risiko umum bila domain absen:** risiko dikenali setelah menjadi kerugian, kontrol dibangun dua kali untuk risiko yang sama sementara risiko besar tanpa kontrol.

### F.4 Domain FIN — Keuangan dan Akuntansi

**Kelompok:** C — Kawal Sumber Daya · **Fungsi:** 12

Domain ini memastikan setiap rupiah tercatat, dilaporkan, dan dikendalikan. FIN adalah domain yang paling sering menjadi titik lemah usaha yang sedang tumbuh, karena pencatatan manual yang dulu memadai tiba-tiba tidak memadai lagi.

**Pertanyaan kunci domain:**
1. Apakah catatan keuangan lengkap, tepat waktu, dan dapat direkonsiliasi dengan bank?
2. Apakah pemilik mengetahui laba rugi, arus kas, dan posisi kas secara berkala?
3. Apakah pembayaran memiliki aturan kewenangan, terlepas dari siapa yang membayar?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| FIN-01 | Pencatatan dan pembukuan transaksi | Transaksi tercatat lengkap dan tepat waktu | Jurnal/buku dan bukti transaksi |
| FIN-02 | Penyusunan laporan keuangan | Laba rugi, neraca, dan arus kas diketahui berkala | Laporan keuangan periodik |
| FIN-03 | Manajemen kas dan arus kas | Kas cukup untuk kewajiban dan operasi | Proyeksi arus kas dan rekam kas |
| FIN-04 | Penagihan dan piutang | Penjualan tertagih sesuai kesepakatan | Daftar piutang dan riwayat penagihan |
| FIN-05 | Pembayaran dan pengelolaan kewajiban | Utang dibayar sesuai jatuh tempo | Daftar kewajiban dan bukti pembayaran |
| FIN-06 | Penganggaran | Anggaran dipakai mengendalikan rencana | Anggaran dan perbandingan realisasi |
| FIN-07 | Pengendalian biaya dan profitabilitas | Diketahui biaya dan margin per produk atau layanan | Analisis biaya dan margin |
| FIN-08 | Pengelolaan aset dan penyusutan | Daftar aset dan nilai terpelihara | Daftar aset tetap dan catatan perubahannya |
| FIN-09 | Pengelolaan pendanaan dan pemodalan | Modal, pinjaman, dan dana investor dikelola sesuai kesepakatan | Rekaman kesepakatan pendanaan |
| FIN-10 | Rekonsiliasi dan verifikasi keuangan | Saldo catatan, bank, dan fisik cocok secara berkala | Dokumen rekonsiliasi berkala |
| FIN-11 | Kebijakan keuangan dan batas kewenangan | Aturan pengeluaran dan pembayaran jelas dan dipakai | Kebijakan tertulis dan bukti penerapannya |
| FIN-12 | Audit dan peninjauan keuangan | Catatan keuangan diperiksa oleh pihak yang tepat | Hasil audit/review dan tindak lanjutnya |

**Catatan proporsionalitas (usaha mikro):** Pencatatan mikro boleh memakai aplikasi sederhana atau buku kas; yang diperiksa adalah keutuhan transaksi, pemisahan uang usaha dari uang pribadi, dan kebiasaan menutup buku berkala. Rekonsiliasi bank adalah kontrol kompensasi paling murah untuk pemisahan tugas yang tidak memungkinkan.

**Antarmuka penting:** FIN menerima data transaksi dari OPS dan MKT, data payroll dari HRM, dan mengalirkan angka ke GOV (keputusan) dan TAX (fiskal).

**Risiko umum bila domain absen:** kas habis tanpa tahu kapan dan kenapa, laba di atas kertas tetapi krisis di rekening, dan keputusan pendanaan tanpa dasar angka.

### F.5 Domain TAX — Perpajakan

**Kelompok:** C — Kawal Sumber Daya · **Fungsi:** 8

Domain ini memastikan kewajiban fiskal dipenuhi, buktinya tersimpan, dan risiko pajak dikelola. Perpajakan dipisahkan dari FIN karena jenis bukti, tenggat, dan konsekuensinya berbeda: kesalahan pajak adalah kesalahan terhadap regulator, bukan hanya kesalahan catatan.

**Pertanyaan kunci domain:**
1. Apakah registrasi, penyetoran, dan pelaporan pajak terpenuhi tepat waktu?
2. Apakah bukti potong dan dokumen pendukung tersimpan dan dapat ditelusuri?
3. Bagaimana organisasi memantau perubahan aturan yang mempengaruhinya?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| TAX-01 | Registrasi dan administrasi pajak | Terdaftar dan data administrasi fiskal benar | Bukti registrasi dan data administrasi |
| TAX-02 | Perhitungan, penyetoran, dan pelaporan pajak | Kewajiban dipenuhi tepat waktu dan benar | Bukti penyetoran dan bukti pelaporan |
| TAX-03 | Pemotongan dan pemungutan atas pihak ketiga | Kewajiban pemotongan/pemungutan terpenuhi | Bukti potong dan laporannya |
| TAX-04 | Manajemen bukti dan dokumen pajak | Dokumen pajak tersimpan dan dapat ditelusuri | Arsip pajak teratur |
| TAX-05 | Penggunaan fasilitas dan insentif pajak | Insentif digunakan benar bila syaratnya terpenuhi | Kajian kelayakan dan dokumen penggunaan |
| TAX-06 | Pengelolaan risiko dan koreksi pajak | Risiko pajak dikenali; koreksi ditangani terkendali | Catatan koreksi, keberatan, atau penyelesaian |
| TAX-07 | Pemantauan perubahan aturan pajak | Perubahan aturan dipahami dan diterapkan | Catatan pemantauan dan penyesuaian |
| TAX-08 | Koordinasi dengan penasihat pajak | Penasihat kompeten digunakan sesuai kebutuhan | Rekaman penugasan dan hasil pekerjaan |

**Catatan proporsionalitas (usaha mikro):** Banyak usaha mikro menggunakan layanan penasihat pajak atau mekanisme pajak yang disederhanakan oleh negara. HMS memeriksa bukan pilihan mekanismenya, melainkan kesungguhan memenuhi tenggat dan menyimpan bukti.

**Antarmuka penting:** TAX menerima data transaksi dari FIN dan data payroll dari HRM; TAX mengembalikan posisi fiskal ke FIN untuk rekonsiliasi.

**Risiko umum bila domain absen:** denda yang menumpuk diam-diam, insentif yang hangus karena dokumen tidak lengkap, dan catatan pajak yang menghambat saat due diligence pendanaan.

### F.6 Domain MKT — Pasar, Pemasaran, dan Pelanggan

**Kelompok:** B — Kawal Nilai Inti · **Fungsi:** 12

Domain ini memastikan organisasi mengenal pasarnya, menjual, dan menjaga hubungan dengan pelanggan. MKT adalah sumber pendapatan; kualitas domain lain pada akhirnya diuji oleh kemampuan MKT menjanjikan dan menyelesaikan transaksi secara jujur.

**Pertanyaan kunci domain:**
1. Untuk siapa organisasi menjual dan apa janjinya?
2. Apakah harga menutup biaya dan sesuai nilai yang dijanjikan?
3. Apa yang terjadi ketika pelanggan berkeluh — dan apakah keluhan dipelajari?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| MKT-01 | Riset pasar dan intelijen pasar | Kebutuhan, perilaku, dan pesaing dipahami | Catatan riset berkala |
| MKT-02 | Segmentasi dan penentuan sasaran | Segmen dan sasaran pasar dinyatakan jelas | Catatan strategi sasaran |
| MKT-03 | Nilai tawaran dan penetapan harga | Harga menutup biaya dan sesuai nilai yang dijanjikan | Kajian harga dan catatan revisinya |
| MKT-04 | Merek dan identitas | Identitas konsisten dan penggunaannya sah | Pedoman identitas dan bukti pendaftaran (LEG-06) |
| MKT-05 | Kanal dan aktivasi pemasaran | Kanal dipilih dengan sengaja dan dijalankan | Rencana kanal dan hasil aktivitas |
| MKT-06 | Penjualan dan pengelolaan transaksi | Transaksi berjalan, tercatat, dan tertagih | Rekaman penjualan dan bukti transaksi |
| MKT-07 | Pengelolaan hubungan pelanggan | Data dan interaksi pelanggan terpelihara | Catatan pelanggan dan riwayat interaksi |
| MKT-08 | Layanan pelanggan dan penanganan keluhan | Keluhan ditangani dan menjadi masukan perbaikan | Log keluhan dan penyelesaiannya |
| MKT-09 | Pengukuran kepuasan dan loyalitas | Kepuasan diukur berkala, bukan dikira | Hasil survei atau umpan balik terdokumentasi |
| MKT-10 | Kemitraan dan distribusi | Mitra dan jalur distribusi dikelola | Perjanjian dan penilaian mitra berkala |
| MKT-11 | Etika promosi dan kepatuhan iklan | Promosi jujur dan sesuai aturan | Catatan peninjauan materi promosi |
| MKT-12 | Analisis performa pemasaran dan penjualan | Diketahui kanal dan produk paling efektif | Laporan analitik berkala |

**Catatan proporsionalitas (usaha mikro):** Usaha mikro sering menjual melalui satu kanal dan menjalankan pemasaran secara intuitif. HMS tidak memaksa kerangka pemasaran formal; yang diperiksa adalah kejelasan sasaran, kejujuran promosi, dan pencatatan penjualan yang menghubungkan MKT dengan FIN.

**Antarmuka penting:** MKT menerima kesiapan produk dari PRD dan kapasitas dari OPS; MKT mengalirkan komitmen pelanggan ke OPS dan data transaksi ke FIN.

**Risiko umum bila domain absen:** promosi menjanjikan yang tidak bisa dikirim, penjualan tidak tercatat, dan pertumbuhan kanal tanpa mengetahui mana yang menguntungkan.
### F.7 Domain PRD — Produk, Layanan, dan Inovasi

**Kelompok:** B — Kawal Nilai Inti · **Fungsi:** 10

Domain ini memastikan organisasi menawarkan produk atau layanan yang dirancang dengan sengaja, diuji sebelum dijual, dan terus diperbaiki. PRD menjawab pertanyaan "apa yang sebenarnya kita jual dan seberapa layak?"

**Pertanyaan kunci domain:**
1. Apakah desain produk memenuhi kebutuhan yang nyata, bukan kebutuhan yang diasumsikan?
2. Apakah produk diuji layak sebelum ditawarkan?
3. Ke mana umpan balik pelanggan mengalir, dan siapa yang bertindak atasnya?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| PRD-01 | Konsep dan desain produk/layanan | Produk dirancang berdasar kebutuhan yang jelas | Dokumen desain atau spesifikasi |
| PRD-02 | Pengelolaan siklus hidup produk | Tahap produk (baru, tumbuh, matang) diketahui dan dikelola | Peta siklus dan catatan keputusan |
| PRD-03 | Riset dan pengembangan | Perbaikan produk berbasis percobaan, bukan tebakan | Rekaman kegiatan riset dan hasilnya |
| PRD-04 | Pengelolaan portofolio produk | Kombinasi produk sehat: tidak semua bergantung pada satu | Kajian portofolio berkala |
| PRD-05 | Pengujian kelayakan sebelum rilis | Produk layak dijual sebelum ditawarkan | Hasil uji dan kriteria kelulusan |
| PRD-06 | Pipeline inovasi | Ide dicatat, diseleksi, dan diambil keputusannya | Daftar ide dan catatan keputusan |
| PRD-07 | Dokumentasi produk | Manual dan dokumentasi tersedia dan terbarui | Dokumentasi produk terkini |
| PRD-08 | Aliran umpan balik pengguna | Masukan pelanggan dipakai untuk pengembangan | Rekaman umpan balik dan perubahan yang mengikutinya |
| PRD-09 | Pengelolaan konten produk digital | Informasi produk di kanal digital akurat | Daftar konten dan catatan pemutakhiran |
| PRD-10 | Penghentian produk | Produk lama dihentikan terkendali dengan komunikasi yang layak | Rencana penghentian dan bukti komunikasi |

**Catatan proporsionalitas (usaha mikro):** Usaha mikro sering berangkat dari produk yang sudah berjalan. HMS memeriksa kualitas kesadaran: apakah perubahan produk dilakukan berdasarkan umpan balik dan pengujian, atau murni mengikuti selera sesaat. Dokumen desain boleh sederhana satu halaman; yang penting ada dan dipakai.

**Antarmuka penting:** PRD menyerahkan produk yang siap ke MKT untuk dijanjikan dan ke OPS untuk dikirim; PRD menerima umpan balik dari MKT dan data kualitas dari QSE.

**Risiko umum bila domain absen:** produk yang berubah terus tanpa arah, cacat produk yang berulang, dan kejutan ketika produk utama mulai tidak diminati.

### F.8 Domain OPS — Operasi dan Rantai Pasok

**Kelompok:** B — Kawal Nilai Inti · **Fungsi:** 11

Domain ini memastikan janji kepada pelanggan ditepati: barang diproduksi atau layanan dikerjakan, dikirim, dan mutunya terjaga dengan biaya yang sehat. OPS adalah tempat "janji bertemu kemampuan".

**Pertanyaan kunci domain:**
1. Apakah organisasi sanggup memenuhi pesanan pada kapasitas dan waktu yang dijanjikan?
2. Apakah pemasok dan stok dikelola sehingga pekerjaan tidak berhenti mendadak?
3. Apakah mutu keluaran diperiksa, bukan diasumsikan?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| OPS-01 | Perencanaan operasi dan kapasitas | Kapasitas disesuaikan dengan permintaan | Rencana operasi |
| OPS-02 | Pengadaan dan pemilihan pemasok | Pemasok dipilih berdasar kriteria yang jelas | Kriteria pilihan dan rekaman penilaian |
| OPS-03 | Pengelolaan kinerja pemasok | Kinerja pemasok dipantau dan dibicarakan | Catatan penilaian pemasok berkala |
| OPS-04 | Pengelolaan persediaan | Stok cukup tanpa menumpuk dan mati | Catatan stok dan hasil opname |
| OPS-05 | Pengiriman produk dan layanan | Pesanan dihasilkan dan diserahterimakan sesuai janji | Rekaman pesanan dan bukti serah terima |
| OPS-06 | Logistik dan distribusi | Barang bergerak dengan biaya dan waktu yang masuk akal | Rekaman pengiriman |
| OPS-07 | Pengendalian mutu operasional | Standar keluaran diperiksa pada titik yang tepat | Hasil pemeriksaan mutu terdokumentasi |
| OPS-08 | Perawatan aset dan peralatan | Alat dan fasilitas produksi siap pakai | Jadwal dan log perawatan |
| OPS-09 | Pengukuran kinerja operasi | Kecepatan, kualitas, dan biaya operasi diketahui | Indikator operasi dan tinjauannya |
| OPS-10 | Penjadwalan dan pengendalian alur kerja | Antrian pekerjaan terkendali, tidak menumpuk di satu titik | Jadwal dan catatan alur kerja |
| OPS-11 | Kapasitas eksternal dan subkontrak | Pekerjaan yang dialihkan ke pihak lain dikelola | Perjanjian dan penilaian pelaksana subkon |

**Catatan proporsionalitas (usaha mikro):** Pada usaha mikro, pemilik sering sekaligus operasional. HMS memeriksa hal yang paling sering hilang: bukti serah terima pesanan dan catatan stok. Keduanya adalah penghubung langsung dengan FIN-01; tanpa keduanya, pembukuan menjadi tebakan.

**Antarmuka penting:** OPS menerima komitmen dari MKT dan spesifikasi dari PRD; OPS mengirim data transaksi, stok, dan serah terima ke FIN; OPS menerapkan standar mutu dan K3 dari QSE.

**Risiko umum bila domain absen:** janji yang gagal saat permintaan naik, stok menumpuk di tempat yang salah, dan cacat terulang karena tidak ada titik periksa.

### F.9 Domain HRM — Sumber Daya Manusia dan Budaya

**Kelompok:** C — Kawal Sumber Daya · **Fungsi:** 12

Domain ini memastikan organisasi memperoleh, mengelola, dan mempertahankan orang yang tepat, dengan hubungan kerja yang sah dan lingkungan yang sehat. HRM juga menjaga pengetahuan agar tidak hilang bersama kepindahan orang.

**Pertanyaan kunci domain:**
1. Apakah setiap orang memiliki peran yang jelas dan dasar hubungan kerja yang sah?
2. Apakah gaji dan hak karyawan dikelola benar dan tepat waktu?
3. Apa yang terjadi pada pekerjaan ketika orang kunci keluar?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| HRM-01 | Perencanaan kebutuhan SDM | Kebutuhan peran dan kapasitas diketahui | Rencana kebutuhan SDM |
| HRM-02 | Rekrutmen dan seleksi | Orang yang cocok dipilih dengan proses yang adil | Prosedur seleksi dan rekaman keputusan |
| HRM-03 | Kontrak kerja dan administrasi kepegawaian | Hubungan kerja sah dan terdokumentasi | Kontrak kerja dan berkas pegawai |
| HRM-04 | Penggajian dan tunjangan | Gaji, tunjangan, dan program wajib dibayar benar | Rekaman payroll dan bukti pembayaran |
| HRM-05 | Orientasi dan pelatihan | Orang baru paham pekerjaan dan standarnya | Materi orientasi dan rekaman pelatihan |
| HRM-06 | Manajemen kinerja | Kinerja dibicarakan dan ditindaklanjuti | Hasil evaluasi dan rencana tindak lanjut |
| HRM-07 | Kesejahteraan dan relasi karyawan | Hak dan kesejahteraan dikelola secara layak | Kebijakan kesejahteraan dan rekaman penerapan |
| HRM-08 | Disiplin dan penanganan masalah kinerja | Masalah ditangani adil dan berprosedur | Prosedur disiplin dan rekaman kasus |
| HRM-09 | Kepindahan dan alih pengetahuan | Pengetahuan penting tidak hilang saat orang keluar | Ceklis offboarding dan hasil serah terima |
| HRM-10 | Budaya dan keterlibatan | Lingkungan kerja sehat dan terjaga | Kajian/survei budaya dan tindakan mengikutinya |
| HRM-11 | Anti-diskriminasi dan anti-pelecehan | Tempat kerja aman dan salur pelaporan tersedia | Kebijakan dan salur pelaporan yang bekerja |
| HRM-12 | Kesinambungan peran kunci | Peran kunci memiliki rencana penggantian | Peta peran kunci dan rencana penggantian |

**Catatan proporsionalitas (usaha mikro):** Usaha mikro tanpa karyawan dapat menandai fungsi HRM sebagai "tidak relevan dengan justifikasi" — kecuali menggunakan tenaga lepas/kontrak, yang tetap menuntut perjanjian yang jelas. Begitu ada orang pertama, HRM-03 dan HRM-04 menjadi kritis: kesalahan paling mahal di usaha kecil adalah hubungan kerja yang tidak sah.

**Antarmuka penting:** HRM mengirim data payroll ke FIN dan TAX; HRM menerima standar perilaku dari GOV (kode etik) dan standar keselamatan dari QSE.

**Risiko umum bila domain absen:** sengketa ketenagakerjaan yang mahal, pengetahuan hilang bersama orang yang keluar, dan lingkungan kerja yang tidak sehat diam-diam merusak mutu.

### F.10 Domain TEC — Teknologi, Data, dan Keamanan Informasi

**Kelompok:** D — Kawal Sistem dan Jaminan · **Fungsi:** 12

Domain ini memastikan sistem yang dipakai usaha dikelola, data terlindungi, dan risiko teknologi dikendalikan — termasuk risiko baru dari otomasi dan kecerdasan buatan. Hampir semua fungsi lain kini berjalan di atas TEC; kegagalan TEC merambat ke semuanya.

**Pertanyaan kunci domain:**
1. Apa sistem penting usaha ini dan apa yang terjadi bila masing-masing mati sehari?
2. Apakah data penting dicadangkan dan pemulihannya pernah diuji?
3. Siapa boleh mengakses apa, dan apakah hak akses ditinjau?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| TEC-01 | Rencana dan arah teknologi | Keputusan teknologi mengikuti kebutuhan usaha | Rencana/keputusan teknologi |
| TEC-02 | Pengadaan dan pemeliharaan sistem | Sistem yang dipakai terdaftar dan terkelola | Daftar sistem, lisensi, dan kontraknya |
| TEC-03 | Infrastruktur dan konektivitas | Perangkat dan jaringan siap digunakan | Inventaris dan catatan pemeliharaan |
| TEC-04 | Keamanan informasi dasar | Hak akses, kata sandi, dan akun dikendalikan | Kebijakan akses dan bukti penerapan |
| TEC-05 | Pencadangan dan pemulihan data | Data penting dicadangkan dan pemulihan diuji | Jadwal cadangan dan bukti uji pulihkan |
| TEC-06 | Pengelolaan data dan kualitasnya | Data akurat, konsisten, dan dapat dipercaya | Praktik pengelolaan data dan pemeriksaannya |
| TEC-07 | Perlindungan teknis data pribadi | Data pribadi dilindungi secara teknis | Kontrol teknis dan catatannya (berpasangan dengan LEG-07) |
| TEC-08 | Dukungan pengguna | Kendala teknis ditangani dan dicatat | Salur pelaporan dan log penanganan |
| TEC-09 | Manajemen perubahan sistem | Perubahan sistem diuji sebelum dipakai | Rekaman perubahan dan hasil uji |
| TEC-10 | Kepemilikan dan kehadiran digital | Domain, situs, dan akun resmi terkontrol dan tidak hilang | Daftar aset digital dan kepemilikannya |
| TEC-11 | Tata kelola otomasi dan penggunaan AI | Penggunaan otomasi/AI disengaja, diawasi, dan etis | Pedoman penggunaan dan evaluasi berkala |
| TEC-12 | Respons insiden keamanan | Insiden teknis ditangani cepat dan dipelajari | Prosedur respons dan log insiden |

**Catatan proporsionalitas (usaha mikro):** Usaha mikro pun sudah penuh teknologi: akun email bisnis, media sosial, aplikasi kasir. Dua kegagalan paling murah dicegah: pencadangan data (TEC-05) dan kepemilikan akun/domain yang tercatat (TEC-10) — akun bisnis yang terikat pada akun pribadi mantan karyawan adalah kegagalan klasik.

**Antarmuka penting:** TEC melayani semua domain; TEC bekerja berpasangan dengan LEG-07 (hukumnya) untuk privasi, dan dengan RSK-07/RSK-08 untuk insiden.

**Risiko umum bila domain absen:** data hilang permanen, akun usaha tidak bisa diakses lagi, dan keputusan teknologi yang mahal tapi tidak menjawab masalah.

### F.11 Domain QSE — Mutu, Keselamatan Kerja, dan Lingkungan

**Kelompok:** D — Kawal Sistem dan Jaminan · **Fungsi:** 10

Domain ini memastikan janji mutu dipenuhi secara sistematis, tempat kerja aman, dan dampak lingkungan dikelola. QSE adalah domain jaminan: ia tidak menghasilkan pendapatan langsung, tetapi menjaga agar pendapatan tidak berhenti karena kecelakaan, cacat berulang, atau sanksi.

**Pertanyaan kunci domain:**
1. Apa janji mutu organisasi, dan bagaimana janji itu diukur?
2. Apa bahaya kerja yang nyata di tempat kerja ini dan bagaimana dikendalikan?
3. Apakah masalah mutu/K3 ditangani sampai akar penyebabnya?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| QSE-01 | Sistem mutu dan standar layanan | Janji mutu didefinisikan dan berlaku | Kebijakan/standar mutu |
| QSE-02 | Pemantauan dan pengukuran mutu | Mutu diukur pada titik yang bermakna | Data mutu dan tinjauannya |
| QSE-03 | Keselamatan dan kesehatan kerja | Bahaya dikenali dan dikendalikan | Identifikasi bahaya dan prosedur pengendalian |
| QSE-04 | Pengelolaan dampak lingkungan | Dampak dikenali dan dikelola | Catatan dampak dan tindakan |
| QSE-05 | Kepatuhan regulasi mutu/K3/lingkungan | Aturan sektoral terpenuhi | Register kewajiban dan bukti pemenuhan |
| QSE-06 | Ketidaksesuaian dan tindakan korektif | Masalah ditangani sampai akar penyebab | Rekaman ketidaksesuaian dan tindakannya |
| QSE-07 | Audit internal mutu/QSE | Praktik diperiksa berkala oleh pihak yang tepat | Rencana audit dan hasilnya |
| QSE-08 | Kesadaran dan pelatihan mutu-K3 | Semua pihak paham standar yang berlaku | Rekaman sosialisasi dan pelatihan |
| QSE-09 | Efisiensi sumber daya dan limbah | Penggunaan sumber daya bijak dan limbah terkelola | Catatan penggunaan dan penanganan |
| QSE-10 | Perbaikan berkelanjutan | Perbaikan berjalan sistematis, bukan karena insiden saja | Agenda perbaikan dan hasilnya |

**Catatan proporsionalitas (usaha mikro):** Standar mutu mikro boleh sesederhana daftar "ciri kerja yang benar" yang disepakati semua pelaksana. K3 tidak boleh ditunda karena usaha kecil: satu kecelakaan dapat mengakhiri usaha. Prinsip proporsionalitas mengatur kedalaman kontrol, bukan keberadaannya pada pekerjaan yang berisiko.

**Antarmuka penting:** QSE menyerahkan standar mutu ke OPS dan standar perilaku ke HRM; QSE menerima data ketidaksesuaian dari OPS dan insiden dari RSK.

**Risiko umum bila domain absen:** cacat berulang yang mengikis pelanggan, kecelakaan kerja yang berakhir sengketa, dan sanksi regulasi yang tidak disiapkan.

### F.12 Domain ADM — Administrasi, Fasilitas, dan Kesinambungan

**Kelompok:** D — Kawal Sistem dan Jaminan · **Fungsi:** 10

Domain ini menjaga "dapur organisasi": rekaman, fasilitas, keputusan tertulis, dan kemampuan tetap berjalan saat terganggu. ADM sering dianggap pekerjaan rendah; pada kenyataannya, hampir semua sengketa dan pemeriksaan regulator berakhir di kualitas rekaman.

**Pertanyaan kunci domain:**
1. Bisakah organisasi menemukan rekaman penting dalam lima menit?
2. Apakah keputusan penting tertulis dan dapat ditelusuri?
3. Apa rencana organisasi bila proses penting terganggu hari ini?

| Kode | Fungsi | Hasil utama | Bukti minimum |
|---|---|---|---|
| ADM-01 | Administrasi umum dan arsip | Surat dan berkas teratur dan mudah dicari | Sistem arsip yang bekerja |
| ADM-02 | Pengelolaan rekaman dan retensi | Rekaman penting dipelihara sesuai jangka wajibnya | Daftar rekaman dan masa simpannya |
| ADM-03 | Fasilitas dan tempat kerja | Tempat kerja layak dan terpelihara | Catatan pemeliharaan fasilitas |
| ADM-04 | Keamanan fisik dan pengendalian akses | Akses fisik ke tempat dan aset dikendalikan | Daftar akses dan kebijakannya |
| ADM-05 | Dokumentasi keputusan dan rapat | Keputusan penting tertulis dan ditindaklanjuti | Notulen dan daftar keputusan |
| ADM-06 | Korespondensi dan komunikasi resmi | Surat resmi dikelola dan terlacak | Register surat masuk/keluar |
| ADM-07 | Rencana kesinambungan dasar | Proses penting punya rencana saat terganggu | Rencana dasar dan kontak darurat |
| ADM-08 | Pengelolaan kontrak layanan pendukung | Vendor pendukung terdaftar dan dikelola | Register kontrak layanan |
| ADM-09 | Kalender kewajiban administratif | Tenggat administratif tidak terlewat | Kalender kewajiban dan bukti pemenuhan |
| ADM-10 | Pengelolaan kegiatan internal | Kegiatan organisasi berjalan tertata | Rencana kegiatan dan evaluasinya |

**Catatan proporsionalitas (usaha mikro):** Arsip mikro boleh berupa folder digital beraturan dan kotak berkas; yang diperiksa adalah kebiasaan menyimpan dan kemampuan menemukan kembali. Rekaman keputusan penting — perjanjian bagi hasil, kesepakatan komisi, keputusan harga — adalah perlindungan paling murah untuk hubungan kemitraan.

**Antarmuka penting:** ADM melayani semua domain dengan rekaman dan kalender kewajiban; ADM bekerja berpasangan dengan TEC-05 (cadangan digital) dan QSE-03 (keselamatan fasilitas).

**Risiko umum bila domain absen:** berkas hilang saat paling dibutuhkan, tenggat terlewat tanpa ada yang sadar, dan usaha berhenti lama saat terjadi gangguan kecil.

---

## G. Profil Penerapan Proporsional

### G.1 Pendekatan

Prinsip "minimum" HMS-001 D.13 dioperasionalkan melalui dua alat:

1. **Fungsi Fondasi Inti (FFI):** dua belas fungsi — satu dari setiap domain — yang paling sering menjadi penyebab kegagalan ketika absen. FFI adalah lantai pemeriksaan: pada setiap penilaian, dua belas fungsi ini wajib memiliki status (aktif, direncanakan, ditunda, tidak relevan, atau absen) beserta buktinya.
2. **Profil penerapan (P-0 sampai P-4):** pola kedalaman penerapan sesuai konteks. Profil adalah alat diskusi dan pemetaan, bukan kewajiban hukum dan bukan sertifikasi tahap.

Keduanya menjawab kebingungan klasik: "usaha sekecil apa pun harus punya apa?" dan "usaha sebesar apa pun tidak boleh lupa apa?"

### G.2 Dua Belas Fungsi Fondasi Inti (FFI)

| No. | Kode | Fungsi | Mengapa kritis |
|---:|---|---|---|
| 1 | GOV-01 | Tujuan dan arah | Semua keputusan butuh dasar arah; tanpa itu, usaha berjalan mengikuti suasana |
| 2 | LEG-01 | Legalitas dan perizinan dasar | Legalitas adalah hak hidup usaha; bermula dan berakhir di sini |
| 3 | RSK-01 | Register risiko | Risiko yang tidak ditulis tidak pernah dikelola |
| 4 | FIN-01 | Pencatatan transaksi | Seluruh keputusan keuangan dan pajak berdiri di atas pencatatan |
| 5 | TAX-02 | Pemenuhan pajak inti | Kewajiban terhadap negara dengan tenggat dan sanksi yang pasti |
| 6 | MKT-06 | Penjualan dan pencatatan transaksi | Tanpa penjualan tertata, usaha tidak menghasilkan pendapatan yang dapat dikelola |
| 7 | PRD-01 | Desain produk/layanan | Produk tanpa definisi yang jelas tidak dapat dijaga mutunya |
| 8 | OPS-05 | Pengiriman produk/layanan | Janji kepada pelanggan ditepati atau di sini |
| 9 | HRM-03 | Administrasi kepegawaian | Sahnya hubungan kerja; kritis begitu ada orang pertama |
| 10 | TEC-05 | Pencadangan data | Kegagalan data adalah kegagalan yang tidak dapat dinegosiasikan |
| 11 | QSE-01 | Standar mutu | Janji mutu yang tidak didefinisikan tidak dapat dipertahankan |
| 12 | ADM-01 | Arsip dan rekaman | Bukti pada akhirnya berbentuk rekaman; rekaman hilang, bukti hilang |

FFI bukan daftar kewajiban hukum. HRM-03, misalnya, berstatus "tidak relevan dengan justifikasi" pada usaha tanpa karyawan. Yang wajib adalah pemeriksaannya, bukan keberadaannya.

### G.3 Lima Profil Penerapan

| Profil | Konteks umum | Fokus arsitektur | Pola kepemilikan | Kontrol kompensasi khas |
|---|---|---|---|---|
| P-0 Solo/Mikro | Pemilik tunggal atau tim sangat kecil; transaksi sederhana | 12 FFI aktif dengan bukti sederhana; fungsi lain dinisbahkan statusnya | Pemilik memegang hampir semua fungsi | Pemisahan akun usaha-pribadi, catatan keputusan, tinjauan eksternal berkala |
| P-1 Mikro–Kecil | Beberapa karyawan; transaksi meningkat; kewajiban pajak dan ketenagakerjaan nyata | FFI ditambah fungsi kritis operasi dan hukum | Kombinasi peran terdokumentasi; pakar eksternal pada pajak/hukum | Rekonsiliasi berkala, persetujuan pemilik pada transaksi tertentu |
| P-2 Kecil–Menengah | Tim fungsional mulai terbentuk; pelanggan berulang dan kontrak B2B | Sebagian besar domain punya pemilik dan bukti berkala | Beberapa pemegang kunci; pemisahan kas–pembelian dimulai | Pemisahan tugas pada titik keuangan, peninjauan sampel |
| P-3 Menengah–Besar | Multi-unit atau multi-kanal; kewajiban lebih banyak; dana eksternal | Seluruh domain aktif; antarmuka dikelola formal | Pemilik fungsi jelas; manajemen berjenjang dengan matriks kewenangan | Audit internal, tinjauan kinerja periodik terdokumentasi |
| P-4 Besar/Terregulasi | Sektor terregulasi, data sensitif, multi-yurisdiksi | Penuh, ditambah pemetaan kewajiban sektoral dan lintas negara | Fungsi spesialis dan komite; kepatuhan formal | Audit independen, program kepatuhan, uji kesinambungan |

### G.4 Aturan memakai profil

1. Profil ditetapkan dari konteks nyata: ukuran, jumlah orang, jenis transaksi, sektor, kewajiban hukum, dan dana pihak ketiga — bukan dari ambisi atau kebanggaan.
2. Organisasi boleh berada "di antara dua profil"; yang wajib adalah kesepakatan eksplisit profil mana yang dipakai sebagai lantai pemeriksaan.
3. Pindah profil bukan prestasi untuk dipamerkan, melainkan akibat dari berubahnya konteks; pemicu perubahan diatur pada G.5.
4. Kedalaman bukti mengikuti profil: bukti P-0 boleh sederhana, bukan bentuknya yang wajib disamakan antar-profil.

### G.5 Pemicu peninjauan arsitektur

Arsitektur fungsi wajib ditinjau ulang ketika salah satu terjadi:
- menambah karyawan pertama, karyawan kesepuluh, atau lompatan kepala baru;
- menerima dana pihak ketiga (pinjaman, investasi, hibah, kontrak pemerintah);
- membuka lokasi, kanal, atau unit baru;
- memasuki sektor terregulasi atau menangani data pribadi dalam volume baru;
- kontrak B2B besar dengan kewajiban penjaminan;
- mengadopsi sistem, otomasi, atau AI yang mengubah cara kerja;
- terjadi insiden besar, sengketa, atau pemeriksaan regulator.

---

## H. Aturan Kombinasi Peran dan Kontrol Kompensasi

### H.1 Dasar

Meneruskan HMS-001 bagian J: organisasi kecil boleh menggabungkan peran selama (a) konflik kepentingannya dikenali, (b) kontrol kompensasinya diterapkan, dan (c) keputusan kombinasinya dicatat. Tabel berikut memberi contoh kombinasi yang paling sering muncul dan kontrol kompensasinya; daftar ini contoh pola, bukan daftar wajib.

### H.2 Contoh kombinasi berisiko dan kontrol kompensasinya

| Kombinasi | Konflik kepentingan utama | Contoh kontrol kompensasi |
|---|---|---|
| Penyimpan kas + pencatat transaksi | Sembunyikan selisih dengan tidak mencatat | Rekonsiliasi bank berkala oleh pemilik/pihak lain; peninjauan sampel bukti |
| Penjual + penentu harga/penyetujuan kredit | memberi keringanan kepada pelanggan tertentu | Batas kewenangan tertulis; persetujuan pemilik di atas batas; catatan diskon |
| Pembeli + penerima barang | Terima barang yang tidak sesuai pembelian | Bukti penerimaan dari pihak lain; rekonsiliasi pembelian–penerimaan–pembayaran |
| Pengelola payroll + pemegang data pegawai | Membuat perubahan gaji tanpa persetujuan | Persetujuan pemilik atas setiap perubahan gaji; verifikasi periodik |
| Pengelola sistem + pemegang hak akses | Memberi akses tanpa jejak | Daftar hak akses ditinjau berkala; log aktivitas; akun pribadi dilarang dipakai bersama |
| Penjaga stok + pencatat stok | Tutup selisih stok dengan pencatatan | Opname berkala oleh pihak lain; penelusuran selisih |
| Pelaksana operasi + penilai mutu | Menilai pekerjaannya sendiri | Kriteria mutu tertulis; pemeriksaan oleh orang lain atau sampel oleh pemilik |
| Penjaga kepatuhan + pelaksana program kepatuhan | Menilai kepatuhan dirinya sendiri | Tinjauan periodik terdokumentasi oleh pemilik/eksternal |
| Pemilik memegang semua (P-0) | Tidak ada pemeriksaan internal sama sekali | Akun terpisah, catatan keputusan, rekonsiliasi bank, tinjauan eksternal berkala (akuntan/penasihat) |

### H.3 Ketentuan

1. Kontrol kompensasi harus ditulis, dipilih dari analisis risiko, dan ditinjau saat konteks berubah; kontrol yang hanya "biasanya dilakukan" tidak dihitung.
2. Beberapa kombinasi dapat dilarang oleh peraturan tertentu pada sektor atau yurisdiksi tertentu; penilaian kewajiban tetap merujuk sumber resmi (LEG-02), bukan dokumen ini.
3. Bila kombinasi tidak dapat dikompensasi dengan layak, fungsi harus dipisahkan atau dialihdayakan dengan pengawasan yang jelas.

---
## I. Antarmuka Kritis Antar-Domain

Kegagalan organisasi sering bukan kegagalan bagian, melainkan kegagalan sambungan. Antarmuka berikut wajib diperiksa pada setiap penilaian:

| Dari | Ke | Objek yang diserahterimakan | Risiko bila sambungan putus |
|---|---|---|---|
| GOV | Semua | Arah strategi, matriks kewenangan | Kerja berjalan tanpa dasar keputusan; konflik kewenangan |
| LEG | Semua | Register kewajiban hukum | Kewajiban baru tidak pernah diketahui bagian pelaksananya |
| RSK | Semua | Register risiko dan kontrol | Kontrol dibangun ganda sementara risiko besar kosong |
| MKT | OPS | Komitmen pelanggan: volume, tenggat, spesifikasi | Janji yang tidak dapat dipenuhi |
| MKT | FIN | Data penjualan dan pengakuan pendapatan | Pendapatan tidak tercatat atau tercatat ganda |
| PRD | OPS | Spesifikasi dan kriteria kesiapan produk | Produksi berjalan tanpa standar yang disepakati |
| OPS | FIN | Data transaksi, stok, bukti serah terima | Pembukuan menjadi tebakan |
| HRM | FIN, TAX | Data kehadiran dan payroll | Gaji salah; kewajiban fiskal ketenagakerjaan terlewat |
| FIN | TAX | Data transaksi untuk posisi fiskal | Rekonflik antara pembukuan dan pelaporan pajak |
| QSE | OPS, HRM | Standar mutu dan keselamatan | Mutu dan K3 dipahami berbeda-beda antarbagian |
| TEC | Semua | Integritas, akses, dan cadangan data sistem | Keputusan diambil dari data yang rusak atau hilang |
| ADM | Semua | Rekaman, notulen, kalender kewajiban | Tenggat terlewat; bukti tidak dapat ditemukan |

Aturan pemeriksaan antarmuka: untuk setiap sambungan, tentukan (1) objek yang diserahkan, (2) bentuk dan waktunya, (3) penerima dan tanda terimanya, (4) apa yang terjadi bila terlambat. Sambungan tanpa jawaban keempat adalah sambungan rapuh.

---

## J. Keterlacakan ke HMS-001

Setiap prinsip doktrinal HMS-001 bagian H diterjemahkan ke dalam HMS-002 agar tidak ada prinsip yang berhenti sebagai slogan:

| Prinsip HMS-001 | Terjemahan operasional di HMS-002 | Rujukan |
|---|---|---|
| 1. Purpose Before Structure | Fungsi dipilih dari tujuan dan risiko; struktur menyusul | E.1, G.3 |
| 2. Function Before Title | Peta menilai fungsi, bukan jabatan; hasil utama tiap fungsi ditetapkan | D.3, F |
| 3. Clear Ownership | Satu pemilik akuntabel per fungsi aktif | E.3, H |
| 4. Proportionate Design | Profil P-0 sampai P-4 dan bukti bergradasi | G |
| 5. Separation with Safeguards | Matriks kombinasi peran dan kontrol kompensasi | H |
| 6. Evidence over Assertion | Bukti minimum per fungsi; status lima nilai dengan justifikasi | D.12, D.13, F |
| 7. Process Clarity | Antarmuka dan alur serahterima didefinisikan | I |
| 8. Risk and Compliance Awareness | Domain RSK dan LEG sebagai kelompok kawal; register kewajiban | F.2, F.3 |
| 9. Measured Improvement | Basis pengukuran diserahkan ke HMS-003; status fungsi dipantau | B.7, D.13 |
| 10. Adaptability and Continuity | Pemicu peninjauan (G.5), kesinambungan (ADM-07), succession (HRM-12) | G.5 |

Dokumen turunan HMS-003 dan seterusnya wajib melanjutkan keterlacakan ini; putusnya jejak keterlacakan dari HMS-001 adalah temuan tata kelola.

---

## K. Cara Menggunakan Dokumen Ini

### K.1 Alur pemeriksaan standar

1. **Tetapkan konteks:** tujuan, sektor, ukuran, kewajiban hukum, dan sumber daya (meneruskan HMS-001 M.1).
2. **Tetapkan profil kerja:** pilih lantai pemeriksaan P-0 sampai P-4 sesuai konteks (G.3) dan catat alasannya.
3. **Inventarisasi fungsi:** untuk tiap domain, tetapkan status tiap fungsi — aktif, direncanakan, ditunda, tidak relevan, atau absen — beserta alasannya (D.13).
4. **Periksa bukti:** cari bukti minimum pada fungsi berstatus aktif; catat kualitas dan keterbatasan bukti (HMS-001 M.2–M.3).
5. **Periksa kepemilikan:** pastikan tiap fungsi aktif punya satu pemilik akuntabel; daftar kombinasi peran (H.2).
6. **Periksa antarmuka:** telusuri sambungan kritis (I) dan tandai sambungan rapuh.
7. **Rekap kesenjangan:** daftar fungsi absen dan antarmuka putus menjadi bahan diagnosis HMS-007.
8. **Tetapkan tindakan:** prioritas perbaikan disusun dengan pemilik, tenggat, dan indikator; evaluasi ulang dijadwalkan.

### K.2 Catatan khusus usaha mikro

Mulai dari FFI. Dua belas fungsi itu, masing-masing satu halaman bukti, adalah pemeriksaan pertama yang paling bernilai. Jangan memulai dari membangun dokumen untuk 131 fungsi; itu kekeliruan yang justru bertentangan dengan doktrin proporsionalitas HMS-001.

### K.3 Catatan untuk penilai

- Status "tidak relevan" harus diberi justifikasi konteks, bukan diberikan karena buktinya tidak ketemu.
- Ketiadaan bukti membatasi tingkat keyakinan, bukan otomatis membuktikan fungsi tidak pernah berjalan (HMS-001 Aksioma 6).
- Peta fungsi tidak mengubah penilai menjadi pemberi opini hukum atau pajak; temuan di bidang itu dirujuk ke profesional yang tepat (LEG-02, TAX-08).

---

## L. Batas Klaim dan Penggunaan

Pengguna HMS-002 tidak boleh:
- menyatakan peta fungsi HMS-002 sebagai daftar kewajiban hukum atau standar internasional resmi;
- menyamakan keberadaan fungsi pada peta dengan kewajiban universal bagi semua organisasi;
- menggunakan daftar FFI sebagai syarat legal, sertifikasi, atau syarat pendanaan yang tidak didasarkan perjanjian eksplisit;
- menyatakan 131 fungsi telah tervalidasi, diuji lapangan, atau diakui regulator;
- mengganti pemetaan kewajiban hukum nyata dengan peta fungsi konseptual ini;
- menggunakan hasil pemeriksaan fungsi untuk menghakimi kualitas individu;
- menyembunyikan status "absen" atau mengubahnya menjadi "tidak relevan" tanpa justifikasi.

Pernyataan yang diperbolehkan harus spesifik dan sesuai bukti, misalnya: "Pemeriksaan ini menggunakan peta fungsi HMS-002 v1.0.0-draft pada 12 domain untuk menginventarisasi fungsi dan kesenjangan organisasi dalam ruang lingkup proyek ini; pemeriksaan bukan audit, bukan opini hukum, dan bukan sertifikasi."

---

## M. Risiko Penyalahgunaan dan Mitigasi

| Risiko | Dampak potensial | Mitigasi awal |
|---|---|---|
| Peta dipakai sebagai daftar kewajiban universal | Beban tidak proporsional bagi usaha kecil | Profil penerapan (G) dan batas klaim (L) |
| "131 fungsi" diklaim angka final dan tervalidasi | Klaim menyesatkan | Status draft; isu terbuka (N); kriteria penerimaan (O) |
| Penilai memaksa semua fungsi aktif | Dokumentasi hiasan yang tidak dipakai | Status "ditunda"/"tidak relevan" dengan justifikasi (D.13) |
| Kombinasi peran tanpa kontrol kompensasi | Kecurangan dan kesalahan tanpa deteksi | Aturan H dan pencatatan keputusan kombinasi |
| Antarmuka tidak diperiksa | Kegagalan di sambungan luput | Daftar antarmuka kritis (I) |
| Peta dipakai menghakimi orang | Ketidakadilan | Fokus pada sistem dan fungsi (HMS-001 I.6) |
| Referensi standar disalahpahami sebagai kesesuaian | Klaim sertifikasi palsu | Bagian Q: referensi informatif, bukan kesesuaian |
| Peta digandakan ke sektor tanpa penyesuaian | Kesalahan konteks sektoral | Isu terbuka profil sektoral (N) |
| Versi peta berubah tanpa kendali | Perbandingan antarwaktu tidak sah | Kendali versi HMS-005 dan changelog dokumen |

---

## N. Isu Terbuka untuk Tinjauan

Isu berikut diputuskan secara eksplisit melalui tinjauan konseptual sebelum dokumen dinaikkan statusnya:
1. Apakah 12 domain dan 131 fungsi adalah struktur final, atau perlu penyesuaian setelah telaah sektoral pertama?
2. Apakah domain TAX cukup berdiri sendiri sepanjang waktu, atau bergabung ke FIN pada versi tertentu?
3. Apakah penempatan K3 pada QSE (bukan HRM) akan dipertahankan setelah telaah ketenagakerjaan?
4. Bagaimana pembobotan kekritisan antarfungsi ditetapkan tanpa membuat peta menjadi daftar kewajiban?
5. Perlukah profil P-0 sampai P-4 diberi definisi kuantitatif (misalnya jumlah pegawai), atau tetap kontekstual?
6. Kapan dan bagaimana versi berbahasa Inggris disusun untuk perbandingan lintas yurisdiksi?
7. Bagaimana peta ini diuji pada pilot pertama (HMS-004) dan kriteria keberhasilannya?
8. Apakah FFI perlu ditinjau berdasarkan hasil pilot sebelum disebut "fondasi inti" secara final?

---

## O. Kriteria Penerimaan HMS-002

HMS-002 dapat dipertimbangkan untuk naik ke status "Approved for Internal Methodology Use" setelah seluruh kriteria berikut dipenuhi:

- [ ] Peta domain–fungsi ditinjau keutuhannya dan tiap fungsi dinilai kejelasan hasil dan buktinya.
- [ ] Konsistensi istilah dengan HMS-001 (fungsi, peran, jabatan, bukti, kontrol) diperiksa dan dicatat.
- [ ] FFI dan profil penerapan disepakati sebagai alat pemeriksaan, bukan kewajiban.
- [ ] Aturan kombinasi peran dan kontrol kompensasi dinilai memadai dan selaras HMS-001 bagian J.
- [ ] Antarmuka kritis diperiksa kelengkapannya terhadap skenario organisasi nyata (minimal tiga konteks berbeda).
- [ ] Keterlacakan ke sepuluh prinsip HMS-001 terpenuhi tanpa putus.
- [ ] Batas klaim dan kalimat pernyataan yang diperbolehkan ditinjau oleh pihak yang memahami hukum klaim komersial.
- [ ] Referensi diperiksa edisi dan status keberlakuannya.
- [ ] Tidak ada formula, bobot, ambang, atau data kalibrasi yang masuk ke dokumen publik.
- [ ] Isu terbuka (N) memiliki pemilik dan tanggal keputusan.
- [ ] Tinjauan konseptual dan persetujuan pemilik metodologi dicatat.
- [ ] Versi, tanggal, dan changelog diperbarui.

---

## P. Arah Pengembangan Prospektif

Butir berikut adalah ide pengembangan jangka panjang yang dicatat secara eksplisit sebagai rencana, bukan hasil:

1. **Profil sektoral:** penyesuaian peta untuk konteks yang berbeda secara struktural, dimulai dari sektor yang paling sering dilayani (misalnya perdagangan, jasa profesional, produksi pangan) — masing-masing melalui telaah kewajiban sektoral yang nyata.
2. **Versi berbahasa Inggris:** penyusunan versi paralel untuk perbandingan lintas yurisdiksi, dengan pemetaan istilah yang diaudit.
3. **Pemetaan analitik ke kerangka internasional:** peta fungsi disandingkan dengan klausul kunci kerangka referensi (mutu, risiko, kepatuhan, kesinambungan, keamanan informasi) sebagai alat belajar — tanpa pernyataan kesesuaian.
4. **Evaluasi domain TEC jangka panjang:** apakah tumbuh menjadi dua domain (infrastruktur dan data/kecerdasan) seiring meluasnya penggunaan otomasi dan AI — keputusan melalui tinjauan konseptual, bukan tren.
5. **Pengukuran kematangan per fungsi:** peta ini menjadi tulang punggung konstruk HMS-003; skala 0–5 HMS-001 diterapkan per fungsi kritis dengan bukti bergradasi.
6. **Digitalisasi instrumen:** lembar kerja pemeriksaan per domain, templat register risiko/kewajiban, dan ceklis FFI yang dapat dipakai lapangan (HMS-006).
7. **Riset longitudinal:** pengamatan jangka panjang atas organisasi peserta pilot untuk memahami fungsi mana yang benar-benar membedakan keberlangsungan — dasar bagi revisi generasi berikutnya, dengan publikasi hanya atas data yang diizinkan.

---

## Q. Referensi dan Dasar Pengembangan

### Q.1 Status referensi

Seluruh referensi pada dokumen ini bersifat **informatif**. Penyebutan standar, kerangka, atau peraturan tidak berarti HMS mengadopsi, memenuhi, atau tersertifikasi menurutnya. Edisi dan status keberlakuan setiap sumber wajib diperiksa ulang sebelum digunakan, karena standar diperbarui dan peraturan berubah menurut tanggal dan yurisdiksi.

### Q.2 Kerangka internasional (informatif)

| Sumber | Judul/edisi | Relevansi bagi HMS-002 |
|---|---|---|
| ISO 37000:2021 | Governance of organizations — Guidance | Prinsip tata kelola yang menginformasikan domain GOV |
| ISO 9001:2015 | Quality management systems — Requirements | Pendekatan proses dan kendali informasi terdokumentasi; menginformasikan QSE dan ADM |
| ISO 31000:2018 | Risk management — Guidelines | Prinsip pengelolaan risiko; menginformasikan RSK |
| ISO/IEC 27001:2022 | Information security, cybersecurity and privacy protection — Information security management systems — Requirements | Pengendalian keamanan informasi; menginformasikan TEC |
| ISO 22301:2019 | Security and resilience — Business continuity management systems — Requirements | Kesinambungan usaha; menginformasikan ADM-07 |
| ISO 37301:2021 | Compliance management systems — Requirements with guidance for use | Pengelolaan kepatuhan; menginformasikan LEG |
| ISO 56002:2019 | Innovation management — Innovation management system — Guidance | Pengelolaan inovasi; menginformasikan PRD |
| COSO (2013) | Internal Control — Integrated Framework | Komponen pengendalian internal; menginformasikan RSK dan FIN |
| COSO (2017) | Enterprise Risk Management — Integrating with Strategy and Performance | Pengelolaan risiko terintegrasi strategi; menginformasikan GOV dan RSK |

### Q.3 Konteks hukum Indonesia (informatif, contoh)

| Sumber | Substansi ringkas | Relevansi |
|---|---|---|
| UU No. 20 Tahun 2008 | Usaha Mikro, Kecil, dan Menengah | Konteks segmentasi usaha yang dilayani profil P-0/P-1 |
| PP No. 7 Tahun 2021 | Kemudahan, pelindungan, dan pemberdayaan koperasi dan UMKM; kriteria modal usaha dan penjualan tahunan | Konteks kriteria UMKM yang dipakai saat menetapkan profil |
| PP No. 5 Tahun 2021 | Penyelenggaraan perizinan berusaha berbasis risiko | Konteks legalitas dan perizinan dasar (LEG-01, LEG-03) |
| UU No. 13 Tahun 2003 | Ketenagakerjaan | Konteks hubungan kerja dan program wajib (LEG-05, HRM) |
| UU No. 27 Tahun 2022 | Pelindungan Data Pribadi | Konteks pemrosesan data pribadi (LEG-07, TEC-07) |

Kewajiban hukum nyata harus selalu ditetapkan dari sumber resmi yang berlaku pada tanggal pemeriksaan, yurisdiksi, dan sektor organisasi (LEG-02). Dokumen ini tidak pernah menjadi dasar penentuan kewajiban hukum.

### Q.4 Prinsip pengutipan

Referensi hanya diperbanyak bila: dapat diverifikasi, relevan dengan klaim yang dibahas, mencantumkan penerbit dan edisi, dan diperiksa status terbarunya. Standar yang disebut pada versi berikutnya wajib ditinjau ulang edisinya sebelum dipertahankan.

---

## R. Riwayat Perubahan

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 1.0.0-draft | 2026-12-22 | Konsolidasi baseline arsitektur fungsi: 12 domain, 131 fungsi, FFI, profil P-0–P-4, kombinasi peran, antarmuka kritis, keterlacakan doktrin, batas klaim, kriteria penerimaan, dan referensi informatif | Draft untuk tinjauan konseptual |

---

## S. Pernyataan Penutup

Peta fungsi adalah alat melihat, bukan alat menghakimi. Nilai HMS-002 tidak diukur dari banyaknya fungsi yang dicatat aktif, melainkan dari kejujuran organisasi mengenali pekerjaan pentingnya, kesengajaan menetapkan pemiliknya, dan kesediaan memeriksa buktinya — semuanya sepadat konteksnya, tidak lebih dan tidak kurang.

**HMS-002 menerjemahkan doktrin HMS-001 menjadi peta pekerjaan, dan menyerahkan peta itu kepada HMS-003 untuk diukur — dengan tetap terbuka terhadap revisi yang beralasan dan terdokumentasi.**
