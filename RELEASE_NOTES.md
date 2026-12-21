## What's Changed

### Features
- A fresh install starts on the Balanced preset, so a new game no longer needs a preset applied first. Updating keeps your current settings
- Warfare shares squads with other mods: it marks the squads it holds, leaves alone squads another mod is driving, and takes them back once that mod lets go. A player order from the Warfare PDA still takes a squad back from any mod. Mod authors can register as squad controllers through the new Warfare API (see the README); AlifePlus now goes through it

### Improvements
- Games without Warfare are closer to a game without the mod: Warfare's place roles, starting squads and offline-combat exclusions now apply only while Warfare's simulation runs (Background or Full)
- The Renegade Base HQ is now furnished only in full Warfare, like the Sin and UNISG HQs
- GAMMA: the Sin and UNISG HQ stock additions now apply only in full Warfare with that HQ installed, and the Sin stock builds on GAMMA's current trader stock instead of an old copy of it, so items other mods add stay in it
- The Warfare log level now defaults to INFO

### Bug Fixes
- Fix place roles lost in the move to DLTX: the Sin mine is a base without a lair flag, misplaced entries are back on their own places, dropped lair and resource entries return, and the NPP North camp is a base again
- Fix patrols and recalls changing a squad another mod holds
- Fix clear-camp tasks (GAMMA) hopping camps and cancelling instead of completing
- Fix the log level and busyhands tracer settings being saved empty on a fresh install
- GAMMA: fix the new-game Warfare mode selector being hidden by No Extra Gamemode Options in New Game Menu
