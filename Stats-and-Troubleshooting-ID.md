# Ritme Klik, Statistik & Troubleshooting

> **Language / Bahasa:** [English](Stats-and-Troubleshooting) | **Bahasa Indonesia**

## 1. Pengaturan Kecepatan, Mode Eksekusi & Hemat CPU/RAM

Di tab **Kecepatan** pada dashboard (tersimpan terpisah per akun):

- **Speed Profile**:
  - `stealth`: jeda antar klik dan antar run paling santai (1,8 - 8,8 detik antar run + micro-break 7,5 - 22 detik setiap 22-38 run).
  - `fast`: seimbang untuk farming harian dan Guild War (0,95 - 4,2 detik antar run + micro-break 4,5 - 13,5 detik).
  - `turbo`: jeda paling singkat untuk speed-farming.
- **Execution Mode**:
  - `hybrid` *(disarankan)*: menggerakkan kursor melengkung (Cubic Bézier) ke koordinat acak Gaussian di dalam tombol dengan durasi tahan klik alami.
  - `dom`: tap DOM langsung tanpa gerakan mouse virtual.
- **Mode Hemat CPU/RAM**: khusus mode Headless, memangkas sprite animasi battle dan membatasi cat canvas ke 1 FPS sambil menjaga tombol dan CAPTCHA tetap jelas (menghemat RAM/VGA saat menjalankan 2 akun bersamaan).

---

## 2. Membaca Statistik Akun & Peta Klik Mouse

Di tab **Statistik & Peta**:

- **Frekuensi CAPTCHA**: Dihitung murni dari jumlah run dan jam aktif bot saja (waktu AFK/Idle tidak dihitung agar data tetap akurat).
- **Peta Layar GBF (Heatmap)**:
  - Titik putih/biru muda menandakan klik mouse virtual (`Hybrid`).
  - Titik ungu menandakan tap DOM (`DOM`).
- **Sebaran Relatif ke Tengah Tombol**: Memetakan jarak acak `(dx, dy)` dari pusat tombol. Titik yang menyebar melingkar membuktikan klik tidak menekan 1 piksel mati berulang kali.

---

## 3. Troubleshooting Cepat

- **Error validasi saat menyimpan preset**:
  - Pastikan `questUrl` diawali `https://game.granbluefantasy.jp/...`.
  - Pastikan `character` dan `skill` di rentang `1-4`, serta `slot` summon di rentang `1-6`.
  - Gunakan `"code": "auto"` (bukan `"full_auto"`).
- **Port CDP bentrok di Windows**:
  - Hindari port `9222` (sering dipakai Microsoft Edge WebView2 di Windows). Pakai `9225`, `9226`, dst di `accounts.config.json`.
- **Sesi login habis / minta login ulang**:
  - Jalankan ulang `bun run account:setup acc1 --windowed` (atau `acc2`), login sampai `#mypage`, lalu tutup.
- **Tutup Chrome bot untuk bebaskan RAM**:
  - Gunakan tombol **Tutup Chrome Bot (Bebaskan RAM)** di tab Workflow (hanya menutup Chrome milik akun tersebut, tidak mengganggu browser utama kamu).
- **Cara menarik update dari repo asli (`upstream`) nanti**:
  ```powershell
  git fetch upstream
  git merge upstream/main
  bun run workflow:validate
  bun run audit:secrets
  git push origin custom-dashboard
  ```
