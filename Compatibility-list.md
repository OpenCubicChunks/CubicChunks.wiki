This is meant to be the community maintained mod compatibility list. If people start abusing it, I will only allow certain people to access it. Don't remove this part. Always mention the exact cubic chunks build or commit hash used when testing, and the tested mod version. The mod list should be organized alphabetically by mod name. Don't specify version "Any" unless you really are absolutely sure there is nothing in cubic chunks that could break this mod.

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
| 1.12 Concrete | 1.0       | Any        | Stable             | Most mods that just add blocks are safe |
| AbyssalCraft | 1.9.4-pre4 | 615         | Ingame (stable)    | Crashes when return from mod dimension to Y>255 |
| Aether Legacy | 1.4       | (TODO)      | Mostly stable      | Problems returning from aether in earlier CC versions |
| BetterFonts | 1.7.4       | Any         | Stable             | There is no conflict possible |
| BetterFPS   | 1.4.5       | 625         | Stable             | No obvious problems |
| Biomes O'Plenty | 6.2.0-2254 | 625      | Mostly Stable      | No change in Custom Cubic gen, BoP gen not tested |
| Bloodmoon  | 1.5.1        | 689         | Stable             | More testing needed. Does not crash, but haven't seen a blood moon yet. |
| Buildcraft  | 7.99.3      | (TODO)      | (Mostly) Stable    | (TODO retest with latest) Needs more testing.<br>Quarry and mining well dig only down to y=0. No other issues known. |
| Cavern      | 1.7.9       | 615         | Ingame (unstable)  | Doesn't generate terrain in overworld above various Y levels. <br>Will freeze player on attempting to reach those heights |
| Chisel      | 0.0.9.13    | 625         | Stable             | |
| Corail Pillars | 2.0.0    | ?           | Stable             | This and its extension mods work |
| Diamond Glass | 1.1.0     | 689         | Stable             | |
| Dynamic Lights | (TODO)   | 625         | Stable             | Occasionally doesn't show lights, but that can happen with torches anyway. Not needed if use Optifine. |
| Earthworks  | 1.3.2       | ?           | Stable             | |
| Ebon Arts   | 2.5.0a      | ?           | Stable             | |
| Elevator Mod | 1.3.2      | Any         | Stable             | Earlier versions don't work outside vanilla bounds |
| FoamFix     | (TODO)      | (TODO)      | Stable             | (TODO: retest/confirm again) Some features may need to be disabled) |
| Glazed Teracotta | 0.1.1  | 625         | Stable             | |
| Hardcore ORE | 0.0.23     | Any         | Stable             | |
| Infinity Chest (JPN) | 1.2.11 | 625       | Stable             | Great barrel mod, no obvious problems |
| Iron Chest  | 7.0.19.803  | 615         | Stable             | |
| Journeymap  | Recent      | ?           | Stable             | Map overwrites itself a lot, but waypoints are decent |
| Just Enough Items | 4.5.0.287 | Any     | Stable             | |
| Just Enough Pattern Banners | 1.2 | 689 | Stable             | |
| Just Enough Resources | 0.6.1 | ?       | Stable             | |
| Lever & Button Lights | 1.3 | 689       | Stable             | |
| Malisis Doors | 6.1.3     | 689         | Mostly Stable      | Animations don't work above Y=2047; some doors can't be doubled; otherwise OK |
| Master Builders Mod | 1.7 | ?           | Stable             | No obvious problems |
| Modern Lights | 1.0.3     | 689         | Stable             | |
| More Overlays | 1.12      | 689         | Mostly Stable      | Doesn't work below Y=0 |
| Mr. Crayfish's Furniture | 4.1.2 | ?    | Stable             | |
| Mr. Crayfish's Painting | 1.0.2 | ?     | Stable             | |
| Mystcraft | 0.13.2.00     | 685         | Ingame (unstable)  | Going to and coming back from the worlds, and loading more chunks once traveled there, is problematic |
| Optifine    | Any         | 640+        | Stable             | Some shaders also work; Sildur's recommended |
| Ore Excavation | 1.3.95   | ?           | Mostly Stable      | Might occasionally not mine multiple blocks at once, possibly in connected chunks, but haven't been able to reproduce the bug |
| Personal Cars | 1.2       | ?           | Stable             | |
| Platforms   | 1.3.4       | 530         | Stable             | |
| Quark       | 1.2-93      | 689         | Stable      | |
| Skye's Donuts | 1.2.0     | Any         | Yummy              | |
| Skyland (Kegare's) | 1.4.0 | 615        | World Load Crash   | Not working |
| Tinker's Construct | 2.7.0.26 | 615     | (TODO)             | Needs lots of testing |
| Twilight Forest | 2.4.0   | 625         | Ingame (stable)    | Game freeze on return from twilight forest to Y>255 |
| Utility Worlds | 1.1.0    | ?           | Stable             | Earlier versions of UW had problems returning from dimensions. <br>The mining world provides a way for other mods to generate ore |
| Void Craft  | 0.19.6      | 615         | Ingame (Stable)    | Crash on return from void to Y>255 |
| WAILA/HWYLA | 1.8.15      | Any         | Stable             | |
| Xaero's Minimap | 1.13.5  | 689         | Stable             | Waypoints and radar are flawless, minimap less so |
| XTones      | 1.0.1-3     | ?           | Stable             | |

