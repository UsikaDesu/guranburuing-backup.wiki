# Contoh Preset Siap Pakai

> **Language / Bahasa:** [English](Preset-Examples) | **Bahasa Indonesia**

Salin contoh di bawah ke **Editor Preset -> Mode JSON** (atau simpan sebagai file `.json` di folder `templates/`), lalu sesuaikan `questUrl` dan `accountId` dengan akunmu.

---

## Contoh 1: 1-Turn Burst (Meat / NM90 / NM95)
Cocok untuk clear 1 turn super cepat (Quick Summon -> Skill -> Attack -> Reload -> Result):

```json
{
  "name": "GW NM90 - 1T Burst",
  "description": "Quick Call -> C1S1 -> C2S1 -> Attack -> F5 -> Result",
  "accountId": "acc1",
  "mode": "combat",
  "questUrl": "https://game.granbluefantasy.jp/#quest/supporter/980671/1/0/10116",
  "isSolo": true,
  "chargeAttack": "off",
  "supporterPriority": ["Hades", "Celeste"],
  "autoElixir": true,
  "speedProfile": "fast",
  "steps": [
    { "code": "quick_call", "waitForNetwork": "summon_result.json" },
    { "code": "skill", "character": 1, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "skill", "character": 2, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload" },
    { "code": "confirm_result" }
  ]
}
```

---

## Contoh 2: Rotasi Manual 2-3 Turn (Per Turn + Target Skill + Guard)
Contoh rotasi manual bertahap dari Turn 1 ke Turn 2 (pakai skill target teman & Guard) lalu Turn 3:

```json
{
  "name": "Rotasi Manual 3 Turn",
  "description": "T1: C4S1 + Summon 2 + Attack | T2: C2S1 ke MC + Guard + Attack | T3: Quick Call + Attack",
  "accountId": "acc2",
  "mode": "combat",
  "questUrl": "https://game.granbluefantasy.jp/#quest/supporter/980701/1/0/10116",
  "isSolo": true,
  "chargeAttack": "on",
  "supporterPriority": ["Hades"],
  "autoElixir": true,
  "speedProfile": "fast",
  "steps": [
    { "code": "skill", "name": "T1: C4S1", "character": 4, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "summon", "name": "T1: Summon Slot 2", "slot": 2, "ensureCast": true, "waitForNetwork": "summon_result.json" },
    { "code": "attack", "name": "T1: Attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload", "name": "T1: F5 ke Turn 2" },

    { "code": "skill", "name": "T2: C2S1 target MC", "character": 2, "skill": 1, "targetCharacter": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "guard", "name": "T2: Guard All" },
    { "code": "attack", "name": "T2: Attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload", "name": "T2: F5 ke Turn 3" },

    { "code": "quick_call", "name": "T3: Quick Summon", "waitForNetwork": "summon_result.json" },
    { "code": "attack", "name": "T3: Attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload", "name": "T3: F5 selesai" },
    { "code": "confirm_result" }
  ]
}
```

---

## Contoh 3: Opening Manual lalu Full Auto + Refresh (NM150 / NM200)
Menekan setup penting di Turn 1 (misal Nier/Death swap), lalu menyerahkan sisa battle ke Full Auto bawaan game yang otomatis F5 tiap selesai Attack:

```json
{
  "name": "GW NM150 - Setup T1 + FA Refresh",
  "description": "C4S1 -> Death (Slot 2) -> Full Auto dengan F5 otomatis tiap attack",
  "accountId": "acc2",
  "mode": "combat",
  "questUrl": "https://game.granbluefantasy.jp/#quest/supporter/980701/1/0/10116",
  "isSolo": true,
  "supporterPriority": [],
  "autoElixir": true,
  "speedProfile": "fast",
  "steps": [
    { "code": "skill", "character": 4, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "summon", "slot": 2, "ensureCast": true, "waitForNetwork": "summon_result.json" },
    {
      "code": "auto",
      "mode": "full",
      "reloadAfterAttack": true,
      "delayAfterMs": 400,
      "timeoutMs": 600000
    },
    { "code": "confirm_result" }
  ]
}
```

---

## Contoh 4: Smart Full Auto + Auto Green/Blue Potion
Tidak perlu menyusun urutan skill manual; bot membaca skill yang siap pakai, menekan Quick Summon T1, otomatis minum Blue/Green Potion jika HP kritis, dan F5 tiap turn:

```json
{
  "name": "GW NM90 - Smart FA + Auto Potion",
  "accountId": "acc1",
  "mode": "combat",
  "questUrl": "https://game.granbluefantasy.jp/#quest/supporter/980671/1/0/10116",
  "isSolo": true,
  "supporterPriority": [],
  "autoElixir": true,
  "speedProfile": "fast",
  "steps": [
    {
      "code": "smart_full_auto",
      "tacticalSkillsMode": "smart",
      "quickSummon": true,
      "autoPotion": true,
      "bluePotionHpThreshold": 0.5,
      "greenPotionHpThreshold": 0.45,
      "delayAfterMs": 350,
      "maxLoops": 25
    },
    { "code": "confirm_result" }
  ]
}
```

---

## Contoh 5: Raid Finder / Gold Bar Farm dengan Target Honors
Masuk raid lewat Finder (`#quest/assist`), burst sampai mencapai target honors Blue Chest, lalu langsung keluar cari raid berikutnya:

```json
{
  "name": "PBHL Blue Chest Burst",
  "mode": "assist",
  "questUrl": "https://game.granbluefantasy.jp/#quest/assist",
  "raidSlot": 4,
  "targetScore": 1500000,
  "supporterPriority": ["Hades", "Bahamut"],
  "autoElixir": false,
  "autoBerry": true,
  "speedProfile": "fast",
  "steps": [
    { "code": "quick_call", "waitForNetwork": "summon_result.json" },
    { "code": "reload" },
    { "code": "skill", "character": 4, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "skill", "character": 3, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload" },
    {
      "code": "repeat",
      "repeatCount": 4,
      "subSteps": [
        { "code": "exit_if_score", "targetScore": 1500000 },
        { "code": "attack", "optional": true, "waitForNetwork": "normal_attack_result.json" },
        { "code": "reload" }
      ]
    },
    { "code": "confirm_result" }
  ]
}
```

---

## Contoh 6: Quest Multi-Wave (2 Wave)
Misalnya untuk Shiny Slime Search atau quest 2-3 wave menggunakan `wait_wave`:

```json
{
  "name": "Slime 2 Wave Cepat",
  "mode": "combat",
  "questUrl": "https://game.granbluefantasy.jp/#quest/supporter/400181/4",
  "isSolo": true,
  "waves": 2,
  "supporterPriority": ["Kaguya", "Nobiyo"],
  "autoElixir": true,
  "speedProfile": "fast",
  "steps": [
    { "code": "skill", "name": "Wave 1: Nuke MC S1", "character": 1, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "wait_wave", "wave": 2 },
    { "code": "skill", "name": "Wave 2: Nuke MC S2", "character": 1, "skill": 2, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "confirm_result" }
  ]
}
```
