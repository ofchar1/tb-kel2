# ADR 0001 — Pemilihan Penyedia Cloud dan Model Deployment

**Status:** Diterima  
**Tanggal:** 2026-12-17

## 1. Konteks

BatikMart merupakan sistem toko batik online yang dirancang untuk membantu UMKM memperkenalkan produk batik melalui platform digital. Sistem membutuhkan infrastruktur cloud yang dapat menjalankan aplikasi web berbasis PHP dan Apache serta database PostgreSQL 17.

Berdasarkan analisis kebutuhan, BatikMart memiliki dua skenario perencanaan, yaitu 1.000 dan 10.000 pengguna. Untuk tahap awal, kebutuhan infrastruktur perlu mempertimbangkan efisiensi biaya, performa, keamanan, lokasi pusat data, dan kemungkinan pengembangan kapasitas.

Berdasarkan matriks penilaian pada dokumen keputusan teknologi, IDCloudHost memperoleh nilai tertinggi sebesar 4,10.

## 2. Keputusan

Kelompok memilih **IDCloudHost dengan paket Basic Standard** sebagai penyedia cloud utama BatikMart. Paket tersebut memiliki spesifikasi 2 Core CPU, RAM 4 GB, dan Storage 60 GB dengan harga dasar Rp225.000 per bulan.

Model deployment yang digunakan adalah **Public Cloud**. Docker Compose dan Kubernetes Kind digunakan untuk pengujian aplikasi di lingkungan lokal sebelum penerapan pada infrastruktur cloud.

Kapasitas paket tersebut digunakan sebagai kapasitas awal dan akan dievaluasi kembali apabila jumlah pengguna serta beban aplikasi meningkat.

## 3. Alternatif yang Ditolak

- **AWS Lightsail:** Memiliki fitur dan skalabilitas yang baik, tetapi biaya dasar US$24 per bulan lebih tinggi dibandingkan alternatif yang dipilih berdasarkan perbandingan awal.
- **DigitalOcean Droplet:** Menyediakan spesifikasi yang sesuai, tetapi memperoleh nilai akhir 3,60 pada matriks penilaian.
- **Google Cloud Compute Engine:** Memiliki kemampuan performa dan skalabilitas yang baik, tetapi biaya total belum dapat dipastikan karena memerlukan perhitungan konfigurasi tambahan.

## 4. Konsekuensi

**Keuntungan:**
- Biaya awal relatif terjangkau untuk pengembangan BatikMart.
- Spesifikasi server sesuai untuk tahap awal aplikasi.
- Penggunaan teknologi umum seperti PHP, PostgreSQL, dan Docker membantu mengurangi ketergantungan pada fitur khusus penyedia cloud.

**Risiko:**
- Kapasitas 2 Core CPU dan RAM 4 GB belum tentu mencukupi untuk skenario 10.000 pengguna.
- Penambahan kapasitas dan replika aplikasi perlu disesuaikan dengan kemampuan infrastruktur serta layanan yang tersedia.
- Lokasi pusat data dan mekanisme backup perlu dikonfirmasi ketika layanan digunakan.

Keputusan ini dapat dievaluasi kembali apabila kebutuhan sistem, jumlah pengguna, atau biaya operasional mengalami perubahan.
