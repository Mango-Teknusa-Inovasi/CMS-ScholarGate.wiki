# 1. Getting Started — Panduan Memulai

Halaman ini memandu Anda melakukan instalasi CMS ScholarGate di lingkungan lokal (*development*) maupun server.

---

## 💻 Kebutuhan Sistem (System Requirements)

| Komponen | Kebutuhan Minimum | Rekomendasi |
|---|---|---|
| **PHP Version** | PHP 8.2 | **PHP 8.3+** |
| **Ekstensi PHP Wajib** | `pdo`, `mbstring`, `openssl`, `tokenizer`, `json`, `fileinfo`, `gd`, `zip`, `curl` | `pdo_pgsql` atau `pdo_mysql` |
| **Database Engine** | MySQL 8.0 / MariaDB 10.5 | **PostgreSQL 14+** |
| **Dependency Manager** | Composer 2.x | Composer 2.7+ |
| **Node.js (Dev Only)** | Node.js 20+ & npm | Node.js 22 LTS *(hanya saat build frontend)* |
| **Cloud Storage (Opsional)** | - | Cloudflare R2 / AWS S3 |

---

## ⚡ Instalasi Cepat di Lingkungan Lokal

Ikuti langkah-langkah berikut di terminal:

### 1. Kloning Repositori
```bash
git clone https://github.com/Mango-Teknusa-Inovasi/CMS-ScholarGate.git
cd CMS-ScholarGate
```

### 2. Instalasi Dependensi PHP
```bash
composer install
```

### 3. Konfigurasi Environment (`.env`)
Salin file `.env.example` menjadi `.env`, lalu buat application key:
```bash
cp .env.example .env
php artisan key:generate
```

Sesuaikan konfigurasi database Anda di `.env`:
```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=scholargate_db
DB_USERNAME=postgres
DB_PASSWORD=your_password
```
*(Atau jika menggunakan SQLite lokal: buat file `touch database/database.sqlite` dan set `DB_CONNECTION=sqlite`)*.

### 4. Eksekusi Migrasi & Data Sampel
```bash
php artisan migrate --seed
```

### 5. Kompilasi Aset Frontend (React 19 + Tailwind v4)
```bash
npm install --legacy-peer-deps
npm run dev
```

### 6. Jalankan Server Lokal
Buka tab terminal baru lalu jalankan:
```bash
php artisan serve
```

Akses website melalui browser di: **`http://127.0.0.1:8000`**.

---

## 🔑 Kredensial Bawaan (Default Credentials)

Saat menjalankan `php artisan migrate --seed`, sistem menyediakan akun pengujian:

| Akun | URL Akses | Email Default | Password Default |
|---|---|---|---|
| **Super Admin** | `/admin/login` | `admin@scholargate.test` | `Scholargate!Admin2026` |
| **Member Area** | `/login` | `member@scholargate.test` | `Scholargate!Member2026` |

> [!CAUTION]
> Pada lingkungan server produksi, segera ganti password administrator melalui menu **Admin CMS $\to$ Pengguna** demi keamanan.

---

## 🛠️ Instalasi Alternatif: Web Installer (`/install`)

Jika Anda mengunggah paket rilis `.zip` langsung ke shared hosting (cPanel/Hostinger):
1. Buka domain Anda di browser: `https://domain-anda.com/install`.
2. Wizard instalasi akan memverifikasi ekstensi PHP dan izin folder `storage/` serta `bootstrap/cache/`.
3. Masukkan konfigurasi koneksi database dan buat akun administrator utama.
4. Setelah selesai, installer otomatis terkunci demi keamanan sistem (`storage/app/installed`).
