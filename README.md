Identitas Mahasiswa
- **Nama** : Septina Asti Nabila
- **NIM**  : 23215005
- **Tempat PKL** : Dinas Perpustakaan dan Kearsipan Kab. Tegal 

Judul Sistem : **Perancangan Sistem E-Agenda Pimpinan Berbasis Web untuk Pengelolaan Agenda dan Kegiatan Instansi Perpustakaan**

Deskripsi Sistem :
Sistem E-Agenda Berbasis Web merupakan aplikasi yang dirancang untuk membantu pengelolaan agenda pimpinan dan kegiatan instansi secara terkomputerisasi. Sistem ini memudahkan administrator dalam mengelola data pengguna, data pegawai, agenda pimpinan, serta jadwal kegiatan sehingga proses pencatatan dan pencarian data menjadi lebih efektif dan efisien.

Teknologi yang Digunakan :
- HTML
- CSS
- JavaScript
- PHP Native
- MySQL
- Bootstrap
- XAMPP
- Sublime Text

Cara Menjalankan Sistem Secara Lokal : 
### 1. Clone Repository

```bash
git clone https://github.com/AstiNabila/Sistem-E-Agenda-Berbasis-Web-.git
```

### 2. Pindahkan Folder Project

Salin folder project ke direktori:

```
C:\xampp\htdocs\
```

---

### 3. Jalankan XAMPP

Aktifkan layanan berikut:

- Apache
- MySQL

---

### 4. Import Database

1. Buka browser.
2. Masuk ke **http://localhost/phpmyadmin**.
3. Buat database baru (misalnya `e_agenda`).
4. Import file database (.sql) yang tersedia pada project.

---

### 5. Konfigurasi Koneksi Database

Pastikan file konfigurasi database telah sesuai.

Contoh konfigurasi:

```php
$host = "localhost";
$user = "root";
$password = "";
$database = "e_agenda";
```

---

### 6. Jalankan Aplikasi

Buka browser kemudian akses:

```
http://localhost/E-Agenda
```

---

## Fitur Sistem

- Login Admin
- Dashboard
- Manajemen Data User
- Manajemen Data Pegawai
- Manajemen Agenda Pimpinan
- Manajemen Jadwal Kegiatan
- CRUD Data
- Logout

---

## Lisensi

Repository ini dibuat untuk memenuhi kebutuhan Praktik Kerja Lapangan (PKL) dan sebagai media pembelajaran.
