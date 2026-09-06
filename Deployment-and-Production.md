# 9. Deployment & Produksi — Deployment and Production

CMS ScholarGate dioptimalkan untuk berjalan mulus di server hosting standar (Hostinger, cPanel, DirectAdmin) maupun VPS Linux (Ubuntu/Debian).

---

## ⚡ Karakteristik Produksi ScholarGate

- **Zero Node Process**: Node.js **tidak diperlukan** di server produksi. Seluruh aset JavaScript/React dan CSS dikompilasi secara statis ke dalam folder `public/build/` pada tahap build.
- **Single Document Root**: Web server (Nginx/Apache/LiteSpeed) cukup diarahkan langsung ke folder **`public/`**.

---

## 🚀 Langkah Deployment di Server VPS (Ubuntu/Debian)

### 1. Instalasi Dependensi Server
```bash
sudo apt update
sudo apt install -y php8.3-fpm php8.3-pgsql php8.3-curl php8.3-gd php8.3-mbstring php8.3-zip php8.3-xml nginx git
```

### 2. Kloning dan Konfigurasi Aplikasi
```bash
cd /var/www
sudo git clone https://github.com/Mango-Teknusa-Inovasi/CMS-ScholarGate.git scholargate
cd scholargate

# Pasang dependensi PHP produksi
composer install --no-dev --optimize-autoloader

# Salin konfigurasi environment
cp .env.example .env
php artisan key:generate
```

### 3. Kompilasi Aset Frontend (Bisa dilakukan di lokal atau CI/CD)
```bash
npm ci --legacy-peer-deps
npm run build
```

### 4. Eksekusi Migrasi & Cache Produksi
```bash
php artisan migrate --force
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 5. Atur Izin Akses Folder
```bash
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

---

## 🌐 Konfigurasi Nginx Virtual Host

```nginx
server {
    listen 80;
    server_name sman1gedeg.sch.id www.sman1gedeg.sch.id;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name sman1gedeg.sch.id www.sman1gedeg.sch.id;

    root /var/www/scholargate/public;
    index index.php index.html;

    ssl_certificate /etc/letsencrypt/live/sman1gedeg.sch.id/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sman1gedeg.sch.id/privkey.pem;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

---

## 🔄 Pembaruan Rutin (Routine Updates)

Saat ada pembaruan versi baru dari GitHub:
```bash
cd /var/www/scholargate
git pull origin main
php artisan migrate --force
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
```
*(Atau gunakan perintah `php artisan scholargate:update`)*.
