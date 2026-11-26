# Click Rhythm, Statistics, and Troubleshooting

> **Language / Bahasa:** **English** | [Bahasa Indonesia](Stats-and-Troubleshooting-ID)

## 1. Speed, Execution Mode & CPU/RAM Saver

In the **Speed** (`Kecepatan`) tab on the dashboard (saved separately per account):

- **Speed Profile**:
  - `stealth`: slowest, most relaxed pacing (1.8 - 8.8s between runs plus 7.5 - 22s micro-breaks every 22-38 runs).
  - `fast`: balanced for daily farming and Guild War (0.95 - 4.2s between runs plus 4.5 - 13.5s micro-breaks).
  - `turbo`: minimal delays for speed-farming.
- **Execution Mode**:
  - `hybrid` *(recommended)*: moves the cursor along a Cubic Bezier curve to a Gaussian-sampled point inside the target button with natural press hold times.
  - `dom`: direct DOM tap without virtual mouse movement.
- **CPU/RAM Saver Mode (`Mode Hemat CPU/RAM`)**: Headless-only option that trims battle sprite animations and caps canvas painting to 1 FPS while keeping buttons and CAPTCHAs crisp (saves RAM/GPU when running multiple accounts concurrently).

---

## 2. Reading Account Stats & Click Heatmap

In the **Stats & Map** (`Statistik & Peta`) tab:

- **CAPTCHA Frequency**: Calculated strictly from active bot runs and active bot hours (idle/AFK time is excluded so numbers stay accurate).
- **GBF Screen Map (Heatmap)**:
  - White/light-cyan dots represent virtual mouse clicks (`Hybrid`).
  - Violet dots represent direct DOM taps (`DOM`).
- **Button-Center Offset Spread**: Plots `(dx, dy)` relative to each button's center. A circular scatter confirms clicks are randomized rather than hitting a single static pixel.

---

## 3. Quick Troubleshooting

- **Preset validation error on save**:
  - Ensure `questUrl` starts with `https://game.granbluefantasy.jp/...`.
  - Ensure `character` and `skill` are `1-4`, and summon `slot` is `1-6`.
  - Use `"code": "auto"` (not `"full_auto"`).
- **Windows CDP port conflict**:
  - Avoid port `9222` (often held by Microsoft Edge WebView2 on Windows). Use `9225`, `9226`, etc. in `accounts.config.json`.
- **Expired session / login prompt**:
  - Re-run `bun run account:setup acc1 --windowed` (or `acc2`), log in until `#mypage`, then close.
- **Free RAM from idle Chrome**:
  - Click **Tutup Chrome Bot (Bebaskan RAM)** in the Workflow tab (closes only that account's bot Chrome, leaving your personal browser untouched).
- **Pulling future updates from `upstream`**:
  ```powershell
  git fetch upstream
  git merge upstream/main
  bun run workflow:validate
  bun run audit:secrets
  git push origin custom-dashboard
  ```
