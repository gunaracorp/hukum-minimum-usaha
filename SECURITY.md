# Kebijakan Keamanan Repository

## Jangan pernah mengunggah

- Personal access token, password, API key, private key, recovery code, atau cookie.
- Data pribadi, data kesehatan, data keuangan, atau identitas klien.
- Dokumen legal/komersial klien tanpa izin tertulis dan dasar pemrosesan yang sah.
- Rahasia dagang, formula, bobot, ambang keputusan, data kalibrasi, dan prompt internal.
- Backup konfigurasi yang mengandung kredensial.

## Pelaporan insiden

Jika kredensial terlanjur dipublikasikan:
1. Revoke/rotasi kredensial segera melalui penyedia layanan.
2. Periksa audit log dan aktivitas yang tidak dikenal.
3. Hapus kredensial dari versi aktif dan riwayat Git sesuai prosedur penyedia.
4. Terbitkan kredensial pengganti dengan hak minimum.
5. Catat insiden tanpa memasukkan nilai rahasia.

Menghapus teks dari commit terbaru tidak otomatis menghapusnya dari seluruh riwayat Git, fork, cache, atau log.

## Pelaporan kerentanan

Laporkan masalah keamanan melalui kanal kontak resmi pemilik repository. Sertakan langkah reproduksi, dampak, dan bukti minimum yang tidak mengungkap data pribadi atau rahasia. Jangan menguji sistem atau mengakses data pihak lain tanpa izin.
