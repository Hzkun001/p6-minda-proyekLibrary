# Proyek Aplikasi Diari P6Minda

Sebuah aplikasi diari modern untuk Android yang dikembangkan menggunakan teknologi terbaru dari ekosistem Android Jetpack.

## Deskripsi

Aplikasi ini adalah sebuah diari digital pribadi yang memungkinkan pengguna untuk mencatat pemikiran, pengalaman, dan momen berharga mereka. Didesain dengan antarmuka yang bersih dan minimalis, aplikasi ini fokus pada kemudahan penggunaan dan pengalaman pengguna yang menyenangkan.

## Fitur Utama

- **UI Modern**: Antarmuka yang dibangun sepenuhnya menggunakan Jetpack Compose dengan tema Material 3.
- **Penyimpanan Lokal**: Menggunakan Room Database untuk menyimpan semua entri diari secara aman di perangkat.
- **Navigasi Intuitif**: Navigasi antar layar yang mulus menggunakan Jetpack Navigation for Compose.
- **Asynchronous**: Mengandalkan Kotlin Coroutines untuk operasi latar belakang yang efisien, memastikan aplikasi tetap responsif.
- **Pengaturan Pengguna**: Memanfaatkan DataStore untuk menyimpan preferensi sederhana pengguna.

## Teknologi & Dependensi

- **Kotlin**: Bahasa pemrograman utama.
- **Jetpack Compose**: Toolkit UI modern untuk membangun antarmuka pengguna native.
- **Material 3**: Komponen dan pedoman desain terbaru dari Google.
- **ViewModel & Lifecycle**: Untuk mengelola data terkait UI dengan cara yang sadar akan siklus hidup.
- **Room Database**: Lapisan abstraksi SQLite untuk penyimpanan data lokal yang persisten.
- **Navigation Compose**: Untuk navigasi di dalam aplikasi Compose.
- **DataStore**: Solusi penyimpanan data key-value yang modern dan efisien.
- **Kotlin Coroutines**: Untuk manajemen konkurensi dan tugas asynchronous.

## Setup Proyek

Untuk menjalankan proyek ini, ikuti langkah-langkah berikut:

1.  **Clone repositori** ini ke mesin lokal Anda.
2.  Buka proyek menggunakan **Android Studio** (versi terbaru direkomendasikan).
3.  Tunggu hingga proses **Gradle Sync** selesai untuk mengunduh semua dependensi yang diperlukan.
4.  Jalankan aplikasi pada **emulator** atau **perangkat Android fisik** (API level 24 atau lebih tinggi).

## Struktur Proyek

Proyek ini mengikuti arsitektur yang direkomendasikan Google dengan pemisahan yang jelas antara UI, data, dan logika bisnis, memanfaatkan komponen arsitektur Android Jetpack.

## Dokumentasi Proyek
<p align="center">
  <img src="https://github.com/user-attachments/assets/efc5cf04-a158-4857-9ab7-e541c40d747e" width="350" alt="Screenshot 1" />
  <img src="https://github.com/user-attachments/assets/621c06e7-7466-4f40-9261-428beff1522c" width="350" alt="Screenshot 2" />
  <img src="https://github.com/user-attachments/assets/f8384a45-8b87-4055-a4d4-e28309d54cbe" width="350" alt="Screenshot 3" />
  <img src="https://github.com/user-attachments/assets/1b4da6b7-59b8-4308-9ba1-028de922090c" width="350" alt="Screenshot 4" />
</p>

---
*README ini dibuat secara otomatis berdasarkan struktur dan dependensi proyek.*
