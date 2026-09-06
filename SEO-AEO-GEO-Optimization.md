# 6. Optimasi SEO, AEO & GEO

CMS ScholarGate dirancang dengan filosofi **Search Engine & Answer Engine Optimization First**. Seluruh metadata dan schema terinjeksi otomatis tanpa memerlukan plugin SEO pihak ketiga.

---

## 🎯 3 Pilar Optimasi ScholarGate

1. **SEO (Search Engine Optimization)**: Memastikan artikel berita dan informasi sekolah terindeks dengan cepat dan berperingkat tinggi di Google, Bing, dan mesin pencari konvensional.
2. **AEO (Answer Engine Optimization)**: Mengoptimalkan konten agar mudah dikutip oleh asisten AI seperti ChatGPT, Perplexity, Claude, dan Google Gemini melalui file peta teks `llms.txt` dan Schema FAQPage.
3. **GEO (Geographic Engine Optimization)**: Memperkuat kehadiran lokal institusi sekolah melalui koordinat latitude/longitude, alamat fisik, dan structured data `EducationalOrganization` untuk Google Maps & pencarian lokal.

---

## 🤖 Endpoint Otomatis untuk Mesin Pencari & AI

| Endpoint URL | Peran & Sasaran |
|---|---|
| `/sitemap.xml` | Peta situs XML berstandar protokol sitemap (beranda, profil, seluruh artikel terbit, dan prestasi). |
| `/robots.txt` | Memberi izin akses crawler publik dan memblokir area privat (`/admin`, `/install`, `/update`, `/login`, dll.). |
| `/llms.txt` | Indeks ringkas teks bersih untuk dikonsumsi crawler AI/LLM. |
| `/site.webmanifest` | Manifest PWA untuk pemasangan pintasan website sekolah di layar utama smartphone. |

---

## 🔍 Integrasi Google Search Console

Menghubungkan website sekolah ke Google Search Console sangat mudah dalam 3 langkah:
1. Buka [Google Search Console](https://search.google.com/search-console) lalu tambahkan properti URL website Anda (contoh: `https://sman1gedeg.sch.id`).
2. Pilih metode verifikasi **HTML Tag**.
3. Salin kode meta yang diberikan, buka **Admin CMS $\to$ Pengaturan $\to$ SEO / AEO**, tempelkan kode tersebut, lalu klik **Simpan**.
4. Di Google Search Console, klik **Verifikasi** dan kirimkan `https://domain-anda.com/sitemap.xml`.

---

## 🏷️ Structured Data JSON-LD Otomatis

Setiap halaman publik memuat schema markup terstandarisasi Schema.org:
- **Beranda**: `EducationalOrganization`, `WebSite`, `BreadcrumbList`.
- **Halaman Artikel Berita**: `NewsArticle`, memuat judul, tanggal terbit, nama penulis, gambar cover 1200x630, dan publisher.
- **Halaman Profil**: `AboutPage`, profil sekolah, struktur, dan FAQ (`FAQPage`).
