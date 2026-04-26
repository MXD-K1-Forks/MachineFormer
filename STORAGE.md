# Storage Design - Machine Mayhem

## Data Requirements

- **Local Storage**: Game progress, unlocked levels, star ratings, upgrades purchased, currency, control settings, game settings
- **No Backend Required**: Single-player game, all data local

## Storage Strategy

### localStorage Keys

```json
// Game save: localStorage key "machine_mayhem_save"
{
  "currentLevel": 3,
  "unlockedLevels": [1, 2, 3],
  "stars": { "1": 3, "2": 2, "3": 1 },
  "currency": 450,
  "weapons": ["rivet_gun", "steam_cannon"],
  "equippedWeapons": ["rivet_gun", "steam_cannon"],
  "weaponUpgrades": { "rivet_gun": 2, "steam_cannon": 1 },
  "armorLevel": 1,
  "mobilityUpgrades": { "doubleJump": true, "dash": false },
  "utilityUpgrades": { "autoRepair": false, "scrapMagnet": true }
}

// Settings: localStorage key "machine_mayhem_settings"
{
  "screenShake": true,
  "quality": "high",
  "controlLayout": "B",
  "keyBindings": { "left": "ArrowLeft", "right": "ArrowRight", "jump": "Space", "shoot": "KeyZ" }
}
```

## Implementation Notes

- Auto-save at checkpoints and level completion
- Save settings immediately on change
- Load save on game start, create default if none exists