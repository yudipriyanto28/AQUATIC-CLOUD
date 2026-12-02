# AQUATIC - Sistem Informasi Kepegawaian

## Menjalankan aplikasi
1. Ekstrak folder proyek.
2. Buka folder `AQUATIC_CLOUD` melalui Visual Studio Code.
3. Jalankan `login.html` dengan ekstensi Live Server atau buka langsung di browser.
4. Login demo: username `admin`, password `aquatic123`.

## Struktur
- `index.html`: dashboard
- `login.html`: halaman login demo
- `pegawai.html`: CRUD pegawai dan pencarian
- `departemen.html`: ringkasan 8 departemen
- `laporan.html`: rekap dan cetak laporan
- `css/style.css`: desain responsif
- `js/app.js`: fungsi JavaScript dan data demo

## Catatan penting
Aplikasi ini adalah prototipe front-end statis. Data disimpan di LocalStorage browser pada perangkat yang sama, bukan database cloud. Login hanya simulasi dan bukan keamanan untuk produksi. GitHub Pages dapat menerbitkan versi statis ini, tetapi tidak menjalankan PHP atau database server. Untuk penyimpanan online multi-pengguna, hubungkan ke backend/database seperti Supabase atau layanan backend lain.

Data 50 pegawai bersifat fiktif untuk kebutuhan demonstrasi.
