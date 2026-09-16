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

### 1. Editor Berita Lengkap (TipTap WYSIWYG) & AI Copilot
- Ruang kerja penulisan profesional dengan dukungan formatting teks lengkap: headings, bold/italic/underline/strikethrough, highlight warna, alignment, blockquote, bullet/ordered list, tabel data interaktif, penyematan video YouTube responsif, dan pengunggahan gambar langsung.
- Dilengkapi tombol **✨ Bantuan AI** untuk membuat draf baru, mengoreksi ejaan EYD V, memperluas poin kegiatan, meringkas laporan, hingga mengubah nada tulisan.
- Terintegrasi langsung dengan tombol **✨ Tulis Artikel AI** untuk menyusun berita utuh dari poin kegiatan ringkas.

### 2. Pustaka Media Terpusat (*Reusable Media Library*)
- Mencegah duplikasi file dan menghemat ruang penyimpanan server:
  - **Pilih dari Pustaka Media**: Memilih langsung gambar atau foto yang pernah diunggah sebelumnya untuk dijadikan sampul artikel atau prestasi.
  - **Unggah File Baru**: Mengunggah foto baru dengan kompresi otomatis ke format modern WebP dan validasi aspek rasio lanskap 16:9 / 16:10.

### 3. Scraper Instagram Mandiri Bawaan Laravel (*Zero-Key Auto-Journalism*)
- Menjembatani publikasi kegiatan media sosial ke website resmi tanpa batasan kuota pihak ketiga:
  - **Bebas Kuota (Zero-Key)**: Berjalan langsung di dalam server Laravel tanpa mewajibkan API key berbayar seperti RapidAPI.
  - **Arsitektur 4-Tier**: Mengombinasikan emulasi bot SSR, Native Web API dengan opsi cookie sesi, RapidAPI fallback, dan Meta oEmbed.
  - **Ekstraksi Terarah**: Hanya mengambil media (foto tunggal, carousel multi-slide, reels) milik postingan terkait; menyaring keluar foto profil, akun kolaborator, dan postingan rekomendasi.
  - **Optimasi WebP Otomatis**: Media otomatis diunduh, dikompresi ke WebP, dan didaftarkan ke Pustaka Media.
  - **Draf Berita Jurnalistik Instan**: Menyusun naskah berita 5W+1H lengkap dengan pilihan gaya penulisan (*Berita Formal*, *Rilis Prestasi*, *Liputan Ekskul*), judul, excerpt, tag, dan metadata SEO/AEO.

### 4. Manajemen Kategori & Tag Cepat
- Membuat dan memilih kategori serta tag langsung dari dalam form artikel tanpa perlu berpindah halaman (*inline creation*).

### 5. Editor Prestasi Berlayout Lebar (Wide Two-Column Layout)
- Ruang kerja lebar menyerupai editor artikel, mempermudah penyusunan liputan lomba panjang beserta dokumentasi foto, badge peringkat juara, dan kutipan apresiasi.

### 6. Pengaturan Berbasis Tab (Tabbed Settings Hub)
- Pengaturan terbagi rapi ke dalam beberapa tab:
  - **Umum**: Identitas sekolah, kontak, jam operasional, alamat GEO maps.
  - **AI & RAG Intelligence**: OpenAI API key, pemilihan model, dan penyamaran nama brand AI.
  - **Social Login (OIDC)**: Konfigurasi Google OAuth dan custom OpenID Connect (Keycloak/Authentik).
  - **Branding**: Upload logo utama, favicon otomatis, apple-touch icon, dan warna aksen.
  - **SEO / AEO / GEO**: Token verifikasi Google Search Console & Bing Webmaster.
  - **Cloud Backup**: Manajemen backup lokal dan Cloudflare R2.
  - **Maintenance**: Mode pemeliharaan sistem.

### 7. Manajemen Pengguna & Hak Akses (RBAC)
- Pengelolaan pengguna dengan 3 tingkatan peran: `Admin`, `Editor`, dan `Member`.
- Fitur pencarian live, generator kata sandi aman, aktivasi/penonaktifan akun, serta peningkatan/penurunan peran instan.
