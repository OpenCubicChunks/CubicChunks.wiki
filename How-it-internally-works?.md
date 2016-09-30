This section contains information mainly intended for developers who want to help writing this mod.
It contains technical details about how this mod internally works.

##Cubic Chunks world type

This was not part of the original Tall Worlds Mod, but I wanted to add it for a few reasons:
 * To avoid possibly corrupting vanilla worlds when player acciedentaly loads them
 * To allow joining non Cubic Chunks servers
 * Because most of the code changes needed to do that are also needed to use Cubic Chunk only in some dimensions

##`Column` and `Cube`

Normally Minecraft uses `Chunk` class, which represents a 16x256x16 blocks pieces of terrain, and it has only X and Z coordinates. The idea of Cubic Chunks is to change chunk size to 16x16x16 and add Y coordinate to it. But that would require modifying huge sections of the code and would be incompatible with every mod that does anything in any way related to Chunks. And there would be no place to store data that only makes sense in terms of a single block column - like heightmap and biome array.

Instead, this mod makes `Chunk` height ~~infinite~~ unbounded. Chunks are now simply containers for Cubic Chunks. In the code a Cubic Chunk is a `Cube`, and to avoid confusion the infinite `Chunk` is called `Column`. 

Most of the `Chunk` class public interface remains (mostly) the same as in vanilla. Here is general overview of changes and their interactions with vanilla/forge:

 * `public ExtendedBlockStorage[] getBlockStorageArray()` - this method is implemented because Minecraft block ticking code uses it. Minecraft already ticks blocks per cube, and for the code that does it - the order of entries in that array doesn't matter. These entries can also be null. So entries retirned by Cubic Chunks version of this method aren't in any specific order.

 * `public void generateSkylightMap()` - does nothing, heightmap is handled differently. May be changed in the future.

 * `public void populateChunk(IChunkProvider, IChunkGenerator)` - unsupported, may be readded for compatibility

 * `public void setStorageArrays(ExtendedBlockStorage[])` - unsupported

 * `public void fillChunk(PacketBuffer, int, boolean)` - unsupported, used by vanilla to fill chunk from packet data

 * `public int[] getHeightMap()` - Currently returns internal heightmap from Opacity Index. Modifying values in that array is a bad idea.

 * `public void setHeightMap(int[])` - currently unsupported

 * `public void removeInvalidTileEntity(BlockPos)` - unsupported because it's never used.

There are also some methods that have ambiguous meaning with Cubic Chunks, their functionality have been moved somewhere else or is never needed anymore or that are in some other way problematic:

*TODO: list problematic methods*

####Something about naming

#####Coordinates:

When referring to different types coordinates it's very easy to get confused if all of them are named `z`, `y` and `z`. To avoid that each type of coordinate has different name in code:
 * Block coordinate in the world: `blockX`, `blockY`, `blockZ` (in older parts of code also `xAbs`, `yAbs`, `zAbs`) 
 * Cube/Column coordinates in the world: `cubeX`, `cubeY`, `cubeZ` (in older parts of code also `chunkX`/`chunkZ` and `columnX`/`columnZ`)
 * Block position within column/cube: `localX`, `localY`, `localZ` (in older parts of code also `xRel`, `yRel`, `zRel`)
 * Block/Chunk position relative to something else should also be named to avoid confusion

#####Some class names:

Some class names are different than MCP names:
 * `ChunkProviderClient` and `ChunkProviderServer` - these are names `ClientCubeCache` and `ServerCubeCache`
There is no class that extends `ChunkProviderOverworld`, terrain generation is handled differently.

##Terrain generation

Note: Terrain generation is currently changing very quickly, this information is very likely to become outdated very soon

Terrain generation is a bit more complicated with Cubic Chunks, and it quickly became impossible to handle it the same way as vanilla.

CubicChunks mod adds something called Generation Pipeline. It tries to generate as many cubes as possible within 40ms/tick. There are currently 5 generation stages (technically 6):
 * TERRAIN - generates basic terrain shape (stone and ocean water blocks)
 * SURFACE - replaces surface stone blocks with biome specific blocks (dirt/grass/sand)
 * FEATURES - currently generates only caves and ravines
 * LIGHTING - calculates lightinng
 * POPULATION - generates trees, ores and other features. Currently inactive in CutsomCubic world type
 * LIVE - cube doesn't need further processing

There are currently 3 different Cubic world types, each of them generates terrain differently:
 * CustomCubic - this is mostly unfinished terrain generator, populator is currently not used due to performance issues (population hasn't been tested with 1.9).
 * FlatCubic - currently not configurable superflat world with infinite depth. Uses only TERRAIN and LIGHTING stages, all other stages have NullProcessor.
 * VanillaCubic - a hack to allow generating vanilla terrain, uses only TERRAIN, LIGHTING and POPULATION stages.

There is also a small thing called ColumnGenerator that generates biome data.

##Chunk loading
####Addresses and MapDB
CubicChunks uses MapDB library for cube/column data storage. At the time Cuchaz started writing CubicChunks MapDB only supported primitives as keys in the database (it may support objects now). So to keep it fast and simple Cuchaz decided to use `long` as key - the long value called cube address stores cube location. You can read more about it in in [AddressTools class](https://github.com/Barteks2x/CubicChunks/blob/90daa1ccc1cb56ac1c6cdc18f35f7d71b777c1e1/src/main/java/cubicchunks/util/AddressTools.java#L27).

####Client-Server communication - sending block updates and chunk data
Minecraft block update packets use a single byte to store height. It means that CubicChunks mod needs to use custom packets to send block updates. It generally works the same way as in vanilla, except that custom packets are used.

Sending Chunk/Cube data also needs custom packets - there is PacketCube, PacketColunn, PacketUnloadCube and PacketUnloadColumn.

####CubePlayerManager

Vanilla PlayerManager manages loading and unloading chunks as players move in the world. This class is replaced with implementation that loads and unloads Cubes and Columns instead of Chunks.

##Lighting - LightingManager, LightProcessors and OpacityIndex

//TODO: Lighting

##ASM/Mixin

Some things in CubicChunks mod require modifying vanilla code. CubicChunks uses [Mixin](https://github.com/SpongePowered/Mixin/wiki) library to do that. 
//TODO: More about mixin