# Cranial Autopsy

> **New in 1.1.0.**

**Coroner → Perform a cranial autopsy**, on a body lying on a [[table|Autopsy-Table]]. Open the skull, remove the brain, and recover the bullets lodged in the head.

It is **independent from the [[torso autopsy|Autopsy-Mini-Game]]**: do either one first, or only one of them.

## Requirements
- **Light** nearby (lamp or lit flashlight).
- The **head must be uncovered**: hats, hoods, full masks and wigs have to come off. Glasses don't matter, and neither do the clothes on the torso.
- The **head must be shaved** (see below). A beard doesn't matter.
- A **scalpel**, or another [incision blade](Autopsy-Mini-Game#incision-blades) for the first cut. The membrane and the brain always need a scalpel.
- **Forceps**: needle holder, forged forceps or tweezers.
- A **saw**: oscillating bone saw, bone saw or any other saw. **Bolt cutters don't work** on a skull.
- Only **one player at a time** per body in multiplayer.

You only need the tool for the current step to start or resume. Like the torso autopsy, it can be **stopped at any time** and resumed later.

## Shaving the head
**Coroner → Shave the head** appears when the body has hair. On a body lying on the floor, it only shows if you carry a suitable tool.

| Tool | Speed | Notes |
|---|---|---|
| **Electric sheep shears** (charged) | fast | Used first. Takes a little battery charge |
| **Razor** (any razor, straight razor included) | twice as slow | |

Scissors and manual sheep shears don't work. Shaving gives no item and no XP.

With **Wigs And Fake Beards**, use that mod's own hair collection option instead: see [Mod Compatibility](Mod-Compatibility#wigs-and-fake-beards).

## The steps
You look at the top of the head: **face at the top, nape at the bottom**. [Hand tremor](Autopsy-Mini-Game#hand-tremor) and [beta blockers](Autopsy-Mini-Game#beta-blockers) work as in the torso autopsy.

### 1. Scalp incision (scalpel or another blade)
Follow the dotted line **from one ear to the other**, in two cuts that meet at the top of the head. Cruder blades have the same [penalties](Autopsy-Mini-Game#incision-blades) as on the torso: more tremor, narrower path, ragged edges, less XP.

### 2. Folding the scalp (forceps)
Pull **one flap toward the face, the other toward the nape**. Too fast, and the skin tears.

### 3. Sawing the skull
The cut goes all around the skull, in **12 sections**.

| Tool | How to use | Risks |
|---|---|---|
| **Oscillating bone saw** | Hold and **follow the line** without stopping | Stay still and the **Blade depth** gauge fills up: after about 2 seconds, the blade reaches the brain. Too fast and it slips off the line. One battery charge per section |
| **Bone saw or any other saw** | Click a marker and **saw back and forth along the line** | Each slip has a 20 % chance to damage the brain, and can cut your hand (10 % with a bone saw, 35 % with the others) |

### 4. Skull cap (hands)
**Grab the skull cap and pull hard.** It resists at first, then comes loose. You get a [[Skull cap|Items#skull-cap]].

### 5. Dura mater (scalpel)
**Four cuts, from the edges to the centre**, to open the membrane around the brain.

### 6. Brain (scalpel, then hands)
Cut the **five attachments** (nerves and brain stem), then **grab the brain and gently lift it out**. You get a [[Brain|Items#organs]].

Cutting next to an attachment or pulling too fast damages the brain. The damage stays on the item.

## Bullets in the head
A bullet that hit the head has about a **60 % chance** of still being inside. Removing the brain gives you the **[[Spent Bullet|Items#spent-bullet]]**, with its caliber in the tooltip.

## Report
At the end, a report grades your work, for information only: incision accuracy, skin tears, brain damage, hand cuts and a score out of 100.

## XP

| Step | Base XP |
|---|---|
| Scalp incision (complete) | 5 to 25, depending on accuracy (less with a cruder blade) |
| Folding the scalp | 4 |
| Each section of the skull (12) | 1.5 (×1.5 with a bone saw or oscillating bone saw) |
| Skull cap | 2 |
| Dura mater | 2 |
| Brain | 6 |

Uses the **autopsy** multiplier of the [[sandbox options|Sandbox-Options]]. See [[First Aid Training|First-Aid-Training]].

## With Zombie Virus Vaccine
There is only one brain per body. If the brain or the skull was already taken with **Collect a Body Part**, the cranial autopsy isn't available. If you removed the brain here, the skull collected afterwards is empty. See [[Mod Compatibility|Mod-Compatibility#zombie-virus-vaccine]].
