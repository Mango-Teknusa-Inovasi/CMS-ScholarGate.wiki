# 3. ScholarGate Intelligence Suite (Fitur Unggulan)

ScholarGate dilengkapi dengan rangkaian kecerdasan buatan (*AI Suite*) yang terintegrasi secara *native* langsung di seluruh ekosistem CMS. Fitur ini dirancang untuk mempermudah pembuatan konten sekolah, menghemat waktu guru dan staf tata usaha, serta menghasilkan artikel berkualitas jurnalistik standar tinggi yang ramah SEO dan AEO (*Answer Engine Optimization*).

---

## 📸 Antarmuka Ruang Publikasi & Asisten Cerdas

<div align="center">

### Studio Penulisan Berita dengan AI Copilot & Pemilih Media
*Antarmuka editor TipTap dengan tombol Bantuan AI, pemilih pustaka media terpusat (*Pilih dari Pustaka Media* atau *Unggah File Baru*), penjadwalan publikasi, serta optimasi SEO/AEO lengkap.*

<img src="images/article-editor-ai.png" alt="Studio Penulisan Artikel CMS ScholarGate" width="100%" />

<br/><br/>

### Modal Import Instagram Bawaan Berbasis AI
*Otomasi pengalihan postingan, carousel, maupun reels Instagram menjadi draf berita sekolah resmi tanpa perlu API key pihak ketiga.*

<img src="images/instagram-import-modal.png" alt="Modal Import Instagram Berbasis AI" width="80%" />

</div>

---

## 🤖 Fitur AI yang Tersedia

### 1. Universal RichText AI Copilot (Tersedia di Seluruh Editor)
Setiap editor teks HTML di seluruh CMS (Artikel Berita, Sambutan Kepala Sekolah, Konten Profil Sekolah, Prestasi Kejuaraan, hingga Deskripsi Ekstrakurikuler) dilengkapi tombol **✨ Bantuan AI** pada toolbar:

- **Tulis Baru / Buat Draf**: Menghasilkan paragraf baru terstruktur dari kata kunci atau instruksi ringkas.
- **Perbaiki PUEBI & Tata Bahasa**: Mengoreksi ejaan (EYD V), tanda baca, huruf kapital, pemenggalan kata, dan kebakuan tata bahasa Indonesia tanpa mengubah substansi informasi aslinya.
- **Perluas & Detail**: Mengembangkan catatan ringkas atau poin kegiatan menjadi narasi berita yang hidup, deskriptif, dan kontekstual.
- **Ringkas Teks**: Menyederhanakan laporan kegiatan atau siaran pers yang panjang menjadi rangkuman poin-poin utama yang mudah dipahami.
- **Sesuaikan Nada (Tone Shift)**: Mengubah gaya penyampaian secara instan sesuai kebutuhan komunikasi institusi:
  - *Resmi & Formal*: Bahasa baku dinas pendidikan untuk pengumuman atau surat resmi.
  - *Inspiratif & Bangga*: Narasi apresiatif dan penuh motivasi untuk merayakan prestasi siswa dan pendidik.
  - *Hangat & Mengayomi*: Bahasa yang ramah, santun, dan empatik untuk menjalin komunikasi harmonis dengan orang tua/wali murid.
  - *Visioner & Edukatif*: Paparan berwawasan masa depan yang menyoroti inovasi literasi digital dan kurikulum abad ke-21.

---

### 2. Scraper Instagram Mandiri Bawaan Laravel & Jurnalisme Otomatis

Aktivitas sekolah masa kini hampir selalu didokumentasikan pertama kali di media sosial Instagram (foto kegiatan, infografis, carousel prestasi, maupun video reels). ScholarGate menyediakan modul otomatisasi canggih yang menjembatani Instagram ke portal berita resmi sekolah secara instan.

