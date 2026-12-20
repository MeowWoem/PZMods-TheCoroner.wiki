# Blood Typing

Determine someone's **blood group**. Useful on roleplay servers to help identify a body, or simply to know who you have on your table.

There are two tests. They can be used side by side and always look for the **same true blood group**.

| | [Blood group card](#blood-group-card) (1.1.0) | [Quick test](#quick-test-wounds-overhaul) |
|---|---|---|
| **Needs** | [Blood Grouping Kit](Items#blood-grouping-kit) and a [Blood Sample](Blood-Analysis#1-drawing-blood) | [Wounds Overhaul](Mod-Compatibility#wounds-overhaul) and its Blood Typing Kit |
| **On** | Corpses and living players | Corpses |
| **Errors come from** | Your handling, never from a dice roll | Chance, at low First Aid |
| **Leaves a trace** | A card you can keep and read again | The last result, in the menu |
| **XP** | Yes | No |

## Blood group card

> **New in 1.1.0.** No other mod needed.

1. Draw blood from a corpse, yourself or another player: see [[Blood Analysis|Blood-Analysis#1-drawing-blood]].
2. With a **Blood Grouping Kit** in your inventory and some **light**, right-click the **Blood Sample → Determine blood group**. No table or microscope needed.

The test uses one dose of blood and one test of the kit (10 per kit) **when the first drop of blood falls**. You can stop at any time: right-click the card → **Resume the test**.

### The instructions
Below **First Aid 4**, the test explains nothing until you have read the kit's instructions: right-click the kit → **Read the instructions**, or use the button in the test window. You can leave the page open next to the test. Closing it counts as read, and your character remembers it. An Illiterate character can't read it.

### The steps
The card has four wells: **anti-A, anti-B, anti-D** and a **control**.

1. **Blood**: hold the click over each well, with the same amount in all four. Too little gives a weak reaction, too much hides the clumps.
2. **Reagents**: put a drop from each bottle into the well **of the same name**. The bottles are not in order, and a drop in the wrong well can't be taken back. Right click puts the bottle down.
3. **Stirring**: take a **clean stick for each well**, then hold the click and stir. A used stick carries its reagent into the next well and can cause a false reaction.
4. **Reading**: hold the click on the card and move it to rock it. The reaction is about three times slower if you don't.

### Reading the result

| Clumps in | Meaning |
|---|---|
| Anti-A only | **A** |
| Anti-B only | **B** |
| Both | **AB** |
| Neither | **O** |
| Anti-D | Rh **+** (no clumps: Rh **−**) |
| **Control** | The test is **invalid** |

- Anti-A and anti-B react in about 10 seconds. **Anti-D takes about 20**: don't conclude Rh − too early.
- After **60 seconds**, the blood dries and makes **false clumps at the edges** of the wells.
- These are real seconds. Pausing the game or closing the window stops the reaction.
- **Old blood** can clump on its own everywhere, even in the control.
- From **First Aid 6**, a time gauge appears and hovering a well describes its reaction.

Pick the ABO group and the Rh, or **Invalid test**. As with the [[blood analysis|Blood-Analysis]], the game doesn't say whether you are right: it lists your handling mistakes, well by well.

### Keeping the card
The **[[Blood Group Card|Items#blood-group-card]]** keeps the sample code, who it came from, the group read and who read it. Right-click it → **View the card** to see the wells again.

Make one while you are alive, and someone can compare it with a body later. Two strangers share a blood group more than one time in four, so a match **doesn't prove** an identity. A mismatch rules it out, as long as both tests were done properly.

### XP
Up to **15 base XP**, depending on how many wells were handled without a mistake (half if you concluded before anti-D had finished reacting). The rules are the same as for the [[blood analysis|Blood-Analysis#xp]].

## Quick test (Wounds Overhaul)

> Needs **[Wounds Overhaul](Mod-Compatibility#wounds-overhaul)** and its **Blood Typing Kit**. Its blood system must be enabled in the Wounds Overhaul sandbox options (it's off by default), otherwise the kit doesn't spawn.

1. Have a **Blood Typing Kit** with tests left in your inventory.
2. Make sure there is **light**.
3. Right-click the corpse (on a table or on the floor) → **Coroner → Determine blood group**.

Your character walks to the body and runs the test. The result appears above your head: **Blood group: A+**, for example. Each test uses **one test** of the kit (10 tests per kit).

The option is greyed out without a kit, or in the dark. Once you have a result, the menu shows it: *Determine blood group (last result: A+)*.

### Reading errors
With little First Aid, the reading can be **wrong**:

| First Aid | Chance of a wrong reading |
|---|---|
| 0 | 15 % |
| 4 | 7.5 % |
| 8 and more | 0 % |

To be sure, **type the blood again**: a second test with the same result is very likely right. Only your last result is remembered.

## Whose blood?
- A **living player** always has the same blood group. It comes from Wounds Overhaul if that mod has already determined it, otherwise from the character's name (and username in multiplayer). The Coroner then shares it with Wounds Overhaul, so both mods agree.
- A **dead player** keeps the blood group they had while alive, even after coming back as a zombie.
- **Any other body** gets a blood group the first time it is needed, and it never changes after that.

Groups follow a real-world distribution: O+ 37.4 %, A+ 35.7 %, B+ 8.5 %, O− 6.6 %, A− 6.3 %, AB+ 3.4 %, B− 1.5 %, AB− 0.6 %.

## Multiplayer
- **Quick test**: each player gets **their own reading**. Two players can read a different group on the same body at low First Aid.
- **Card**: the result is written on the card, so anyone holding it reads the same thing.
- The true group is the same for everyone.
