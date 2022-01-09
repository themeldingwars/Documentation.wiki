The [[zone]] files contain all the necessary zone/region/map information

A Zone in Firefall is the map you play in, eg New Eden, Devils Tusk.</br>
The Zone file contains layers for the whole area and links to the gtchunks for the terrain and finer more localized data.

## Getting the chunks for the zone
To get the list of chunks for a zone, look under the `ChunkRefParent` for the `ChunkZoneRange` and get the `CubeFaceId` from it.</br>
Then get all the `ChunkRef` or `ChunkRef2` nodes and get the `X` and `Y` values from them.</br>
The name can be made from this data like this. `{CubeFaceId}_{X}_{Y}.gtchunk`, the `X` and `Y` are per `ChunkRef` or `ChunkRef2`.</br>
The chunk files are found in a sub folder called `chunks` in the same folder as the zone files.

# Format
The format of the Zone file is made up of a header and then a series of layers(or called nodes) that can have sub layers.

```csharp
uint        Magic;    
int         Version;  
ulong       Timestamp;
string      Name;
RootLayer   Root;
```

## Layer Node Format
```csharp
ulong   NodeMarker;
int     NodeId;
int     Length;
byte[] NodeData;
Layer[] SubLayers;
```

A layer starts with a market of `0x12ED5A12ED5B12ED` following that is an `int` for the node type id and another `int` for the length of the layer. </br>
Inside the layer can be layer data and sub layers.</br>
The layer data comes before the sublayers, and can be found if you scan from the offset of the `Length` item in the current layer to the next layer marker or the end of the layer data.</br>

The GtChunks use the same layer format but with different ids.

# Layer (node) Types

| Name               | ID                 | Description                                                    |
| ------------------ | ------------------ | :------------------------------------------------------------- |
| Root               | `0x30000` (196608) | Base layer                                                     |
| SkyboxRecord       | `0x20000` (196608) | Skybox Record                                                  |
| DefaultEnviroment  | `0x20100` (131328) | Default Environment                                             |
| EnviromentPropData | `0x50001` (327681) | Environment Prop Data                                           |
| ChunkRefParent     | `0x20400` (132096) | Parent layer for the chunk references                          |
| ChunkRef           | `0x10100` (65792)  | A reference to a gtchunk                                       |
| ChunkRef2          | `0x10101` (65793)  | A reference to a gtchunk                                       |
| ChunkZoneRange     | `0x10000` (65536)  | References the zones cube face record used int eh chunks names |

## 010 Editor Template

- [zone.bt](https://github.com/themeldingwars/Documentation/blob/master/010%20Templates/zone.bt)

## Implementations

- Reader has been implemented in FauFau: [Zone.cs](https://github.com/themeldingwars/FauFau/blob/master/FauFau/Formats/Zone.cs)