# Prediksi Harga Sewa Kos di Sekitar Universitas Brawijaya

Proyek kelompok mata kuliah Penerapan Kecerdasan Artifisial, S1 Teknik Informatika, Universitas Brawijaya. Proyek ini mengestimasi harga sewa kos dari karakteristik kamar, fasilitas, dan jarak ke kampus.

## Data dan fitur

Setelah pemeriksaan kelengkapan, dataset berisi 205 listing dalam radius 2 km dari Tugu Rektorat UB. Data dikumpulkan secara manual dari listing Mamikos. Satu baris mewakili satu listing atau tipe kamar, sehingga satu gedung dapat muncul dalam beberapa baris. Target prediksi adalah harga sewa bulanan dalam rupiah (`price_per_month`). Jarak yang digunakan sebagai fitur adalah jarak rute motor ke UB.

| Kelompok | Contoh | Cara digunakan |
| --- | --- | --- |
| Numerik | Jarak ke UB, luas kamar, minimum periode sewa | Dimasukkan sebagai angka. Jarak dinyatakan dalam kilometer dan minimum sewa dalam bulan. |
| Ketersediaan fasilitas | AC, dapur, shower, pemanas air, meja, kursi, lemari, kasur | Untuk fitur ketersediaan, `0` berarti tidak tersedia dan `1` berarti tersedia. |
| Tipe fasilitas biner | Jenis kloset dan kategori kamar mandi | Diubah menjadi indikator berdasarkan kode pada data sumber. |
| Kategorikal | Tipe kos, parkir, kulkas, televisi | Diperlakukan sebagai kategori. Tipe kos mencakup putra, putri, dan campur. |
| Identitas listing | Nama, alamat, koordinat | Alamat dan koordinat membantu membentuk kelompok gedung. Nama digunakan dalam audit data. Identitas listing dikeluarkan dari masukan model. |

Total ada 20 fitur masukan, terdiri dari 3 numerik, 13 biner, dan 4 kategorikal. Indikator ketersediaan kasur dikeluarkan karena nilainya konstan.

## Evaluasi

- Sebanyak 166 listing digunakan untuk pengembangan model dan 39 listing untuk pengujian.
- Listing dikelompokkan berdasarkan gedung. Pembagian data menjaga agar kamar dari gedung yang sama berada di sisi yang sama pada setiap split.
- Kandidat model dibandingkan menggunakan validasi silang lima fold dengan GroupKFold. Model dipilih berdasarkan rata-rata Mean Absolute Error (MAE) validasi, lalu dilatih ulang pada seluruh data pengembangan.

## Hasil

CatBoost memperoleh rata-rata MAE validasi terendah, yaitu Rp192.716, di antara regresi linear berganda, Random Forest, XGBoost, LightGBM, dan CatBoost. Pada 39 listing uji, hasilnya sebagai berikut.

| Model | MAE uji | RMSE uji |
| --- | ---: | ---: |
| Baseline median | Rp415.406 | Rp504.539 |
| CatBoost | Rp155.035 | Rp200.388 |

MAE CatBoost menunjukkan bahwa estimasi harga berbeda sekitar Rp155 ribu dari harga listing secara rata-rata absolut. Hasil ini terbatas pada sampel uji dan cakupan wilayah penelitian. Pada segmen Rp2 juta ke atas, 3 dari 4 listing uji diprediksi terlalu rendah. Sampel segmen tersebut kecil, dan performa model di luar radius studi masih perlu dievaluasi.

## Menjalankan notebook

1. Buka [notebook proyek](./prediksi_harga_kos_ub.ipynb). Tabel metrik dan grafik evaluasi sudah tersimpan di dalamnya.
2. Untuk mengulang eksperimen, unduh notebook dan buka di Google Colab. Jalankan sel instalasi, lalu jalankan sel berikutnya sampai muncul permintaan unggah.
3. Unggah satu CSV sumber proyek sesuai skema notebook, lalu lanjutkan eksekusi. Untuk Jupyter lokal, isi variabel lingkungan `KOS_CSV_PATH` dengan path ke CSV sebelum memulai kernel.

CSV sumber tidak disertakan di repositori. Untuk menjalankan ulang eksperimen, pembaca memerlukan file sumber secara terpisah.

## Kontribusi pribadi

Dalam proyek kelompok ini, saya mengusulkan dua perubahan dalam perancangan fitur.

- Mempertimbangkan fasilitas tambahan seperti shower, pemanas air, dan kulkas sebagai kandidat fitur yang berpotensi membedakan kos di segmen harga yang berbeda.
- Mengganti penilaian kualitas furnitur dengan indikator tersedia atau tidak tersedia. Empat anggota tim belum memiliki panduan visual untuk menilai kualitas secara seragam, sehingga pencatatan ketersediaan lebih mudah diterapkan secara konsisten.

AI digunakan untuk membantu eksplorasi dan penyusunan kode selama proyek berlangsung.

## Referensi proyek

- Christian, Y., Herman, & Jerry. (2023). *Rental Price Prediction of Boarding Houses in Batam City Using Linear Regression and Random Forest Algorithms*. Journal of Applied Informatics and Computing, 7(2), 263–270.
- Mohede, N. R. J., Rahmat, B., & Kartini, K. (2024). *Prediction of Boarding House Rental Prices Using Multiple Linear Regression Method*. International Journal of Education, Information Technology and Others, 7(3), 191–199. [DOI](https://doi.org/10.5281/zenodo.13688260)
- Rahman, A., Yusnita, A., & Ekawati, H. (2025). *Penerapan Algoritma XGBoost Dalam Prediksi Harga Sewa Kos Di Kota Samarinda*. Bulletin of Information Technology, 6(2).
- Samhadi, R. M., Basuki, B. M., & Sugiono. (2022). *Implementasi Multiple Linear Regression pada Machine Learning untuk Prediksi Harga Kost di Kota Malang*. Fakultas Teknik, Universitas Islam Malang.
- Syawaludin & Antonius Bagas Sunu W. A. (2025). *Perbandingan Model Ensemble Learning Dalam Memprediksi Harga Sewa Indekos di Jakarta*. Jurnal Informatika dan Teknik Elektro Terapan, 13(3S1). [DOI](https://doi.org/10.23960/jitet.v13i3S1.7737)
- Utomo, D., Fauzi, A., & Sanjaya, A. (2026). *Implementation of Machine Learning using the Multiple Linear Regression Method for Boarding House (Kost) Rental Price Prediction Around Universitas BSI Jatiwaringin Campus*. Journal of Artificial Intelligence and Engineering Applications, 6(1).
