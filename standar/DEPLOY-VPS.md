# Deploy ke VPS Coderoach

Berlaku untuk agen AI dan orang di repo mana pun yang app-nya jalan di VPS
Coderoach (Dokploy). Sumbernya `standar/DEPLOY-VPS.md` di
`mwafiudin/coderoach-app`, disebar ke tiap repo lewat `sebar-standar.yml`
(ADR 0086, 0088). Jangan sunting salinan di repo ini: perubahan dibuat di sumber,
lalu disebar ulang.

## Kapan berlaku

Sebelum apa pun yang memicu build atau deploy di VPS: merge ke cabang yang
dipantau Dokploy atau gudang build, tombol Deploy di Dokploy, `gudang bangun`,
atau `docker build` di VPS.

## Langkah pertama: wawancara singkat

Sebelum membaca konfigurasi atau menjalankan perintah deploy apa pun, tanyakan
tiga hal ini dalam satu pesan (pertanyaan terstruktur bila alatnya ada), lalu
tunggu jawabannya:

1. **Tiket.** Bagian dari tiket yang sudah ada (sebut kodenya, mis. `T-0123`),
   perlu tiket baru, atau tidak perlu? Diperbarui sesudah deploy?
2. **Lokasi build.** Otomatis (perangkat yang menyala dulu, VPS bila tidak ada),
   perangkat tertentu, atau VPS?
3. **Jatah CPU di perangkat.** Ringan (2 thread, 4 GB), sedang (4 thread,
   8 GB), atau kuat (6 thread, 12 GB)? VPS selalu dibatasi, lihat di bawah.

Tunjukkan dulu siapa yang akan membangun dan berapa beban sekarang. Dari
perangkat di tailnet Coderoach:

```
curl http://100.106.136.33:47700/api/status
```

Dari checkout coderoach-app: `node agen/src/utama.ts gudang status`, lalu
`gudang pilih <perangkat>` atau `gudang ringan|sedang|kuat` bila jawabannya
bukan "otomatis".

Kalau tidak ada orang yang bisa ditanya (run otonom): pilih otomatis dan
jatah sedang, jangan deploy di jam ganti shift, dan tulis asumsi itu di laporan.

## Sesudah merge: deploy jalan sendiri, tanpa perangkat Farrez

Untuk app yang sudah lewat gudang, merge ke cabang yang dipantau (biasanya
`main`) sudah memicu deploy. Pengatur di VPS memeriksa commit baru tiap menit.
Bila 60 detik tidak ada perangkat siap, VPS membangun sendiri di batas 25% inti
kedua, lalu memasang imagenya. PC atau laptop yang mati bukan penghalang, hanya
membuat build lebih lambat (VPS sekitar 20 menit untuk app Next.js, perangkat
sekitar 8 menit dingin dan 11 detik dengan cache hangat).

- **Jangan menyimpulkan "harus menghubungi PC Farrez" atau "tidak ada cara
  deploy dari sini".** Alat `gudang` ada di coderoach-app, bukan di repo ini,
  jadi ia tidak akan ketemu di repo klien. Itu bukan tanda tidak ada jalur.
- **Cek status lewat pengatur, bukan lewat riwayat Dokploy.** Dari perangkat di
  tailnet, `curl http://100.106.136.33:47700/api/status` menampilkan
  `pekerjaan` per app dengan `sha`, `tahap` (`antre`, `dibangun`, `terdorong`,
  `dipasang`), dan `oleh` (perangkat atau `vps`). Cari app dan SHA commit Anda.
  Daftar deployment di Dokploy masih menampilkan deploy lama sampai gudang
  selesai memasang.
- **Build VPS yang masih berjalan bukan kegagalan.** Tahap `dibangun` dengan
  pesan "tidak ada perangkat siap" berarti VPS sedang membangun. Tunggu sampai
  `dipasang`, jangan menekan Deploy atau Rebuild di Dokploy: keduanya hanya
  memasang ulang image lama.
- **Berhenti dan lapor hanya bila** tahapnya menggantung lebih dari 45 menit,
  pekerjaannya `gagal`, atau app tidak ada di daftar gudang. Sebut app, SHA, dan
  tahap terakhirnya.

(Uruzin, 17 Des 2026: commit `8d0a575` terpasang oleh VPS dalam 23 menit karena
`pc-ayam` mati sejak 3 Des, tetapi agen di laptop Wafi mencari alat `gudang`,
tidak menemukannya, membaca riwayat Dokploy yang masih menampilkan deploy
`dd1a2fa`, dan menyimpulkan deploy hanya bisa dari PC Farrez.)

## Aturan CPU di VPS

VPS punya 2 inti dan menjalankan semua app produksi. Build Next.js tanpa batas
membuat CPU host 88 sampai 100% selama 2 sampai 3 menit (diukur 2 Des 2026).

- **Build di VPS hanya di inti kedua, paling banyak 25%.** Pembatasnya
  `batasi-build.service` di host. Jangan dimatikan, jangan dilewati.
- **Jangan menjalankan `npm run build`, `docker build`, atau tes berat langsung
  di VPS** di luar jalur Dokploy atau gudang: pembatas hanya mengenali build
  BuildKit.
- **Hindari jam ganti shift outlet Laporta, 12:30 sampai 14:30 UTC** (19:30
  sampai 21:30 WIB). Deploy di jam itu hanya bila pemilik app menyebutnya
  langsung.
- **Uji beban di VPS:** cek dulu tidak ada deployment Dokploy yang `running`,
  dan kembalikan `cpu.max` begitu uji dihentikan. Pembatas mengenai semua build,
  termasuk deploy orang lain.

## Lapor per tahap

Tanpa ditanya: antre, build mulai (di mana), image terkirim, terpasang (task
swarm Running) atau gagal beserta pesannya, dan CPU host VPS selama proses.

## Di mana menitnya tercatat

Coderoach OS, Operasi > Menit CI dan build
(https://coderoach-os.vercel.app/operasi/menit): menit GitHub Actions per
akun, repo, run, dan job, ditambah build di perangkat dan VPS. Pakai untuk
membandingkan sebelum memilih lokasi build.
