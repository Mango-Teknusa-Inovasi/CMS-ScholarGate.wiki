# 8. Cloud Storage & Backup — Cloudflare R2 and Backups

ScholarGate menerapkan strategi penyimpanan media modern berbasis cloud dan pencadangan ganda (*Dual Backup Engine*) untuk menjamin keamanan data institusi sekolah.

---

## ☁️ Cloudflare R2 Object Storage

Media yang diunggah ke CMS dikonversi secara otomatis ke format **WebP** beresolusi optimal dan disimpan langsung ke **Cloudflare R2** (layanan S3-compatible tanpa biaya egress bandwidth).

### Konfigurasi `.env`:
```env
FILESYSTEM_DISK=r2

R2_ACCESS_KEY_ID=your_access_key
R2_SECRET_ACCESS_KEY=your_secret_key
R2_BUCKET=static-cdn-r2
R2_ENDPOINT=https://<account-id>.r2.cloudflarestorage.com
R2_URL=https://cdn.domain-sekolah.sch.id
```

Jika kredensial R2 tidak diatur, sistem secara cerdas beralih ke penyimpanan lokal (`storage/app/public/`) tanpa terjadi error.

---

## 💾 Strategi Pencadangan Ganda (Dual Backup Engine)

Setiap pencadangan database yang dibuat melalui menu **Admin CMS $\to$ Backup & Restore**:
1. Menghasilkan snapshot **Portable JSON v2** yang terkompresi.
2. Salinan backup secara otomatis diunggah ke Cloudflare R2 pada folder `scholargate/backups/`.
3. Indikator status backup ditampilkan di dashboard:
   - `☁️ Cloud + Server`: Berkas tersedia di cloud R2 dan disk lokal.
   - `☁️ Cloud R2`: Berkas aman tersimpan di cloud R2 (dapat diunduh sewaktu-waktu).
   - `🖥️ Server Lokal`: Berkas hanya ada di server lokal.

---

## 🔄 Dua Mode Pemulihan (Restore Modes)

| Mode | Cara Kerja | Penggunaan yang Tepat |
|---|---|---|
| **Merge (CMS Content Only)** | Memperbarui tabel konten berita, prestasi, galeri, dan unduhan saja tanpa mengubah akun pengguna, kata sandi, atau kontak sekolah. | Memperbarui artikel dari lingkungan staging ke live production. |
| **Replace (Full Restore)** | Menyetel ulang seluruh isi database sesuai snapshot cadangan. | Pemulihan darurat setelah server mengalami kerusakan total. |

---

## 💻 Backup & Restore via CLI

Selain panel admin web, tersedia skrip shell native untuk pencadangan fisik SQL:
```bash
# Membuat dump SQL terkompresi gzip
./scripts/backup-db.sh

# Memulihkan database dari file dump
./scripts/restore-db.sh backups/scholargate_YYYYMMDD_HHMMSS.sql.gz --force
```
