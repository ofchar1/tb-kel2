# BatikMart — Kelompok 2

## Gambaran Umum

BatikMart merupakan rancangan sistem toko batik online yang bertujuan membantu UMKM dalam memperkenalkan dan memasarkan produk batik melalui platform digital. Sistem ini dirancang untuk memudahkan pelanggan memperoleh informasi produk batik serta membantu pengelola UMKM dalam mengelola informasi toko.

Dokumentasi ini disusun sebagai bagian dari Praktikum 9 mata kuliah Cloud Computing, dengan fokus pada perancangan dan dokumentasi arsitektur sistem berbasis cloud.

## Anggota Kelompok

| No. | Nama | Peran |
|---|---|---|
| 1 | Hilda Cantika Wiguna | Analis Kebutuhan |
| 2 | M. Iqbal L. H. | Analis Solusi dan Biaya |
| 3 | M. Soleh Hudin | Perancang Diagram |
| 4 | Rendy Dwi Septian | Penulis ADR / Koordinator |
| 5 | Ferdy Dwi Enggar S | Perancang dan Editing Word |

## Aplikasi Dasar

BatikMart menggunakan aplikasi web berbasis PHP dan Apache sebagai dasar pengembangan. Aplikasi tersebut dirancang untuk dijalankan dalam lingkungan container agar lebih mudah diuji dan dikembangkan.

## Teknologi yang Digunakan

- PHP
- Apache
- Docker
- Docker Compose
- Kubernetes
- Kind
- PostgreSQL 17

## Lingkungan Pengembangan dan Deployment

Pengujian lokal dilakukan menggunakan Docker Compose dan Kubernetes melalui Kind. Keduanya digunakan sebagai lingkungan simulasi dan pengujian sebelum aplikasi diarahkan menuju lingkungan cloud.

Untuk rencana deployment produksi, kelompok memilih IDCloudHost dengan paket Basic Standard sebagai penyedia cloud awal. Spesifikasi dan kapasitas layanan akan dievaluasi kembali sesuai kebutuhan aplikasi dan pertumbuhan pengguna.

## Cara Menjalankan Aplikasi

### Menggunakan Docker Compose

Jalankan perintah berikut dari direktori utama repository:

```bash
docker compose up -d --build
```

Setelah container berjalan, buka aplikasi melalui alamat dan port yang dikonfigurasi pada `docker-compose.yml`.

### Menggunakan Kubernetes

Manifest Kubernetes tersedia pada direktori `k8s/`, dengan file utama:

```text
k8s/app.yaml
```

Pengujian Kubernetes dilakukan menggunakan cluster lokal Kind.

## Dokumentasi Arsitektur

Dokumentasi pendukung proyek BatikMart:

- [Dokumen Kebutuhan](docs/kebutuhan.md)
- [Keputusan Teknologi](docs/keputusan.md)
- [Dokumen Arsitektur](docs/arsitektur.md)
- [Architecture Decision Records (ADR)](docs/adr/)

## Repository

Repository ini digunakan untuk menyimpan kode aplikasi dan dokumentasi perancangan arsitektur cloud BatikMart oleh Kelompok 2.