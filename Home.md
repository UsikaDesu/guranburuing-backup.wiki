# GBF Control Panel Wiki

> **Language / Bahasa:** **English** | [Bahasa Indonesia](Home-ID)

Welcome to the **GBF Control Panel** Wiki. This documentation covers one-time setup, dashboard features, and everything you need to build custom turn-by-turn or Full Auto presets.

## Quick Navigation

- **[Preset Guide & Action Reference](Preset-Guide)**: 3 ways to build presets (Macro Recorder, Visual Editor, Direct JSON), Quest URL guide, header fields, and all step action codes.
- **[Ready-to-Use Preset Examples](Preset-Examples)**: 6 complete JSON templates (1T Burst, 2-3T Manual Rotation, NM150/NM200 Full Auto Refresh, Smart Full Auto + Auto Potion, PBHL Raid Finder, and Multi-Wave).
- **[Click Rhythm, Stats & Troubleshooting](Stats-and-Troubleshooting)**: Speed profiles, execution modes, mouse click heatmap guide, and quick fixes.

---

## Quick 4-Step Setup Summary

1. **Install Bun & Dependencies**:
   ```powershell
   git clone https://github.com/UsikaDesu/guranburuing-backup.git
   cd guranburuing-backup
   bun install
   ```
2. **Create Local Configs**:
   ```powershell
   copy .env.example .env
   copy accounts.config.example.json accounts.config.json
   ```
3. **Configure Accounts (`accounts.config.json`)**:
   Use unique `cdpPort` (`9225`, `9226`, etc., avoiding `9222` on Windows) and unique `profileDir` per account.
4. **First-Time Login**:
   ```powershell
   bun run account:setup acc1 --windowed
   ```
   Sign in until `#mypage` loads, then launch **`Start-GBF-UI.bat`** to open **GBF Control Panel** in standalone App Mode (`http://localhost:3030`).

## Dashboard Highlights

- **Standalone App Mode**: Opens in a dedicated app window without browser tabs or address bar.
- **Concurrent Multi-Account Control**: Switch accounts from the always-visible top status bar; settings, last-used preset, stats, and logs stay isolated per account.
- **Visual Preset Editor & Macro Recorder**: Build rotations with dropdowns or record 1 manual battle live (`Rekam Rotasi`).
- **Graceful Stop**: Clicking **Stop** once finishes the active battle through the result screen before exiting cleanly.
- **Auto-Potion in Smart Full Auto**: Automatically casts free heal skills first, then uses Blue/Green Potions if HP drops critically low (skips Zombified/Strong Armed, never touches Full Elixir).
- **Sound & Desktop Alerts**: Built-in WebAudio alarms and desktop notifications for CAPTCHA, Gold Bar drops, and run completion.
