[[gtChunk]] files are used along with [[gtZone]] and [[worldDir]] files. They contain a version that must match the version the game is expecting.

Load order of chunk from client:

- Importing chunk from serialized data...
- **<If unable to read due to unexpected format>** Imported file does not appear to be a world file
- **<When using version number too low>** You need to use a more current version of the software. Try SVN update with appropriate Loading chunk file v<version>.<revision> (code built for v<verison>.<revision>)
- **<Material numbers did not match up>** Invalid number of physics material ids <unsigned integer>
- **<Something was incorrect in the gtchunk>** Failed to read world chunk data
- **<MOPP listed had something incorrect>** Error while loading MOPP data: <string>
- ...chunk loading succeeded.

A Chunk is made up of node layers and those nodes can have sub layers. Some nodes are compressed as well.

# GTChunk Format
```csharp
GTChunkRoot Root;
GTChunkData DataBlocks[];
GTChunkDat2 Dat2Blocks[];
```

The chunk format contains a small index of data at the top followed by several compressed blocks of data.
The chunks are not loaded wholesale by the game, instead the index is parsed on map load and the references to the compressed blocks of data that it contains are stored, which are in turn used to load and unload blocks on demand.
The blocks represent chunk data at different levels of detail.

Chunks have 5 levels of detail.
The levels of detail range from 0 to 4 with 0 being the lowest and 4 being the highest.

For each level of detail, the chunk format contains 1 "shared" block of data and multiple additional "SubChunks" of data.
Think of the area of the chunk as segmented into several smaller parts.
At the highest level of detail, the chunk is made up out of 64 SubChunks.
As the level of detail decreases, at lower level of detail fewer such partitions are made.

As you traverse the game world, the game will dynamically load and replace chunks and SubChunks based on your distance and their bounding boxes.
Some of the data within the blocks can therefore be presumed to have reference ids that help the game client figure out how to replace certain sub parts of data as it loads in more or less detailed versions.

The level of detail partitions are as follows:
| LOD          | SubChunks    |
| -----------  | -------------|
| 0            | 1            |
| 1            | 1            |
| 2            | 4            |
| 3            | 16           |
| 4            | 64           |

At LOD 4, SubChunks are referred to in the following way in-game, with 0x0 representing the bottom left corner:

|   | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| - | --- | --- | --- | --- | --- | --- | --- | --- |
| 7 | 0x7 | 1x7 | 2x7 | 3x7 | 4x7 | 5x7 | 6x7 | 7x7 |
| 6 | 0x6 | 1x6 | 2x6 | 3x6 | 4x6 | 5x6 | 6x6 | 7x6 |
| 5 | 0x5 | 1x5 | 2x5 | 3x5 | 4x5 | 5x5 | 6x5 | 7x5 |
| 4 | 0x4 | 1x4 | 2x4 | 3x4 | 4x4 | 5x4 | 6x4 | 7x4 |
| 3 | 0x3 | 1x3 | 2x3 | 3x3 | 4x3 | 5x3 | 6x3 | 7x3 |
| 2 | 0x2 | 1x2 | 2x2 | 3x2 | 4x2 | 5x2 | 6x2 | 7x2 |
| 1 | 0x1 | 1x1 | 2x1 | 3x1 | 4x1 | 5x1 | 6x1 | 7x1 |
| 0 | 0x0 | 1x0 | 2x0 | 3x0 | 4x0 | 5x0 | 6x0 | 7x0 |

The data blocks are compressed, the shared blocks using Deflate and the SubChunk blocks using LZMA.
This is indicated with the shared blocks using "DATA" as the magic and the SubChunk blocks using "DAT2".

Within the data blocks are layer/nodes parsed in the same manner as the root/index and zone layer, described in the next section.

