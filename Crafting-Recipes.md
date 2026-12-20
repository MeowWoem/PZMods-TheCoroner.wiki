# Crafting Recipes

All recipes are in the vanilla crafting window.

## Organ condition
Several recipes check the organ's state. You can read it in the [[organ tooltip|Items#organ-tooltip]]:

| Appearance (First Aid 3+) | Decomposition level |
|---|---|
| normal | 0 |
| slightly discolored | 1 |
| discolored and soft | 2 |
| advanced decomposition | 3 |

**Damage** = damage from the autopsy + pathological lesions (diseased organs). **Infection** is visible from First Aid 6. When a recipe refuses an organ, its tooltip says why.

Organs are always **fully consumed** by a recipe.

## Cut Up Chest Plate
| | |
|---|---|
| **Inputs** | 1 [Chest plate](Items#chest-plate) + a saw, small saw ([bone saw](Items#bone-saw) included) or crude saw (kept) |
| **Output** | **2 Human Bones** + **6 Small Animal Bones** |
| **Category / XP** | Carving · Carving +5 |
| **Notes** | Can be done in hand or from the floor |

## Human bones in vanilla recipes
A **Human Bone** is accepted by **every vanilla recipe that takes an Animal Bone** (bone club and the other bone recipes). The bone club made from a human bone is the small one, like with an animal bone.

## Make Bowl of Liver Tan
| | |
|---|---|
| **Inputs** | 1 **Liver** + a bowl with 0.3 L of water |
| **Output** | 1 vanilla **Bowl of Brain Tan** (tanning paste for leather) |
| **Category** | Cooking |
| **Condition** | Liver **not in advanced decomposition** (level 2 or less) |

## Make Catgut (Sinew Thread)
| | |
|---|---|
| **Inputs** | 1 **Intestines** + a sharp knife (kept, not dull) |
| **Output** | **3 Sinew Thread** (vanilla, used for stitching) |
| **Category / XP** | Tailoring · Tailoring +10 |
| **Condition** | Intestines **not infected**, decomposition level 1 or less, damage 2 or less |

## Make Bladder Canteen
| | |
|---|---|
| **Inputs** | 1 **Bladder** + scissors or a sharp knife (kept) + 1 Leather Strips + 1 Twine |
| **Output** | 1 **[Bladder Canteen](Items#bladder-canteen)** (0.5 L, wearable) |
| **Category / XP** | Tailoring · Tailoring +15 |
| **Condition** | Bladder **not infected**, decomposition level 1 or less, **no damage at all** |

## Specimen jars
One recipe per organ and per preservative: *Preserve Heart in Alcohol*, *Preserve Heart in Formalin*, etc.

| | |
|---|---|
| **Inputs** | 1 organ + 1 Empty Jar + 1 Jar Lid + any container holding **0.5 L** of preservative |
| **Alcohol** | Rubbing alcohol, vodka, gin, rum, whiskey, scotch, tequila or brandy · organ decomposition level **1 or less** |
| **Formalin** | [Formalin](Items#formalin) · organ decomposition level **2 or less** (fixes tissue better) |
| **Category / XP** | Medical · First Aid +5 |

| Organ(s) | Result |
|---|---|
| Heart | Specimen Jar - Heart |
| Left or right lung | Specimen Jar - Lung |
| Liver | Specimen Jar - Liver |
| Stomach | Specimen Jar - Stomach |
| Intestines | Specimen Jar - Intestines |
| Pancreas | Specimen Jar - Pancreas |
| Left or right kidney | Specimen Jar - Kidney |
| Spleen | Specimen Jar - Spleen |
| Bladder | Specimen Jar - Bladder |

## Convert Electric Shears into an Oscillating Saw
| | |
|---|---|
| **Skill** | Electrical 5 |
| **Inputs** | a screwdriver and a file (kept) + 1 **Electric Sheep Shears** + 1 Small Saw Blade **or** Hacksaw Blade + 2 Electronics Scrap + 1 Electric Wire + 2 Screws + 1 Duct Tape **or** Glue |
| **Output** | 1 **[Oscillating bone saw](Items#oscillating-bone-saw)** |
| **Category / XP** | Electrical · Electrical +15 |
| **Notes** | The shears' battery charge carries over to the saw. Can be done on any surface |

## Digital Thermometer
| | |
|---|---|
| **Skill** | Electrical 2 |
| **Inputs** | a screwdriver (kept) + 1 small electronic device (any item tagged *misc electronic*) + 2 Electronics Scrap + 1 Electric Wire + 1 Duct Tape **or** Glue |
| **Output** | 1 **[Digital thermometer](Items#digital-thermometer)**, without battery charge |
| **Category / XP** | Electrical · Electrical +8 |

## Blood analysis

> **New in 1.1.0.** Every supply of the [[blood analysis|Blood-Analysis]] can be made from scratch. No magazine needed: only the skill counts. Everything comes out full.

### Forge Blood Collection Needle
| | |
|---|---|
| **Skill** | Blacksmithing 7, at a forge |
| **Inputs** | 1 piece of steel (`Base.SteelPiece`) + 1 charcoal + a ball-peen hammer, metalworking pliers, a small punch set and small files (kept, light wear) |
| **Output** | 1 **[Blood Collection Needle](Items#blood-collection-needle)** |
| **XP** | Blacksmithing +45 |

### Make Blood Collection Kit
| | |
|---|---|
| **Skill** | Glassmaking 4 |
| **Inputs** | 1 **Blood Collection Needle** + 1 Leather Strips + 2 uses of a ceramic crucible with molten glass + a glassblowing pipe and pliers (kept) |
| **Output** | 1 **[Blood Collection Kit](Items#blood-collection-kit)** (10 uses) |
| **Category / XP** | Medical · Glassmaking +60 |

### Make Microscope Slides
| | From molten glass | From a glass pane |
|---|---|---|
| **Skill** | Glassmaking 2 | none |
| **Inputs** | 1 use of a ceramic crucible with molten glass + a glassblowing pipe and pliers (kept) | 1 glass pane (`Base.GlassPanel`) + a file or small files (kept, light wear) |
| **Output** | 1 **[Box of Microscope Slides](Items#box-of-microscope-slides)** (20 uses) | same |
| **Category / XP** | Medical · Glassmaking +45 | Medical · Glassmaking +10 |

### Make Blood Stain
| | From ink | From berries |
|---|---|---|
| **Skill** | First Aid 2 | First Aid 2 |
| **Inputs** | 2 pens (any color) + 0.2 L of rubbing alcohol or strong alcohol + 1 empty glass bottle or jar | 10 berries or violets (rotten ones work) + 0.3 L of water + 1 empty glass bottle or jar |
| **Output** | 1 **[Blood Stain](Items#blood-stain)** (20 uses) | same |
| **Category / XP** | Medical · First Aid +5 | Medical · First Aid +5 |

The Blood Grouping Kit can't be crafted.

## Morgue Drawers (build menu)
| | |
|---|---|
| **Skills** | Metalworking 5, Electrical 3 |
| **Tools** | Blowtorch (6 uses), Welding Rods (6) |
| **Materials** | 2 Sheet Metal, 4 Small Metal Sheets, 4 Metal Pipes, 4 Hinges, 10 Electronics Scrap, 2 Electric Wire |
| **XP** | Metalworking +60, Electrical +20 |
| **Category** | Furniture |

See [[Morgue Drawers|Morgue-Drawers]].

## Vanilla uses of organs
- **Stew, Soup, Stir fry** (as meat), **chum** for fishing.
- **Fishing lure**.
- **Compost** once rotten.

See [[Organs as Food|Organs-and-Food]].
