# C. Analisis Solusi dan Biaya BatikMart

### C.1 Pemeriksaan Regulasi

BatikMart merupakan platform e-commerce yang digunakan untuk menawarkan dan memperjualbelikan produk batik secara online. Berdasarkan karakteristik tersebut, BatikMart diasumsikan sebagai Penyelenggara Sistem Elektronik (PSE) Lingkup Privat.

Pemeriksaan regulasi yang berkaitan dengan BatikMart adalah sebagai berikut:

1. **Perlindungan data pribadi**

   BatikMart berpotensi mengelola data pribadi pengguna, seperti nama, alamat, nomor kontak, informasi akun, dan data transaksi. Oleh karena itu, pengelolaan data pribadi harus memperhatikan ketentuan Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi beserta peraturan pelaksanaannya, termasuk Peraturan Pemerintah Nomor 33 Tahun 2026.

2. **Penyelenggara Sistem Elektronik**

   Berdasarkan Peraturan Pemerintah Nomor 71 Tahun 2019, PSE dibedakan menjadi PSE Lingkup Publik dan PSE Lingkup Privat. BatikMart diasumsikan termasuk PSE Lingkup Privat karena merupakan platform yang dikelola oleh pihak nonpemerintah untuk menyediakan layanan perdagangan secara elektronik.

   Pasal 20 mengatur kewajiban penempatan pusat data dan pusat pemulihan bencana bagi PSE Lingkup Publik di Indonesia, dengan pengecualian sesuai ketentuan yang berlaku. Sementara itu, Pasal 21 memperbolehkan PSE Lingkup Privat melakukan penyimpanan, pemrosesan, dan pengelolaan sistem elektronik serta data elektronik di dalam maupun di luar wilayah Indonesia, dengan tetap memastikan efektivitas pengawasan dan penegakan hukum.

3. **Kewajiban pendaftaran PSE**

   Karena BatikMart menyediakan layanan penawaran dan perdagangan barang melalui sistem elektronik, pengelolanya perlu memperhatikan kewajiban pendaftaran PSE Lingkup Privat sesuai ketentuan yang berlaku, termasuk Peraturan Menteri Komunikasi dan Informatika Nomor 5 Tahun 2021.

4. **Kesimpulan regulasi**

   BatikMart perlu menerapkan perlindungan data pribadi, memenuhi kewajiban pendaftaran PSE, serta memastikan penyimpanan dan pengelolaan data sesuai ketentuan hukum Indonesia. Penggunaan penyedia cloud di luar Indonesia tidak otomatis dilarang bagi PSE Lingkup Privat, tetapi tetap harus memenuhi persyaratan pengawasan dan penegakan hukum.

### C.2 Alternatif Penyedia Cloud

Beberapa penyedia cloud dipertimbangkan sebagai alternatif untuk menjalankan aplikasi BatikMart. Perbandingan dilakukan berdasarkan spesifikasi komputasi dan harga dasar layanan yang tersedia.

| Penyedia | Layanan | Spesifikasi | Harga dasar |
|---|---|---|---|
| IDCloudHost | Basic Standard | 2 Core CPU, RAM 4 GB, Storage 60 GB | Rp225.000/bulan |
| AWS | Lightsail Linux dengan IPv4 | 2 vCPU, RAM 4 GB, SSD 80 GB | US$24/bulan |
| DigitalOcean | Basic Droplet | 2 vCPU, RAM 4 GiB, SSD 80 GiB | US$24/bulan |
| Google Cloud | Compute Engine E2 Standard-2 | 2 vCPU, RAM 8 GB, Persistent Disk terpisah | Biaya mengikuti konfigurasi dan wilayah |

Harga tersebut merupakan harga dasar layanan berdasarkan informasi yang tersedia, bukan total biaya operasional keseluruhan. Biaya tambahan seperti backup, transfer data, penyimpanan tambahan, alamat IP, pajak, dan layanan pendukung perlu diperhitungkan sebelum menentukan biaya akhir.

Untuk Google Cloud, total biaya belum ditetapkan karena masih memerlukan perhitungan konfigurasi mesin, wilayah, penyimpanan, dan kebutuhan transfer data melalui kalkulator harga resmi.

### C.3 Kriteria Pemilihan

Pemilihan penyedia cloud dilakukan menggunakan beberapa kriteria dengan bobot berdasarkan tingkat kepentingannya terhadap kebutuhan BatikMart.

| Kriteria | Bobot |
|---|---:|
| Biaya | 30% |
| Performa dan spesifikasi | 25% |
| Skalabilitas | 15% |
| Keamanan | 15% |
| Lokasi pusat data | 10% |
| Kemudahan penggunaan | 5% |
| **Total** | **100%** |

Kriteria biaya mendapat bobot terbesar karena BatikMart merupakan aplikasi yang masih berada pada tahap awal pengembangan dan perlu mempertimbangkan efisiensi anggaran. Performa dan spesifikasi juga menjadi pertimbangan penting agar aplikasi dapat berjalan dengan baik. Sementara itu, skalabilitas, keamanan, lokasi pusat data, dan kemudahan penggunaan digunakan untuk menilai kesesuaian penyedia cloud dalam jangka panjang.

