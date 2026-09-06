# 7. Keamanan & RBAC — Security Policy and RBAC

CMS ScholarGate menerapkan standar keamanan berlapis selaras dengan pedoman **OWASP Top 10** dan **ASVS**.

---

## 👥 Role-Based Access Control (RBAC)

Sistem membedakan pengguna ke dalam 3 tingkatan peran:

| Peran | Ruang Lingkup Akses |
|---|---|
| **Super Admin (`admin`)** | Akses penuh ke seluruh sistem: manajemen pengguna, backup & restore database, konfigurasi API AI, pengaturan domain OIDC, dan pembaruan sistem. |
| **Editor (`editor`)** | Diberikan kepada guru/staf humas: membuat dan menerbitkan artikel, prestasi, galeri foto, ekstrakurikuler, dan file unduhan. Tidak dapat mengakses backup atau manajemen pengguna. |
| **Member (`member`)** | Siswa, wali murid, dan alumni: mengakses halaman portal siswa, materi unduhan internal, dan pengaturan profil pribadi. |

---

## 🛡️ Kontrol Keamanan Utama

### 1. Autentikasi Ganda (Session + Sanctum Token)
- Pengguna web Inertia menggunakan session terenkripsi dengan proteksi cookie `SameSite=lax` dan `HttpOnly`.
- Panggilan API asinkron menggunakan token Bearer Laravel Sanctum yang tersinkronisasi otomatis.

### 2. Socialite & OpenID Connect (OIDC) Multi-Provider
- Mendukung autentikasi Single Sign-On (SSO) melalui Google, GitHub, Authentik, Keycloak, dan OIDC kustom.
- Pengguna yang masuk via OIDC secara default diberi peran `member` untuk mencegah eskalasi hak akses (*privilege escalation*).
- Status CSRF diverifikasi secara ketat pada setiap callback OAuth.

### 3. Sanitasi Konten HTML (Anti-XSS)
- Seluruh input HTML dari editor dibersihkan di sisi server menggunakan `HTMLPurifier`. Tag berisiko seperti `<script>`, `<object>`, dan `<iframe>` yang tidak sah dihapus secara otomatis.

### 4. Pelindung Injeksi Prompt AI (AI Security Shield)
- Input pengguna ke endpoint AI difilter menggunakan `filterPromptInjection` untuk mendeteksi instruksi jailbreak.
- Teks materi pengguna dibungkus dalam tag `<untrusted_material>` agar AI tidak dapat dieksploitasi untuk membocorkan instruksi sistem.
- Model backend disamarkan dengan nama model kustom (`custom_ai_model_name`).

### 5. HTTP Security Headers
Setiap respon dilengkapi header keamanan modern:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`
- `Strict-Transport-Security: max-age=31536000; includeSubDomains` (pada HTTPS)
