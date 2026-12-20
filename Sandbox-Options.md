# Sandbox Options

All options are on a dedicated **The Coroner** page of the sandbox settings. In multiplayer, they are set by the server.

| Option | Default | Range | Effect |
|---|---|---|---|
| **First Aid XP multiplier (global)** | 1 | 0–10 | Multiplies all First Aid XP given by the mod |
| **Autopsy XP multiplier** | 1 | 0–10 | Incision, skin, ribs, chest plate, organs, cranial autopsy (× global) |
| **Time of death XP multiplier** | 1 | 0–10 | Correct time of death estimates (× global) |
| **Cause of death XP multiplier** | 1 | 0–10 | Correct cause of death conclusions (× global) |
| **Blood analysis XP multiplier** (1.1.0) | 1 | 0–10 | Blood smears, microscope conclusions and blood group cards (× global) |
| **XP: reduction per First Aid level (%)** | 10 | 0–25 | Above the level below, each First Aid level reduces the mod's XP by this percentage (never below 20 %). 0 = no reduction. See [First Aid Training](First-Aid-Training#diminishing-returns) |
| **XP: reduction starts after level** | 3 | 0–10 | Full XP up to this First Aid level |
| **Hand tremor multiplier** | 1 | 0–3 | How much the hands shake during the autopsy. 0 = perfectly steady |
| **Beta blockers: tremor reduction (%)** | 50 | 0–100 | 100 = perfectly steady hands, 0 = no effect |
| **Beta blockers: duration (in-game hours)** | 4 | 0.5–24 | How long one dose lasts. A new dose restarts the timer |
| **Time of death: maximum range width** | 6 | 2–30 | The upper bound can be at most this many times the lower bound. Lower = harder |
| **Organs are edible** | on | | Off: no Eat option and no stew / soup / stir fry. Fishing, chum and crafting still work. **Restart the game or server** after changing it on a running save |
| **Infected organs transmit the infection** | on | | Off: infected organs are as safe as the others. Organs already harvested keep their state |
| **Eating human organs: psychological effects** | on | | Stress and unhappiness after eating human flesh. See [Cannibalism](Cannibalism). Ignored when a supported cannibalism mod is active |
| **Eating human organs: strength of the effects** | 1 | 0–3 | Multiplies stress, unhappiness, guilt and cravings. 0 = none |
| **Cannibal trait** | on | | Gained after enough human meals: human flesh comforts, but cravings set in after a day without it |
| **Cannibal trait: meals needed** | 10 | 1–100 | One organ = one meal, a dish counts a fraction per organ. Also sets how fast the character gets used to it |
| **Hide organs added to dishes** | on | | An organ in a stew, soup or stir fry passes for ground beef. Off: the organ shows in the dish name and everyone knows |
| **Suspicious meat: First Aid level** | 7 | 1–11 | From this level, a character notices doubtful meat in a dish. 11 = never |
| **Suspicious meat: Cooking level** | 8 | 1–11 | Same, with Cooking. 11 = never |
| **Zombie Virus Vaccine: block its autopsy** | on | | Only with Zombie Virus Vaccine. Replaces its autopsy with The Coroner's menu. See [Mod Compatibility](Mod-Compatibility#zombie-virus-vaccine) |
| **Morgue drawers: corpse chance (%)** | 10 | 0–100 | Chance for each drawer to hold a body the first time it is loaded |
| **Morgue drawers: infected corpse chance (%)** | 50 | 0–100 | Chance for such a body to be infected |
| **Blood samples from living players** (1.1.0) | on | | Players can test their own blood, or that of a consenting player. Off: corpses only. See [Blood Analysis](Blood-Analysis#1-drawing-blood) |
| **Side effects of blood draws** (1.1.0) | on | | A living person may feel unwell or faint after a blood draw, and more than 3 tubes in 24 hours causes weakness. See [Blood Analysis](Blood-Analysis#feeling-unwell) |

Internal names (for `SandboxVars` / server files): `TheCoroner.XpMultiplier`, `AutopsyXpMultiplier`, `TimeOfDeathXpMultiplier`, `CauseOfDeathXpMultiplier`, `BloodXpMultiplier`, `XpDiminishingPerLevel`, `XpDiminishingStartLevel`, `TremorMultiplier`, `BetaBlockerTremorReduction`, `BetaBlockerDuration`, `TimeOfDeathMaxRatio`, `OrgansEdible`, `OrgansInfectious`, `CannibalismEffects`, `CannibalismStrength`, `CannibalTrait`, `CannibalTraitMeals`, `HideOrgansInDishes`, `SuspicionFirstAid`, `SuspicionCooking`, `BlockZVVAutopsy`, `MorgueCorpseChance`, `MorgueCorpseInfectedChance`, `LivingBloodTest`, `BloodDrawEffects`.

Example in `<server>_SandboxVars.lua`:
```lua
TheCoroner = {
    XpMultiplier = 1.0,
    AutopsyXpMultiplier = 1.0,
    TimeOfDeathXpMultiplier = 1.0,
    CauseOfDeathXpMultiplier = 1.0,
    BloodXpMultiplier = 1.0,
    XpDiminishingPerLevel = 10,
    XpDiminishingStartLevel = 3,
    TremorMultiplier = 1.0,
    BetaBlockerTremorReduction = 50,
    BetaBlockerDuration = 4.0,
    TimeOfDeathMaxRatio = 6.0,
    OrgansEdible = true,
    OrgansInfectious = true,
    CannibalismEffects = true,
    CannibalismStrength = 1.0,
    CannibalTrait = true,
    CannibalTraitMeals = 10,
    HideOrgansInDishes = true,
    SuspicionFirstAid = 7,
    SuspicionCooking = 8,
    BlockZVVAutopsy = true,
    MorgueCorpseChance = 10,
    MorgueCorpseInfectedChance = 50,
    LivingBloodTest = true,
    BloodDrawEffects = true,
},
```