### C.4 Matriks Penilaian Alternatif

Setiap penyedia cloud diberikan skor antara 1 sampai 5. Skor 1 menunjukkan tingkat kesesuaian yang rendah, sedangkan skor 5 menunjukkan tingkat kesesuaian yang tinggi terhadap kebutuhan BatikMart.

| Kriteria | Bobot | IDCloudHost | AWS | DigitalOcean | GCP |
|---|---:|---:|---:|---:|---:|
| Biaya | 30% | 5 | 3 | 3 | 2 |
| Performa dan spesifikasi | 25% | 4 | 4 | 4 | 5 |
| Skalabilitas | 15% | 3 | 5 | 4 | 5 |
| Keamanan | 15% | 3 | 5 | 4 | 5 |
| Lokasi pusat data | 10% | 5 | 5 | 3 | 5 |
| Kemudahan penggunaan | 5% | 4 | 3 | 4 | 3 |
| **Nilai akhir** | **100%** | **4,10** | **4,05** | **3,60** | **4,00** |

Perhitungan nilai akhir dilakukan dengan mengalikan skor setiap kriteria dengan bobotnya, kemudian menjumlahkan seluruh hasil perkalian tersebut.

Berdasarkan matriks penilaian, IDCloudHost memperoleh nilai tertinggi sebesar 4,10, diikuti AWS sebesar 4,05, Google Cloud sebesar 4,00, dan DigitalOcean sebesar 3,60.

Penilaian tersebut merupakan penilaian awal berdasarkan spesifikasi dan pertimbangan yang digunakan dalam tugas ini. Skor biaya Google Cloud masih bersifat sementara karena total biaya penggunaannya belum dihitung secara lengkap. Skor keamanan dan skalabilitas juga merupakan penilaian komparatif yang perlu dikonfirmasi kembali melalui fitur dan ketentuan layanan masing-masing penyedia.

### C.5 Analisis Sensitivitas

Analisis sensitivitas dilakukan untuk mengetahui apakah perubahan bobot kriteria dapat memengaruhi hasil pemilihan penyedia cloud.

Pada skenario ini, bobot biaya dinaikkan dari 30% menjadi 40%, bobot performa dan spesifikasi diturunkan dari 25% menjadi 20%, serta bobot lokasi pusat data diturunkan dari 10% menjadi 5%. Bobot kriteria lainnya tetap.

Hasil perhitungan pada skenario perubahan bobot adalah sebagai berikut:

| Penyedia | Nilai Awal | Nilai Setelah Perubahan |
|---|---:|---:|
| IDCloudHost | 4,10 | 4,15 |
| AWS | 4,05 | 3,90 |
| DigitalOcean | 3,60 | 3,55 |
| Google Cloud | 4,00 | 3,70 |

Berdasarkan hasil analisis, IDCloudHost tetap memperoleh nilai tertinggi setelah perubahan bobot, yaitu 4,15. Hal ini menunjukkan bahwa IDCloudHost tetap menjadi alternatif dengan nilai terbaik pada skenario perubahan bobot yang diuji.

Namun, hasil analisis sensitivitas ini masih bergantung pada skor awal dalam matriks penilaian. Perubahan harga dan hasil perhitungan biaya Google Cloud secara lengkap dapat memengaruhi hasil perbandingan.

### C.6 Keputusan Akhir

Berdasarkan hasil perbandingan alternatif, pembobotan kriteria, dan analisis sensitivitas, penyedia cloud yang dipilih untuk BatikMart adalah **IDCloudHost dengan paket Basic Standard**.

Keputusan tersebut didasarkan pada beberapa pertimbangan berikut:

1. **Biaya:** Harga dasar paket sebesar Rp225.000 per bulan dengan spesifikasi 2 Core CPU, RAM 4 GB, dan Storage 60 GB dinilai sesuai untuk kebutuhan awal pengembangan BatikMart.
2. **Lokasi pusat data:** IDCloudHost menyediakan pilihan pusat data di Indonesia. Pemilihan lokasi pusat data yang digunakan secara spesifik perlu dikonfirmasi ketika melakukan pemesanan layanan.
3. **Model deployment:** BatikMart menggunakan model Public Cloud karena sumber daya komputasi disediakan oleh penyedia cloud dan digunakan untuk menjalankan aplikasi serta database.
4. **Risiko vendor lock-in:** Ketergantungan terhadap layanan penyedia cloud dapat terjadi apabila aplikasi menggunakan fitur khusus yang hanya tersedia pada penyedia tersebut. Risiko ini dikurangi dengan menggunakan teknologi yang umum, seperti PHP, PostgreSQL, dan Docker, serta melakukan backup data secara berkala.
5. **Evaluasi keputusan:** Pemilihan penyedia cloud akan dievaluasi kembali apabila jumlah pengguna meningkat secara signifikan, biaya layanan berubah, kebutuhan sumber daya bertambah, atau layanan tidak lagi memenuhi kebutuhan ketersediaan dan keamanan BatikMart.

Keputusan ini merupakan pilihan awal untuk kebutuhan pengembangan BatikMart dan dapat ditinjau kembali berdasarkan hasil pengujian aplikasi serta perkembangan kebutuhan sistem.