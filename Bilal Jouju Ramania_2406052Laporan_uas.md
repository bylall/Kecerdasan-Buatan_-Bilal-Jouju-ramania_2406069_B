# Laporan UAS Kecerdasan Buatan

# Prediksi Penyakit Jantung Menggunakan Algoritma Decision Tree dan K-Nearest Neighbor (KNN)

  Keterangan          Isi
  ------------------- -------------------------
  **Nama**            **Bilal Jouju Ramania**
  **NIM**             **2406069**
  **Program Studi**   **Teknik Informatika**
  **Mata Kuliah**     **Kecerdasan Buatan**

------------------------------------------------------------------------

# 1. Pendahuluan

## 1.1 Latar Belakang

Penyakit jantung merupakan salah satu penyebab utama kematian di dunia.
Dengan memanfaatkan machine learning, data kesehatan pasien dapat
digunakan untuk membantu memprediksi kemungkinan seseorang menderita
penyakit jantung sehingga mendukung proses pengambilan keputusan.

Pada proyek ini digunakan Heart Disease Dataset dengan dua algoritma
klasifikasi, yaitu Decision Tree dan K-Nearest Neighbor (KNN).

## 1.2 Rumusan Masalah

1.  Bagaimana karakteristik dataset penyakit jantung?
2.  Bagaimana membangun model klasifikasi menggunakan Decision Tree dan
    KNN?
3.  Algoritma manakah yang memiliki performa terbaik?

## 1.3 Tujuan

-   Menganalisis dataset.
-   Melakukan preprocessing.
-   Membangun model klasifikasi.
-   Membandingkan performa kedua algoritma.

# 2. Business Understanding

## Problem Statement

Deteksi dini penyakit jantung penting agar pasien memperoleh penanganan
lebih cepat. Dibutuhkan model AI yang mampu membantu prediksi
berdasarkan data medis.

## Goals

Membangun model klasifikasi penyakit jantung menggunakan machine
learning.

## Solution Statement

Algoritma yang digunakan: - Decision Tree - K-Nearest Neighbor (KNN)

Evaluasi menggunakan Accuracy, Precision, Recall, F1-Score, dan
Confusion Matrix.

# 3. Data Understanding

Dataset yang digunakan adalah Heart Disease Dataset.

Informasi yang akan dilengkapi setelah notebook dijalankan: - Jumlah
data - Jumlah atribut - Tipe data - Distribusi target

  Variabel   Keterangan
  ---------- -----------------------------
  age        Umur pasien
  sex        Jenis kelamin
  cp         Jenis nyeri dada
  trestbps   Tekanan darah
  chol       Kolesterol
  fbs        Gula darah puasa
  restecg    Hasil EKG
  thalach    Detak jantung maksimum
  exang      Angina akibat olahraga
  oldpeak    Depresi ST
  slope      Kemiringan ST
  ca         Jumlah pembuluh darah utama
  thal       Kondisi thalassemia
  target     Status penyakit jantung

# 4. Exploratory Data Analysis (EDA)

Tahapan: - Cek missing value - Cek duplicate - Histogram - Countplot
target - Heatmap korelasi - Pie chart - Pairplot

Setiap visualisasi akan dijelaskan berdasarkan hasil notebook.

# 5. Data Preparation

Tahapan: - Memisahkan fitur dan target - Train-test split -
StandardScaler

# 6. Modeling

Model yang digunakan: 1. Decision Tree 2. K-Nearest Neighbor (KNN)

# 7. Evaluation

Metrik: - Accuracy - Precision - Recall - F1-Score - Confusion Matrix

Tabel hasil akan diisi sesuai output notebook.

# 8. Kesimpulan

Kesimpulan akan disusun berdasarkan hasil evaluasi model terbaik.

# 9. Saran

-   Menambah jumlah data.
-   Mencoba algoritma lain seperti Random Forest atau XGBoost.
-   Melakukan hyperparameter tuning.

# Daftar Pustaka

Akan dilengkapi menggunakan 5 jurnal ilmiah yang relevan.
