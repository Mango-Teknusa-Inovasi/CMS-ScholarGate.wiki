# 4. Arsitektur Sistem — Architecture and Design

CMS ScholarGate dirancang menggunakan pola **Modular Monolith** yang memadukan keandalan arsitektur backend enterprise dengan kelincahan frontend modern.

---

## 🏗️ Pola Monolit Modular

- **Single Application Root**: Seluruh aplikasi (backend, frontend, routing, dan installer) berjalan dalam satu kesatuan proyek Laravel tanpa memerlukan proses daemon Node.js yang terus aktif di server produksi.
- **Inertia.js Monolith Bridge**: Menghubungkan controller Laravel langsung dengan komponen halaman React 19 tanpa memerlukan overhead pembuatan REST API boilerplate untuk tampilan halaman.
- **Dual API Surface**:
  - Rute Web Inertia untuk halaman publik dan dashboard admin.
  - JSON REST API di bawah `/api/v1/*` untuk mutasi asinkron, upload media, dan integrasi AI.

---

## 📊 Diagram Lapisan Aplikasi

```text
┌─────────────────────────────────────────────────────────────┐
│  1. Presentation Layer (Tampilan)                          │
│  • React 19 + TypeScript + Inertia.js 2.0 SPA Pages         │
│  • TailwindCSS v4 + Framer Motion Micro-Animations          │
│  • Blade root template (resources/views/app.blade.php)      │
│  • RichTextEditor dengan Embedded AI Copilot                │
├─────────────────────────────────────────────────────────────┤
│  2. Application / HTTP Layer                                │
│  • Web Controllers (PageController, Install, Update)        │
│  • API Controllers (/api/v1/admin/* & /api/v1/public/*)     │
│  • Middleware Guards (Sanctum, Admin, SuperAdmin, Security) │
├─────────────────────────────────────────────────────────────┤
│  3. Domain & AI Service Layer                               │
│  • OpenAiArticleService (Copilot, Prompt Gen, RAG Engine)   │
│  • InstagramArticleImportService & InstagramScraperService  │
│  • BackupService (Dual Cloudflare R2 Sync & Portable JSON)  │
│  • SeoService & HtmlSanitizer (HTMLPurifier)                │
│  • MediaService (WebP Optimization & S3 Storage)            │
├─────────────────────────────────────────────────────────────┤
│  4. Infrastructure & Support Layer                          │
│  • Eloquent ORM Models (Article, User, Achievement, etc.)   │
│  • Cloudflare R2 / AWS S3 Storage Adapter                   │
│  • PostgreSQL / MySQL / SQLite Database Drivers             │
│  • WordPress-Style Hook System (App\Support\Hook)           │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 Alur Komunikasi & Pipeline Lalu Lintas

```text
Permintaan Pengguna (Browser)
       │
       ▼
public/index.php ──▶ Middleware Stack (SecurityHeaders, Session, Sanctum)
                          │
       ┌──────────────────┴──────────────────┐
       │                                     │
       ▼                                     ▼
Rute Web / Inertia                   Rute JSON API (/api/v1/*)
(PageController)                     (ArticleAiController, Resources)
       │                                     │
       ▼                                     ▼
Render React 19 Page                 Eksekusi Service / Domain Logic
(dengan State Props)                 (OpenAI / Cloudflare R2 / Database)
                                             │
                                             ▼
                                     Return JSON Response
```

---

## 🛡️ Batasan Keamanan Arsitektur

1. **Prinsip Least Privilege**: Pemisahan hak akses antara publik (tamu), `member`, `editor`, dan `admin`.
2. **Penyaringan Konten pada Sisi Server**: Semua konten HTML yang dikirim pengguna diverifikasi dan disanitasi menggunakan `ezyang/htmlpurifier` sebelum masuk ke database.
3. **Whitelist Pengaturan Publik**: Hanya parameter pengaturan tertentu yang diizinkan dibaca oleh publik melalui `App\Support\PublicSettings`.
4. **Isolasi File Media**: Media yang diunggah diproses menjadi WebP dengan nama unik UUID untuk mencegah serangan *path traversal* atau eksekusi berkas skrip jahat.