<details>
  <summary>Although ultimately the index lists the data offsets, the chunks all store the data in the following order: </summary>
  
  | Data                    |
  | ----------------------- |
  | Root/Index              |
  | LOD-0 Shared Data       |
  | LOD-0 SubChunk 0x0 Data |
  | LOD-1 Shared Data       |
  | LOD-1 SubChunk 0x0 Data |
  | LOD-2 Shared Data       |
  | LOD-2 SubChunk 0x0 Data |
  | LOD-2 SubChunk 1x0 Data |
  | LOD-2 SubChunk 0x1 Data |
  | LOD-2 SubChunk 1x1 Data |
  | LOD-3 SubChunk 0x0 Data |
  | LOD-3 SubChunk 1x0 Data |
  | LOD-3 SubChunk 2x0 Data |
  | LOD-3 SubChunk 3x0 Data |
  | LOD-3 SubChunk 0x1 Data |
  | LOD-3 SubChunk 1x1 Data |
  | LOD-3 SubChunk 2x1 Data |
  | LOD-3 SubChunk 3x1 Data |
  | LOD-3 SubChunk 0x2 Data |
  | LOD-3 SubChunk 1x2 Data |
  | LOD-3 SubChunk 2x2 Data |
  | LOD-3 SubChunk 3x2 Data |
  | LOD-3 SubChunk 0x3 Data |
  | LOD-3 SubChunk 1x3 Data |
  | LOD-3 SubChunk 2x3 Data |
  | LOD-3 SubChunk 3x3 Data |
  | LOD-4 Shared Data       |
  | LOD-4 SubChunk 0x0 Data |
  | LOD-4 SubChunk 1x0 Data |
  | LOD-4 SubChunk 2x0 Data |
  | LOD-4 SubChunk 3x0 Data |
  | LOD-4 SubChunk 4x0 Data |
  | LOD-4 SubChunk 5x0 Data |
  | LOD-4 SubChunk 6x0 Data |
  | LOD-4 SubChunk 7x0 Data |
  | LOD-4 SubChunk 0x1 Data |
  | LOD-4 SubChunk 1x1 Data |
  | LOD-4 SubChunk 2x1 Data |
  | LOD-4 SubChunk 3x1 Data |
  | LOD-4 SubChunk 4x1 Data |
  | LOD-4 SubChunk 5x1 Data |
  | LOD-4 SubChunk 6x1 Data |
  | LOD-4 SubChunk 7x1 Data |
  | LOD-4 SubChunk 0x2 Data |
  | LOD-4 SubChunk 1x2 Data |
  | LOD-4 SubChunk 2x2 Data |
  | LOD-4 SubChunk 3x2 Data |
  | LOD-4 SubChunk 4x2 Data |
  | LOD-4 SubChunk 5x2 Data |
  | LOD-4 SubChunk 6x2 Data |
  | LOD-4 SubChunk 7x2 Data |
  | LOD-4 SubChunk 0x3 Data |
  | LOD-4 SubChunk 1x3 Data |
  | LOD-4 SubChunk 2x3 Data |
  | LOD-4 SubChunk 3x3 Data |
  | LOD-4 SubChunk 4x3 Data |
  | LOD-4 SubChunk 5x3 Data |
  | LOD-4 SubChunk 6x3 Data |
  | LOD-4 SubChunk 7x3 Data |
  | LOD-4 SubChunk 0x4 Data |
  | LOD-4 SubChunk 1x4 Data |
  | LOD-4 SubChunk 2x4 Data |
  | LOD-4 SubChunk 3x4 Data |
  | LOD-4 SubChunk 4x4 Data |
  | LOD-4 SubChunk 5x4 Data |
  | LOD-4 SubChunk 6x4 Data |
  | LOD-4 SubChunk 7x4 Data |
  | LOD-4 SubChunk 0x5 Data |
  | LOD-4 SubChunk 1x5 Data |
  | LOD-4 SubChunk 2x5 Data |
  | LOD-4 SubChunk 3x5 Data |
  | LOD-4 SubChunk 4x5 Data |
  | LOD-4 SubChunk 5x5 Data |
  | LOD-4 SubChunk 6x5 Data |
  | LOD-4 SubChunk 7x5 Data |
  | LOD-4 SubChunk 0x6 Data |
  | LOD-4 SubChunk 1x6 Data |
  | LOD-4 SubChunk 2x6 Data |
  | LOD-4 SubChunk 3x6 Data |
  | LOD-4 SubChunk 4x6 Data |
  | LOD-4 SubChunk 5x6 Data |
  | LOD-4 SubChunk 6x6 Data |
  | LOD-4 SubChunk 7x6 Data |
  | LOD-4 SubChunk 0x7 Data |
  | LOD-4 SubChunk 1x7 Data |
  | LOD-4 SubChunk 2x7 Data |
  | LOD-4 SubChunk 3x7 Data |
  | LOD-4 SubChunk 4x7 Data |
  | LOD-4 SubChunk 5x7 Data |
  | LOD-4 SubChunk 6x7 Data |
  | LOD-4 SubChunk 7x7 Data |
</details>

# Layer (node) Types
## Index / Root
The following nodes only occur at the top of the file and describe where to find the rest of the data.
| Name              | ID                  | Parent            | Description                    |
| ----------------- | ------------------- | ----------------- | ------------------------------ |
| GTChunkRoot       | `0x000400` (262144) |                   | Root node of the index.         |
| GTChunkLod        | `0x010400` (262145) | GTChunkRoot       | Represents a LOD, contains offset and size for Shared Data.  |
| GTChunkSubChunk   | `0x020400` (262146) | GTChunkLod        | Represents a SubChunk, contains its offset, size and bounds. |

## Data
The following nodes occur as part of the data blocks.
| Name               | ID                  | Description                    |
| ------------------ | ------------------- | ------------------------------ |
| TerrainChunk       | `0x040100` (262400) | Contains child nodes for the visual representation of the base terrain. |
| CollisionGeometry  | `0x040101` (262401) | Only appears on LOD 3. Collision data for terrain and static objects. One node per SubChunk. |
| CollisionGeometry3 | `0x040103` (262403) | Only appears on LOD 3. Additional collision data, possibly for invisible blockers. |
| CollisionGeometry2 | `0x040105` (262405) | Only appears on LOD 3. Additional collision data, for water volumes and maybe more. |
| Props              | `0x040200` (262656) | Contains child nodes for additional elements to add such as lights, particle effects, audio, statically placed monster models, etc.  |
| WaterObjectChunk   | `0x040208` (262664) | Visual representation of certain water elements local to the chunk. |
| GeometryTree       | `0x040210` (262672) | Visual representation of static objects. Data within the nodes is split into 64 segments representing the full chunk area. At low LOD a single node will contain all segments while at higher LOD the nodes are split out over the SubChunks only containing their respective segments. |


## 010 Editor Templates

- [gtchunk.bt](https://github.com/themeldingwars/Documentation/blob/master/010%20Templates/gtchunk.bt)
- [gtchunk.payload.bt](https://github.com/themeldingwars/Documentation/blob/master/010%20Templates/gtchunk.payload.bt)
- [_common_gtlayer.bt](https://github.com/themeldingwars/Documentation/blob/master/010%20Templates/_common_gtlayer.bt)

## Implementations

- Reader and Writer have been implemented in FauFau: [GtChunk.cs](https://github.com/themeldingwars/FauFau/blob/master/FauFau/Formats/GtChunk.cs)