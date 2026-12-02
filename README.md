# TugasBesarKomputasiStatistik_10_RB

# PENGEMBANGAN PEMROGRAMAN FUNGSI R UNTUK ANALISIS TABEL KONTINGENSI PADA DATA STRUKTUR KETENAGAKERJAAN DI PROVINSI LAMPUNG: IMPLEMENTASI KELAS S3, S4, DAN R5

Repositori ini berisi *source code*, dataset, dan laporan tugas besar untuk mata kuliah **Komputasi Statistik**. Proyek ini mengembangkan package R bernama **kontab** untuk melakukan analisis tabel kontingensi menggunakan uji Chi-Square Independensi serta menerapkan konsep pemrograman berorientasi objek menggunakan kelas S3, S4, dan Reference Class (R5).

## Latar Belakang

Ketenagakerjaan merupakan salah satu aspek penting dalam pembangunan daerah yang dapat dikaji berdasarkan berbagai karakteristik, salah satunya tingkat pendidikan dan status pekerjaan. Hubungan antara kedua variabel tersebut perlu dianalisis untuk memperoleh gambaran mengenai struktur ketenagakerjaan di suatu wilayah.

Penelitian ini berfokus pada analisis hubungan antara tingkat pendidikan dan status pekerjaan penduduk berusia 15 tahun ke atas yang bekerja di Provinsi Lampung. Untuk mengetahui hubungan tersebut, digunakan metode **Chi-Square Independensi** yang dilengkapi dengan perhitungan frekuensi harapan, residual Pearson, dan Cramér's V.

Selain melakukan analisis statistik, proyek ini juga mengembangkan package R bernama **kontab** melalui fungsi `hitung_kontab()`. Pengembangan package menerapkan tiga sistem pemrograman berorientasi objek dalam R, yaitu S3, S4, dan R5, untuk membandingkan struktur objek, validasi tipe data, serta mekanisme pengelolaan dan pembaruan objek.

## Rumusan Masalah & Tujuan

1. Mengembangkan fungsi R melalui package `kontab` untuk melakukan analisis tabel kontingensi pada data struktur ketenagakerjaan di Provinsi Lampung.
2. Menganalisis hubungan antara tingkat pendidikan dan status pekerjaan menggunakan uji Chi-Square Independensi, frekuensi harapan, residual Pearson, dan Cramér's V.
3. Membandingkan implementasi kelas S3, S4, dan Reference Class (R5) berdasarkan struktur objek, validasi tipe data, serta pengelolaan dan pembaruan objek.

## Data

* **Sumber Data:** Dataset `pekerja_lampung` yang tersedia dalam package `kontab`.
* **Jenis Data:** Data sekunder berbentuk tabel kontingensi.
* **Wilayah Penelitian:** Provinsi Lampung.
* **Jumlah Data (N):** 4.697.658 observasi.
* **Ukuran Tabel Kontingensi:** 6 × 4.
* **Variabel Utama:**
    * Tingkat pendidikan (SD, SMP, SMA, dan Perguruan Tinggi).
    * Status pekerjaan (berusaha sendiri, usaha dengan buruh tidak tetap, usaha dengan buruh tetap, buruh/karyawan, pekerja bebas, dan pekerja keluarga).

## Metode Analisis

1. **Analisis Tabel Kontingensi:** Menyajikan distribusi frekuensi berdasarkan kombinasi tingkat pendidikan dan status pekerjaan.
2. **Uji Chi-Square Independensi:** Menguji apakah terdapat hubungan yang signifikan antara tingkat pendidikan dan status pekerjaan.
3. **Frekuensi Harapan (Expected Frequency):** Menghitung jumlah pengamatan yang diharapkan apabila kedua variabel tidak memiliki hubungan.
4. **Residual Pearson:** Mengidentifikasi perbedaan antara frekuensi pengamatan dan frekuensi harapan pada setiap sel tabel kontingensi.
5. **Cramér's V:** Mengukur kekuatan hubungan antara kedua variabel kategorikal.
6. **Pengembangan Package R:** Mengimplementasikan fungsi `hitung_kontab()` dalam package `kontab` untuk menggabungkan seluruh perhitungan statistik.
7. **Implementasi OOP:** Menerapkan dan membandingkan tiga sistem pemrograman berorientasi objek dalam R, yaitu S3, S4, dan R5.

## Temuan Utama (Hasil)

* **Uji Chi-Square:** Diperoleh nilai Chi-Square sebesar **923.887,8** dengan derajat bebas (df) 15 dan p-value yang sangat kecil (ditampilkan sebagai 0 oleh R). Hasil pengujian menunjukkan bahwa terdapat hubungan yang signifikan antara tingkat pendidikan dan status pekerjaan.
* **Frekuensi Harapan:** Menghasilkan nilai frekuensi yang diharapkan pada setiap kombinasi kategori tingkat pendidikan dan status pekerjaan sebagai pembanding terhadap frekuensi pengamatan.
* **Residual Pearson:** Residual positif terbesar sebesar **618,71** terdapat pada kategori buruh/karyawan dengan pendidikan Perguruan Tinggi. Sementara itu, residual negatif terbesar sebesar **-379,70** terdapat pada kategori buruh/karyawan dengan pendidikan SD.
* **Cramér's V:** Diperoleh nilai sebesar **0,2560403** atau sekitar **0,256**, yang menunjukkan bahwa kekuatan hubungan antara tingkat pendidikan dan status pekerjaan relatif tidak terlalu kuat.
* **Perbandingan Kelas:** Implementasi S3, S4, dan R5 menghasilkan perhitungan statistik yang sama, tetapi memiliki perbedaan dalam struktur objek, validasi tipe data, akses data, serta mekanisme pengelolaan dan pembaruan objek.
* **Keberhasilan Package:** Package `kontab` berhasil menggabungkan perhitungan Chi-Square, derajat bebas, p-value, frekuensi harapan, residual Pearson, dan Cramér's V melalui satu fungsi utama, yaitu `hitung_kontab()`.

## Struktur Repositori

* `data/` : Berisi dataset yang digunakan dalam analisis struktur ketenagakerjaan di Provinsi Lampung.
* `R/` : Berisi source code fungsi dan implementasi kelas S3, S4, dan R5 dalam package `kontab`.
* `man/` : Berisi dokumentasi fungsi dalam package R.
* `laporan/` : Berisi dokumen laporan tugas besar.
* `README.md` : Dokumentasi proyek dan petunjuk penggunaan package.

## Cara Menjalankan Script

1. Clone repositori ini:
   ```bash
   git clone <URL_REPOSITORI>
   ```
2. Buka proyek menggunakan RStudio.
3. Instal package yang dibutuhkan sesuai dengan dependensi yang digunakan dalam proyek.
4. Instal dan panggil package `kontab`:
   ```r
   library(kontab)
   ```
5. Panggil dataset yang digunakan:
   ```r
   data("pekerja_lampung")
   ```
6. Jalankan fungsi analisis tabel kontingensi:
   ```r
   hasil <- hitung_kontab(pekerja_lampung)
   ```
7. Gunakan implementasi kelas S3, S4, dan R5 untuk melihat hasil analisis serta membandingkan karakteristik masing-masing kelas.

## Anggota Kelompok 10 (Kelas RB)

* Zoland Ryo Febriano (124450065)
* Adinda Deswita Maharani (124450083)
* Bunga Clarisa Sefa (124450097)
* Jeremi Marolop Partogi Situmorang (124450111)
