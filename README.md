# Backend Inventaris & Peminjaman Barang Sekolah (Laravel 10)

Backend API berbasis **Laravel 10** untuk mencatat inventaris barang sekolah serta mengelola proses peminjaman dan pengembalian oleh siswa. Repositori ini merupakan pasangan backend dari [`fe-aplikasi-gudang`](https://github.com/Hansooyoung/fe-aplikasi-gudang).

## Modul Utama

- **Autentikasi:** Pengelolaan akses pengguna melalui `AuthController`.
- **Inventaris & Vendor:** Pengelolaan barang inventaris, jenis barang, dan data vendor.
- **Data Sekolah:** Pengelolaan data jurusan, kelas, dan siswa.
- **Sirkulasi Barang:** Pencatatan peminjaman dan pengembalian barang inventaris.

## Cara Menjalankan

```bash
# 1. Pasang dependensi PHP
composer install

# 2. Salin konfigurasi lingkungan & buat key aplikasi
cp .env.example .env
php artisan key:generate

# 3. Sesuaikan koneksi database di .env, lalu jalankan migrasi
php artisan migrate

# 4. Jalankan server lokal
php artisan serve
```