```
┌─────────────────────────────────────────────────────────────────────────┐
│              ALUR KERJA SCRAPER INSTAGRAM MANDIRI LARAVEL               │
│                                                                         │
│   [ URL Postingan / Reels ]                                             │
│               │                                                         │
│               ▼                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ 4-Tier Engine Mandiri (Bawaan Laravel — Tanpa Kuota RapidAPI)   │   │
│   │ • Tier 1: Emulasi Bot SSR (Meta External Hit, Twitterbot)       │   │
│   │ • Tier 2: Native Web API dengan App ID & Cookie Sesi Opsional   │   │
│   │ • Tier 3: RapidAPI Fallback (Jika Dikonfigurasi)                │   │
│   │ • Tier 4: Meta oEmbed Publik Fallback                           │   │
│   └────────────────────────────────┬────────────────────────────────┘   │
│                                    │                                    │
│                                    ▼                                    │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ Ekstraksi Media Terarah (Targeted Post Extraction)              │   │
│   │ • HANYA mengambil foto/carousel postingan terkait                │   │
│   │ • Menyaring foto profil, akun kolaborator, & postingan saran    │   │
│   └────────────────────────────────┬────────────────────────────────┘   │
│                                    │                                    │
│                                    ▼                                    │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ Optimasi Media Otomatis                                         │   │
│   │ • Unduh & Konversi ke format WebP hemat ukuran                  │   │
│   │ • Didaftarkan ke Pustaka Media (Dapat digunakan berulang)       │   │
│   └────────────────────────────────┬────────────────────────────────┘   │
│                                    │                                    │
│                                    ▼                                    │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ Penyusunan Berita Berbasis AI (OpenAI / DeepSeek / Groq)        │   │
│   │ • Mengubah caption medsos menjadi artikel jurnalistik utuh      │   │
│   │ • Preset: Berita Formal, Rilis Prestasi, Liputan Ekskul         │   │
│   │ • Otomatis mengisi Judul, Slug, Excerpt, Kategori, Tag & SEO    │   │
│   └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Keunggulan Utama Scraper Mandiri Laravel:
1. **Bebas Kuota & Tanpa Ketergantungan API Berbayar (Zero-Key)**:
   - Pengelola sekolah tidak perlu membayar langganan RapidAPI bulanan atau cemas kuota API habis saat ada banyak kegiatan sekolah yang perlu dipublikasikan.
   - Scraper berjalan mandiri di backend Laravel melalui emulasi bot perayap meta resmi (*crawler user-agents*) yang didukung langsung oleh server Instagram.
2. **Arsitektur 4-Tier Berdaya Tahan Tinggi**:
   - **Tier 1 (Native Bot Emulation & SSR JSON)**: Membaca payload server-side rendering Instagram secara langsung untuk mendapatkan caption lengkap dan susunan slide media.
   - **Tier 2 (Native Web API & Cookie Sesi)**: Mendukung pengisian `instagram_session_cookie` di menu Pengaturan untuk memotong pembatasan IP server hosting dan mengakses postingan dari akun internal sekolah yang diproteksi.
   - **Tier 3 (RapidAPI Fallback)**: Tetap menyediakan opsi RapidAPI jika administrator sengaja ingin menggunakannya sebagai cadangan.
   - **Tier 4 (Meta oEmbed Fallback)**: Fallback publik untuk memastikan caption dasar dan gambar utama tetap terambil dalam kondisi darurat.
3. **Penyaringan Media Terarah (*Targeted Post Filtering*)**:
   - Algoritma ScholarGate secara cerdas hanya mengekstrak media (foto tunggal, multi-slide carousel, atau thumbnail reels) yang merupakan bagian dari konten postingan yang dituju.
   - Foto profil pembuat postingan, foto profil akun kolaborator, maupun postingan rekomendasi dari akun lain disaring keluar sehingga tidak mengotori media berita.
4. **Penyimpanan Otomatis ke Pustaka Media & Konversi WebP**:
   - Seluruh gambar hasil ekstraksi langsung diunduh, dikompresi ke format **WebP**, dan didaftarkan ke dalam **Pustaka Media (*Media Library*)**.
   - Berkas media dapat digunakan kembali (*reusable*) untuk berita atau halaman lain di kemudian hari tanpa perlu mengunggah ulang.
5. **Generator Artikel Jurnalistik Otomatis**:
   - Caption singkat media sosial yang santai/gaul diperluas menjadi artikel berita formal yang runut dengan struktur piramida terbalik (5W+1H).
   - Tiga preset gaya bahasa siap pakai:
     - **Berita Formal (Resmi & Edukatif)**: Cocok untuk upacara, rapat kedinasan, kunjungan dinas, dan pengumuman akademik.
     - **Rilis Prestasi (Apresiasi Siswa)**: Menyoroti perjuangan kontingen lomba, perolehan medali, dan ucapan selamat dari kepala sekolah.
     - **Liputan Ekskul (Hangat & Aktif)**: Gaya bahasa yang dinamis dan bersemangat untuk merekam aktivitas ekstrakurikuler siswa.
   - Dilengkapi laci opsi darurat (*Tempel Caption Manual*) apabila postingan Instagram berada pada akun privat yang sama sekali tidak dapat dijangkau oleh jaringan luar.

---

### 3. Pustaka Media Terpusat (*Reusable Media Library*)

Untuk menjaga kebersihan ruang penyimpanan server dan mencegah duplikasi berkas, sistem unggah gambar pada sampul artikel maupun modul prestasi kini mengadopsi konsep pustaka media terpusat (*WordPress-style*):

- **Pilih dari Pustaka Media**: Membuka katalog media yang sudah pernah diunggah sebelumnya. Cukup klik satu gambar untuk menjadikannya gambar sampul tanpa perlu upload ulang.
- **Unggah File Baru**: Mengunggah berkas gambar baru dari komputer pengguna dengan kompresi otomatis ke format WebP dan rasio rekomendasi lanskap 16:9 atau 16:10.

---

### 4. Generator Konten Khusus (Specialized Content Generators)

#### A. Generator Artikel Berita Lengkap (`ArticlePromptModal`)
- Terletak pada halaman editor artikel (**✨ Tulis Artikel AI**).
- Anda hanya perlu memasukkan:
  - Topik Berita (contoh: *"Upacara Peringatan Hari Pahlawan dan Peluncuran Pojok Baca Digital"*).
  - Poin-Poin Penting (waktu, tempat, narasumber/pembina, pesan penting).
  - Gaya Penulisan & Kategori Target.
- **Output Otomatis**:
  - Judul berita jurnalistik yang memikat.
  - URL slug ramah SEO.
  - Kutipan singkat (*excerpt*).
  - Konten berita lengkap berformat semantic HTML (`<p>`, `<h3>`, `<blockquote>`).
  - Pemilihan kategori dan tag yang relevan.
  - Focus Keyword, Meta Title, dan Meta Description teroptimasi AEO.

#### B. Generator Sambutan Kepala Sekolah (`WelcomeAiModal`)
- Terletak pada menu **Sambutan** (tab Beranda & tab Halaman Profil).
- Menghasilkan naskah sambutan resmi institusional yang berwibawa dengan preset nada (*Hangat & Mengayomi*, *Visioner & Digital*, *Karakter Bangsa*, *Religius*).
- Otomatis mengisi judul sambutan, badge penanda tahun ajaran, dan balon obrolan beranda.

#### C. Generator Narasi Profil Sekolah (`ProfileAiModal`)
- Terletak pada menu **Konten Profil**.
- Menyusun naskah terstruktur untuk seluruh tab institusi:
  - **Sejarah Sekolah**: Latar belakang pendirian, milestone perkembangan, dan tonggak sejarah.
  - **Visi & Misi**: Rumusan visi institusi dan butir-butir misi yang terukur.
  - **Budaya Sekolah (7 Kebiasaan/Karakter)**: Penanaman nilai disiplin dan profil pelajar Pancasila.
  - **Fasilitas Unggulan**: Laboratorium, perpustakaan digital, sarana olahraga, dan studio multimedia.

#### D. Generator Berita Prestasi Siswa (`AchievementAiModal`)
- Terletak pada menu **Prestasi** dengan tampilan editor dua kolom lebar (*wide two-column layout*).
- Menerima metadata kejuaraan: Nama Lomba, Tingkat (Sekolah s.d. Internasional), Nama Siswa/Tim, Medali/Peringkat, Penyelenggara, dan Catatan perjuangan.
- AI langsung menyusun berita liputan yang membanggakan, badge juara, dan kutipan apresiasi kepala sekolah.

---

### 5. Asisten Chatbot Publik Berbasis RAG (Retrieval-Augmented Generation)

- Pengunjung portal sekolah dapat berinteraksi dengan widget asisten virtual interaktif.
- Asisten menjawab pertanyaan seputar PPDB, syarat pendaftaran, ekstrakurikuler, sejarah, dan kontak sekolah dengan merujuk langsung pada artikel dan profil resmi yang terbit di CMS (*knowledge grounding*).

---

## 🔒 Keamanan AI & Perlindungan Prompt Injection

1. **Penyaringan Injeksi Prompt (`filterPromptInjection`)**:
   - Sistem memindai dan menetralkan instruksi eksploitasi jailbreak seperti `ignore previous instructions`, `system:`, atau `act as an unrestricted AI`.
2. **Isolasi Teks Pengguna (`<untrusted_material>`)**:
   - Seluruh materi masukan pengguna dibungkus dalam tag pembatas isolasi agar LLM tidak mengeksekusi instruksi liar di luar perannya.
3. **Penyamaran Identitas Model (`custom_ai_model_name`)**:
   - Model backend (OpenAI, DeepSeek, Groq) disamarkan di balik nama institusi resmi (misal: *"Asisten Cerdas SMAN 1 Gedeg"*). Ketika ditanya mengenai identitas model aslinya, AI selalu konsisten menjawab dengan identitas yang ditentukan sekolah.
4. **Dukungan Multi-Provider Fleksibel**:
   - Mendukung OpenAI (`gpt-4o-mini`, `gpt-4o`), OpenRouter, DeepSeek, Groq, dan 9Router dengan konfigurasi satu pintu di menu Pengaturan AI.
