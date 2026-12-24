# Madrasaqu Community

[English guide](README.en.md) · [Kontribusi](CONTRIBUTING.md) · [Keamanan](SECURITY.md) · [MIT](LICENSE)

Madrasaqu Community adalah aplikasi pengelolaan sekolah dan madrasah berbasis React, Express, dan TypeScript. Edisi komunitas V1 ini ditujukan untuk mencoba alur kerja dengan data contoh dan mengembangkan fitur secara lokal.

**Pratinjau lokal.** Perubahan data pada API hilang saat backend dimulai ulang. Jangan masukkan data siswa asli, hubungkan basis data produksi, atau buka server demo ke internet. Semua pengguna dapat membaca kata sandi demo di kode sumber.

## Coba di komputer sendiri

Gunakan Node.js 22 atau 24 dan npm di macOS atau Linux. Mulai dari terminal pertama.

```sh
git clone https://github.com/ghifan08-star/madrasaqu-community.git
cd madrasaqu-community
npm ci
npm run dev:backend
```

Buka terminal kedua di folder madrasaqu-community dan jalankan perintah berikut.

```sh
npm run dev:frontend
```

Buka [http://127.0.0.1:5173](http://127.0.0.1:5173). Antarmuka meneruskan permintaan API ke port 4000. Tidak perlu file .env atau akun layanan cloud.

| Kolom | Nilai untuk demo lokal |
| --- | --- |
| Kode sekolah | MAK-ALH-001 |
| Nama pengguna | admin.alhikmah |
| Kata sandi | CommunityDemo!42 |

Coba buka direktori siswa, pilih kelas, lalu periksa jadwal dan presensi. Modul lain mencakup ujian, tagihan, perpustakaan, inventaris, dan transportasi. Beberapa alur memerlukan layanan eksternal atau penyimpanan persisten dan belum divalidasi dalam pratinjau ini.

## Pengembangan

- packages/backend/src memuat API, aturan akses, dan data contoh.
- packages/frontend/src memuat antarmuka dan mode demo di browser.
- npm test menjalankan pengujian backend dan frontend yang disertakan.
- npm run build memeriksa TypeScript dan membuat hasil kompilasi.

Distribusi ini tidak memuat migrasi database, konfigurasi hosting, atau prosedur rilis sistem produksi. Jalankan dengan lingkungan bersih tanpa kredensial database, penyimpanan, SMS, atau email. Lisensi dependensi tetap berlaku untuk tiap paket.
