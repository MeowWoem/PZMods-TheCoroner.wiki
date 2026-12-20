# Blood Analysis

> **New in 1.1.0.**

Draw blood from a corpse, from yourself or from another player, prepare a slide and read it under a **microscope**: zombie infection, infected wound or septicemia.

**The game never tells you whether your conclusion is right.** It tells you what you did badly and why; the diagnosis is yours.

To find a blood group from the same sample, see [[Blood Typing|Blood-Typing]].

## What you need

| Item | Used for | Uses |
|---|---|---|
| [Blood Collection Kit](Items#blood-collection-kit) | Drawing blood | 10 tubes |
| [Box of Microscope Slides](Items#box-of-microscope-slides) | Preparing a slide | 20 slides |
| [Blood Stain](Items#blood-stain) | Coloring the cells | 20 doses |
| A **microscope** | Preparing and reading slides | |

All three supplies can be [found](Loot-Locations#blood-analysis) or [crafted](Crafting-Recipes#blood-analysis). You also need **light**.

## 1. Drawing blood

| From | How |
|---|---|
| **A corpse** (table or floor) | **Coroner → Draw a blood sample**. Up to 3 tubes per body |
| **Yourself** | Right-click the Blood Collection Kit → **Draw your own blood** |
| **Another player** | Right-click them → **Draw blood from X**. In multiplayer, they have to accept |

You get a **[[Blood Sample|Items#blood-sample]]** holding **3 doses**. Each tube has a code (e.g. `S-7762`), repeated on the slides and cards made from it, so you can keep track of them.

- A corpse's blood can be drawn for about **48 hours**, longer if the body was kept [[cold|Morgue-Drawers]]. For a zombie, the clock starts when you put it down.
- Blood **degrades in the tube** and is ruined after about **3 days**. Degraded blood has crushed, deformed cells and is harder to read.
- A slide, once prepared, **no longer degrades**.

Blood draws from the living can be turned off in the [[sandbox options|Sandbox-Options]].

### Feeling unwell
A living person can react badly to a blood draw.

| Effect | When | What happens |
|---|---|---|
| **Feeling unwell** | 5 % base risk | Slight nausea, less endurance, blurred vision for a minute or two |
| **Weakness** | Always, beyond **3 tubes in 24 hours** | Much less endurance, some tiredness and thirst, slightly blurred vision |
| **Fainting** | Only someone **standing** with **Fear of Blood** who feels unwell (about 1 in 3) | Passes out for about 9 seconds. An attack wakes them up |

The risk goes **up** with Fear of Blood (×4), hunger, thirst, tiredness, a drawer below First Aid 2, or more than 3 tubes in 24 hours. It goes **down** with a drawer at First Aid 6 or more, and above all when the person is **sitting or in a vehicle** (about a third of the risk). It never costs health.

**Sit down first.** The option *Side effects of blood draws* turns all of this off.

## 2. Preparing the slide
Right-click a **microscope** → **Blood analysis → Prepare a slide**. A dose of blood, a slide and a dose of stain are used **as soon as you click the green frame**.

**Smear**: hold the green frame and slide it to the right, **steadily and in one go**. The whole slide should take between 1 and 5 seconds.
- Too slow: the layer is too thick.
- Too fast: the layer is too thin.
- Releasing the click ends the smear.

Only the well-spread zones can be read. A summary shows what went wrong in the others. Higher First Aid makes the game more tolerant.

**Stain**: hold the click to add dye, release when the color is right.
- Too pale: the cells are hard to see, and almost transparent ones can't be marked.
- Too dark: the view darkens and misleading deposits appear.

From **First Aid 6**, a gauge shows your speed and the amount of dye.

## 3. Reading the slide

| Control | Action |
|---|---|
| Mouse wheel | Fine focus |
| Side bar | Coarse focus |
| Drag | Move the slide |
| Left click on a cell | Mark it as **infected** (red) |
| Right click on a cell | Mark it as a **healthy white blood cell** (blue) |

- The sharp point is different on every slide and shifts a little as you move: adjust the focus as you go.
- The microscope **keeps its focus setting** from one use to the next.
- A map shows the parts of the slide you have already examined. Only well-spread zones seen **in focus** count.
- From **First Aid 6**, hovering a cell shows its name.
- A slide can be examined **as many times as you want**: **Blood analysis → Examine slide**.

### Knowing what to look for
The legend shows the infected cell and the toxic neutrophil only once you have **earned** them: reach **First Aid 4**, or read **[[Forensic Medicine I|Forensic-Books]]**. Until then, they appear as "?".

<details>
<summary><b>Spoiler: telling the cells apart</b></summary>

- **Infected cell**: thin filaments that **come out of the nucleus**. In a recent infection most of them are discreet and look like ordinary white blood cells; in an advanced one, most are obvious.
- **Reactive lymphocyte** (healthy, the main trap): short, thick folds that stay **inside** the nucleus. There are always a few, and many more when the person has a cold.
- **Toxic neutrophil** (septicemia): band-shaped nucleus, dark granules, sometimes swallowed bacteria.
- **Red blood cells with inclusions, stain deposits, crushed cells and dirt** mean nothing. They are there to fool you.

</details>

### Dirty lens
Spots that **don't move with the slide** are on the lens. Each use makes it a little dirtier, and a microscope found in the world is rarely clean. Use **Blood analysis → Clean the lens**, with an alcohol wipe or a cotton ball with alcohol.

## 4. Concluding
Tick what you found, then **Conclude**. Nothing ticked means *No infection*. **Inconclusive** is also a valid answer, for example on a ruined slide.

| Box | Choices |
|---|---|
| **Zombie infection** | recent, advanced, terminal |
| **Bacterial infection** | infected wound, septicemia |

Your conclusion, your name and the share of the slide you examined are written on the slide and shown in its tooltip.

### Stage of the zombie infection
Mark the infected cells **and** the healthy white blood cells: the game works out the share of infected ones from your marks.

| Stage | Infected white blood cells |
|---|---|
| Recent | under 20 % |
| Advanced | 20 to 50 % |
| Terminal | over 50 % |

- The count varies a lot between slides of the same blood. Prepare several to be sure.
- A **very recent infection can leave no trace** on a slide. A negative result isn't a guarantee: test again later.
- *Terminal* doesn't mean dead: a living person gets there before the end.
- An **infected wound** brings in healthy white blood cells, so the stage can be underestimated.

### On a corpse
The infection **keeps spreading after death**, while the healthy white blood cells die off. Someone shot early in their infection can look terminal a day later. Draw the blood **early**, or keep the body [[cold|Morgue-Drawers]], which slows it down. Once the blood is in the tube, the infection no longer changes.

### Infected wound or septicemia?
- **Bacteria alone**: an infected wound.
- **Bacteria and toxic neutrophils**: septicemia.

Septicemia comes from compatible mods: Wounds Overhaul, Casualties Undead and Wound Expansion (see [[Mod Compatibility|Mod-Compatibility]]).

## XP

| Activity | Base XP |
|---|---|
| Preparing a slide | up to 8, depending on the smear and the stain |
| Conclusion at the microscope | up to 15, depending on the share of the **whole** slide you examined: a bad smear lowers the maximum |

XP rewards **care, not the right answer**. Each kind of test rewards **once per corpse**, shared by all players, and **once per living person for each player**. Doing better on the same subject gives you the difference. The report shows the XP you got, or why you got none.

See [[First Aid Training|First-Aid-Training]].
