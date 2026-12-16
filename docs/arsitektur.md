# Arsitektur Sistem BatikMart

## 1. Gambaran Umum
BatikMart merupakan rancangan sistem toko batik online untuk membantu UMKM memperkenalkan produk batik kepada masyarakat melalui platform digital. Sistem ini dirancang untuk memudahkan pelanggan memperoleh informasi mengenai produk batik serta membantu pengelola UMKM dalam mengelola informasi toko.

Dokumen ini menjelaskan rancangan arsitektur BatikMart menggunakan pendekatan C4 Model, yang terdiri dari diagram konteks (Level 1) dan diagram container (Level 2).

Dokumen pendukung:
- [Kebutuhan Sistem](kebutuhan.md)
- [Keputusan Teknologi](keputusan.md)
- [Architecture Decision Records](adr/)

## 2. Diagram Konteks (C4 Level 1)

Diagram berikut menunjukkan hubungan antara pengguna dan sistem BatikMart.

```mermaid
flowchart LR
    pelanggan["Pelanggan<br/>Melihat informasi produk batik"]
    pengelola["Pengelola UMKM<br/>Mengelola informasi toko"]
    sistem["BatikMart<br/>Sistem informasi toko batik online"]

    pelanggan -->|"Mengakses informasi produk"| sistem
    pengelola -->|"Mengelola informasi toko"| sistem

    classDef kita fill:#0B1250,stroke:#0B1250,color:#fff
    class sistem kita
```
## 3. Diagram Container (C4 Level 2)

Diagram berikut menggambarkan komponen teknis utama aplikasi BatikMart berdasarkan aplikasi dasar yang telah diuji menggunakan Docker Compose dan Kubernetes.

```mermaid
flowchart LR
    browser["Pengguna<br/>Web Browser"]

    subgraph deployment["Lingkungan Deployment · Kubernetes (Kind)"]
        web["Web Application<br/>PHP · Apache<br/>Container"]
        db[("Database<br/>PostgreSQL 17<br/>Container")]
    end

    browser -->|"HTTP · Port 8081 melalui port-forward"| web
    web -->|"PostgreSQL Protocol · Port 5432"| db
```
## 4. Penjelasan Komponen

### 4.1 Pengguna
Pengguna mengakses sistem melalui browser untuk memperoleh informasi yang disediakan oleh BatikMart.

### 4.2 Web Application
Aplikasi web menggunakan PHP dan Apache yang berjalan di dalam container. Komponen ini menjadi bagian utama untuk menangani permintaan pengguna.

### 4.3 Database
Database menggunakan PostgreSQL 17 yang berjalan di dalam container terpisah. Database berfungsi sebagai penyimpanan data aplikasi.

### 4.4 Lingkungan Deployment
Aplikasi diuji menggunakan Docker Compose dan Kubernetes melalui cluster Kind. Kubernetes mengelola deployment aplikasi web dan database dalam namespace yang telah ditentukan.

## 5. Catatan Pengembangan

Rancangan ini merupakan dokumentasi awal arsitektur BatikMart. Penyesuaian fitur aplikasi, layanan eksternal, provider cloud, dan region akan mengikuti hasil analisis kebutuhan serta keputusan teknologi kelompok.