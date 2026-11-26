# Preset Guide & Action Reference

> **Language / Bahasa:** **English** | [Bahasa Indonesia](Preset-Guide-ID)

## 1. 3 Ways to Create Presets

### Method A: Macro Recorder (Easiest)
Ideal if you want to play 1 battle manually and convert it into an automated preset:
1. Select an account in the top bar and make sure that account's bot Chrome is open (or click **Buka GBF (Headless)** and enable **Live Preview**).
2. In the **Workflow** tab, click **Rekam Rotasi** (Record Rotation).
3. Open the quest **Supporter** page so `questUrl` and your Supporter choice are captured automatically, then play 1 battle manually:
   - Click Skills (including targeted ally skills), Summon slots 1-6, Quick Summon, Guard, Ougi ON/OFF, Potions, Attack, or press **F5** to reload.
   - If you turn on **Full Auto** and press **F5** after Attack, the recorder automatically upgrades it to `Full Auto + Refresh F5`.
4. Every action appears live in the **Rekam Rotasi** card, grouped into **Turn 1**, **Turn 2**, **Turn 3**, up to the **Result Screen**.
5. Click **Selesai & Buka Editor** -> review in the **Visual Editor** -> enter a file name -> click **Validasi dan Simpan**.

> When executed later, recorded presets still run through the **Universal Workflow Engine + Human Motor** (Gaussian click jitter, Bezier cursor curves, Log-Normal delays, and CAPTCHA detection), not fixed-pixel replay.

### Method B: Visual Preset Editor (No JSON Typing)
1. In the **Workflow** tab, click **Buat Baru** (New) or select an existing preset and click **Edit Preset**.
2. Fill in the header fields: Name, Account Owner, Quest URL, Supporter priority, Ougi, Speed Profile.
3. Build your step sequence with the quick-add buttons (`+ Skill`, `+ Summon`, `+ Attack`, `+ Reload F5`, `+ Full Auto Refresh`, `+ Smart Full Auto`, `+ Guard`, `+ Potion`, `+ Confirm Result`).
4. Reorder or remove steps with **Naik** (Up), **Turun** (Down), or **Hapus** (Delete), then click **Validasi dan Simpan**.
5. Switch to the **Mode JSON** tab anytime to inspect or edit the raw JSON directly.

### Method C: Edit JSON Files Directly
All presets live in `templates/` as `.json` files (filenames may only contain lowercase letters, numbers, `-`, or `_`). After manual edits, validate all templates with:

```powershell
bun run workflow:validate
```

---

## 2. How to Get the Right Quest URL

- **Solo / Guild War / Event / Trial Quests**:
  1. Navigate to the **Select a Support Summon** screen in GBF (right before starting the battle).
  2. Copy the URL from your browser address bar, for example:
     `https://game.granbluefantasy.jp/#quest/supporter/980701/1/0/10116`
  3. Paste it into `questUrl`.
- **Raid Finder (Joining Public Raids / Gold Bar Farming)**:
  - Set `questUrl` to `https://game.granbluefantasy.jp/#quest/assist`.
  - Set `raidSlot` to `1`, `2`, `3`, or `4` matching your Finder filter slot.

---

## 3. Preset Header Field Reference

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `name` | string | Yes | Display name shown in the dashboard and logs |
| `description` | string | No | Short summary of the rotation |
| `accountId` | string | No | Restricts the preset to a specific account (e.g. `"acc1"` or `"acc2"`). Omit to allow all accounts |
| `mode` | `"combat"` \| `"assist"` \| `"routine"` | No | Defaults to `"combat"`. Use `"assist"` for Raid Finder |
| `questUrl` | string | Yes | Supporter quest URL or `#quest/assist` |
| `isSolo` | boolean | No | Set `true` for solo/GW/Arcarum quests to bypass multi-raid honor guard |
| `supporterPriority` | string[] | No | Preferred summon names in order, e.g. `["Hades", "Bahamut"]`. Empty `[]` picks the first available supporter |
| `chargeAttack` | `"on"` \| `"off"` | No | Sets the Ougi toggle at battle start (`"on"` = Auto, `"off"` = Hold) |
| `speedProfile` | `"stealth"` \| `"fast"` \| `"turbo"` | No | Default speed profile for this preset |
| `autoElixir` | boolean | No | Defaults to `true`. Automatically uses Half-Elixirs when AP is low |
| `autoBerry` | boolean | No | Defaults to `true`. Automatically uses Soul Berries when EP is low (raids) |
| `humanMotor` | boolean | No | Defaults to `true`. Enables Bezier mouse movement, Gaussian click jitter, and Log-Normal delays |
| `stopOnCaptcha` | boolean | No | Defaults to `true`. Halts immediately and alerts if a CAPTCHA screen appears |
| `raidSlot` | number (1-4) | No | Finder tab filter slot (for `#quest/assist`) |
| `targetScore` | number | No | Minimum target honors (e.g. `1500000` for PBHL Blue Chest) |
| `exitIfHpPct` | number (0-100) | No | Exits combat early once boss HP drops to or below this percentage (e.g. `12` for Seofon HL) |
| `waves` | number | No | Total waves in multi-wave quests (e.g. `2` for Shiny Slime Search) |
| `defaultRuns` | number | No | Default run count when launched from CLI without a count argument |
| `steps` | array | Yes | Ordered list of combat steps to execute |

