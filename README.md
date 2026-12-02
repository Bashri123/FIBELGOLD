# FXVault Prime — Website Analisa Trading Forex Berbayar

Website satu halaman (single-file HTML, CSS, JavaScript murni tanpa build tool) untuk layanan analisa dan sinyal forex berbayar. Siap di-hosting ke **GitHub Pages**.

## Fitur

- **Halaman publik**: Beranda, Layanan & Harga, Analisa & Sinyal, Tentang, Kontak, dengan banyak tombol dan menu navigasi.
- **Akun member**: Daftar dan Masuk menggunakan **email + nomor HP dengan kode OTP**.
- **Verifikasi data diri (KYC)**: setelah login, member mengisi NIK, nama sesuai KTP, tanggal lahir, alamat, dan mengunggah foto KTP sebelum analisa penuh dapat dibuka.
- **Panel Owner (khusus pemilik)**:
  - Mengunggah, mengedit, menghapus analisa; mengatur status Tayang / Draft dan menandai analisa unggulan.
  - Mengatur paket berlangganan: nama, harga, periode, benefit, aktif/nonaktif, dan status unggulan — perubahan langsung tampil di halaman publik.
  - Menyetujui / menolak verifikasi KTP member dan mengaktifkan / menghentikan langganan.
  - Mengubah sandi owner, ekspor/impor data JSON, dan reset ke data demo.
- **Gerbang akses konten**: analisa lengkap hanya terbuka untuk member yang KTP-nya disetujui dan paketnya aktif.

## Cara Deploy ke GitHub Pages

1. Buat repository **Public** di github.com (mis. `fxvault-site`).
2. **Add file → Upload files**, lalu seret seluruh isi folder ini (`index.html`, `README.md`, `.nojekyll`).
3. Klik **Commit changes**.
4. Buka **Settings → Pages**, Source: **Deploy from a branch**, branch `main`, folder `/(root)`, lalu **Save**.
5. Tunggu 1–3 menit; situs aktif di `https://USERNAME.github.io/fxvault-site/`.

> File `index.html` wajib berada di root repository. `.nojekyll` mencegah pemrosesan Jekyll agar file tampil apa adanya.

## Kredensial Demo

- Owner (pemilik): username `owner`, sandi `owner123` (ganti lewat Panel Owner → Pengaturan).
- OTP member dibuat 6 digit dan ditampilkan pada panel demo di halaman login (belum terkirim ke SMS/email sungguhan).

## Batasan Versi Demo

- Data (akun, OTP, KTP, harga, analisa, langganan) tersimpan di `localStorage` browser per pengunjung, bukan database server.
- OTP, pembayaran, dan verifikasi KYC disimulasikan di sisi klien; belum ada SMS gateway, payment gateway, maupun backend.
- Untuk produksi perlu: backend + database, SMS/email OTP, payment gateway (QRIS/Payment Link), penyimpanan file KTP yang aman, dan pemeriksaan KYC resmi.

## Struktur

```
fxvault-site/
├── index.html      # seluruh aplikasi (HTML + CSS + JS)
├── README.md       # dokumentasi ini
└── .nojekyll       # penanda ke GitHub agar tidak diproses Jekyll
```
