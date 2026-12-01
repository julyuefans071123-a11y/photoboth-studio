# Ruang Foto — Photobooth Studio

Aplikasi photobooth berbasis browser dalam Bahasa Indonesia. Tidak perlu instalasi atau server aplikasi; buka `index.html` di browser modern.

## Fitur

- Live preview kamera, pemilihan perangkat kamera, dan opsi mirror.
- Pengambilan 2–4 foto dengan timer 3, 5, atau 10 detik.
- Kontrol flash/torch jika kamera dan browser mendukungnya.
- Kustomisasi tulisan strip, warna latar, ukuran dan pilihan font.
- Unggah font sendiri dalam format TTF, OTF, WOFF, atau WOFF2.
- Preview strip otomatis, unduh sebagai PNG, dan cetak melalui dialog print browser.
- Filter hitam-putih.

## Menjalankan

Kamera browser memerlukan izin pengguna dan konteks aman (**HTTPS** atau `localhost`). Cara termudah untuk pengembangan lokal:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000` di Chrome, Edge, atau Firefox, lalu izinkan akses kamera. Untuk penggunaan online, deploy halaman ini ke hosting HTTPS seperti GitHub Pages.

## Catatan perangkat

- Flash/torch hanya tersedia jika perangkat, driver kamera, dan browser mengekspos kemampuan torch. Banyak webcam laptop tidak memiliki flash.
- Hasil cetak dikirim ke dialog print browser. Pilih printer dan ukuran kertas di sana; matikan header/footer browser bila ingin strip lebih bersih.
- Font Google digunakan sebagai pilihan bawaan; font sistem dan font yang diunggah tetap dapat dipilih tanpa koneksi Google Fonts.
