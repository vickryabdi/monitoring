# RONA Hijab Studio Full v4

Website toko hijab responsif + backend Node.js + panel admin. Data merek, harga, produk, gambar ilustrasi dan stok demo adalah contoh. Mode default `demo` tidak menghubungi layanan pembayaran maupun kurir.

## 1. Jalankan di laptop/PC

Instal Node.js 22 atau lebih baru. Ekstrak ZIP, buka terminal pada folder `rona-full`.

```sh
cp .env.example .env
```

Di Windows, salin `.env.example` menjadi `.env` melalui File Explorer. Isi `ADMIN_PASSWORD` dengan password unik panjang minimal 16 karakter. Jangan gunakan password pengujian atau membagikan .env. Jalankan:

```sh
npm start
```

- Toko: http://localhost:3000/
- Admin: http://localhost:3000/admin
- Tes otomatis: `npm test` (membuat database sementara; tidak menyentuh database toko)

Untuk akses perangkat lain dalam Wi-Fi yang sama, gunakan alamat IP lokal komputer server (misal http://192.168.1.10:3000) dan izinkan port pada firewall. Hanya gunakan mode demo dan data fiktif untuk pengujian HTTP lokal. Jangan mengekspos port secara langsung ke internet.

## 2. Panel admin

Login menggunakan `ADMIN_PASSWORD`. Dashboard menampilkan jumlah pesanan, pesanan lunas, omzet produk lunas (belum termasuk ongkir) dan stok. Tambah/edit produk, tipe, label, harga, berat kemasan, stok per warna, aktif/nonaktif. Lihat pesanan, rincian pelanggan, cek status pembayaran/pengiriman, unduh laporan CSV. Stok dikurangi ketika checkout berhasil dibuat. Pesanan demo pending dapat dibatalkan admin untuk mengembalikan stok. Pesanan asli yang berstatus gagal/expired/cancel dikembalikan setelah diverifikasi Midtrans; gunakan cek status admin untuk pesanan yang belum menerima notifikasi.

## 3. Publikasikan domain uji

Paket berisi Dockerfile dan contoh Blueprint `render.yaml` untuk satu instance dengan disk persisten. Alternatif: hosting Node.js 22 dengan volume data privat. Buat repositori privat milik toko, unggah isi folder ini tanpa `.env` dan data pelanggan, lalu deploy melalui akun hosting. Pada Render, gunakan Blueprint atau web service Docker, pastikan disk `/app/data` dapat ditulis pengguna aplikasi (sesuaikan permission jika diperlukan), `DATA_FILE=/app/data/store.json`, `MODE=demo`, `ADMIN_PASSWORD` kuat, dan `PUBLIC_URL` tepat sesuai HTTPS URL hasil deployment (tanpa slash akhir). Konfigurasi contoh dapat membutuhkan paket berbayar; cek harga dan persyaratan platform. Gunakan domain sementara yang disediakan hosting untuk uji di HP/laptop/PC. Untuk domain custom, beli/daftarkan domain pilihan, tambahkan di dashboard hosting, ikuti petunjuk DNS dan HTTPS penyedia. Tidak ada domain atau akun hosting yang dibuat oleh paket ini.

## 4. Midtrans dan Biteship

Buat akun merchant atas nama pemilik toko. Isi kredensial sandbox/staging pada environment server (bukan JavaScript atau repositori). Gunakan MODE=sandbox, PUBLIC_URL=https://domain-uji, MIDTRANS_SERVER_KEY, BITESHIP_API_KEY (staging), STORE_NAME, STORE_PHONE, STORE_EMAIL, STORE_HOURS, ORIGIN_POSTAL, ORIGIN_ADDRESS, PRODUCT_WEIGHTS sesuai kemasan riil. Masukkan stok riil melalui admin. Gunakan database terpisah untuk setiap mode; katalog baru di sandbox/produksi memiliki stok nol untuk menghindari penjualan tidak sengaja. Untuk webhook Midtrans, set payment notification URL `https://domain-uji/api/midtrans/webhook`. Backend memeriksa status melalui API server Midtrans sebelum mengubah pesanan menjadi lunas dan membuat order Biteship. Biteship memerlukan saldo dan layanan kurir aktif; mode staging tidak menjemput barang. Pelacakan memakai status order Biteship; nomor resi dapat belum tersedia pada awal proses. Kurir instan belum didukung karena memerlukan koordinat asal/tujuan. Metode pembayaran muncul di halaman Snap sesuai pengaturan merchant.

Dokumentasi: https://docs.midtrans.com/ dan https://biteship.com/id/docs/api/orders/create.

## 5. Sebelum transaksi produksi (wajib)

- Lakukan UAT sandbox nyata: tarif kurir, pembayaran berhasil/gagal/expired, callback, webhook, resi dan pickup, rekonsiliasi status, serta perangkat fisik melalui HTTPS.
- Validasi harga, berat, stok, alamat, kontak, foto produk, kebijakan privasi dan retur/refund. Draf kebijakan bukan nasihat hukum.
- Siapkan database produksi terpisah, backup/restore, pemantauan, rekonsiliasi pesanan otomatis, audit keamanan, rate limiting/WAF, proses penanganan refund, kebijakan retensi dan penghapusan data. Aplikasi saat ini menyimpan data dalam JSON atomik pada satu instance, bukan basis data terdistribusi. Session admin dan quote tersimpan di memori; restart membatalkannya. Kunci pelacakan tersimpan lokal di browser pelanggan; pemulihan lintas perangkat belum tersedia. Tidak ada login akun pelanggan.
- Pengiriman dengan status `review_required` atau `creating` setelah kegagalan/restart harus direkonsiliasi manual di dashboard penyedia untuk menghindari order duplikat. Jangan retry pembuatan order tanpa memeriksa provider. Pembayaran yang statusnya tidak pasti juga perlu direkonsiliasi; jangan melepas stok sebelum status terminal terverifikasi. Belum ada job otomatis untuk memeriksa pesanan tertunda.
- MODE=production dan ENABLE_PRODUCTION=YES hanya setelah lulus pengujian, akun disetujui, dan konfigurasi production dipisahkan. Jangan gunakan kredensial live saat pengujian. Kode tersedia tetapi koneksi API nyata belum diuji.

## 6. Hasil pengujian paket

Tes Node: login, akses admin tanpa otorisasi ditolak, tarif simulasi, checkout, penolakan penggunaan quote ulang, token tracking, pembayaran dan resi demo, reservasi stok, tambah produk, pembatalan demo dan logout: lulus. Chromium render 390x844, 768x1024, 1366x768, 1920x1080: pencarian, pilihan warna, keranjang, checkout dan resi simulasi lulus. UI admin login dan tambah produk diuji dengan jembatan ke API lokal. Browser tidak diizinkan membuka alamat localhost secara langsung dalam lingkungan pengujian; belum ada pengujian E2E domain publik atau perangkat fisik. File preview HTML berdiri sendiri hanya mendukung demo pelanggan; panel admin memerlukan server.
