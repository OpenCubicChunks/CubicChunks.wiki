This is meant to be the community maintained mod compatibility list. If people start abusing it, I will only allow certain people to access it. Don't remove this part. Always mention the exact cubic chunks build or commit hash used when testing, and the tested mod version. The mod list should be organized alphabetically by mod name.

Possible status list:
 * Early crash - it crashes before main menu
 * World load crash - crash when loading/creating the world
 * Ingame (unstable) - you get get into the game, but you can get crashes even when not using a specific mod feature
 * Ingame (stable) - the game doesn't crash as long as you don't use any mod blocks/items/features
 * Mostly stable - except a few specific features, the mod mostly works fine
 * Stable - Everything (except world generation in CustomCubic) works correctly



Mod list:

| Mod name    | Mod version | CC version  | Status             | Description |
| ----------- | ----------- | ----------- | ------------------ | ----------- |
| 1.12 Concrete | 1.0       | Any         | Stable             | Most mods that just add blocks are safe |
| AbyssalCraft | 1.9.4-pre4 | 615         | Ingame (stable)    | Crashes when return from mod dimension to Y>255 |
| Aether Legacy | 1.4       | (TODO)      | Mostly stable      | Problems returning from aether in earlier CC versions |
| BetterFonts | (TODO)      | Any         | Stable             | There is no conflict possible |
| BetterFPS   | 1.4.5       | Any         | Stable             | No obvious problems |
| Biomes O'Plenty | 6.2.0-2254 | 615      | Mostly Stable      | No change in Custom Cubic gen, BoP gen not tested |
| Buildcraft  | 7.99.3      | (TODO)      | (Mostly) Stable    | (TODO retest with latest) Needs more testing.<br>Quarry and mining well dig only down to y=0. No other issues known. |
| Cavern      | 1.7.9       | 615         | Ingame (unstable)  | Doesn't generate terrain in overworld above various Y levels. <br>Will freeze player on attempting to reach those heights |
| Chisel      | 0.0.9.13    | Any         | Stable             | |
| Corail Pillars | 2.0.0    | Any         | Stable             | This and its extension mods work |
| Dynamic Lights | (TODO)   | Any         | Stable             | Occasionally doesn't show lights, but that happens with torches anyway |
| Earthworks  | 1.3.2       | Any         | Stable             | |
| Ebon Arts   | 2.5.0a      | Any         | Stable             | |
| Elevator Mod | 1.3.2      | Any         | Stable             | Earlier versions don't work outside vanilla bounds |
| FoamFix     | (TODO)      | (TODO)      | Stable             | (TODO: retest/confirm again) Some features may need to be disabled) |
| Glazed Teracotta | 0.1.1  | Any         | Stable             | |
| Hardcore ORE | 0.0.23     | Any         | Stable             | |
| Infinity Chest (JPN) | 1.2.11 | Any     | Stable             | Great barrel mod, no obvious problems |
| Iron Chest  | 7.0.19.803  | Any         | Stable             | |
| Journeymap  | Recent      | Any         | Stable             | Map overwrites itself a lot, but waypoints are decent |
| Just Enough Items | 4.5.0.287 | Any     | Stable             | |
| Just Enough Resources | 0.6.1 | Any     | Stable             | |
| Malisis Doors | 5.2.0     | Any         | Mostly Stable      | Animations don't work above Y=2047, otherwise OK |
| Master Builders Mod | 1.7 | Any         | Stable             | No obvious problems |
| More Overlays | 1.12      | Any         | Stable             | Some earlier combinations of this and JEI crash |
| Mr. Crayfish's Furniture | 4.1.2 | Any  | Stable             | |
| Mr. Crayfish's Painting | 1.0.2 | Any   | Stable             | |
| Optifine    | Any version | Any version | Early crash        | This is not going to work |
| Ore Excavation | 1.3.95   | Any         | Mostly Stable      | Might occasionally not mine multiple blocks at once, but haven't been able to reproduce the bug |
| Personal Cars | 1.2       | Any         | Stable             | |
| Platforms   | 1.3.4       | 530         | Stable             | |
| Quark       | 1.2-92      | Any         | Mostly Stable      | Possible entity problems? <br>Might be caused by spawning lots of guardians |
| Skye's Donuts | 1.2.0     | Any         | Yummy              | |
| Skyland (Kegare's) | 1.4.0 | 615        | World Load Crash   | Not working |
| Tinker's Construct | 2.7.0.26 | 615     | (TODO)             | Needs lots of testing |
| Twilight Forest | 2.4.0   | 615         | Early Crash        | Too early a version of TF, probably wait for its alpha release |
| Utility Worlds | 1.1.0    | Any         | Stable             | Earlier versions of UW had problems returning from dimensions. <br>The mining world provides a way for other mods to generate ore |
| Void Craft  | 0.19.6      | 615         | Ingame (Stable)    | Crash on return from void to Y>255 |
| WAILA/HWYLA | 1.8.15      | Any         | Stable             | |
| Xaero's Minimap | 1.13    | Any         | Stable             | Waypoints are flawless, minimap less so |
| XTones      | 1.0.1-3     | Any         | Stable             | |

