# 2. Fitur Unggulan — Features Overview

Halaman ini merangkum kapabilitas utama portal publik dan dashboard administrator CMS ScholarGate.

---

## 🌐 Portal Publik (Public Portal)

### 1. Desain Bento Board Grid UI
- Tata letak modular yang modern, ceria, dan sangat responsif di perangkat desktop, tablet, maupun smartphone.
- Dilengkapi micro-interactions dan animasi halus 60fps berbasis Framer Motion (`easeOutExpo`).
- Hero section dinamis dengan sorotan berita utama, sambutan pimpinan sekolah, dan widget pintasan layanan.

### 2. Katalog Berita & Artikel Berbobot
- Tampilan daftar artikel dengan filter kategori interaktif dan pencarian instan.
- Halaman baca artikel dengan tipografi terkurasi (PUEBI-friendly), waktu baca (reading time), counter pembaca terlindungi (1 hit/IP/jam), tombol bagikan ke media sosial, serta **Widget Sidebar Kustom** (pencarian, artikel populer, unduhan berkas cepat, info sekolah).

### 3. Galeri Prestasi & Liputan Kejuaraan
- Menampilkan pencapaian siswa dan sekolah di tingkat lokal, nasional, hingga internasional.
- Kartu prestasi dilengkapi badge juara, filter tingkat lomba, dan liputan berita terperinci.

### 4. Direktori Ekstrakurikuler & Fasilitas
- Menampilkan seluruh kegiatan ekstrakurikuler sekolah dengan jadwal latihan, nama pembina, dan deskripsi kegiatan berformat rich text HTML.
- Didukung 80+ dynamic icon Lucide yang dapat diubah kapan saja dari dashboard.

### 5. Area Member Siswa & Alumni
- Portal khusus siswa dan alumni dengan integrasi avatar Gravatar, pengaturan profil, dan unduhan berkas internal.

---

## 🛡️ Enterprise Admin CMS

### 1. Editor Artikel Lengkap (TipTap WYSIWYG)
- Editor rich text canggih dengan dukungan formatting lengkap: headings, bold/italic/underline, highlight warna, alignment, blockquote, bullet/ordered list, tabel interaktif, penyematan YouTube, dan upload gambar otomatis.
- Terintegrasi dengan **Universal AI Copilot** dan **Generator Artikel AI**.

### 2. Manajemen Kategori & Tag Cepat
- Membuat dan memilih kategori serta tag langsung dari dalam form artikel tanpa perlu berpindah halaman (*inline creation*).

### 3. Otomasi Berita Instagram (Instagram Auto-Journalism)
- Cukup masukkan tautan postingan atau carousel Instagram sekolah.
- Sistem secara otomatis mengunduh gambar beresolusi tinggi, mengonversinya ke WebP, mendaftarkannya ke Media Library, dan menyusun draf berita jurnalistik lengkap beserta layout visual yang rapi.

### 4. Editor Prestasi Berlayout Lebar (Wide Two-Column Layout)
- Ruang kerja lebar menyerupai editor artikel, mempermudah penyusunan liputan lomba panjang beserta dokumentasi foto.

### 5. Pengaturan Berbasis Tab (Tabbed Settings Hub)
- Pengaturan terbagi rapi ke dalam beberapa tab:
  - **Umum**: Identitas sekolah, kontak, jam operasional, alamat GEO maps.
  - **AI & RAG Intelligence**: OpenAI API key, pemilihan model, dan penyamaran nama brand AI.
  - **Social Login (OIDC)**: Konfigurasi Google OAuth dan custom OpenID Connect (Keycloak/Authentik).
  - **Branding**: Upload logo utama, favicon otomatis, apple-touch icon, dan warna aksen.
  - **SEO / AEO / GEO**: Token verifikasi Google Search Console & Bing Webmaster.
  - **Cloud Backup**: Manajemen backup lokal dan Cloudflare R2.
  - **Maintenance**: Mode pemeliharaan sistem.

### 6. Manajemen Pengguna & Hak Akses (RBAC)
- Pengelolaan pengguna dengan 3 tingkatan peran: `Admin`, `Editor`, dan `Member`.
- Fitur pencarian live, generator kata sandi aman, aktivasi/penonaktifan akun, serta peningkatan/penurunan peran instan.
