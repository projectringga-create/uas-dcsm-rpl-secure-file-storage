# Panduan Publikasi Repository GitHub — UAS DCSM RPL

## 1. Nama repository yang disarankan
`uas-dcsm-rpl-secure-file-storage`

## 2. Deskripsi
Secure file storage service berbasis gRPC dengan mTLS, JWT authentication, RBAC/security labels, SHA-256 integrity verification, audit logging, Docker, dan deployment Kubernetes (proyek UAS DCSM RPL).

## 3. Sebelum publikasi
- Pastikan tidak ada private key TLS, password nyata, token, secret, log runtime, atau data pengguna.
- Jangan commit file Kubernetes Secret yang berisi material secret.
- Kredensial demo yang masih tertanam dalam aplikasi harus diberi label jelas sebagai kredensial demonstrasi, bukan kredensial produksi.
- File runtime/certificate yang diperlukan untuk menjalankan demo harus dibuat atau disediakan secara lokal; jangan unggah private key.
- Tinjau `REPOSITORY_REVIEW.md` dan keterbatasan keamanan yang tercatat.

## 4. Membuat repository di GitHub
1. Login ke GitHub.
2. Pilih **New repository**.
3. Isi nama repository: `uas-dcsm-rpl-secure-file-storage`.
4. Isi deskripsi dari bagian 2.
5. Pilih Public atau Private sesuai instruksi pengajar.
6. Jangan centang opsi membuat README, `.gitignore`, atau license tambahan karena repository lokal sudah memiliki file proyek.
7. Klik Create repository.

## 5. Mengunggah repository dari Windows (CMD)
Ekstrak ZIP bersih, lalu masuk ke folder proyek. Sesuaikan path lokasi ekstraksi:

```cmd
cd /d "PATH\TO\UAS_DCSM_RPL"
git init
git status
git add .
git status
```

**Periksa daftar staged files** dari `git status` sebelum commit. Jika ada private key, secret, credential nyata, atau file sensitif, batalkan staging file tersebut dan bersihkan dahulu.

Setelah pemeriksaan dan persetujuan pemilik:

```cmd
git commit -m "Initial commit - UAS DCSM RPL"
git branch -M main
git remote add origin https://github.com/USERNAME/uas-dcsm-rpl-secure-file-storage.git
git push -u origin main
```

Ganti `USERNAME` dengan username GitHub sendiri. Jangan menjalankan commit atau push tanpa pemeriksaan dan persetujuan.

## 6. Link untuk formulir pengumpulan
Setelah repository berhasil dibuat dan push selesai, salin URL repository GitHub dan gunakan URL tersebut sebagai D2.

## 7. Catatan
Panduan ini tidak menyatakan bahwa repository telah dibuat, diuji ulang, atau diunggah ke GitHub. Publikasi dilakukan oleh pemilik akun setelah pemeriksaan dan persetujuan.
