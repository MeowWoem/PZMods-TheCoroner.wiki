# Multiplayer & Servers

Works in **singleplayer** and **multiplayer**, tested on both **hosted** and **dedicated** servers.

## Server setup
In your server `.ini` file:
```ini
WorkshopItems=3838129476
Mods=thecoroner
```
(add them to your existing lists, separated by `;`). Sandbox options: see [[Sandbox Options|Sandbox-Options]].

## How it works with several players
- **Examination**: findings and conclusions are **per character**. Each player examines the body for themselves, and each can give **one** time of death estimate and **one** cause of death per body.
- **Autopsy**: **one player at a time** per body. Someone else trying gets *Someone else is already performing an autopsy on this body*. The lock is released when the player stops, disconnects, dies or walks away. Another player can then **resume** where the first one stopped.
- Each removed organ is saved on the server right away: nothing is lost or duplicated on disconnect. You must stay within 4 tiles of the body.
- **Taking another player's temperature** asks them for confirmation first.
- **Blood typing**: each player gets their own reading (and can be wrong at low First Aid).
- **Window size** ([[Mod Options|Mod-Options]]) is a personal setting, not a server one.
- **Morgue drawers**: the refrigeration switch is shared.
- Debug options are reserved to admins in debug mode.

## Known limitation
On a dedicated server, the name of an organ being cooked can appear in English (e.g. "Heart (Fresh, Uncooked)") whatever your language: the server loads translations before mods. Cosmetic only.
