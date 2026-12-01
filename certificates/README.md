# Sertifikat mTLS

Private key tidak disertakan dalam paket ini. Sertifikat/key demo yang sebelumnya ada telah dikeluarkan dari ZIP untuk mencegah distribusi private key.

Untuk menjalankan server/client, buat atau sediakan pasangan CA, server, dan client certificate/key yang sesuai, kemudian tempatkan file runtime berikut di folder ini:
- `ca.crt`
- `server.crt` dan `server.key`
- `client.crt` dan `client.key`

Jangan commit atau mengirim private key (`*.key`) ke repository publik.
