# Autopsy Mini-Game

**Coroner → Perform an autopsy** on a body lying on a [[table|Autopsy-Table]].

This page covers the **torso**. For the head, see [[Cranial Autopsy|Cranial-Autopsy]].

## Requirements
- **Light** nearby (lamp or lit flashlight).
- The **torso must be undressed**: the tooltip lists what the body is still wearing.
- A **scalpel**, or failing that another [incision blade](#incision-blades) (straight razor, sharp knife, machete). The organ attachments always need a scalpel.
- **Forceps**: needle holder, forged forceps or tweezers.
- A **rib tool** (see [Ribs](#3-ribs)).
- Only **one player at a time** per body in multiplayer.

The autopsy can be **stopped at any time** (Stop button) and resumed later, by you or someone else. Each removed organ is **saved immediately**.

## Hand tremor
Your hands shake during the incision, the rib cut and the organ attachments. The tremor depends on:
- your **First Aid** level (the higher, the steadier);
- your **moodles**: panic, drunkenness, tiredness, pain and exhaustion all make it worse;
- your **profession**: doctors and nurses get steadier hands;
- the **blade** used for the incision (see [Incision blades](#incision-blades));
- **beta blockers** (see below);
- the sandbox **tremor multiplier**.

The label shows *Steady hand*, *Shaky hand* or *Very shaky hand*. When your hand slips, you can **cut yourself**: a real wound on your character.

### Beta blockers
The vanilla **Beta Blockers** pills steady your hands: by default **−50 % tremor for 4 in-game hours** (both adjustable in the [[sandbox options|Sandbox-Options]]). A new dose restarts the timer. The pill bottle's tooltip shows the effect and the time left, and the tremor label shows *(beta blockers)* while they are active.

## The steps

### 1. Y incision (scalpel or another blade)
Click the **green dot**, hold and **follow the dotted line**. Three cuts: left shoulder to sternum, right shoulder to sternum, then down to the lower abdomen.
- Accuracy is measured all along the cut.
- Going off the line or slipping can cut your hand.
- XP depends on accuracy and on the blade.

#### Incision blades
No scalpel? The incision can be done with a cruder blade. When you carry several, the best group is used, and within a group the sharpest blade.

| Blade | Examples | Hand tremor | Path width | Risks | XP |
|---|---|---|---|---|---|
| **Scalpel** | Scalpel | normal | normal | none | ×1 |
| **Fine blade** | Straight Razor, Paring Knife, Fillet Knife, Pocket Knife, Steak Knife, Butterfly Knife, Sushi Knife... | +10 % | −5 % | skin tears a little more easily | ×0.75 |
| **Knife** | Kitchen Knife, Hunting Knife, any sharp knife, stone knives, shivs | +25 % | −15 % | ragged edges; a slip can **nick an organ** (30 %) or **cut your hand deeply** (15 %) | ×0.5 |
| **Machete** | Machete, Crude Machete | +40 % | −25 % | very ragged edges; organ nick 50 %, deep cut 35 % | ×0.5 |

- **Ragged edges**: the skin tears more easily at the next step (opening the skin with forceps).
- **Nicked organs**: a slip low on the vertical cut can nick the **stomach**, **intestines** or **bladder**. The damage stays on the organ when you remove it.
- **Deep cut**: instead of a small cut, your hand gets a deep wound.
- **Wear**: every blade except the scalpel loses condition during the incision.
- **Dull blades** (the scalpel too) make everything worse: more tremor, narrower path, higher risks. Stone and flint blades count as *crude*, like a half-dull blade.
- **Butchering** reduces all these penalties (by half at level 10), but not the XP penalty.
- **Not accepted**: swords and katanas (too long for a controlled cut), scissors, disposable razors, ice picks, butter knives.

Modded blades tagged as sharp knives are usually accepted automatically. Other mods can declare their own blades (see [For modders](Mod-Compatibility#for-modders)).

### 2. Opening the skin (forceps)
Grip the **edge of the incision** with the forceps and **pull gently outward**, one side then the other.
- Pulling **too fast tears the skin** (counted in the report).
- The forceps can lose the flap: grab it again.

### 3. Ribs
**12 markers** (6 per side). The tool used depends on what you carry, in this order of priority:

| Tool | How to use | Notes |
|---|---|---|
| **[Oscillating bone saw](Items#oscillating-bone-saw)** | Click a marker and **hold the saw in place** (0.3 s) | Best tool. Needs a charged battery (one charge per rib). More forgiving, **×1.5 XP** |
| **[Bone saw](Items#bone-saw)** | Click a marker and **saw up and down** | Short strokes, more forgiving, only 10 % chance to cut yourself when slipping, **×1.5 XP** |
| **Bolt cutters** | Click a marker and **hold** | Hold time: 1.5 s, shorter with high Strength (min 0.5 s). Can slip off the rib |
| **Any saw** (saw, small saw, hacksaw, crude saw) | Click a marker and **saw up and down** | Long strokes, 35 % chance to cut yourself when slipping |

When the oscillating saw runs out of battery, the next tool in your inventory takes over.

### 4. Chest plate (hands)
**Grab the chest plate and lift it out** of the body. You get a [[Chest plate|Items#chest-plate]] item.

### 5. Organs (scalpel, then hands)
11 organs, **in a fixed order** (the one in front must come out first):

| # | Organ | # | Organ |
|---|---|---|---|
| 1 | Heart | 7 | Pancreas |
| 2 | Left lung | 8 | Right kidney |
| 3 | Right lung | 9 | Left kidney |
| 4 | Liver | 10 | Spleen |
| 5 | Stomach | 11 | Bladder |
| 6 | Intestines | | |

For each organ:
1. **Cut the attachments** with the scalpel: start at the green marker and follow the dots. The organ tooltip shows *Still attached (n)* or *Ready to be removed*.
2. **Grab the organ and gently lift it out**.

Cutting next to an attachment, or pulling too fast, **damages the organ** (*Damaged (n)*). Damage stays on the organ item and matters for some [[recipes|Crafting-Recipes]].

#### Bullets
Bullets that hit the torso or pelvis may still be inside the body (about 60 % of them). They end up in the organs: when you remove an organ that holds one, you get a **[[Spent Bullet|Items#spent-bullet]]** (caliber in the tooltip). Bullets to the head are recovered with the [[cranial autopsy|Cranial-Autopsy]] (1.1.0).

With [Wounds Overhaul](Mod-Compatibility#wounds-overhaul), bullets already taken out with its *Take out a bullet* practice are not found again during the autopsy, and the other way around.

## Autopsy report
At the end, a report grades your work (for information only, no reward):
- incision accuracy,
- skin tears,
- organ damage,
- hand cuts,
- incision edges (with a cruder blade),
- organs nicked by the incision,
- **score out of 100**: *Exemplary work*, *Good work*, *Acceptable work*, *Sloppy work* or *Butchery*.

## XP
See [[First Aid Training|First-Aid-Training]].
