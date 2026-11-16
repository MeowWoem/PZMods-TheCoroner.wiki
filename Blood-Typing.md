# Blood Typing

Determine the **blood group of a corpse**. Useful on roleplay servers to identify a body, or simply to know who you have on your table.

> For now, blood typing needs **[Wounds Overhaul](Mod-Compatibility#wounds-overhaul)** and its **Blood Typing Kit**. Its blood system must be enabled in the Wounds Overhaul sandbox options (it's off by default), otherwise the kit doesn't spawn. A blood typing kit of our own, for players without Wounds Overhaul, is planned (see [[Roadmap]]).

## How to
1. Have a **Blood Typing Kit** with tests left in your inventory.
2. Make sure there is **light**.
3. Right-click the corpse (on a table or on the floor) → **Coroner → Determine blood group**.

Your character walks to the body and runs the test. The result appears above your head: **Blood group: A+**, for example. Each test uses **one test** of the kit (10 tests per kit).

The option is greyed out without a kit, or in the dark. Once you have a result, the menu shows it: *Determine blood group (last result: A+)*.

## Reading errors
With little First Aid, the reading can be **wrong**:

| First Aid | Chance of a wrong reading |
|---|---|
| 0 | 15 % |
| 4 | 7.5 % |
| 8 and more | 0 % |

To be sure, **type the blood again**: a second test with the same result is very likely right. Only your last result is remembered.

## Whose blood?
- A **dead player** keeps the blood group they had while alive (if Wounds Overhaul had already determined it).
- Any other body gets a blood group the first time someone types it, following the real-world distribution (O+ 37.4 %, A+ 35.7 %, B+ 8.5 %, O− 6.6 %, A− 6.3 %, AB+ 3.4 %, B− 1.5 %, AB− 0.6 %). It never changes after that.

## Multiplayer
Each player gets **their own reading**: two players can read a different group on the same body at low First Aid. The true group is the same for everyone.