---

## 4. Full Step Action Reference (`steps`)

Items inside `"steps": [ ... ]` run sequentially from top to bottom. If the boss dies early (e.g. on Turn 2 of a 3-turn plan), the engine automatically skips remaining combat steps and proceeds to `confirm_result`.

### `skill` (Character Skill)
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
- `character`: frontline character slot (`1` = MC, `2` = char 2, `3` = char 3, `4` = char 4).
- `skill`: skill slot (`1` to `4`).
- `targetCharacter` *(optional)*: set `1` to `4` for single-target ally skills (e.g. targeting MC).
- `ensureCast`: set `true` to verify the skill fired and retry if a drawer or popup blocked it.

### `summon` (Summon Slot 1-6)
```json
{
  "code": "summon",
  "slot": 2,
  "ensureCast": true,
  "waitForNetwork": "summon_result.json"
}
```
- `slot`: summon slot from left to right (`1` to `6`: `1` = main, `2-5` = sub summons, `6` = supporter).

### `quick_call` (Quick Summon)
```json
{
  "code": "quick_call",
  "waitForNetwork": "summon_result.json"
}
```

### `attack` & `reload` (Attack + Fast Turn Advance)
```json
{
  "code": "attack",
  "waitForNetwork": "normal_attack_result.json"
},
{
  "code": "reload"
}
```
- Pairing `attack` with `reload` (F5) cancels attack animations and advances directly to the next turn.
- If you do not want to reload, use `wait_turn` after `attack` instead.

### `auto` (In-Game Full Auto / Semi Auto)
```json
{
  "code": "auto",
  "mode": "full",
  "reloadAfterAttack": true,
  "delayAfterMs": 400,
  "timeoutMs": 600000
}
```
- Important: the canonical action code is `"auto"` (not `"full_auto"`).
- `mode`: `"full"` (Full Auto) or `"semi"` (Semi Auto).
- `reloadAfterAttack`: when `true`, the bot watches for `normal_attack_result.json`, waits `delayAfterMs` (e.g. `400` ms), reloads with F5, and re-enables Full Auto until the battle ends.
- `timeoutMs`: max battle wait in milliseconds (`600000` = 10 minutes).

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
  - `"smart"`: casts ready skills each turn in Field -> Debuff -> Buff -> Damage -> Heal priority.
  - `"turn1_only"`: casts skills on Turn 1 only, then Attack + Reload on later turns.
  - `"off"`: skips skills (Quick Summon + Attack + Reload only).
- `quickSummon`: `true` to trigger Quick Summon on Turn 1 when ready.
- `healHpThreshold` (`0.75`) & `minHealHpThreshold` (`0.60`): HP thresholds for casting free character green heal skills.
- `autoPotion`: defaults to `true` to use **Blue Potion** and **Green Potion** automatically after checking free heal skills (never uses Full Elixir, and automatically skips when **Zombified** or **Strong Armed** is active):
  - `bluePotionHpThreshold`: default `0.50` (uses Blue Potion if average frontline HP < 50% or at least 2 allies are below 55%).
  - `greenPotionHpThreshold`: default `0.45` (uses Green Potion on the lowest-HP ally if below 45%).
- `characters` *(optional)*: restrict skill casting to specific slots, e.g. `[1, 2]`.

### `guard` (Guard All)
```json
{ "code": "guard" }
```

### `heal` (Use Potion at a Specific Step)
```json
{
  "code": "heal",
  "potionType": "blue",
  "optional": true
}
```
- `potionType`: `"green"` (single ally; defaults to lowest HP or specify `"targetCharacter": 1-4`), `"blue"` (all allies), or `"elixir"`.

### `target_enemy` (Switch Enemy Target)
```json
{ "code": "target_enemy", "enemyIndex": 2 }
```
- `enemyIndex`: `1` (top), `2` (middle), or `3` (bottom).

### `repeat` & `exit_if_score` (Loop & Honors Target Exit)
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
- `{ "code": "wait", "ms": 800 }`: fixed wait in milliseconds.
- `{ "code": "wait_random", "minMs": 500, "maxMs": 1200 }`: randomized delay.
- `{ "code": "wait_wave", "wave": 2 }`: waits for Wave 2 in multi-wave quests.
- `{ "code": "confirm_result" }`: confirms the result screen, logs honors/drops, and finishes the loop iteration.

### Common Step Modifiers
- `"optional": true`: if the step fails (e.g. skill on cooldown), continue instead of aborting the run.
- `"delayAfterMs": 300`: extra pause after the step finishes.
- `"retries": 2`: retry count on failure.

Next: **[Ready-to-Use Preset Examples](Preset-Examples)**
