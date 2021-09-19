[[gtChunk]] files are used along with [[gtZone]] and [[worldDir]] files. They contain a version that must match the version the game is expecting.

Load order of chunk from client:

- Importing chunk from serialized data...
- **<If unable to read due to unexpected format>** Imported file does not appear to be a world file
- **<When using version number too low>** You need to use a more current version of the software. Try SVN update with appropriate Loading chunk file v<version>.<revision> (code built for v<verison>.<revision>)
- **<Material numbers did not match up>** Invalid number of physics material ids <unsigned integer>
- **<Something was incorrect in the gtchunk>** Failed to read world chunk data
- **<MOPP listed had something incorrect>** Error while loading MOPP data: <string>
- ...chunk loading succeeded.

Chunks have a maximum bounds size. Unsure of what exactly that size is though. When a chunk exceeds the maximum bounds the following error is returned.
Chunk <integer (%i)>_<sequential integer (%04i)>_<sequential integer (%04i)> exceeds maximum bounds size. Please run Scene Validator in Forge!

## 010 Editor Templates

- [gtchunk.bt](https://github.com/themeldingwars/Documentation/blob/master/010%20Templates/gtchunk.bt)
- [gtchunk.payload.bt](https://github.com/themeldingwars/Documentation/blob/master/010%20Templates/gtchunk.payload.bt)

## Implementations

- Reader and Writer have been implemented in FauFau: [GtChunk.cs](https://github.com/themeldingwars/FauFau/blob/master/FauFau/Formats/GtChunk.cs)