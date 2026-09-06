# 3. ScholarGate Intelligence Suite (Fitur Unggulan)

ScholarGate dilengkapi dengan rangkaian kecerdasan buatan (*AI Suite*) yang terintegrasi langsung di seluruh ekosistem CMS. Fitur ini dirancang untuk mempermudah tugas pembuatan konten sekolah, menghemat waktu tenaga pendidik, dan meningkatkan kualitas literasi digital sekolah.

---

## 🤖 Fitur AI yang Tersedia

### 1. Universal RichText AI Copilot
Tersedia tombol **✨ Bantuan AI** pada toolbar di setiap RichTextEditor di seluruh CMS:
- **Tulis Baru / Buat Draf**: Menghasilkan paragraf baru dari instruksi atau ide mentah.
- **Perbaiki PUEBI & Tata Bahasa**: Mengoreksi ejaan, tanda baca, huruf kapital, dan kebakuan tata bahasa Indonesia tanpa mengubah substansi informasi.
- **Perluas & Detail**: Mengembangkan kalimat singkat menjadi narasi deskriptif dan komprehensif.
- **Ringkas Teks**: Merangkum poin-poin penting dari naskah yang panjang.
- **Sesuaikan Nada (Tone Shift)**: Mengubah gaya penyampaian menjadi:
  - *Resmi & Formal*: Bahasa baku untuk dokumen dinas atau surat resmi.
  - *Inspiratif & Bangga*: Menumbuhkan motivasi dan kebanggaan siswa.
  - *Hangat & Mengayomi*: Nada ramah dan mengayomi untuk komunikasi wali murid.
  - *Visioner & Edukatif*: Wawasan masa depan dan inovasi pembelajaran.

---

### 2. Generator Konten Khusus (Specialized Generators)

#### A. Generator Artikel Berita Lengkap (`ArticlePromptModal`)
- Terletak pada halaman editor artikel (**✨ Tulis Artikel AI**).
- Anda hanya perlu memasukkan:
  - Topik Berita (contoh: *"Upacara HUT RI ke-81 dan Penganugerahan Guru Berprestasi"*).
  - Poin-Poin Penting (waktu, tempat, tokoh pembina, dsb.).
  - Gaya Penulisan & Petunjuk Kategori.
- **Output Otomatis**:
  - Judul berita jurnalistik yang menarik.
  - URL slug ramah SEO.
  - Kutipan singkat (excerpt).
  - Konten berita lengkap berformat HTML (`<p>`, `<h3>`, `<blockquote>`).
  - Pemilihan kategori otomatis yang cocok.
  - Tags, Focus Keyword, Meta Title, dan Meta Description untuk mesin pencari.

#### B. Generator Sambutan Kepala Sekolah (`WelcomeAiModal`)
- Terletak pada menu **Sambutan** (tab Beranda & tab Halaman Profil).
- Menghasilkan narasi sambutan resmi institusional yang berbobot dengan pemilihan preset nada (*Hangat & Mengayomi*, *Visioner & Digital*, *Karakter Bangsa*, *Religius*).
- Otomatis mengisi judul sambutan, badge penanda tahun ajaran, dan teks balon obrolan.

#### C. Generator Narasi Profil Sekolah (`ProfileAiModal`)
- Terletak pada menu **Konten Profil**.
- Menyusun teks terstruktur untuk bagian:
  - **Sejarah Sekolah**: Latar belakang pendirian, milestone perkembangan, dan tonggak sejarah.
  - **Visi & Misi**: Rumusan visi institusi dan butir-butir misi yang terukur.
  - **Budaya Sekolah (7 Kebiasaan/Karakter)**: Penanaman nilai disiplin dan profil pelajar Pancasila.
  - **Fasilitas Unggulan**: Laboratorium, perpustakaan digital, sarana olahraga, dan studio multimedia.

#### D. Generator Berita Prestasi Siswa (`AchievementAiModal`)
- Terletak pada menu **Prestasi** yang kini menggunakan editor berlayout lebar (*wide two-column*).
- Menerima metadata lomba: Nama Kejuaraan, Tingkat (Sekolah s.d. Internasional), Siswa/Tim, Medali/Peringkat, Penyelenggara, dan Catatan perjuangan.
- AI langsung menyusun artikel liputan yang membanggakan, badge label penghargaan, dan kutipan apresiasi kepala sekolah.

---

### 3. Asisten Chatbot Publik Berbasis RAG (Retrieval-Augmented Generation)
- Pengunjung portal sekolah dapat berinteraksi dengan widget asisten cerdas.
- Asisten menjawab pertanyaan seputar PPDB, syarat pendaftaran, ekstrakurikuler, sejarah, dan kontak sekolah dengan merujuk langsung pada artikel dan profil resmi yang terbit di CMS.

---

## 🔒 Keamanan AI & Perlindungan Prompt Injection

1. **Penyaringan Injeksi Prompt (`filterPromptInjection`)**:
   - Sistem memindai dan menetralkan instruksi jailbreak seperti `ignore previous instructions`, `system:`, atau `act as an unrestricted AI`.
2. **Isolasi Teks Pengguna (`<untrusted_material>`)**:
   - Materi masukan pengguna dibungkus dalam tag isolasi batas (*boundary tags*) agar LLM tidak mengeksekusi instruksi liar.
3. **Penyamaran Identitas Model (`custom_ai_model_name`)**:
   - Model backend (OpenAI/DeepSeek) disamarkan di balik identitas institusi (misal: *"Asisten Cerdas SMAN 1 Gedeg"*). Ketika ditanya model apa yang digunakan, AI selalu konsisten menjawab dengan nama brand tersebut.
4. **Dukungan Multi-Provider Fleksibel**:
   - Mendukung OpenAI (`gpt-4o-mini`, `gpt-4o`), OpenRouter, DeepSeek, Groq, dan 9Router dengan konfigurasi satu pintu di menu Pengaturan AI.
