# ADR 0002 — Pemilihan Database PostgreSQL 17

**Status:** Diterima  
**Tanggal:** 2026-12-17

## 1. Konteks

BatikMart merupakan sistem toko batik online yang membutuhkan penyimpanan data untuk mendukung pengelolaan informasi produk, harga, stok, akun pengguna, dan transaksi.

Berdasarkan kebutuhan sistem, database harus mampu menyimpan data secara terstruktur, menjaga konsistensi data, dan mendukung pengembangan aplikasi pada tahap berikutnya.

BatikMart menggunakan PHP dan Apache sebagai teknologi aplikasi. Pada rancangan arsitektur, database ditempatkan dalam container terpisah dari aplikasi web.

Selain itu, sistem berpotensi mengelola data pribadi pengguna sehingga pengelolaan database perlu memperhatikan ketentuan Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi.

## 2. Keputusan

Kelompok memilih **PostgreSQL 17** sebagai sistem manajemen basis data BatikMart.

PostgreSQL digunakan untuk menyimpan data produk batik, informasi stok, akun pengguna, serta data transaksi. Database dijalankan secara terpisah dari container aplikasi web agar pengelolaan dan pemeliharaan komponennya lebih terstruktur.

Pengelolaan database harus dilengkapi pengaturan hak akses, perlindungan kredensial, dan backup secara berkala.

## 3. Alternatif yang Ditolak

- **MySQL:** Merupakan alternatif database relasional yang dapat digunakan untuk aplikasi web, tetapi kelompok menetapkan PostgreSQL 17 sebagai pilihan dalam rancangan arsitektur yang telah disusun.
- **SQLite:** Lebih sederhana untuk aplikasi kecil, tetapi kurang sesuai sebagai pilihan utama untuk sistem yang direncanakan berkembang dan melayani beberapa pengguna secara bersamaan.

## 4. Konsekuensi

**Keuntungan:**
- Mendukung penyimpanan data terstruktur dan relasional.
- Memisahkan database dari aplikasi web melalui container tersendiri.
- Mendukung pengembangan sistem dan pengelolaan data BatikMart.

**Risiko:**
- Database membutuhkan konfigurasi, pemeliharaan, dan backup secara berkala.
- Keamanan data pribadi harus dijaga melalui pengaturan akses dan perlindungan data.
- Kebutuhan kapasitas database perlu dipantau seiring bertambahnya produk, pengguna, dan transaksi.

Keputusan ini akan dievaluasi kembali apabila kebutuhan penyimpanan atau karakteristik data BatikMart berubah.