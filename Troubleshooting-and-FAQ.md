# 10. FAQ & Troubleshooting — Tanya Jawab dan Solusi Masalah

Halaman ini merangkum kendala teknis yang paling umum ditemui dan solusi penyelesaiannya.

---

## ❓ Pertanyaan Umum (FAQ)

### Q: Apakah CMS ScholarGate membutuhkan server Node.js yang berjalan terus-menerus?
**A:** **Tidak.** Seluruh aset frontend (React 19 + TypeScript) dikompilasi menjadi berkas statis di folder `public/build/`. Server produksi hanya membutuhkan web server standar (Apache/Nginx/LiteSpeed) dan PHP 8.2+.

### Q: Mengapa setelah login OIDC sebagai admin, dashboard admin sempat tidak bisa terbuka?
**A:** Pastikan nilai `SANCTUM_STATEFUL_DOMAINS` di file `.env` sudah mencantumkan domain produksi Anda (tanpa `https://` dan tanpa garis miring). Pada ScholarGate v2.2.0, sinkronisasi token session dan Bearer token Sanctum sudah ditangani secara otomatis.

### Q: Apakah AI bisa menggunakan model lain selain OpenAI?
**A:** **Bisa.** Anda dapat menggunakan provider OpenAI-compatible manapun (OpenRouter, DeepSeek, Groq, 9Router). Cukup masukkan API Key dan Model ID yang sesuai pada menu **Admin $\to$ Pengaturan $\to$ AI & RAG Intelligence**.

---

## 🔧 Panduan Pemecahan Masalah (Troubleshooting)

### 1. Perubahan Menu atau Route Tidak Muncul
**Gejala**: Route baru atau menu baru menghasilkan error 404.  
**Solusi**: Bersihkan cache konfigurasi dan rute Laravel:
```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
```

### 2. Error Izin Akses File (Permission Denied)
**Gejala**: Error `Unable to write to storage/logs/laravel.log` atau error upload media.  
**Solusi**: Berikan izin tulis ke folder `storage` dan `bootstrap/cache`:
```bash
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache # (sesuaikan user web server Anda)
```

### 3. Gambar yang Diunggah Tidak Muncul di Browser
**Gejala**: URL gambar menghasilkan error 404.  
**Solusi**: Pastikan symbolic link storage sudah terbentuk:
```bash
php artisan storage:link
```
Jika menggunakan Cloudflare R2, pastikan variabel `R2_URL` di `.env` dapat diakses secara publik dan bucket R2 disetel ke status *Public Access* atau terhubung ke custom domain CDN.

### 4. Tombol AI Menampilkan Pesan "OpenAI API Key belum dikonfigurasi"
**Gejala**: Modal AI tidak dapat menghasilkan tulisan.  
**Solusi**: Masukkan API key yang valid di menu **Admin CMS $\to$ Pengaturan $\to$ Tab AI & RAG Intelligence**, lalu klik **Simpan**. Anda juga dapat mengklik tombol **Uji Koneksi AI** untuk memastikan koneksi ke server LLM berhasil.
