## B.1 Analisis Beban Kerja

1. **Jenis workload:** Web application, karena BatikMart merupakan toko batik online yang diakses melalui browser.
2. **Pola beban:** Spiky, karena jumlah pengunjung dapat meningkat ketika ada promosi atau hari besar.
3. **Waktu beban puncak:** Diperkirakan terjadi saat promosi, hari raya, dan periode belanja tertentu.
4. **Potensi bottleneck:** CPU dan RAM pada aplikasi serta database, jaringan ketika jumlah pengunjung meningkat, dan disk ketika data produk bertambah.
5. **Strategi kapasitas:** Menggunakan horizontal scaling dengan menambah jumlah replika aplikasi ketika beban meningkat. Database perlu dipantau dan disesuaikan kapasitasnya. ## B.2 Asumsi Perhitungan

| Parameter | Asumsi / Hasil Pengamatan |
|---|---|
| Persentase pengguna bersamaan | 10% |
| Interval permintaan | 5 detik |
| CPU time per request | Belum diukur, perlu ditentukan sebagai asumsi |
| RAM Web | 77,82 MiB |
| RAM Database | 136,28 MiB |
| Total RAM aplikasi | 214,10 MiB |
| Data per pengguna per bulan | Belum ditentukan |
| Headroom kapasitas | 30% |

**Sumber data:** Pengamatan aplikasi lokal menggunakan Kubernetes, perintah `kubectl exec`, dan Chrome DevTools Network pada 16 Desember 2026.

Catatan: Pengukuran RAM dan ukuran halaman merupakan pengukuran awal, bukan hasil pengujian beban puncak.

## B.3 Estimasi Kebutuhan Infrastruktur

Estimasi kebutuhan infrastruktur BatikMart dilakukan menggunakan dua skenario, yaitu 1.000 dan 10.000 pengguna. Perhitungan menggunakan asumsi 10% pengguna aktif secara bersamaan, interval permintaan 5 detik, CPU time 0,05 detik per request, pertumbuhan data 1 MB per pengguna per bulan, dan headroom sebesar 30%.

### Estimasi CPU

| Parameter | 1.000 Pengguna | 10.000 Pengguna |
|---|---:|---:|
| Pengguna bersamaan | 100 | 1.000 |
| RPS | 20 | 200 |
| CPU time/request | 0,05 detik | 0,05 detik |
| CPU awal | 1 vCPU | 10 vCPU |
| CPU + headroom 30% | 1,3 vCPU | 13 vCPU |
| Rekomendasi kapasitas | 2 vCPU | 2 mesin × 8 vCPU |

### Estimasi RAM

Berdasarkan pengukuran awal, penggunaan RAM Web sebesar 77,82 MiB dan Database sebesar 136,28 MiB, sehingga total penggunaan RAM aplikasi adalah 214,10 MiB.

Dengan tambahan kebutuhan OS sebesar 500 MiB dan headroom 30%, diperoleh:

RAM = (214,10 + 500) × 1,3 = 928,33 MiB atau sekitar 1 GB.

Nilai ini merupakan estimasi dasar dan perlu disesuaikan berdasarkan hasil pengujian beban.

### Estimasi Disk

Asumsi pertumbuhan data sebesar 1 MB per pengguna per bulan.

| Parameter | 1.000 Pengguna | 10.000 Pengguna |
|---|---:|---:|
| Pertumbuhan data satu tahun | 12 GB | 120 GB |
| Kebutuhan termasuk backup 2× | 24 GB | 240 GB |

Perhitungan belum memasukkan ukuran data awal database.

### Estimasi Bandwidth

Berdasarkan pengujian Chrome DevTools, ukuran data yang ditransfer pada halaman uji adalah 462 byte.

| Parameter | 1.000 Pengguna | 10.000 Pengguna |
|---|---:|---:|
| RPS | 20 | 200 |
| Ukuran transfer/request | 462 byte | 462 byte |
| Estimasi bandwidth | 0,074 Mbps | 0,739 Mbps |

Angka bandwidth merupakan estimasi awal berdasarkan halaman buku tamu yang diuji, sehingga belum mewakili seluruh halaman dan aset BatikMart.

**Catatan asumsi:** CPU time 0,05 detik/request, pertumbuhan data 1 MB/pengguna/bulan, persentase pengguna bersamaan 10%, dan interval permintaan 5 detik merupakan asumsi perencanaan, bukan hasil pengukuran langsung. Hasil aktual perlu diverifikasi melalui pengujian beban aplikasi.

## B.4 Target Layanan dan Kebutuhan Fungsional

### Target Layanan

Target layanan BatikMart ditentukan sebagai berikut:

| Parameter | Target | Keterangan |
|---|---|---|
| Availability | 99,9% | Layanan ditargetkan tersedia selama 99,9% dalam periode pengukuran. |
| Latency p95 | < 2 detik | Sebanyak 95% permintaan halaman ditargetkan selesai dalam waktu kurang dari 2 detik. |
| Error rate | < 1% | Persentase permintaan yang gagal ditargetkan kurang dari 1%. |
| Backup database | 1 kali sehari | Pencadangan database dilakukan setiap hari. |

Target tersebut merupakan sasaran perencanaan dan belum dibuktikan melalui pengujian performa maupun pemantauan jangka panjang.

### Kebutuhan Fungsional

1. Sistem menyediakan daftar produk batik yang dapat dilihat pengunjung.
2. Sistem menyediakan informasi detail produk, termasuk nama, harga, deskripsi, dan stok.
3. Sistem menyediakan fitur pendaftaran dan login pengguna.
4. Sistem menyediakan fitur pemesanan produk bagi pengguna.
5. Sistem menyediakan fitur pengelolaan produk dan stok oleh admin.