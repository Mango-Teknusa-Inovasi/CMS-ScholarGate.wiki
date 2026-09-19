# Selamat Datang di Wiki Resmi CMS ScholarGate

<div align="center">

### Enterprise-Grade School Information Portal & Advanced AI CMS Engine

*Platform website dan sistem manajemen konten sekolah modern berbasis Laravel 13, Inertia.js 2.0, React 19, TypeScript, Cloudflare R2, dan Built-in Enterprise AI Intelligence.*

🌐 **Live Showcase**: [https://sman1gedeg.sch.id](https://sman1gedeg.sch.id) &bull; 📦 **Versi Rilis**: `v2.2.0`

</div>

---

## 📸 Galeri Tampilan Antarmuka (Showcase)

<div align="center">

### 🌟 Portal Publik Interaktif & Bento Board Grid
*Tampilan beranda dinamis dengan tata letak Bento Grid modern, sambutan kepala sekolah, pintasan layanan digital sekolah, berita terkini, etalase prestasi juara, galeri momen ceria, dan direktori ekstrakurikuler.*

<img src="images/portal-beranda.png" alt="Tampilan Beranda Portal Publik ScholarGate" width="100%" />

<br/><br/>

### 📰 Pengalaman Membaca Berita & Sidebar Cerdas
*Tipografi artikel jurnalistik yang nyaman dibaca, estimasi waktu baca, counter kunjungan aman, rekomendasi artikel terkait, serta widget sidebar kustom (Pencarian, Pusat Informasi, Kategori, Berita Populer, dan Kanal Media Sosial Resmi).*

<img src="images/portal-artikel.png" alt="Halaman Baca Artikel Jurnalistik ScholarGate" width="100%" />

</div>

---

## 📌 Pengenalan (Introduction)

**ScholarGate** adalah platform portal informasi dan sistem manajemen konten (CMS) pendidikan generasi baru yang dirancang khusus untuk sekolah menengah atas (SMA), sekolah menengah kejuruan (SMK), madrasah, dan institusi pendidikan modern.

CMS ini menyatukan dua ekosistem utama:
1. **Portal Publik Beranda Interaktif**: Tampilan modern dengan tata letak *Bento Grid*, transisi mulus 60fps tanpa reload (Inertia SPA), katalog prestasi, direktori ekstrakurikuler, dan area member untuk siswa/alumni.
2. **Admin CMS Cerdas Berbasis AI**: Ruang kerja komprehensif bagi pengelola sekolah yang dilengkapi **ScholarGate Intelligence Suite** (asisten AI universal di setiap editor teks, pembuat rilis berita otomatis, sambutan resmi kepala sekolah, narasi profil, hingga peliputan prestasi kejuaraan).
3. **Scraper Instagram Mandiri Bawaan Laravel**: Pengalihan postingan atau reels Instagram sekolah menjadi artikel berita jurnalistik formal secara instan tanpa perlu API key pihak ketiga (Zero-Key & bebas kuota).

---

## 🌟 Mengapa Memilih ScholarGate?

| Aspek | Monolit Tradisional (WordPress/dll.) | CMS ScholarGate |
|---|---|---|
| **Performa & Navigasi** | Sering reload halaman penuh, berat di shared hosting | Silky-smooth SPA navigasi dengan **Inertia.js + React 19**, *zero client reload* |
| **Kecerdasan AI** | Plugin pihak ketiga berbayar & lambat | **Terintegrasi langsung (Built-in AI Suite)** di seluruh RichTextEditor dan rute RAG |
| **Integrasi Media Sosial** | Terbatas pada sematan iframe lambat | **Scraper Instagram Mandiri Bawaan Laravel** (ekstraksi caption, multi-foto, konversi WebP & draf berita otomatis) |
| **Pustaka Media** | Sering duplikasi unggahan berkas yang sama | **Pustaka Media Terpusat** (*Pilih dari Media* atau *Unggah Baru*) dengan kompresi WebP otomatis |
| **Penyimpanan Media** | Membebani disk lokal server hosting | **Cloudflare R2 Object Storage (S3-compatible)** dengan optimasi otomatis ke WebP |
| **Keamanan Data** | Rawan plugin bloat dan SQL injection | Arsitektur modern Laravel 13, sanitasi HTMLPurifier, dan pelindung anti-prompt injection |
| **Pencadangan (Backup)** | Manual via cPanel | **Dual Cloud Backup** otomatis tersinkronisasi ke Cloudflare R2 dengan opsi Merge/Replace |
| **Kesiapan Mesin Pencari** | Butuh banyak plugin SEO terpisah | **Bawaan SEO, AEO & GEO Ready** (Schema JSON-LD, sitemap.xml, robots.txt, llms.txt) |

---

## 🗺️ Peta Dokumentasi Wiki

Gunakan navigasi di bawah ini atau panel samping kanan untuk menjelajahi dokumentasi lengkap:

1. **[1. Getting Started](Getting-Started)**: Panduan instalasi cepat, kebutuhan sistem, konfigurasi `.env`, dan kredensial default.
2. **[2. Fitur Unggulan](Features-Overview)**: Penjelasan modul portal publik, bento grid, area member, dan dashboard admin.
3. **[3. ScholarGate AI Suite](ScholarGate-AI-Suite)**: Panduan lengkap asisten AI copilot, scraper Instagram mandiri, generator berita, dan chatbot RAG.
4. **[4. Arsitektur Sistem](Architecture-and-Design)**: Penjelasan layer arsitektur, traffic flow, dan desain modular monolith.
5. **[5. Panduan Pembuatan Plugin](Plugin-Development)**: Tutorial membuat add-on mandiri dengan Action & Filter hooks.
6. **[6. Panduan Pembuatan Tema](Panduan-Pembuatan-Tema)**: Tutorial membuat tema kustom, manifes theme.json, dan slot `<HookSlot />`.
7. **[7. Optimasi SEO, AEO & GEO](SEO-AEO-GEO-Optimization)**: Optimasi Google Search Console, AI search engine, dan schema data.
8. **[8. Keamanan & RBAC](Security-Policy-and-RBAC)**: Autentikasi Sanctum, Socialite OIDC, dan mitigasi risiko.
9. **[9. Cloud Storage & Backup](Cloud-Storage-and-Backups)**: Panduan setup Cloudflare R2 dan strategi backup ganda.
10. **[10. Deployment & Produksi](Deployment-and-Production)**: Panduan deploy ke cPanel, Hostinger, atau VPS Ubuntu.
11. **[11. FAQ & Troubleshooting](Troubleshooting-and-FAQ)**: Solusi atas pertanyaan dan kendala teknis yang sering ditemui.
12. **[12. Kontak & Dukungan](Contact-and-Support)**: Saluran komunikasi pengembang, pelaporan bug, dan kolaborasi.
