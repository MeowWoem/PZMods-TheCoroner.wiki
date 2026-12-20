# FAQ & Troubleshooting

### I don't see the Coroner submenu.
Right-click **the table or the corpse itself**. Check the mod is enabled for this save.

### "Perform an autopsy" is greyed out.
Hover it: the tooltip says why. Usually one of these:
- **too dark**: light a lamp nearby or hold a lit flashlight;
- the **torso is still dressed** (the tooltip lists the clothes);
- no **blade** for the incision (scalpel, straight razor, sharp knife or machete; swords and scissors don't work), no **forceps / tweezers / needle holder**, or no **rib tool** (bone saw, bolt cutters or a saw);
- the body was **already autopsied**;
- someone else is doing it (multiplayer).

### "Perform a cranial autopsy" is greyed out.
Same as above, hover it. The **head must be uncovered and shaved**, and the skull needs a **saw**: bolt cutters don't work. See [[Cranial Autopsy|Cranial-Autopsy]] (1.1.0).

### How do I know if someone is infected?
Draw some blood and look at it under a microscope: see [[Blood Analysis|Blood-Analysis]] (1.1.0). A very recent infection can go unnoticed, so test again later.

### The microscope shows nothing but a blur, or spots everywhere.
Turn the **mouse wheel** or use the side bar to focus. Spots that don't move with the slide are on the **lens**: clean it with an alcohol wipe or a cotton ball with alcohol.

### Was my blood test right?
The game never says so. It only tells you about your handling mistakes. When in doubt, prepare another slide or another card.

### My character fainted after a blood draw.
That can happen with **Fear of Blood** when standing. Sit down first. See [[Feeling unwell|Blood-Analysis#feeling-unwell]].

### I don't see the Coroner options on a body behind furniture.
Since 1.0.9, bodies are found around the mouse cursor: point at the body itself, even if a table or a counter is in front of it.

### Where did the Zombie Virus Vaccine autopsy go?
It's replaced by **Coroner → Zombie Virus Vaccine** (blood samples and body parts). You can bring the original back with the sandbox option *Zombie Virus Vaccine: block its autopsy*. See [[Mod Compatibility|Mod-Compatibility#zombie-virus-vaccine]].

### I ate an organ and now I feel terrible.
That's the [[psychological effects|Cannibalism]] of eating human flesh. It gets easier with time... maybe too easy.

### I can't place the body on the table.
The table must be **at least 2 tiles long**, with **nothing standing on it and no items on it**, and with no other body on it.

### I can't grab the body lying on the table.
Use **Coroner → Remove corpse from table**. The vanilla *Grab Corpse* is refused on a table since 1.0.11, because it could duplicate the body.

### The autopsy window is too small (or too big).
Go to **Options → Mods → The Coroner** and change the window size. See [[Mod Options|Mod-Options]].

### I have no scalpel.
Use a straight razor, a sharp knife or a machete for the incision. It works, but it's harder and riskier. See [[Incision blades|Autopsy-Mini-Game#incision-blades]]. You still need a scalpel for the organs.

### My hands shake way too much.
Normal at low First Aid. Take [[beta blockers|Autopsy-Mini-Game#beta-blockers]], rest, avoid panic, pain and alcohol. Server owners can lower the tremor in the [[sandbox options|Sandbox-Options]].

### I can't conclude the time of death.
Your range is **too vague** (shown in red). Narrow it: by default the upper bound can be at most 6× the lower bound. Each body accepts only **one** estimate per character.

### No thermometer anywhere.
Containers opened before you installed the mod won't have the new loot. Try a hospital morgue, or [[craft a digital thermometer|Crafting-Recipes#digital-thermometer]].

### I ate an organ and now I'm sick / dying.
It was rotten, raw or **infected**. Check the body for a **bite** before eating, and the organ's tooltip at First Aid 6. Cook your organs. Or better: don't eat them.

### The body on my table never disappears.
On purpose: bodies on an autopsy table are protected from the game's corpse cleanup. Take it off the table and it becomes a normal corpse again.

### Can I add the mod to an existing save?
Yes. Only the loot of already visited areas is missing.

### Can I remove the mod from a save?
The mod's items will disappear; morgue drawers stay as normal vanilla containers. **Make a backup first**: it has not been fully tested.

### Zombies respawn in buildings I cleared.
Not related to this mod (it never spawns or revives zombies).

## Reporting a bug
"ERROR" alone doesn't let me fix anything. Please post on the [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3838129476) or [open an issue](https://github.com/MeowWoem/PZMods-TheCoroner/issues) with:
- your **`console.txt`** (in `C:\Users\<you>\Zomboid\`), or at least the lines mentioning **TCA**;
- your **game version** (42.x), **singleplayer or multiplayer**, **new or existing save**;
- your **mod list** and **what you were doing** when it happened.
