# 📊 Analisis Perbandingan CNN from Scratch vs Transfer Learning (MobileNetV2)

<p align="center">
  <img src="https://img.shields.io/badge/Main_Language-Python-blue?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Framework-PyTorch-EE4C2C?style=for-the-badge&logo=pytorch" alt="PyTorch">
  <img src="https://img.shields.io/badge/Environment-Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab" alt="Google Colab">
  <img src="https://img.shields.io/badge/OS-Arch_Linux-1793D1?style=for-the-badge&logo=archlinux" alt="Arch Linux">
</p>

---

## 👤 Identitas Mahasiswa
> **Tugas 4 (Individu) — Mata Kuliah Machine Learning / Deep Learning**

* **Nama:** Muhammad Shahan Syah Naufal Abdullah
* **NIM:** `452024611028`
* **Jurusan:** Teknik Informatika
* **Instansi:** Universitas Darussalam Gontor

---

## 📂 Struktur Repositori
```text
Klasifikasi-CNN-TransferLearning/
├── cnn_vs_transfer_learning.ipynb       # File Jupyter Notebook eksperimen
├── Analisis_Perbandingan_CNN_....pdf    # Laporan formal format IEEE Standar
└── README.md                            # Dokumentasi proyek 
📝 Penjelasan & Analisis Eksperimen

Proyek ini melakukan studi komparatif antara dua pendekatan utama dalam klasifikasi citra biner menggunakan Deep Learning:
1. Pendekatan CNN from Scratch

    Penjelasan: Di sini, arsitektur jaringan saraf konvolusi dibangun sepenuhnya secara mandiri dari awal (from scratch). Struktur model terdiri dari beberapa lapisan Conv2d untuk ekstraksi fitur spasial, MaxPooling2d untuk reduksi dimensi, diikuti oleh Fully Connected Layer (Linear) di bagian akhir.

    Karakteristik: Model memulai proses latihan dengan bobot acak (random initialization). Oleh karena itu, kurva akurasi merangkak naik secara bertahap dari nilai yang rendah seiring bertambahnya epoch, karena model harus mempelajari pola visual dasar (seperti garis dan tepi) secara mandiri.

    Hasil: Berhasil mencapai akurasi pengujian sebesar 83.33% dalam waktu komputasi yang sangat singkat yaitu 2.66 detik.

2. Pendekatan Transfer Learning (MobileNetV2)

    Penjelasan: Pendekatan ini memanfaatkan arsitektur MobileNetV2 yang sudah dilatih sebelumnya (pre-trained model) menggunakan dataset raksasa ImageNet. Strategi yang diimplementasikan adalah Feature Extraction, di mana seluruh bobot lapisan konvolusi dibekukan (freezing layers), dan hanya memodifikasi serta melatih ulang bagian classifier paling ujung agar sesuai dengan jumlah kelas target (biner).

    Karakteristik: Karena model sudah memiliki "pengetahuan" dasar yang sangat kuat tentang struktur objek visual dunia nyata, grafik loss langsung mengecil drastis dan kurva akurasi langsung melonjak tinggi serta stabil sejak epoch awal tanpa perlu waktu adaptasi yang lama.

📊 Ringkasan Hasil Eksperimen
Metode Arsitektur	Dataset Teruji	Akurasi Pengujian	Waktu Komputasi	Karakteristik Kurva
CNN from Scratch	CIFAR-10 Sub-dataset	83.33%	2.66 Detik	Konvergensi bertahap sejak epoch awal
Transfer Learning	Oxford-IIIT Pet Dataset	Stable High	Optimized
