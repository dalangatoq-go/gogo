# OVO PWA — Repository

Paket ini membungkus `index.html` yang diberikan menjadi proyek PWA statis yang dapat dipasang dari browser perangkat.

## Isi repository

- `index.html` — halaman aplikasi sumber.
- `manifest.webmanifest` — metadata instalasi PWA.
- `sw.js` — service worker untuk cache app shell, mode offline dasar, dan notifikasi push.
- `scan-qr.html` — halaman pemindai QR sederhana (membutuhkan dukungan `BarcodeDetector`).
- `icons/` — ikon aplikasi PNG untuk Android/PWA dan Apple touch icon.

## Menjalankan lokal

Service worker dan instalasi PWA tidak berjalan dari `file://`. Jalankan server lokal, misalnya:

```bash
python -m http.server 8080
```

Buka `http://localhost:8080` untuk pengujian browser. Untuk instalasi pada perangkat lain, deploy ke hosting HTTPS.

## Deploy

Unggah seluruh isi folder repository ini ke root hosting statis (Netlify, Vercel, GitHub Pages, atau hosting HTTPS lain). Jangan hanya mengunggah `index.html`; manifest, `sw.js`, halaman scan QR, dan folder `icons` harus tetap berada di jalur yang sama.

Setelah deploy:

1. Buka URL HTTPS di Chrome Android.
2. Tunggu halaman selesai dimuat.
3. Pilih menu browser **Install app** atau **Tambahkan ke layar utama**.
4. Untuk push notification, izinkan notifikasi saat browser meminta izin. Dukungan push berbeda antar-browser/perangkat.

## Backend yang sudah tertanam

HTML sumber mengarah ke proyek Supabase `jtdnsrsollmknfijdqty` dan memanggil RPC/tabel yang sudah dirujuk oleh kode sumber, termasuk `ox_riwayat`, `ox_rincian`, `push_daftar_public`, serta fitur profil/saldo. Paket ini mempertahankan konfigurasi tersebut; ZIP ini **tidak** membuat atau mengubah schema, RPC, policy, trigger, maupun konfigurasi push di Supabase.

Kunci `anon` Supabase pada frontend memang dapat dilihat publik. Pastikan seluruh tabel/RPC dilindungi Row Level Security, grants, dan validasi server-side yang benar. Jangan pernah memasukkan `service_role` key ke frontend.

## Batasan penting

- Instalasi PWA memerlukan HTTPS (kecuali localhost).
- Cache offline hanya menjamin app shell/aset lokal dapat dibuka; data Supabase, font eksternal, dan fitur online memerlukan internet.
- Push notification memerlukan konfigurasi server push yang cocok dengan VAPID key dan RPC yang dirujuk kode sumber.
- `scan-qr.html` memakai `BarcodeDetector`; bila browser tidak mendukungnya, halaman akan menampilkan pesan kompatibilitas.
- Tampilan dan alur bisnis pada `index.html` dipertahankan dari file sumber. Paket ini bukan aplikasi resmi yang diterbitkan oleh OVO.

## Pembaruan versi cache

Jika mengubah file lalu deploy, naikkan nilai `CACHE_VERSION` di `sw.js` agar browser mengambil app shell terbaru.
