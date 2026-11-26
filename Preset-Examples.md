# Ready-to-Use Preset Examples

> **Language / Bahasa:** **English** | [Bahasa Indonesia](Preset-Examples-ID)

Copy any example below into **Editor Preset -> Mode JSON** (or save as a `.json` file in `templates/`), then update `questUrl` and `accountId` to match your setup.

---

## Example 1: 1-Turn Burst (Meat / NM90 / NM95)
Fast 1-turn clear (Quick Summon -> Skills -> Attack -> Reload -> Result):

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

## Example 2: 2-3 Turn Manual Rotation (Per Turn + Targeted Skill + Guard)
Step-by-step manual rotation across 3 turns with targeted ally buff and Guard:

```json
{
  "name": "Manual 3-Turn Rotation",
  "description": "T1: C4S1 + Summon 2 + Attack | T2: C2S1 on MC + Guard + Attack | T3: Quick Call + Attack",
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
    { "code": "reload", "name": "T1: F5 to Turn 2" },

    { "code": "skill", "name": "T2: C2S1 target MC", "character": 2, "skill": 1, "targetCharacter": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "guard", "name": "T2: Guard All" },
    { "code": "attack", "name": "T2: Attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload", "name": "T2: F5 to Turn 3" },

    { "code": "quick_call", "name": "T3: Quick Summon", "waitForNetwork": "summon_result.json" },
    { "code": "attack", "name": "T3: Attack", "waitForNetwork": "normal_attack_result.json" },
    { "code": "reload", "name": "T3: F5 finish" },
    { "code": "confirm_result" }
  ]
}
```

---

## Example 3: Manual Opening then Full Auto + Refresh (NM150 / NM200)
Runs Turn 1 setup (e.g. Nier/Death swap), then hands over the rest of the fight to in-game Full Auto with automatic F5 after every attack:

```json
{
  "name": "GW NM150 - T1 Setup + FA Refresh",
  "description": "C4S1 -> Death (Slot 2) -> Full Auto with auto F5 after each attack",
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

## Example 4: Smart Full Auto + Auto Green/Blue Potion
Reads ready skills automatically, invokes Turn 1 Quick Summon, drinks Blue/Green Potions when HP drops below threshold, and reloads each turn:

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

## Example 5: Raid Finder / Gold Bar Farm with Target Honors
Joins raids from Finder (`#quest/assist`), bursts until Blue Chest target honors are reached, then exits for the next raid:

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

## Example 6: Multi-Wave Quest (2 Waves)
Useful for Shiny Slime Search or 2-3 wave quests using `wait_wave`:

```json
{
  "name": "Fast 2-Wave Slime",
  "mode": "combat",
  "questUrl": "https://game.granbluefantasy.jp/#quest/supporter/400181/4",
  "isSolo": true,
  "waves": 2,
  "supporterPriority": ["Kaguya", "Nobiyo"],
  "autoElixir": true,
  "speedProfile": "fast",
  "steps": [
    { "code": "skill", "name": "Wave 1: MC S1 Nuke", "character": 1, "skill": 1, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "wait_wave", "wave": 2 },
    { "code": "skill", "name": "Wave 2: MC S2 Nuke", "character": 1, "skill": 2, "ensureCast": true, "waitForNetwork": "ability_result.json" },
    { "code": "confirm_result" }
  ]
}
```
