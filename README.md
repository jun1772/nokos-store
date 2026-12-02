# NOKOS STORE — Starter toko digital

Starter ini menyediakan:
- Halaman pembeli di `/`
- Panel admin/penjual di `/admin`
- Katalog, keranjang, checkout pesanan, pengelolaan produk, stok, dan status pesanan
- Penyimpanan data sederhana di `data.json`

## Menjalankan di komputer
1. Pasang Node.js versi LTS.
2. Ekstrak ZIP ini.
3. Buka terminal di folder hasil ekstrak.
4. Jalankan `npm install`.
5. Jalankan `ADMIN_KEY="buat-kunci-admin-kuat" npm start`.
6. Buka `http://localhost:3000` untuk pembeli dan `http://localhost:3000/admin` untuk admin.

Di Windows PowerShell, set kunci admin dengan:
`$env:ADMIN_KEY="buat-kunci-admin-kuat"; npm start`

## Penting: pembayaran QRIS
Checkout pada paket ini masih mode demo: pesanan dicatat sebagai "Menunggu pembayaran", tetapi TIDAK membuat QRIS, tidak memverifikasi pembayaran, dan tidak memindahkan uang. Agar QRIS otomatis benar-benar aktif, pemilik usaha/wali perlu mendaftar ke payment gateway resmi (misalnya penyedia QRIS berizin), lalu backend perlu diintegrasikan menggunakan API key rahasia dan webhook verifikasi dari penyedia tersebut. Jangan menaruh secret/API key di file frontend. Jangan menganggap screenshot bukti transfer sebagai verifikasi pembayaran.

## Keamanan sebelum online
- Ganti `ADMIN_KEY` dengan nilai acak yang kuat.
- Tambahkan login admin yang aman, HTTPS, rate limiting, validasi input, dan backup database.
- Gunakan database terkelola untuk produksi; `data.json` hanya untuk demo.
- Pastikan produk yang dijual legal dan tidak digunakan untuk melewati verifikasi atau aturan platform.
- Pendaftaran akun pembayaran dan rekening pencairan harus dilakukan oleh pemilik akun yang memenuhi syarat penyedia layanan.
