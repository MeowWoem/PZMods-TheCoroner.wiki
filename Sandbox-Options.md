# Sandbox Options

All options are on a dedicated **The Coroner** page of the sandbox settings. In multiplayer, they are set by the server.

| Option | Default | Range | Effect |
|---|---|---|---|
| **First Aid XP multiplier (global)** | 1 | 0–10 | Multiplies all First Aid XP given by the mod |
| **Autopsy XP multiplier** | 1 | 0–10 | Incision, skin, ribs, chest plate, organs (× global) |
| **Time of death XP multiplier** | 1 | 0–10 | Correct time of death estimates (× global) |
| **Cause of death XP multiplier** | 1 | 0–10 | Correct cause of death conclusions (× global) |
| **Hand tremor multiplier** | 1 | 0–3 | How much the hands shake during the autopsy. 0 = perfectly steady |
| **Beta blockers: tremor reduction (%)** | 50 | 0–100 | 100 = perfectly steady hands, 0 = no effect |
| **Beta blockers: duration (in-game hours)** | 4 | 0.5–24 | How long one dose lasts. A new dose restarts the timer |
| **Time of death: maximum range width** | 6 | 2–30 | The upper bound can be at most this many times the lower bound. Lower = harder |
| **Organs are edible** | on | | Off: no Eat option and no stew / soup / stir fry. Fishing, chum and crafting still work. **Restart the game or server** after changing it on a running save |
| **Infected organs transmit the infection** | on | | Off: infected organs are as safe as the others. Organs already harvested keep their state |
| **Morgue drawers: corpse chance (%)** | 10 | 0–100 | Chance for each drawer to hold a body the first time it is loaded |
| **Morgue drawers: infected corpse chance (%)** | 50 | 0–100 | Chance for such a body to be infected |

Internal names (for `SandboxVars` / server files): `TheCoroner.XpMultiplier`, `AutopsyXpMultiplier`, `TimeOfDeathXpMultiplier`, `CauseOfDeathXpMultiplier`, `TremorMultiplier`, `BetaBlockerTremorReduction`, `BetaBlockerDuration`, `TimeOfDeathMaxRatio`, `OrgansEdible`, `OrgansInfectious`, `MorgueCorpseChance`, `MorgueCorpseInfectedChance`.

Example in `<server>_SandboxVars.lua`:
```lua
TheCoroner = {
    XpMultiplier = 1.0,
    AutopsyXpMultiplier = 1.0,
    TimeOfDeathXpMultiplier = 1.0,
    CauseOfDeathXpMultiplier = 1.0,
    TremorMultiplier = 1.0,
    BetaBlockerTremorReduction = 50,
    BetaBlockerDuration = 4.0,
    TimeOfDeathMaxRatio = 6.0,
    OrgansEdible = true,
    OrgansInfectious = true,
    MorgueCorpseChance = 10,
    MorgueCorpseInfectedChance = 50,
},
```
