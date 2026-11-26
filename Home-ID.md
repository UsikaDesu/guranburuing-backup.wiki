# Wiki GBF Control Panel

> **Language / Bahasa:** [English](Home) | **Bahasa Indonesia**

Selamat datang di Wiki **GBF Control Panel**. Dokumentasi ini merangkum cara setup awal, fitur dashboard, dan panduan lengkap membuat preset rotasi per-turn maupun Full Auto.

## Navigasi Cepat

- **[Panduan Preset & Referensi Aksi](Preset-Guide-ID)**: 3 cara membuat preset (Rekam Rotasi, Editor Visual, JSON langsung), cara mengambil URL Quest, field header, dan daftar lengkap kode aksi `steps`.
- **[Contoh Preset Siap Pakai](Preset-Examples-ID)**: 6 contoh JSON lengkap (1T Burst, Rotasi Manual 2-3 Turn, NM150/NM200 Full Auto Refresh, Smart Full Auto + Auto Potion, PBHL Raid Finder, dan Multi-Wave).
- **[Ritme Klik, Statistik & Troubleshooting](Stats-and-Troubleshooting-ID)**: Speed profile, execution mode, cara membaca peta heatmap klik, dan solusi kendala umum.

---

## Ringkasan Setup 4 Langkah

1. **Install Bun & Dependensi**:
   ```powershell
   git clone https://github.com/UsikaDesu/guranburuing-backup.git
   cd guranburuing-backup
   bun install
   ```
2. **Buat File Konfigurasi Lokal**:
   ```powershell
   copy .env.example .env
   copy accounts.config.example.json accounts.config.json
   ```
3. **Atur Daftar Akun (`accounts.config.json`)**:
   Gunakan `cdpPort` (`9225`, `9226`, dst; hindari `9222` di Windows) dan `profileDir` yang berbeda untuk tiap akun.
4. **Login Pertama Kali**:
   ```powershell
   bun run account:setup acc1 --windowed
   ```
   Login sampai masuk `#mypage`, lalu buka **`Start-GBF-UI.bat`** untuk menjalankan **GBF Control Panel** dalam mode App mandiri (`http://localhost:3030`).

## Ringkasan Fitur Utama Dashboard

- **Mode App Mandiri**: Terbuka di jendela aplikasi terpisah tanpa address bar maupun tab browser.
- **Multi-Akun Bersamaan**: Pindah antar akun dari bilah status di bagian atas; pengaturan, preset terakhir, statistik, dan log tersimpan terpisah per akun.
- **Editor Preset Visual & Rekam Rotasi**: Susun rotasi lewat dropdown atau klik **Rekam Rotasi** lalu mainkan 1 battle manual.
- **Stop Halus**: Klik **Hentikan** sekali akan menyelesaikan battle hingga layar result sebelum berhenti bersih.
- **Auto-Potion di Smart Full Auto**: Memprioritaskan skill heal gratis dulu, lalu memakai Blue/Green Potion saat HP kritis (skip saat Zombified/Strong Armed, tidak pernah menyentuh Full Elixir).
- **Notifikasi Suara & Desktop**: Alarm WebAudio dan popup notifikasi untuk CAPTCHA, Gold Bar drop, dan sesi selesai.
