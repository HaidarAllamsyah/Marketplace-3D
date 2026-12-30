# Marketplace 3D (Lapak3D)

Website marketplace aset model 3D (**Lapak3D**) berbasis **Node.js** dan **HTML/JavaScript** yang mendukung katalog aset 3D berformat `.glb`, kategori gratis dan berbayar, fitur lelang, serta simulasi pembayaran QRIS.

## Struktur Proyek

- `server.js` — Server lokal Node.js untuk menjalankan aplikasi web.
- `lapak3d/` — Halaman frontend marketplace, aset model 3D (`assets/models/*/scene.glb`), thumbnail, dan aset QRIS.
- `package.json` — Daftar dependensi Node.js proyek.

## Prasyarat & Cara Menjalankan

1. Pastikan **Node.js** sudah terpasang.
2. Pasang dependensi proyek:
   ```bash
   npm install
   ```
3. Jalankan server:
   ```bash
   node server.js
   ```