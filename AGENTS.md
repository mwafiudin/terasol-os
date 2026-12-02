# Konvensi repo

<!-- standar:deploy-vps -->
## Deploy ke VPS Coderoach

Sebelum memicu build atau deploy di VPS (merge ke cabang yang di-deploy, tombol
Deploy Dokploy, `gudang bangun`, `docker build` di VPS):

1. **Langkah pertama, sebelum membaca atau menjalankan apa pun: tanyakan tiga
   hal ini kepada pemilik dalam satu pesan, lalu tunggu jawabannya.**
   - Tiket: bagian dari tiket yang ada (sebut kodenya), tiket baru, atau tidak perlu?
   - Lokasi build: otomatis, perangkat tertentu, atau VPS?
   - Jatah CPU perangkat: ringan (2 thread), sedang (4), atau kuat (6)?
2. Build di VPS hanya di inti kedua, paling banyak 25% (`batasi-build`). Jangan
   menjalankan `npm run build` atau `docker build` langsung di VPS.
3. Hindari 12:30 sampai 14:30 UTC (ganti shift outlet Laporta).
4. Lapor per tahap: antre, build di mana, image terkirim, terpasang atau gagal.

Rincian, perintah status gudang, dan alasannya: standar/DEPLOY-VPS.md
<!-- /standar:deploy-vps -->
