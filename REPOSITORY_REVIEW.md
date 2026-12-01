# Catatan Review Repository (paket ZIP bersih)

## Yang dibersihkan dari paket ZIP
- Folder `.git` (ZIP distribusi, bukan pengganti repository Git).
- Private key TLS demo (`ca.key`, `client.key`, `server.key`) dan manifest Kubernetes Secret yang memuat material TLS.
- Data storage runtime, metadata, audit log runtime, cache Python/pytest.
- Backup dokumen dan script reparasi/konversi laporan yang bersifat sementara.

## Temuan penting yang belum diubah
1. `server/auth.py` menggunakan JWT secret fallback yang statis dan demo password hard-coded (`admin123`, `mhs123`). Ini hanya untuk demonstrasi; jangan dipakai di lingkungan nyata. Untuk deployment nyata, secret harus disediakan dari sumber secret management dan password harus disimpan/di-hash. Perubahan ini belum dilakukan karena akan mengubah perilaku aplikasi dan membutuhkan pengujian ulang.
2. `k8s/network-policy.yaml` membatasi port ingress ke 50051, tetapi tidak membatasi sumber pod dan tidak mengatur egress. Enforcement juga bergantung pada CNI. Jangan klaim isolasi jaringan penuh.
3. `k8s/deployment.yaml` menggunakan init container root untuk `chown` metadata. Ini terarah tetapi masih menggunakan UID 0 pada init container.
4. `k8s/deployment.yaml` tidak mencantumkan resource requests/limits, readiness/liveness probes, atau image digest. Ini rekomendasi penguatan lanjutan, bukan perubahan pada ZIP ini.
5. `server/server.py` dan client menggunakan sertifikat/key dari direktori `certificates`; file key tidak disertakan. Paket ZIP bersih bukan langsung siap runtime sampai sertifikat mTLS baru disediakan.
6. Demo credentials dan fallback JWT secret harus diperlakukan sebagai credential demo yang telah diketahui. Pertimbangkan mengganti secret/password sebelum penggunaan lanjutan.

## Status perubahan
Paket ini hanya dibersihkan dari file sensitif/temporer dan diberi catatan review. Source code inti, test sources, Kubernetes manifests selain secret manifest, dokumentasi, dan evidence yang relevan dipertahankan. Tidak ada test runtime atau Kubernetes yang dijalankan dalam review ZIP ini.
