# Kas Perelek Kp. Selagalih — Proyek Aplikasi Android

Proyek Android Studio native (Kotlin + WebViewAssetLoader) yang membungkus aplikasi web **Kas Perelek Kp. Selagalih** menjadi aplikasi Android (`.apk`) dengan dukungan penuh untuk seluruh fitur bawaan.

## Fitur Native Android yang Sudah Terintegrasi
1. **Penyimpanan Offline Permanen (`https://appassets.androidplatform.net`)**: Menggunakan `WebViewAssetLoader` sehingga `localStorage` dan `IndexedDB` berjalan di origin `https://` yang aman dan tidak hilang saat aplikasi ditutup.
2. **Cetak & Simpan PDF A4 (`window.print()`)**: Terhubung langsung ke layanan **Android PrintManager** untuk menyimpan laporan ke PDF A4 atau mencetak langsung ke printer.
3. **Unduh Backup `.json` & Rekap Excel `.xls`**: Otomatis menyimpan file ke folder **Download** HP Android melalui `MediaStore`.
4. **Unggah Foto Tanda Tangan & Restore `.json`**: Mendukung pemilih file/galeri Android (`WebChromeClient.onShowFileChooser`).
5. **Kirim Rekap WhatsApp & Google Sheets**: Membuka WhatsApp (`wa.me`) dan tautan Google Sheets di aplikasi eksternal secara otomatis.
6. **Tombol Back Android**: Terhubung dengan navigasi tab, penutup pop-up, dan konfirmasi keluar aplikasi.

## Cara Build Menjadi File `.apk`

### Cara 1: Menggunakan Android Studio (Komputer/Laptop)
1. Ekstrak file ZIP ini.
2. Buka **Android Studio** -> klik **Open** -> pilih folder hasil ekstrak.
3. Tunggu proses *Gradle Sync* selesai (membutuhkan koneksi internet pertama kali).
4. Klik menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. File `.apk` siap dipasang di HP Android Anda (`app/build/outputs/apk/debug/app-debug.apk`).

### Cara 2: Otomatis via GitHub Actions (Tanpa Install Android Studio)
1. Buat repositori baru di GitHub dan unggah seluruh isi folder proyek ini.
2. Buka tab **Actions** di repositori GitHub tersebut -> pilih workflow **Build Android APK** -> klik **Run workflow**.
3. Setelah selesai (~2-3 menit), unduh file **Kas-Perelek-Selagalih-APK** dari bagian **Artifacts**.
