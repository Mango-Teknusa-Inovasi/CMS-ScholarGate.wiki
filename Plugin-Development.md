# 5. Panduan Pembuatan Plugin — Plugin Development

CMS ScholarGate menyediakan arsitektur plugin modular yang memungkinkan pengembang menambah fitur kustom tanpa memodifikasi kode inti aplikasi (*zero core modification*).

---

## 📁 Struktur Direktori Plugin

Setiap plugin ditempatkan dalam direktori `plugins/<plugin-slug>/`:

```text
plugins/
└── ppdb-online/
    ├── plugin.json               # [Wajib] Manifest metadata plugin
    ├── routes/
    │   ├── web.php               # [Opsional] Rute web (middleware 'web')
    │   └── api.php               # [Opsional] Rute API (middleware 'api', otomatis prefix '/api/v1')
    ├── database/
    │   └── migrations/           # [Opsional] Migrasi tabel database plugin
    ├── src/
    │   ├── PpdbServiceProvider.php
    │   └── Controllers/
    │       └── PpdbController.php
    └── README.md                 # [Opsional] Dokumentasi internal plugin
```

---

## 📄 Spesifikasi Manifest (`plugin.json`)

File `plugin.json` adalah manifest wajib di root folder plugin:

```json
{
  "name": "PPDB Online 2026",
  "slug": "ppdb-online",
  "version": "1.0.0",
  "description": "Modul Penerimaan Peserta Didik Baru Terintegrasi untuk SMA Negeri 1 Gedeg.",
  "author": "Mango Teknusa Inovasi",
  "author_url": "https://mangoteknusa.com",
  "provider": "Plugins\\PpdbOnline\\PpdbServiceProvider",
  "icon": "GraduationCap"
}
```

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `name` | string | **Ya** | Nama tampilan plugin di dashboard admin. |
| `slug` | string | **Ya** | Identifier unik (hanya huruf kecil `a-z`, angka `0-9`, dan `-`). |
| `version` | string | **Ya** | Versi semver (contoh: `1.0.0`). |
| `description` | string | Tidak | Keterangan fungsi modul. |
| `author` | string | Tidak | Nama pembuat. |
| `icon` | string | Tidak | Nama icon Lucide untuk badge visual. |

---

## 🛣️ Rute Plugin (Web & API)

CMS secara otomatis memuat rute dari plugin yang berstatus aktif:

### Rute Web (`routes/web.php`)
```php
<?php

use Illuminate\Support\Facades\Route;

Route::get('/ppdb', function () {
    return inertia('Ppdb/Index', ['title' => 'Pendaftaran PPDB 2026']);
});
```

### Rute API (`routes/api.php`)
```php
<?php

use Illuminate\Support\Facades\Route;

Route::get('/ppdb/status', function () {
    return response()->json(['status' => 'open', 'quota' => 360]);
});
// Dapat diakses di: GET /api/v1/ppdb/status
```

---

## 🗄️ Aturan Isolasi Database & Konvensi Prefix Tabel (Lepas-Pasang Aman)

CMS ScholarGate menerapkan prinsip isolasi data ketat seperti arsitektur WordPress / Laravel Packages untuk menjamin database inti tetap bersih, stabil, dan aman saat plugin dilepas-pasang.

### 🛡️ Aturan Utama (Golden Rule)
1. **DILARANG Mengubah Tabel Inti CMS**:
   - Plugin **tidak boleh** memodifikasi tabel core (`articles`, `users`, `categories`, dll.) dengan menambahkan kolom baru.
   - Penambahan kolom ke tabel inti menyebabkan skema kotor (*dirty schema*), menimbulkan konflik antar plugin, dan meninggalkan kolom zombie saat plugin dicopot.
2. **WAJIB Menggunakan Prefix Tabel Plugin**:
   - Seluruh tabel yang dibuat oleh plugin **wajib** diawali dengan nama slug plugin atau prefix unik, misalnya:
     - Plugin `ppdb-online` $\to$ `ppdb_registrations`, `ppdb_documents`
     - Plugin `elibrary` $\to$ `elibrary_books`, `elibrary_loans`
   - Dengan prefix ini, seluruh tabel plugin terisolasi 100% dan zero-collision dengan core CMS.

---

### 🔄 Siklus Hidup Lepas-Pasang (Plugin Lifecycle)

| Aksi | Status Database | Status Berkas & Rute | Kapan Digunakan |
|---|---|---|---|
| **Aktifkan (Activate)** | Tabel ber-prefix dibuat otomatis via `up()` migration | Rute, hook, dan controller aktif di memori | Saat modul ingin mulai digunakan sekolah |
| **Nonaktifkan (Deactivate)** | **Tabel & data fisik tetap utuh** (*preserved*) | Rute, hook, dan controller diputus dari memori | Saat modul dihentikan sementara tanpa takut kehilangan data riwayat |
| **Hapus Bersih (Uninstall/Delete)** | Seluruh tabel ber-prefix di-drop via `down()` migration | Berkas fisik `plugins/<slug>/` dan data DB dihapus bersih | Saat modul dicopot permanen dari sistem |

---

### 📝 Contoh File Migrasi Berstandar Isolasi

Tempatkan file migrasi di `plugins/<slug>/database/migrations/`:
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('ppdb_registrations', function (Blueprint $table) {
            $table->uuid('id')->primary();
            $table->string('registration_number')->unique();
            $table->string('student_name');
            $table->string('nisn', 10);
            $table->string('status')->default('pending');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('ppdb_registrations');
    }
};
```

---

## 🪝 Sistem Hook (Action & Filter)

ScholarGate menyediakan fasad `App\Support\Hook`:

### Action Hook (Event Listener)
```php
use App\Support\Hook;

// Mendaftarkan event listener
Hook::addAction('article_published', function ($article) {
    \Log::info("Artikel baru terbit: {$article->title}");
}, priority: 10);

// Memicu action
Hook::doAction('article_published', $article);
```

### Filter Hook (Data Transformer)
```php
use App\Support\Hook;

// Mengubah isi data sebelum tampil
Hook::addFilter('article_content', function (string $content) {
    return $content . '<p class="text-xs text-subtle">Dipublikasikan melalui Portal Resmi Sekolah.</p>';
}, priority: 10);

// Menerapkan filter
$content = Hook::applyFilter('article_content', $rawContent);
```

---

## 📦 Mengemas & Mendistribusikan Plugin (.ZIP)

1. Kompres folder plugin menjadi file `.ZIP`:
   ```bash
   cd plugins/
   zip -r ppdb-online.zip ppdb-online/
   ```
2. **Audit Keamanan Otomatis**:
   - CMS memverifikasi ZIP bebas dari serangan *Zip Slip* (`../`).
   - Ukuran maksimal uncompressed: 50MB.
   - File berbahaya (`.env`, `.htaccess`, `.phar`, `.phtml`) otomatis ditolak.
3. Administrator dapat mengunggah file `.ZIP` langsung melalui menu:
   **Admin CMS $\to$ Plugins $\to$ Unggah Plugin (.ZIP)**.
