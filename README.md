# Lab10Web — Praktikum 13: Testing, Debugging, Performa, dan Usability

**Nama:** Pahmi Dwika Fahlevi  
**NIM:** 312510389  
**Dosen:** Agung Nugroho, S.Kom., M.Kom.  
**Mata kuliah:** Pemrograman Web, S1 Teknik Informatika, Universitas Pelita Bangsa

## Fitur
- Login/logout berbasis sesi, role `admin` dan `user`
- CRUD artikel (hapus khusus admin, dilindungi token CSRF)
- Daftar artikel dengan pagination (10 per halaman) dan pencarian judul memakai Fetch API + debounce 350 ms
- API detail artikel: `api/artikel.php?id=1`

## Cara menjalankan
Kebutuhan: PHP 8.x (mysqli, mbstring), MariaDB/MySQL, Apache.

1. Salin folder `Lab10Web` ke document root (`htdocs` atau `/var/www/html`).
2. Buat database dan akun database lokal:
   ```sql
   CREATE DATABASE lab10web CHARACTER SET utf8mb4;
   CREATE USER 'lab10'@'localhost' IDENTIFIED BY 'lab10_lokal';
   GRANT ALL ON lab10web.* TO 'lab10'@'localhost';
   ```
   Untuk XAMPP dengan akun lain, ubah `config.php`.
3. Isi data uji (menghapus tabel `users` dan `artikel` yang lama): `php database/seed.php`
4. Buka `http://localhost/Lab10Web/`

Akun uji `admin` dan `user` dibuat oleh `database/seed.php`; password default ada di berkas itu dan bisa diganti lewat variabel `ADMIN_PASS` / `USER_PASS`. Hanya untuk latihan lokal.

`database/.htaccess` baru berlaku jika Apache mengizinkannya (`AllowOverride All`).

## Struktur
```
Lab10Web/
├── api/          artikel-list.php, artikel.php
├── assets/       css/style.css, js/artikel-list.js
├── database/     schema.sql, seed.php, .htaccess
├── module/       auth/, artikel/, dashboard.php
├── template/     header.php, footer.php
├── config.php
└── index.php
```

## Hasil pengujian (27 Desember 2026, localhost)
| Kelompok | Sebelum perbaikan | Sesudah perbaikan |
|---|---|---|
| TC-01 s.d. TC-10 | 10/10 PASS | 10/10 PASS |
| AJ-01 s.d. AJ-08 | 8/8 PASS | 8/8 PASS |
| Uji tambahan EX-01 s.d. EX-08 | 4/8 PASS | 8/8 PASS |

Perbaikan: wildcard `%` `_` di-escape, halaman di luar rentang dibatasi, folder `database/` ditutup dari web, error koneksi database dikembalikan sebagai JSON, dan daftar hanya mengirim cuplikan 150 karakter (transfer halaman daftar 24.992 → 5.804 byte).

Evaluasi usability dengan responden dicatat di laporan.
