# Panduan Preset & Referensi Aksi

> **Language / Bahasa:** [English](Preset-Guide) | **Bahasa Indonesia**

## 1. 3 Cara Membuat Preset

### Cara A: Rekam Rotasi Otomatis (Paling Mudah)
Cocok jika kamu ingin langsung memainkan 1 battle manual dan mengubahnya menjadi preset otomatis:
1. Pilih akun di bilah atas dashboard, pastikan Chrome bot akun tersebut sedang terbuka (atau klik **Buka GBF (Headless)** lalu nyalakan **Live Preview**).
2. Di tab **Workflow**, klik tombol **Rekam Rotasi**.
3. Buka halaman **Supporter** quest yang ingin direkam (supaya `questUrl` dan pilihan Supporter otomatis tercatat), lalu mainkan 1 battle secara manual:
   - Klik Skill (termasuk skill yang memilih target teman), Summon slot 1-6, Quick Summon, Guard, Ougi ON/OFF, Potion, Attack, maupun tekan **F5** untuk reload.
   - Jika kamu menyalakan **Full Auto** lalu menekan **F5** setelah Attack, perekam otomatis mencatatnya sebagai `Full Auto + Refresh F5`.
4. Setiap klik muncul langsung di kartu **Rekam Rotasi** dan otomatis dikelompokkan menjadi **Turn 1**, **Turn 2**, **Turn 3**, hingga **Result Screen**.
5. Klik **Selesai & Buka Editor** -> cek/rapikan di **Editor Visual** -> beri nama file preset -> klik **Validasi dan Simpan**.

> Saat dijalankan ulang nanti, preset hasil rekaman tetap dijalankan lewat **Universal Workflow Engine + Human Motor** (klik Gaussian acak, kursor Bézier, delay Log-Normal, dan deteksi CAPTCHA), bukan macro klik piksel statis.

### Cara B: Editor Preset Visual (Tanpa Ngetik JSON)
1. Di tab **Workflow**, klik **Buat Baru** (untuk preset baru) atau pilih preset yang ada lalu klik **Edit Preset**.
2. Isi pengaturan dasar: Nama, Pemilik Akun, URL Quest, Supporter, Ougi, Speed Profile.
3. Susun urutan step memakai tombol tambah cepat (`+ Skill`, `+ Summon`, `+ Attack`, `+ Reload F5`, `+ Full Auto Refresh`, `+ Smart Full Auto`, `+ Guard`, `+ Potion`, `+ Confirm Result`).
4. Atur urutan dengan tombol **Naik**, **Turun**, atau **Hapus**, lalu klik **Validasi dan Simpan**.
5. Kamu juga bisa berpindah ke tab **Mode JSON** kapan saja untuk melihat atau mengedit kode JSON mentahnya.

### Cara C: Edit File JSON Langsung
Semua preset berada di folder `templates/` dengan ekstensi `.json` (nama file hanya huruf kecil, angka, `-`, atau `_`). Setelah mengedit manual, validasi seluruh template dengan perintah:

```powershell
bun run workflow:validate
```

---

## 2. Cara Mendapatkan URL Quest yang Benar

- **Quest Solo / Guild War / Event / Trial**:
  1. Masuk ke halaman **Select a Support Summon** di GBF (tepat sebelum masuk battle).
  2. Salin alamat URL dari address bar browser, contohnya:
     `https://game.granbluefantasy.jp/#quest/supporter/980701/1/0/10116`
  3. Tempel ke field `questUrl`.
- **Raid Finder (Join Raid Orang Lain / Gold Bar Farm)**:
  - Gunakan URL: `https://game.granbluefantasy.jp/#quest/assist`
  - Lalu tambahkan `raidSlot` (`1`, `2`, `3`, atau `4` sesuai posisi slot filter di Finder tab).

---

## 3. Referensi Field Utama Preset (Header)

