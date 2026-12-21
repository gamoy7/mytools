# J&T Fast Order by Agun

Aplikasi Android pendamping kurir J&T: akses Fast Order, scan resi, catatan retur, penghasilan harian, dan alat bantu foto dalam satu aplikasi.

![versi](https://img.shields.io/badge/versi-4.9.12-red) ![android](https://img.shields.io/badge/Android-7.0%2B-green)

## Fitur

**Pengiriman**
- **Fast Order**: membuka layanan web Fast Order J&T di dalam aplikasi (nomor HP bisa terisi otomatis di halaman login).
- **Scan Resi**: scan banyak paket sekaligus.
- **Retur & Pengingat**: daftar retur dan belum TF, dengan pengingat harian.
- **Foto Timemark**: foto dengan cap waktu dan lokasi.

**Keuangan**
- **Penghasilan**: hitung penghasilan harian (paket, pickup, bonus, BBM).
- **Keuangan**: catatan dan laporan, dengan periode tutup buku yang bisa diatur.

**Alat bantu**
- **QR Code**: scan dan buat QR.
- **Kolase Foto**: gabung beberapa foto jadi satu, simpan standar (1080 px) atau HD (2160 px), dengan pratinjau layar penuh yang bisa di-zoom.
- **Edit Foto**: potong, putar, filter, atur warna, sensor, stiker, dan **Coretan** (pena, stabilo, neon, titik, garis, panah, kotak, lingkaran, penghapus, pipet warna, dan warna sendiri). Dua jari untuk zoom dan geser saat mencoret.
- **Fake GPS**: lokasi simulasi lewat Opsi Pengembang Android, dengan joystick melayang.

**Pengaturan**
- Profil, tema warna, cadangan dan pemulihan data (JSON), serta cek pembaruan.

## Pasang dan update

1. Unduh `JTFastOrder.apk` dari halaman [Releases](../../releases/latest).
2. Pasang di HP (izinkan pemasangan dari sumber ini bila diminta).
3. Update berikutnya muncul sebagai pop-up **Update tersedia** saat aplikasi dibuka, atau lewat **Pengaturan → Cek Pembaruan**. APK diunduh dan dipasang langsung dari aplikasi; Android tetap meminta Anda mengetuk **Pasang**.

> Pasang dengan kunci tanda tangan yang sama agar update bisa menimpa versi lama. Jika sebelumnya memakai APK dengan tanda tangan berbeda, uninstall dulu dan cadangkan data lewat fitur **Cadangan data**.

## Membuild

Build dijalankan otomatis oleh GitHub Actions (`.github/workflows/build.yml`) setiap push:

1. `JTFastOrder.zip` diekstrak, lalu `gradle assembleRelease` dijalankan (dicoba ulang sampai 3 kali jika gagal karena jaringan).
2. APK diunggah sebagai artifact dan diterbitkan ke rilis **`latest`** bersama `version.json`.
3. Aplikasi membaca `version.json` untuk mengetahui ada versi baru.

**Secrets yang dibutuhkan** (Settings → Secrets and variables → Actions):

| Nama | Isi |
| --- | --- |
| `KEYSTORE_BASE64` | File keystore (`.jks`) dalam format base64 |
| `KEYSTORE_PASSWORD` | Kata sandi keystore |
| `KEY_ALIAS` | Alias kunci |
| `KEY_PASSWORD` | Kata sandi kunci |

## Merilis versi baru

1. Naikkan `versionCode` (wajib) dan `versionName` di `app/build.gradle.kts`.
2. Ubah isi `update_notes.txt`; teks ini tampil di pop-up update.
3. Zip ulang proyek sebagai `JTFastOrder.zip`, unggah ke repo, lalu commit.

Tanpa kenaikan `versionCode`, pop-up update tidak akan muncul di HP pengguna.

## Teknologi

Kotlin, Android SDK 34 (minimal Android 7.0 / API 24), tampilan dibuat dengan kode (tanpa Jetpack Compose), ZXing untuk scan QR, Gradle 8.7 dan Java 17.

---
Dibuat oleh Agun.
