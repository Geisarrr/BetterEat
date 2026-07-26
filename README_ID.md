# 🥗 BetterEat — Aplikasi Web Pemantau Nutrisi & Kalori Harian

[![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net)
[![License](https://img.shields.io/badge/License-MIT-green.style=for-the-badge)]()

**BetterEat** adalah aplikasi web *full-stack* berbasis Laravel yang dirancang untuk membantu masyarakat umum maupun penderita kondisi medis tertentu (seperti Diabetes, Hipertensi, dan Kolesterol) dalam memantau asupan nutrisi harian, menemukan resep makanan sehat sesuai standar Tabel Komposisi Pangan Indonesia (TKPI), serta berinteraksi dalam komunitas kesehatan.

---

## 📌 Fitur-Fitur Utama

### 🧮 1. Kalkulator Gizi & Integrasi Database TKPI
* **100+ Data Pangan Indonesia (TKPI)**: Terintegrasi langsung dengan database resmi *Tabel Komposisi Pangan Indonesia*.
* **Perhitungan Nutrisi Real-time**: Menghitung **5 nilai gizi utama** (Kalori, Protein, Lemak, Karbohidrat, Serat) secara otomatis berdasarkan takaran gramasi atau porsi acuan (Piring, Mangkok, Porsi, atau Gram Custom).
* **Rekomendasi Alternatif Sehat**: Memberikan saran bahan makanan pengganti yang lebih rendah kalori namun tetap kaya protein secara otomatis.
* **Pencatatan Otomatis**: Hasil kalkulasi gizi dapat langsung dimasukkan ke jurnal makanan harian pengguna.

### 🥗 2. Manajemen & Pencarian Resep Sehat
* **Filter Kategori Penyakit**: Memfilter resep sesuai kondisi kesehatan (*Diabetes, Hipertensi, Kolesterol, Asam Urat, Fitness, Diet Nusantara*).
* **Batas Budget & Kalori**: Pencarian resep berdasarkan estimasi anggaran biaya (misal: <= Rp 25.000) dan ambang batas kalori.
* **Kalkulasi Nutrisi Resep Otomatis (Admin)**: Admin cukup memasukkan bahan baku dan takaran gram, lalu sistem secara otomatis menghitung total kalori, gizi, dan *Glycemic Index* (GI) resep.
* **Koleksi Resep Simpanan**: Menyimpan resep favorit pengguna cukup dengan satu klik (*Save/Unsave Toggle*).

### 💬 3. Community Hub (Ruang Diskusi & Berbagi)
* **Berbagi Tips & Artikel**: Unggah postingan, foto makanan sehat, dan pengalaman pola makan.
* **Komentar Bercabang (Nested Replies)**: Mendukung diskusi dengan balasan komentar bertingkat.
* **Interaksi Sosial & Moderasi**: Fitur *Like* postingan, pengelolaan konten pribadi, serta pelaporan postingan untuk dimoderasi oleh admin.

### 👤 4. Profil Kesehatan Personal & Jurnal Makanan
* **Pembuatan Profil Otomatis**: Profil kesehatan otomatis dibuat saat pengguna melakukan registrasi.
* **Monitoring Target Kalori**: Memantau konsumsi kalori harian terhadap target pribadi (misal: 2.000 kkal/hari) melalui indikator *progress bar* visual.

### 🛡️ 5. Dashboard Analitik Admin
* **Role-Based Access Control (RBAC)**: Pemisahan hak akses antara akun `user` dan `admin`.
* **Statistik Sesi 7 Hari**: Memantau tren keaktifan pengguna, jumlah sesi harian, dan postingan komunitas.
* **Manajemen Konten & Moderasi**: Mengelola database master TKPI, mengubah role akun, mengelola resep, serta memoderasi postingan/komentar yang terlaporkan.

---

## 📖 Panduan Cara Menggunakan Aplikasi (User Guide)

Jika Anda ingin mencoba dan menggunakan aplikasi **BetterEat**, berikut langkah-langkah penggunaan setiap fiturnya:

### 🔑 1. Pendaftaran & Login Akun
1. Buka halaman utama dan klik tombol **Register**.
2. Isi nama lengkap, username, email, dan password.
3. Setelah berhasil mendaftar, Anda dapat *login* menggunakan **email atau username**.
4. Buka menu **Profil** untuk memperbarui usia, berat badan (kg), kondisi kesehatan, serta target kalori harian Anda.

### 🧮 2. Menggunakan Kalkulator Gizi
1. Buka menu **Kalkulator Gizi** pada navigasi atas.
2. Ketik nama bahan makanan pada kolom pencarian (contoh: *Beras merah, Dada ayam, Tempe*).
3. Pilih porsi/satuan yang sesuai (misal: 1 Piring atau ketik gramasi custom seperti 150g).
4. Klik tombol **Hitung Kandungan Nutrisi**.
5. Ringkasan total kalori, protein, lemak, karbohidrat, dan grafik perbandingan akan langsung muncul di panel kanan.
6. Cek juga kolom **Alternatif Lebih Sehat** untuk melihat saran opsi bahan makanan lain dengan kalori lebih rendah.

### 🥗 3. Menjelajahi & Menyimpan Resep
1. Buka menu **Resep**.
2. Gunakan tab filter kategori kesehatan (misal: *Diabetes* atau *Hipertensi*) atau filter batas anggaran biaya (misal: *Rp 25.000*).
3. Klik pada kartu resep untuk melihat **Detail Bahan, Langkah Memasak, dan Rincian Gizi Lengkap**.
4. Klik tombol **Simpan Resep** (ikon penanda/bookmark) untuk memasukkan resep ke koleksi pribadi Anda di menu **Simpanan**.

### 💬 4. Berinteraksi di Community Hub
1. Buka menu **Komunitas**.
2. Untuk membuat postingan baru, klik kotak *"Apa yang sedang Anda pikirkan?"*, masukkan judul, isi cerita/resep, pilih kategori, dan unggah foto (opsional).
3. Anda dapat menyukai (*like*) postingan pengguna lain, memberikan komentar utama, atau membalas (*reply*) komentar tertentu.
4. Jika Anda pemilik postingan/komentar, Anda dapat mengedit atau menghapusnya kapan saja.

### 🛡️ 5. Fitur Khusus Admin (Management Panel)
1. Login menggunakan akun bertipe **Admin**.
2. Masuk ke halaman **Admin Dashboard** untuk melihat analitik pengguna dan statistik platform.
3. Gunakan menu **Manajemen Resep** untuk menambah resep baru—masukkan bahan-bahan TKPI dan gramasinya, lalu sistem akan menghitung otomatis total gizinya.
4. Gunakan menu **Data TKPI** untuk mengedit atau menambah database bahan pangan baru.
5. Gunakan menu **Moderasi Komunitas** untuk meninjau atau menghapus konten yang dilaporkan.

---

## 🛠️ Teknologi yang Digunakan (Tech Stack)

* **Backend**: Laravel 11 (PHP 8.2+)
* **Frontend**: Blade Templates, Tailwind CSS, JavaScript / Alpine.js
* **Database**: MySQL / SQLite (12 Tabel Relasional)
* **Otentikasi**: Laravel Session-based Auth (Dukungan multi-field Login: Email atau Username)
* **Asset Bundler**: Vite

---

## 🗄️ Arsitektur Database

Aplikasi ini menggunakan 12 tabel relasional:
1. `users` — Menyimpan kredensial akun, role (`user`, `admin`), dan foto profil.
2. `user_profiles` — Menyimpan umur, berat badan (kg), kondisi kesehatan, dan target kalori harian.
3. `food_nutrition_tkpi` — Database master 100+ bahan makanan mentah/olahan Indonesia beserta nilai gizi per 100g.
4. `calorie_logs` — Catatan jurnal makan harian pengguna yang terhubung ke akun user dan data TKPI.
5. `recipes` — Data resep masakan beserta gizi, estimasi harga, waktu masak, dan langkah-langkah.
6. `recipe_ingredients` — Tabel pivot yang menghubungkan resep dengan bahan pangan TKPI dan gramasinya.
7. `disease_categories` — Master kategori kondisi kesehatan (Diabetes, Hipertensi, dll).
8. `recipe_disease_categories` — Tabel pivot relasi resep dengan kategori penyakit.
9. `saved_recipes` — Daftar resep yang disimpan/di-bookmark oleh pengguna.
10. `posts` — Postingan diskusi komunitas beserta lampiran gambar dan tag kategori.
11. `comments` — Komentar utama dan balasan komentar bertingkat (`parent_comment_id`).
12. `post_likes` — Catatan *like* pengguna pada postingan komunitas.

---

## 🚀 Panduan Instalasi & Jalankan di Lokal (Setup Guide)

### Prasyarat Sensus Sistem
* PHP >= 8.2
* Composer
* Node.js & NPM
* Database MySQL / MariaDB (atau SQLite)

### Langkah-Langkah Instalasi

1. **Clone Repository**
   ```bash
   git clone https://github.com/Geisarrr/BetterEat.git
   cd BetterEat
   ```

2. **Install Dependensi PHP**
   ```bash
   composer install
   ```

3. **Install & Build Asset Frontend**
   ```bash
   npm install
   npm run build
   ```

4. **Konfigurasi Environment (.env)**
   Salin file `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
   Atur konfigurasi koneksi database Anda di file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=bettereat
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **Generate App Key & Storage Link**
   ```bash
   php artisan key:generate
   php artisan storage:link
   ```

6. **Jalankan Migrasi Database & Seeder**
   Perintah ini akan otomatis mengisi database dengan 100 data TKPI, akun admin bawaan, sampel resep, dan data dummy komunitas:
   ```bash
   php artisan migrate:fresh --seed
   ```

7. **Jalankan Server Lokal**
   ```bash
   php artisan serve
   ```
   Buka peramban (browser) Anda dan akses `http://127.0.0.1:8000`.

---

## 🔑 Akun Login Bawaan (Default Credentials)

Setelah menjalankan `php artisan db:seed`, Anda dapat menggunakan akun bawaan ini untuk menguji aplikasi:

| Role / Peran | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@bettereat.com` | `password123` |
| **User (Siti)** | `siti@example.com` | `password` |
| **Test User** | `test@example.com` | `password123` |

---

## 📄 Lisensi

Proyek ini dibuat untuk tujuan pembelajaran dan bersifat open-source di bawah lisensi [MIT License](LICENSE).
