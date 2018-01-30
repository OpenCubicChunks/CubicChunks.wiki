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
| 1.12 Concrete | 1.0       | Any         | Stable             | Most mods that just add blocks are safe |
| AbyssalCraft | 1.9.4-pre4 | 698         | (TODO)             | Needs testing to see it works now |
| Aether Legacy | 1.4       | 698         | Stable             | |
| BetterFonts | 1.7.4       | Any         | Stable             | There is no conflict possible |
| BetterFPS   | 1.4.5       | 773         | Stable             | No obvious problems |
| Biomes O'Plenty | 6.2.0-2254 | 625      | Mostly Stable      | No change in Custom Cubic gen, BoP gen not tested |
| Bloodmoon  | 1.5.1        | 723         | Stable             | Moon turns red but no changes to mob spawning in CustomCubic | 
| Buildcraft  | 7.99.3      | 711         | (Mostly) Stable    | Needs more testing.<br>Quarry and mining well dig only down to y=0. No other issues known. |
| Cavern      | 1.8.3       | 773         | Early Crash        | |
| ChickenChunks | 1.12.2-2.4.1.71    | 809| Not Working | No crash, but no loaded chunks either.|
| Chisel      | 0.0.9.13    | 773         | Stable             | |
| chiselsandbits | 14.11    | 809         | Stable             | |
| Chunk Animator | 1.12.2        | Any (?)     | Stable             | Individual cubes animate correctly, up / down animation modes may not work well
| Compressed Blocks | 1.3   | 698         | Stable             | |
| Corail Pillars | 2.0.0    | ?           | Stable             | This and its extension mods work |
| Diamond Glass | 1.1.0     | 773         | Stable             | |
| Dynamic Lights | (TODO)   | 625         | Stable             | Occasionally doesn't show lights, but that can happen with torches anyway. Not needed if use Optifine. |
| Earthworks  | 1.3.2       | 773         | Stable             | |
| Ebon Arts   | 2.5.0a      | 723         | Stable             | |
| Elevator Mod | 1.3.2      | 711         | Stable             | 1.11.x version works, others not tested outside vanilla bounds |
| FoamFix     | (TODO)      | (TODO)      | Stable             | (TODO: retest/confirm again) Some features may need to be disabled) |
| Glazed Terracotta | 0.1.1 | 625         | Stable             | |
| Hardcore ORE | 0.0.8c     | 773         | Stable             | |
| Immersive Engineering | 0.12-76     | 809 | Stable           | tools not tested yet |
| Immersive Petroleum| 1.12.2-1.1.6     | 809 | Mostly Stable           | breaking the distillation tower causes a crash; otherwise fine |
| Infinity Chest (JPN) | 1.2.11 | 711     | Stable             | Great barrel mod, no obvious problems |
| Iron Chest  | 7.0.34.820  | 773         | Stable             | |
| Journeymap  | Recent      | ?           | Stable             | Map overwrites itself a lot, but waypoints are decent |
| Just Enough Items | 4.8.0.105 | 773     | Stable             | |
| Just Enough Pattern Banners | 1.2.1 | 773 | Stable           | |
| Just Enough Resources | 0.8.4 | 773     | Stable             | |
| Lever & Button Lights | 1.3 | 689       | Stable             | |
| Malisis Doors | 7.1.0     | 773         | Mostly Stable      | Animations don't work above Y=2047; some doors can't be doubled; otherwise OK |
| Master Builders Mod | 1.7 | ?           | Stable             | No obvious problems |
| Modern Lights | 1.0.3     | 773         | Stable             | |
| More Overlays | 1.12      | 773         | Mostly Stable      | Doesn't work below Y=0 |
| Mr. Crayfish's Furniture | 4.1.5 | 773  | Stable             | |
| Mr. Crayfish's Painting | 1.0.2 | 711   | Stable             | |
| Mystcraft | 0.13.2.00     | 698         | Ingame (unstable)  | Chunks don't load beyond a certain range from entrance; can't leave dimension |
| Open Glider | 1.0.0       | 698         | Stable             | |
| Optifine    | Any         | 640+        | Stable             | Some shaders also work; Sildur's recommended |
| Ore Excavation | 1.4.109  | 773         | Mostly Stable      | Occasionally doesn't mine multiple blocks at once, possibly in connected chunks |
| Personal Cars | 1.4       | 773         | Stable             | |
| Platforms   | 1.3.4       | 773         | Stable             | |
| Quantum Storage | 4.4.3   | 773         | Stable             | |
| Quark       | 1.3-112     | 773         | Stable             | |
| Signals | 1.12.2-1.2.0-3     | 809         | Stable             | Signals/Itemhopper/Stations/Routing tested|
| Skye's Donuts | 1.2.0     | Any         | Yummy              | |
| Skyland (Kegare's) | (TODO) | (TODO)    | (TODO)             | Wasn't working in 615; needs testing in later build |
| Sugi Forest | (TODO)      | (TODO)      | (TODO)             | Needs testing |
| Tinker's Construct | 2.7.0.26 | 615     | (TODO)             | Needs lots of testing |
| Twilight Forest | 3.3.202 | 773         | Stable             | |
| Utility Worlds | 1.1.0    | 773         | Stable             | The mining world provides a way for other mods to generate ore |
| Void Craft  | 0.19.6      | 698         | Stable             | |
| WAILA/HWYLA | 1.8.20      | Any         | Stable             | |
| WallpaperCraft | 1.06     | 723         | Stable             | |
| Xaero's Minimap | 1.14    | 773         | Stable             | Waypoints and radar are flawless, minimap less so |
| XTones      | 1.0.6-9     | 773         | Stable             | |
