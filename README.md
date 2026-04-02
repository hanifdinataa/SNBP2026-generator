# SNBP Generator (FAKE) 2026

Generator tampilan pengumuman SNBP untuk kebutuhan desain, simulasi UI, dan konten kreatif.

## Disclaimer
- Proyek ini hanya untuk kebutuhan pembelajaran, simulasi, dan hiburan.
- Jangan gunakan untuk penipuan, pemalsuan dokumen resmi, atau tindakan yang merugikan pihak lain.
- Semua data diisi manual di sisi klien (browser), tidak ada backend penyimpanan data.

## Fitur Utama
- Mode hasil `Lulus (biru)` / `Tidak Lulus (merah)`.
- Form biodata lengkap: NISN, nomor registrasi, nama, tanggal lahir, sekolah, domisili.
- Randomizer:
  - NISN
  - Nomor registrasi
- Datalist bantuan input:
  - Nama kampus
  - Program studi
  - Kabupaten/Kota
  - Provinsi
- Generate QR code otomatis.
- Tombol sosial:
  - Instagram
  - LinkedIn
- Dialog konfirmasi/notifikasi custom (Uiverse style) dengan tombol `YA` / `TIDAK`.
- Tampilan responsif mobile dan desktop.

## Teknologi
- HTML
- CSS
- JavaScript (vanilla)
- Library QR code (file lokal `qrcode-engine-snbp.js`)

## Struktur File Penting
- `index.html` -> halaman utama generator
- `snbp-controller.js` -> logic form, randomizer, mode toggle, social button, modal alert custom
- `ui-shell.css` -> styling utama panel input + modal alert custom
- `result-theme.css` -> styling kartu hasil pengumuman
- `qrcode-engine-snbp.js` -> generator QR
- `logo-snpmb.png`, `logo-snbp-main.png` -> aset logo

## Menjalankan Secara Lokal
1. Clone/download repository.
2. Buka file berikut di browser:
   - `snbp-fake/index.html`
3. Isi data, lalu klik `GENERATE`.

## Deploy ke GitHub Pages
Jika repo ini berisi dua folder (`snbp-fake` dan `snbt-generator`), publikasi dari root repo lalu akses:
- `/snbp-fake/`
- `/snbt-generator/`

## Catatan Pengembangan
- Tombol modal sosial dan konfirmasi berada di `snbp-controller.js`.
- Jika ingin ganti teks popup, edit fungsi:
  - `alertAuthor()`
  - `alertLinkedIn()`
  - `showUiverseAlert()` / `showUiverseConfirm()`