| Field | Tipe | Wajib? | Keterangan |
| :--- | :--- | :--- | :--- |
| `name` | string | Ya | Nama tampilan preset di dashboard dan log |
| `description` | string | Tidak | Catatan singkat rotasi agar mudah diingat |
| `accountId` | string | Tidak | Membatasi preset hanya untuk akun tertentu (misal `"acc1"` atau `"acc2"`). Kosongkan agar bisa dipakai semua akun |
| `mode` | `"combat"` \| `"assist"` \| `"routine"` | Tidak | Default `"combat"`. Gunakan `"assist"` untuk Raid Finder |
| `questUrl` | string | Ya | URL Supporter quest atau `#quest/assist` |
| `isSolo` | boolean | Tidak | `true` untuk quest solo/GW/Arcarum agar tidak menunggu honor guard multi-raid |
| `supporterPriority` | string[] | Tidak | Daftar urutan summon yang dicari, misal `["Hades", "Bahamut"]`. Kosong `[]` berarti ambil supporter teratas yang tersedia |
| `chargeAttack` | `"on"` \| `"off"` | Tidak | Mengatur tombol Ougi otomatis di awal battle (`"on"` = Auto Ougi, `"off"` = Hold Ougi) |
| `speedProfile` | `"stealth"` \| `"fast"` \| `"turbo"` | Tidak | Profil kecepatan default untuk preset ini |
| `autoElixir` | boolean | Tidak | Default `true`. Otomatis minum Half-Elixir saat AP kurang |
| `autoBerry` | boolean | Tidak | Default `true`. Otomatis minum Soul Berry saat EP kurang (untuk raid) |
| `humanMotor` | boolean | Tidak | Default `true`. Mengaktifkan gerakan mouse Bézier, acakan klik Gaussian, dan delay Log-Normal |
| `stopOnCaptcha` | boolean | Tidak | Default `true`. Langsung berhenti dan kirim alarm jika layar CAPTCHA terdeteksi |
| `raidSlot` | number (1-4) | Tidak | Nomor slot filter Raid Finder (khusus `#quest/assist`) |
| `targetScore` | number | Tidak | Target honors minimum (misal `1500000` untuk Blue Chest PBHL) |
| `exitIfHpPct` | number (0-100) | Tidak | Keluar otomatis jika HP boss sudah turun di bawah persentase ini (misal `12` di Seofon HL) |
| `waves` | number | Tidak | Jumlah wave pada quest multi-wave (misal `2` untuk Shiny Slime Search) |
| `defaultRuns` | number | Tidak | Jumlah run default jika dijalankan lewat CLI tanpa argumen |
| `steps` | array | Ya | Daftar urutan aksi battle yang akan dijalankan |

---

## 4. Referensi Lengkap Step Aksi (`steps`)

Setiap item di dalam `"steps": [ ... ]` dijalankan berurutan dari atas ke bawah. Jika boss sudah mati di tengah urutan (misal di Turn 2 dari rencana 3 Turn), engine otomatis berhenti menyerang dan langsung lanjut ke `confirm_result`.

### `skill` (Skill Karakter)
```json
{
  "code": "skill",
  "character": 4,
  "skill": 1,
  "targetCharacter": 1,
  "ensureCast": true,
  "waitForNetwork": "ability_result.json"
}
```
- `character`: posisi karakter frontline (`1` = MC, `2` = karakter 2, `3` = karakter 3, `4` = karakter 4).
- `skill`: urutan skill karakter (`1` sampai `4`).
- `targetCharacter` *(opsional)*: isi `1` sampai `4` jika skill meminta pilih target teman (misal buff single-target ke MC).
- `ensureCast`: `true` agar bot memastikan skill benar-benar terkirim dan melakukan retry jika popup/drawer sempat terlewat.

### `summon` (Summon Slot 1-6)
```json
{
  "code": "summon",
  "slot": 2,
  "ensureCast": true,
  "waitForNetwork": "summon_result.json"
}
```
- `slot`: nomor posisi summon dari kiri ke kanan (`1` sampai `6`, dimana slot `1` adalah main summon, `2-5` sub summon, `6` supporter summon).

### `quick_call` (Quick Summon)
```json
{
  "code": "quick_call",
  "waitForNetwork": "summon_result.json"
}
```

### `attack` & `reload` (Serang + Pindah Turn Cepat)
```json
{
  "code": "attack",
  "waitForNetwork": "normal_attack_result.json"
},
{
  "code": "reload"
}
```
- Kombinasi `attack` diikuti `reload` (F5) memotong animasi serangan dan langsung membawa battle ke Turn berikutnya.
- Jika tidak ingin reload, cukup pakai `wait_turn` setelah `attack`.

