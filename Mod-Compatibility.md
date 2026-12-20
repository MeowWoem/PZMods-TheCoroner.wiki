# Mod Compatibility

Compatibility code is built into The Coroner and only runs when the other mod is enabled. Nothing to install separately.

| Mod | Status |
|---|---|
| [Wounds Overhaul](#wounds-overhaul) | Supported (injuries, causes of death, organs, bullets, blood typing) |
| [TooltipLib](#tooltiplib) | Supported |
| [Wound Expansion](#wound-expansion) | Supported |
| [Casualties Undead](#casualties-undead) | Supported |
| [The Only Cure](#the-only-cure) | Supported |
| [HarvestZ's Cannibalism](#cannibalism-mods) | Supported |
| [Cannibalism in Zombie Apocalypse](#cannibalism-mods) | Supported |
| [Zombie Virus Vaccine](#zombie-virus-vaccine) | First patch |
| [Necroa](#necroa) | Supported |
| [Wigs And Fake Beards](#wigs-and-fake-beards) | Supported (1.1.0) |
| [NPC mods](#npc-mods) (Bandits, Project A-Life...) | Not tested yet |

## Wounds Overhaul
- Its **"Practise on the body"** option is moved into the **Coroner** submenu, so all corpse-related actions are in one place.
- Its injuries on a **dead player** show up in the [external examination](External-Examination) (Wounds tab):

| First Aid | Findings |
|---|---|
| 0 | Open fracture (bone through the skin), third-degree burn, skin graft, sutured wound, tourniquet |
| 3 | Poorly stitched wound, extreme pallor (massive blood loss) |
| 6 | Signs of sepsis, signs of overdose |

- New causes of death: **Blood loss**, **Sepsis** and **Overdose**.
- **Diseased organs**: a liver or kidneys damaged by drugs or alcohol keep their lesions when harvested (*Diseased (n)* in the tooltip from First Aid 3).
- **Bullets**: bullets taken out with its *Take out a bullet* practice are not found again during the autopsy, and bullets recovered during the autopsy can no longer be taken out with its practice.
- **[[Blood typing|Blood-Typing]]**: its Blood Typing Kit can determine a corpse's blood group from the Coroner submenu. A dead player keeps the blood group they had while alive. From 1.1.0, both mods share the same blood group for living players too, and The Coroner has its [own test](Blood-Typing#blood-group-card).
- **Septicemia** shows up in the [[blood analysis|Blood-Analysis]] (1.1.0), on the living and on the dead.

## TooltipLib
The mod's extra tooltip lines (organs, chest plate, spent bullets, beta blockers) are registered as a TooltipLib provider instead of hooking the tooltip directly.

## Wound Expansion
Its wounds, conditions and scars on a **dead player** show up in the [[external examination|External-Examination]] (Wounds tab). The subtler ones need a higher First Aid level:

| First Aid | Findings |
|---|---|
| 0 | Abrasion, small puncture wound, avulsion, frostbite (mild, blistered, severe), bruise, wound infested with maggots, tourniquet, scars (old scar, bite scar, burn scar) |
| 3 | Sprain, dislocated joint, swelling, inflamed wound, necrotic tissue, embedded debris, poorly stitched wound, reopened wound |
| 6 | Signs of concussion, old joint damage, nerve damage, internal bleeding, signs of sepsis |

- New causes of death: **Blood loss** (internal bleeding) and **Sepsis**.
- Zombies and morgue bodies can carry Wound Expansion injuries too.
- Wound Expansion skin marks (scars, sling, compression bandage, iodine, tourniquet) are shown on the 3D body.
- **Septic fever** shows up as septicemia in the [[blood analysis|Blood-Analysis]] (1.1.0).

## Casualties Undead
On a **dead player**:

| First Aid | Findings |
|---|---|
| 0 | Amputations (open, cauterized or healed stump), missing limbs, prostheses, missing eyes, tourniquet, injection marks |
| 3 | Broken ribs, infected wound, necrotic tissue, tourniquet pressure injury, extreme pallor (massive blood loss), signs of hypothermia or heatstroke |
| 6 | Collapsed lung, bleeding inside the skull, signs of concussion, compartment syndrome, signs of organ failure, signs of overdose, signs of sepsis |

- New causes of death: **Blood loss**, **Sepsis**, **Exposure** (cold or heat), **Overdose**, **Organ failure**.
- **Diseased organs**: organs damaged before death (heart, lungs, liver, kidneys, gut) keep their lesions when harvested. The tooltip shows *Diseased (n)* from First Aid 3, and diseased organs are refused by recipes that need a healthy organ (catgut, bladder canteen).
- **Amputated limbs are hidden** on the 3D body of the examination and autopsy windows.
- Its **"Dissect corpse"** option is hidden: the autopsy replaces it.
- Zombies and morgue bodies can show its injuries and causes of death (but never amputations).
- **Sepsis and septic shock** show up in the [[blood analysis|Blood-Analysis]] (1.1.0).

## The Only Cure
On a **dead player**: amputated arms (hand, forearm, upper arm), the **state of the stump** (open, cauterized or healed), **prostheses** and **tourniquets** show up in the examination, and amputated limbs are hidden on the 3D body. Dying with an open stump gives the cause **Blood loss**.

> Casualties Undead and The Only Cure are not compatible with each other (their own choice): use one or the other.

## Cannibalism mods
- **HarvestZ's Cannibalism**: The Coroner's organs count as **human meat** for its insanity system.
- **Cannibalism in Zombie Apocalypse**: **cooked organs ease the cravings** of its cannibals.

With either one active, The Coroner's own [[cannibalism|Cannibalism]] effects and Cannibal trait are turned off: that mod handles the consequences. If both are active, HarvestZ's Cannibalism takes priority.

## Zombie Virus Vaccine
First compatibility patch. Both mods have an "autopsy" on the same corpses, so The Coroner takes over Zombie Virus Vaccine's.

With the sandbox option **Zombie Virus Vaccine: block its autopsy** (on by default):
- Its autopsy options (on the ground and on its morgue table) and its *place corpse on the morgue table* option are **removed**.
- They are replaced by **Coroner → Zombie Virus Vaccine**, on any corpse:
  - **Collect Blood Samples**: same tools (mask, gloves, scalpel, forceps), chances, experience and options as Zombie Virus Vaccine, on the ground or on a table. Only fresh zombie corpses (under 12 hours by default), once per body.
  - **Collect a Body Part**: brain, skull, teeth, large / regular / small bones. **Each once per body, and the body stays**. No more choosing between the brain and the skull: take the skull first and you get it with the brain inside. Requires blood samples first, the body lying **on a table**, a **scalpel** and **any saw**, including the [[bone saw|Items#bone-saw]] and the [[oscillating bone saw|Items#oscillating-bone-saw]].
- Works on **any table**, including the ones already on the map.
- A corpse already on its morgue table can still be removed, and the table cleaned.

The [[cranial autopsy|Cranial-Autopsy]] (1.1.0) shares the same brain: it isn't available once the brain or the skull has been collected, and a brain removed with it leaves an empty skull to collect. It gives The Coroner's own Brain, not the brain item of Zombie Virus Vaccine.

With the option **off**, Zombie Virus Vaccine works exactly as usual and The Coroner adds nothing to its menus.

A message on the main menu lists these changes the first time both mods are enabled. A deeper integration is planned (see [[Roadmap]]).

## Necroa
Necroa draws its zombie appearance with invisible worn items. The Coroner no longer treats them as clothing: they stay on the 3D body of the examination and autopsy windows, and they no longer block the autopsy (*the torso must be undressed*).

## Wigs And Fake Beards

> **New in 1.1.0.**

The head has to be shaved before a [[cranial autopsy|Cranial-Autopsy]]. With Wigs And Fake Beards, The Coroner's *Shave the head* option steps aside: use that mod's hair collection option, with a razor or shears, and keep the hair. It also works on a body lying on a table. A wig worn by the body has to be taken off first.

## Missing body parts
With an amputation mod, the examination adapts:
- **rigor** is tested on the other arm, or on a leg when both arms are missing (*Leg stiffness*); impossible if no limb is left;
- the **eye** test moves to the remaining eye; impossible if both are missing;
- on an amputated limb, only the highest missing part keeps its wound marker (*Missing (amputated)*).

## NPC mods
Bandits, Project A-Life and other NPC mods are **not tested yet**. Dedicated support is planned. Feedback and bug reports are very welcome (see [[FAQ|FAQ#reporting-a-bug]]).

## For modders
Other wound or medical mods can plug into The Coroner through a provider API in `TCA_Wounds.lua` (`TCA.Wounds.registerProvider{ ... }`): record wounds at death, add wound types with their First Aid level and detection chance, add causes of death, organ lesions, and worn items to keep on the 3D body. Look at `TCA_Compat_WoundExpansion.lua` for a complete example, or get in touch.

**Septicemia** (1.1.0): add an optional `sepsisLevel(character)` function to your provider, returning a number from 0 to 1, and the septicemia of your mod shows up in the [[blood analysis|Blood-Analysis]].

**Incision blades**: modded blades with the `SharpKnife` tag (or slashing small blades) are accepted automatically. To place a blade in a specific group, or to forbid it:
```lua
TCA.Autopsy.registerIncisionBlade("MyMod.SurgicalKnife", "scalpel");
```
Groups: `"scalpel"`, `"fine"`, `"knife"`, `"large"`, or `"none"` to refuse the item. The first argument is the full type (`Module.Item`) or the short type.
