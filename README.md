# Kasir POS Update

Repo publik khusus file update aplikasi kasir POS. Kode sumber aplikasi tidak ditaruh di sini.

## Cara rilis versi baru
1. Buat Release baru, tag misalnya `v1.1.0`.
2. Upload file ZIP Windows, APK Android, dan `latest.json` ke Release itu.
3. Isi `latest.json` dengan versi, URL download kedua file, ukuran, dan SHA-256.
4. Aplikasi mengecek `latest.json` dari Release terbaru:
   `https://github.com/aboy204/kasir-pos-update/releases/latest/download/latest.json`
