# Optimasi Model Prediktif Harga Emas Dunia Menggunakan Feature Engineering Indikator Teknikal dan Algoritma Ensemble Learning

Proyek ini merupakan tugas mata kuliah **Data Mining** (Program Studi Statistika Terapan dan Komputasi, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Semarang) yang membandingkan kinerja algoritma *ensemble learning* dalam memprediksi harga penutupan harian emas dunia (**XAU/USD**) pada hari perdagangan berikutnya. Eksperimen dilakukan menggunakan data historis dari Investing.com dengan mengevaluasi dua skenario target prediksi, pengaruh penambahan 13 indikator teknikal, serta optimasi *hyperparameter* terhadap *baseline* model naif.

## Dataset & Pembagian Data

* **Sumber & Periode Mentah:** Data historis harian spot XAU/USD dari Investing.com (16 November 2021 – 16 November 2026, total **1.295 baris** dan 7 atribut awal).
* **Preprocessing & Data Bersih:** Kolom `Vol.` dihapus karena kosong seluruhnya, tipe data tanggal dan numerik dirapikan, diurutkan secara kronologis tanpa duplikat, serta dibersihkan dari nilai kosong akibat fitur *rolling* dan pergeseran target (`shift(-1)`), menyisakan **1.274 baris** (14 Desember 2021 – 15 November 2026).
* **Chronological Split (80:20):**
  * **Data Latih:** **1.019 baris** (14 Desember 2021 – 24 November 2025), dengan harga penutupan maksimum **USD 4.356**.
  * **Data Uji:** **255 baris** (25 November 2025 – 15 November 2026), dengan lonjakan harga hingga mencapai **USD 5.400,25**.

## Metodologi & Eksperimen

* **Himpunan Fitur:**
  * **Tanpa Feature Engineering (5 fitur):** `Open`, `High`, `Low`, `Price`, dan `Change %`.
  * **Dengan Feature Engineering (18 fitur):** 5 fitur dasar ditambah 13 indikator teknikal (`Lag_1`, `Lag_2`, `Lag_3`, `Lag_5`, `SMA_5`, `SMA_10`, `SMA_20`, `EMA_5`, `EMA_10`, `EMA_20`, `RSI_14`, `Volatility_10`, dan `Volatility_20`).
* **Skenario Target Prediksi:**
  * **Skenario A (Harga Absolut):** Memprediksi harga penutupan hari perdagangan berikutnya ($t+1$) secara langsung.
  * **Skenario B (Return ke Harga):** Memprediksi *return* harian berikutnya lalu mengonversinya kembali ke skala harga USD.
* **Algoritma & Tuning:** **Random Forest Regressor**, **XGBoost Regressor**, dan **LightGBM Regressor** dievaluasi dengan parameter awal maupun hasil `RandomizedSearchCV` (`TimeSeriesSplit` 5 lipatan pada data latih, mengoptimalkan MAE), lalu dibandingkan terhadap **Model Naif** (MAE **57,895 USD**, RMSE **82,284 USD**, MAPE **1,286%**).

## Ringkasan Hasil Utama

* **Keterbatasan Prediksi Harga Absolut (Skenario A):** Model berbasis pohon kesulitan mengekstrapolasi nilai di luar rentang data latih saat harga uji melonjak di atas USD 4.356, sehingga menghasilkan MAPE **5,222% – 7,772%** (terbaik dicapai XGBoost tanpa FE dengan MAE **249,375 USD** dan MAPE **5,222%**).
* **Performa Terbaik Model ML (Skenario B):** Mengubah target ke *return* menurunkan tingkat kesalahan secara signifikan di semua algoritma. Konfigurasi terbaik dicapai oleh **Random Forest tanpa FE setelah tuning** dengan MAE **58,748 USD**, RMSE **82,774 USD**, dan MAPE **1,303%** (diikuti ketat oleh LightGBM dengan MAE **58,811 USD** dan MAPE **1,309%**).
* **Dampak Feature Engineering & Perbandingan Baseline:** Penambahan 13 indikator teknikal belum menurunkan MAE pada seluruh kombinasi pengujian (kenaikan MAE berkisar **+0,19% hingga +45,22%**), dan belum ada model *machine learning* yang mengungguli model naif pada periode uji tersebut.

## Penulis

* **Kirana Aripuspa Wardani** (2404010010)
* **Inayah Syafa Shalihah Prayitno** (2404010020)
* **Zakia Fitriana Azzahra** (2404010032)

Kalau kamu juga berencana menambahkan bagian struktur folder repositori atau cara menjalankan *notebook* di `README.md`, beri tahu saja nama file/folder di repositori kalian supaya bisa langsung disesuaikan.
