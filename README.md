# School Equipment Inventory & Lending Backend (Laravel 10)

A **Laravel 10** REST API backend for managing school equipment inventory and tracking student borrowing and return workflows. Paired with the Vue.js frontend in [`fe-aplikasi-gudang`](https://github.com/Hansooyoung/fe-aplikasi-gudang).

## Core Modules

- **Authentication:** User authentication and access handling (`AuthController`).
- **Inventory & Vendors:** Equipment inventory (`BarangInventaris`), item categories (`JenisBarang`), and vendor records.
- **School Directory:** Department (`Jurusan`), class (`Kelas`), and student (`Siswa`) data management.
- **Circulation Logs:** Borrowing (`Peminjaman`) and return (`Pengembalian`) transaction endpoints.

## Quick Start

```bash
# 1. Install PHP dependencies
composer install

# 2. Configure environment and app key
cp .env.example .env
php artisan key:generate

# 3. Update database settings in .env, then run migrations
php artisan migrate

# 4. Start the local server
php artisan serve
```

<details>
<summary>Ringkasan Bahasa Indonesia</summary>

Backend API Laravel 10 untuk pencatatan inventaris barang sekolah serta pengelolaan peminjaman dan pengembalian oleh siswa. Pasangan dari frontend [`fe-aplikasi-gudang`](https://github.com/Hansooyoung/fe-aplikasi-gudang).

</details>
