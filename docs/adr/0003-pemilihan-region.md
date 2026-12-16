# ADR 0003 — Pemilihan Region Cloud

**Status:** Diterima  
**Tanggal:** 2026-12-17

## 1. Konteks

BatikMart merupakan platform toko batik online yang ditujukan untuk membantu UMKM memperkenalkan produk batik kepada pelanggan melalui layanan digital.

Sebagian besar pengguna yang menjadi sasaran layanan berada di Indonesia. Oleh karena itu, lokasi pusat data menjadi salah satu pertimbangan dalam menentukan infrastruktur cloud, terutama untuk mendukung waktu respons aplikasi dan pengelolaan data pengguna.

Berdasarkan analisis regulasi pada dokumen keputusan teknologi, BatikMart diasumsikan sebagai Penyelenggara Sistem Elektronik (PSE) Lingkup Privat. Pengelolaan data pribadi harus memperhatikan Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi dan ketentuan penyelenggaraan sistem elektronik yang berlaku.

## 2. Keputusan

Kelompok memilih **pusat data di Indonesia** sebagai lokasi utama deployment BatikMart pada layanan IDCloudHost, dengan tetap melakukan konfirmasi terhadap lokasi pusat data yang tersedia saat pemesanan layanan.

Pemilihan lokasi Indonesia dipertimbangkan untuk mendukung kedekatan layanan dengan pengguna utama, mengurangi potensi latensi jaringan, serta mempermudah pengelolaan dan pemenuhan kebutuhan regulasi.

## 3. Alternatif yang Ditolak

- **Region luar Indonesia:** Tidak dipilih sebagai lokasi utama karena kelompok memprioritaskan kedekatan pusat data dengan pengguna BatikMart di Indonesia.
- **Pemilihan region tanpa mempertimbangkan lokasi pengguna:** Tidak dipilih karena lokasi pusat data dapat memengaruhi waktu respons aplikasi dan pengalaman pengguna.

## 4. Konsekuensi

**Keuntungan:**
- Lokasi pusat data lebih dekat dengan mayoritas pengguna di Indonesia.
- Berpotensi memberikan waktu respons jaringan yang lebih baik.
- Mempermudah pertimbangan pengelolaan data sesuai ketentuan Indonesia.

**Risiko:**
- Ketersediaan lokasi pusat data bergantung pada pilihan yang disediakan IDCloudHost.
- Lokasi Indonesia tidak secara otomatis menjamin kepatuhan terhadap seluruh regulasi perlindungan data.
- Perlu mempertimbangkan backup dan pemulihan bencana agar data tetap tersedia ketika terjadi gangguan.

Keputusan ini dapat ditinjau kembali apabila lokasi pengguna, kebutuhan layanan, atau ketersediaan infrastruktur cloud mengalami perubahan.