### `auto` (Full Auto / Semi Auto Bawaan Game)
```json
{
  "code": "auto",
  "mode": "full",
  "reloadAfterAttack": true,
  "delayAfterMs": 400,
  "timeoutMs": 600000
}
```
- Catatan penting: kode aksi resminya adalah `"auto"` (bukan `"full_auto"`).
- `mode`: `"full"` (Full Auto) atau `"semi"` (Semi Auto).
- `reloadAfterAttack`: jika `true`, bot memantau respons `normal_attack_result.json`, menunggu `delayAfterMs` (misal `400` ms), lalu otomatis F5 reload dan menyalakan Full Auto kembali sampai battle selesai.
- `timeoutMs`: batas waktu tunggu maksimal battle dalam milidetik (`600000` = 10 menit).

### `smart_full_auto` (Smart Full Auto + Auto Potion)
```json
{
  "code": "smart_full_auto",
  "tacticalSkillsMode": "smart",
  "quickSummon": true,
  "autoPotion": true,
  "autoBluePotion": true,
  "autoGreenPotion": true,
  "bluePotionHpThreshold": 0.5,
  "greenPotionHpThreshold": 0.45,
  "healHpThreshold": 0.75,
  "minHealHpThreshold": 0.6,
  "delayAfterMs": 350,
  "maxLoops": 25
}
```
- `tacticalSkillsMode`:
  - `"smart"`: pakai semua skill ready tiap turn dengan prioritas Field -> Debuff -> Buff -> Damage -> Heal.
  - `"turn1_only"`: hanya pakai skill di Turn 1, turn selanjutnya langsung Attack + Reload.
  - `"off"`: tanpa skill (hanya Quick Summon + Attack + Reload).
- `quickSummon`: `true` untuk menekan Quick Summon di Turn 1 jika siap.
- `healHpThreshold` (`0.75`) & `minHealHpThreshold` (`0.60`): batas HP untuk memakai **skill heal hijau gratis** milik karakter.
- `autoPotion`: `true` (default) untuk mengaktifkan heal otomatis memakai **Blue Potion** & **Green Potion** setelah skill heal gratis dicek (tidak pernah memakai Full Elixir, dan otomatis skip jika terkena **Zombified** atau **Strong Armed**):
  - `bluePotionHpThreshold`: default `0.50` (minum Blue Potion jika rata-rata HP frontline < 50% atau minimal 2 ally HP < 55%).
  - `greenPotionHpThreshold`: default `0.45` (minum Green Potion tepat ke karakter dengan HP terendah jika HP < 45%).
- `characters` *(opsional)*: batasi karakter mana yang boleh memakai skill, contoh `[1, 2]` (hanya MC dan karakter 2).

### `guard` (Guard All)
```json
{ "code": "guard" }
```

### `heal` (Minum Potion di Step Tertentu)
```json
{
  "code": "heal",
  "potionType": "blue",
  "optional": true
}
```
- `potionType`: `"green"` (1 karakter, otomatis pilih HP terendah atau atur `"targetCharacter": 1-4`), `"blue"` (semua karakter), atau `"elixir"`.

### `target_enemy` (Ganti Target Musuh)
```json
{ "code": "target_enemy", "enemyIndex": 2 }
```
- `enemyIndex`: `1` (atas), `2` (tengah), atau `3` (bawah).

### `repeat` & `exit_if_score` (Pengulangan & Berhenti di Target Honors)
```json
{
  "code": "repeat",
  "repeatCount": 6,
  "subSteps": [
    { "code": "exit_if_score", "targetScore": 1500000 },
    { "code": "attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload" }
  ]
}
```

### `wait`, `wait_random`, `wait_wave`, `confirm_result`
- `{ "code": "wait", "ms": 800 }`: jeda tetap dalam milidetik.
- `{ "code": "wait_random", "minMs": 500, "maxMs": 1200 }`: jeda acak.
- `{ "code": "wait_wave", "wave": 2 }`: menunggu masuk Wave 2 pada quest multi-wave.
- `{ "code": "confirm_result" }`: konfirmasi layar result, catat honors/drop, lalu tutup 1 siklus loop.

### Parameter Tambahan yang Berlaku di Semua Step
- `"optional": true`: jika step ini gagal (misal skill masih cooldown), run tidak dihentikan dan lanjut ke step berikutnya.
- `"delayAfterMs": 300`: jeda tambahan setelah step selesai.
- `"retries": 2`: jumlah percobaan ulang jika step gagal.

Berikutnya: **[Contoh Preset Siap Pakai](Preset-Examples-ID)**
