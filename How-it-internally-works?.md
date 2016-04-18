This section contains information mainly intended for developers who want to help writing this mod.
It contains technical details about how this mod internally works.

##Cubic Chunks world type

This was not part of the original Tall Worlds Mod, but I wanted to add it for a few reasons:
 * To avoid possibly corrupting vanilla worlds when player acciedentaly loads them
 * To allow joining non Cubic Chunks servers
 * Because most of the code changes needed to do that are also needed to use Cubic Chunk only in some dimensions

##`Column` and `Cube`

Normally Minecraft uses `Chunk` class, which represents a 16x256x16 blocks pieces of terrain, and it has only X and Z coordinates. The idea of Cubic Chunks is to change chunk size to 16x16x16 and add Y coordinate to it. But that would require modifying huge sections of the code and would be incompatible with every mod that does anything in any way related to Chunks. And there would be no place to store data that only makes sense in terms of a single block column - like heightmap and biome array.

Instead, this mod makes `Chunk` infinite in height. Chunks are now simply containers for Cubic Chunks. In the code a Cubic Chunk is a `Cube`, and to avoid confusion the infinite height `Chunk` is called `Column`. 

Most of the `Chunk` class public interface remains (mostly) the same as in vanilla, with a few exceptions:

 * `public ExtendedBlockStorage[] getBlockStorageArray()`:

    This method makes no sense in Cubic Chunks. It returns reference to the internal `ExtendedBlockStorage` array which simply doesn't exist with Cubic Chunks. Currently it throws `UnsupportedOperationException`, but it may be required to implement it in the future as vanilla uses it in several places to iterate over all chunk sections.

 * `public void generateSkylightMap()`:

    Normally this method generates skylight. It's entirely replaced by LightingManager now. Currently it throws `UnsupportedOperationExceptopn` but it may be required to implement it for compatibility.

 * `public void populateChunk(IChunkProvider, IChunkGenerator)`:

    Populating a Column makes no sense as it has infinite height. Currently throws `UnsupportedOperationException` but it may be needed to implement it in the future to allow using vanilla terrain generator.

 * `public void setStorageArrays(ExtendedBlockStorage[])`:

    This method makes no sense with Cubic Chunks and will never be implemented. Currently throws `UnsupportedOperationException`.

 * `public void fillChunk(PacketBuffer, int, boolean)`:

    This method is used to decode `Chunk` data from a packet in vanilla. CubicChunks neer sends the whole `Column` at once, so it's not needed. Currently throws `UnsupportedOperationException`.

 * `public int[] getHeightMap()`:

    There is no heightmap array in current implementation of Column. Currently throws `UnsupportedOperationException`.

 * `public void setHeightMap(int[])`:

    Same as `getHeightMap()`

 * `public void removeInvalidTileEntity(BlockPos)`:

    Currently unimplemented because it's never used in Minecraft code. Throws `UnsupportedOperationException`.

There are also some methods that have ambiguous meaning with Cubic Chunks, their functionality have been moved somewhere else or is never needed anymore or that are in some other way problematic:

*TODO: list problematic methods*

####Something about naming

##Terrain generation

##Chunk loading
####Addresses
####Client-Server communication - sending block updates and chunk data
####CubePlayerManager

##Lighting - LightingManager, LightProcessors and OpacityIndex

##CubicChunkSystem class

##ASM 