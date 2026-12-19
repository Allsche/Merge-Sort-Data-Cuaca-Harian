# Merge Sort Data Cuaca Harian

Laboratorium web interaktif untuk memvisualisasikan dan membandingkan performa algoritma **Merge Sort** menggunakan pendekatan **Top-Down (Rekursif)** dan **Bottom-Up (Iteratif)** pada dataset cuaca harian (suhu dan curah hujan).

## Fitur Utama

- **Perbandingan Algoritma (Benchmarking):** Mengukur jumlah operasi perbandingan (*comparisons*) serta rata-rata waktu eksekusi (`ms`) antara Merge Sort Top-Down dan Bottom-Up secara berdampingan.
- **Dukungan Dataset Fleksibel:**
  - Mendukung unggah file `.csv` dengan format standar **BMKG** (`Tanggal`, `Tavg`, `RR`) maupun **Kaggle** (`Formatted Date`, `Temperature`).
  - Dilengkapi generator **Data Contoh 365 Hari** untuk pengujian instan tanpa perlu menyiapkan file eksternal.
- **Kontrol Pengurutan Dinamis:** Mengurutkan data berdasarkan parameter **Suhu (°C)** atau **Curah Hujan (mm)** secara menaik (*ascending*) maupun menurun (*descending*).
- **Antarmuka Interaktif & Motion Design:**
  - Objek cuaca 3D interaktif yang merespons interaksi kursor dan mode data.
  - Koreografi animasi berbasis **GSAP** untuk transisi elemen, penghitung angka telemetri, grafik batang benchmark, dan pratinjau tabel hingga 500 baris.
  - Mendukung mode terang (*Light Mode*) dan mode gelap (*Dark Mode*).

## Teknologi yang Digunakan

- **Struktur & Gaya:** HTML5, CSS3 (Custom Properties, CSS Grid, Flexbox)
- **Logika & Parsing Data:** Vanilla JavaScript (ES6+)
- **Animasi & Visual 3D:** GSAP (GreenSock Animation Platform) & Zdog / WebGL ringan
- **Tipografi:** Plus Jakarta Sans / IBM Plex Sans & JetBrains Mono

## Cara Menjalankan

### 1. Secara Lokal
1. Clone atau unduh repositori ini.
2. Buka file `index.html` (atau `code.html`) langsung menggunakan browser modern (Chrome, Edge, Firefox, atau Safari). Tidak memerlukan proses *build* atau server backend tambahan.

### 2. Melalui GitHub Pages
1. Pastikan file HTML utama dinamai `index.html`.
2. Buka tab **Settings** -> **Pages** di repositori GitHub ini.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Klik **Save** dan tunggu beberapa saat hingga tautan website aktif.

## Analisis Singkat Algoritma

| Aspek | Merge Sort Top-Down | Merge Sort Bottom-Up |
| :--- | :--- | :--- |
| **Pendekatan** | Rekursif (*Divide and Conquer*) | Iteratif (menggabungkan *sub-array* ukuran $1, 2, 4, 8, \dots$) |
| **Kompleksitas Waktu** | $O(n \log n)$ pada semua kasus | $O(n \log n)$ pada semua kasus |
| **Kompleksitas Ruang** | $O(n)$ array bantu + $O(\log n)$ *call stack* | $O(n)$ array bantu tanpa beban rekursi |
| **Stabilitas** | Stabil (mempertahankan urutan asli nilai yang sama) | Stabil (mempertahankan urutan asli nilai yang sama) |
