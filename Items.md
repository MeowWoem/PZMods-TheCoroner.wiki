# Items

All items use the `TCA` module (e.g. `TCA.BoneSaw`), handy for debug spawning or server admins. Where to find them: [[Loot Locations|Loot-Locations]].

## Tools

### Thermometer
<img src="images/items/Item_TCA_Thermometer.png" width="48"> `TCA.Thermometer` · weight 0.05

Mercury thermometer. Takes a body's temperature during the [[external examination|External-Examination]] (hold 3 s), or the temperature of the living: yourself or another player. See [[Thermometers]].

### Digital thermometer
<img src="images/items/Item_TCA_DigitalThermometer.png" width="48"> `TCA.ThermometerDigital` · weight 0.05

Rare and **much faster** (1 s on a body). Runs on a regular **battery**, about **50 readings** per battery. Insert or remove the battery from its inventory menu. Can be [[crafted|Crafting-Recipes#digital-thermometer]] (Electrical 2); a crafted one comes without a charge.

### Bone saw
<img src="images/items/Item_TCA_BoneSaw.png" width="48"> `TCA.BoneSaw` · weight 0.6

Manual saw made for bone: shorter strokes, better guided blade, fewer injuries when it slips, ×1.5 XP on the ribs. Also counts as a **small saw** in crafting recipes.

### Oscillating bone saw
<img src="images/items/Item_TCA_BoneSawOscillating.png" width="48"> `TCA.BoneSawOscillating` · weight 1.2

The best tool for the ribs: just hold it on each rib. Runs on a **battery** (one charge per rib, about 50 ribs per battery). Insert or remove the battery from its inventory menu. ×1.5 XP on the ribs. Can be [crafted](Crafting-Recipes#convert-electric-shears-into-an-oscillating-saw) from electric sheep shears (Electrical 5).

### Formalin
<img src="images/items/Item_TCA_Formalin.png" width="48"> `TCA.Formalin` · weight 0.2 · 0.5 L

Bottle of preserving fluid used to make [[specimen jars|Crafting-Recipes#specimen-jars]]. **Deadly if you drink it.** The fluid can be poured into other containers like any vanilla liquid.

### Vanilla tools used by the mod
| Item | Used for |
|---|---|
| Scalpel | Y incision, organ attachments |
| Straight razor, sharp knives, machetes | Y incision without a scalpel ([cruder, riskier](Autopsy-Mini-Game#incision-blades)) |
| Needle holder, forged forceps, tweezers | Opening the skin |
| Bolt cutters, saw, small saw, hacksaw, crude saw | Ribs (if you have no bone saw) |
| Beta Blockers | [Steadier hands](Autopsy-Mini-Game#beta-blockers) during the autopsy |
| Battery | Oscillating bone saw, digital thermometer |
| Blood Typing Kit ([Wounds Overhaul](Mod-Compatibility#wounds-overhaul)) | [Blood typing](Blood-Typing) of a corpse |

## Organs
Harvested during the [[autopsy|Autopsy-Mini-Game]]. They are **food** (raw meat, dangerous uncooked) that rots, can be cooked, used as **fishing lure** or chum, composted once rotten, and **can be infected**. See [[Organs as Food|Organs-and-Food]].

| | Organ | ID | Weight | Hunger | Calories | Fresh / Rotten (days) |
|---|---|---|---|---|---|---|
| <img src="images/items/Item_TCA_Organ_heart.png" width="32"> | Heart | `TCA.Organ_heart` | 0.3 | −35 | 200 | 2 / 4 |
| <img src="images/items/Item_TCA_Organ_lung_l.png" width="32"> | Left lung | `TCA.Organ_lung_l` | 0.6 | −40 | 280 | 1 / 3 |
| <img src="images/items/Item_TCA_Organ_lung_r.png" width="32"> | Right lung | `TCA.Organ_lung_r` | 0.6 | −40 | 280 | 1 / 3 |
| <img src="images/items/Item_TCA_Organ_liver.png" width="32"> | Liver | `TCA.Organ_liver` | 1.5 | −90 | 900 | 1 / 3 |
| <img src="images/items/Item_TCA_Organ_stomach.png" width="32"> | Stomach | `TCA.Organ_stomach` | 0.2 | −20 | 110 | 1 / 3 |
| <img src="images/items/Item_TCA_Organ_intestines.png" width="32"> | Intestines | `TCA.Organ_intestines` | 2.0 | −80 | 900 | 1 / 2 |
| <img src="images/items/Item_TCA_Organ_pancreas.png" width="32"> | Pancreas | `TCA.Organ_pancreas` | 0.1 | −12 | 120 | 1 / 2 |
| <img src="images/items/Item_TCA_Organ_kidney_r.png" width="32"> | Right kidney | `TCA.Organ_kidney_r` | 0.15 | −15 | 90 | 1 / 3 |
| <img src="images/items/Item_TCA_Organ_kidney_l.png" width="32"> | Left kidney | `TCA.Organ_kidney_l` | 0.15 | −15 | 90 | 1 / 3 |
| <img src="images/items/Item_TCA_Organ_spleen.png" width="32"> | Spleen | `TCA.Organ_spleen` | 0.15 | −15 | 95 | 1 / 3 |
| <img src="images/items/Item_TCA_Organ_bladder.png" width="32"> | Bladder | `TCA.Organ_bladder` | 0.05 | −5 | 25 | 1 / 2 |

### Organ tooltip
Below the vanilla tooltip, organs show extra lines depending on your **First Aid** level:
- always: **Damaged (n)** or **Intact** (damage from the autopsy);
- from First Aid 3: **appearance** (normal → advanced decomposition, with a hint on how long ago the person died) and **Diseased (n)** for organs damaged before death ([[Casualties Undead|Mod-Compatibility#casualties-undead]]);
- from First Aid 6: **infection** (*blackened, hardened tissue*).

## Autopsy by-products

### Chest plate
<img src="images/items/Item_TCA_ChestPlate.png" width="48"> `TCA.ChestPlate` · weight 0.6

The rib cage section removed during the autopsy. [[Saw it|Crafting-Recipes#cut-up-chest-plate]] into human bones.

### Human Bone
`TCA.HumanBone` · weight 1.5 · vanilla bone icon

Works exactly like a vanilla **animal bone**: a small blunt weapon, and accepted by **every vanilla recipe that takes an animal bone** (bone club and more). Also found in coffins.

### Spent Bullet
`TCA.SpentBullet` · weight 0.01

Deformed projectile recovered from an organ. Its **caliber** is shown in the tooltip. Too deformed to be reused (but it is metal).

## Crafted items

### Bladder Canteen
<img src="images/items/Item_TCA_BladderCanteen.png" width="48"> `TCA.BladderCanteen` · weight 0.15 · 0.5 L

A canteen made from a human bladder. Holds 0.5 L and **can be worn** like the vanilla canteens. *Better not to think about it.*

### Specimen jars
Organs preserved in alcohol or formalin. Decorative mementos.

| | Item | ID | Weight |
|---|---|---|---|
| <img src="images/items/Item_TCA_Specimen_Heart.png" width="32"> | Specimen Jar - Heart | `TCA.Specimen_Heart` | 1.5 |
| <img src="images/items/Item_TCA_Specimen_Lung.png" width="32"> | Specimen Jar - Lung | `TCA.Specimen_Lung` | 1.8 |
| <img src="images/items/Item_TCA_Specimen_Liver.png" width="32"> | Specimen Jar - Liver | `TCA.Specimen_Liver` | 2.7 |
| <img src="images/items/Item_TCA_Specimen_Stomach.png" width="32"> | Specimen Jar - Stomach | `TCA.Specimen_Stomach` | 1.4 |
| <img src="images/items/Item_TCA_Specimen_Intestines.png" width="32"> | Specimen Jar - Intestines | `TCA.Specimen_Intestines` | 3.2 |
| <img src="images/items/Item_TCA_Specimen_Pancreas.png" width="32"> | Specimen Jar - Pancreas | `TCA.Specimen_Pancreas` | 1.3 |
| <img src="images/items/Item_TCA_Specimen_Kidney.png" width="32"> | Specimen Jar - Kidney | `TCA.Specimen_Kidney` | 1.35 |
| <img src="images/items/Item_TCA_Specimen_Spleen.png" width="32"> | Specimen Jar - Spleen | `TCA.Specimen_Spleen` | 1.35 |
| <img src="images/items/Item_TCA_Specimen_Bladder.png" width="32"> | Specimen Jar - Bladder | `TCA.Specimen_Bladder` | 1.25 |

### Morgue drawers
Built from the build menu. See [[Morgue Drawers|Morgue-Drawers]].

## Books
| Book | ID | Pages | Unlocks |
|---|---|---|---|
| Forensic Medicine I: Early Signs | `TCA.ForensicsBook1` | 180 | Cheat sheet part 1 |
| Forensic Medicine II: Timeline of Death | `TCA.ForensicsBook2` | 220 | Cheat sheet part 2 |
| Forensic Medicine III: Cold and Special Cases | `TCA.ForensicsBook3` | 260 | Cheat sheet part 3 |

See [[Forensic Books & Cheat Sheet|Forensic-Books]].
