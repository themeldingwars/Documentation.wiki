These file are a listing of the [[worldMap]] chunks for the mini map.

## 010 Editor Template

- [worldDir.bt](https://github.com/themeldingwars/Documentation/blob/master/010%20Templates/worldDir.bt)

## Format

### Header

```
int Unknown;
int Unknown2;
char[] Magic; // 4
int Version;
byte NumChunkDefs;
int Unknown4;
FString Path;
int Unknown5;
```

### Chunk Definition

```
int x, y;
FString ChunkName; // eg. 1_08_0000030184_opt.worldMap
int Unknown;
int Unknown2;

int ChunkName1, ChunkName2, ChunkName3; // 1, 8, 30184

int Unknown3;

float x2, y2, z2;
float x3, y3, z3;
float x4, y4, z4;
```

### Sample Output

```
[10:38:28][WorldDir] Opening file: F:\Games\Firefall_Public_Test\system\maps\12.worldDir
[10:38:28][WorldDir] Header: Unknown: 0.00
 Unknown2: 97.00
 Magic: WMAP
 Version: 3.00
 NumChunkDefs: 5.00
 Unknown4: 0.00
 path: \\s-us-nfs-3\ToolsData\Environments\stabilization\BakedData\all_users\world
 Unknown5: 590.00
[10:38:28][WorldDir] 
Reading Chunk defs:
-----------------------------------------------
[10:38:28][WorldDir] ChunkDef: Pos: (x: 100, y: 89)
		ChunkName: 5_10_0000259802_opt.worldMap
		Unknown: 0.00 Unknown2: 18,650.00
		ChunkName1: 5.00
		ChunkName2: 10.00
		ChunkName3: 259,802.00
		x2: -512.00
		y2: -512.00
		z2: 0.00
		x3: 512.00
		y3: 512.00
		z3: 0.00
		x4: -512.00
		y4: -512.00
		z4: 1,024.00
[10:38:28][WorldDir] ChunkDef: Pos: (x: 100, y: 89)
		ChunkName: 5_11_0000259802_opt.worldMap
		Unknown: 0.00 Unknown2: 11,822.00
		ChunkName1: 5.00
		ChunkName2: 11.00
		ChunkName3: 259,802.00
		x2: -256.00
		y2: -256.00
		z2: 0.00
		x3: 256.00
		y3: 256.00
		z3: 0.00
		x4: -256.00
		y4: -256.00
		z4: 512.00
[10:38:28][WorldDir] ChunkDef: Pos: (x: 100, y: 89)
		ChunkName: 5_08_0000063194_opt.worldMap
		Unknown: 0.00 Unknown2: 38,218.00
		ChunkName1: 5.00
		ChunkName2: 8.00
		ChunkName3: 63,194.00
		x2: -2,048.00
		y2: -2,048.00
		z2: 0.00
		x3: 2,048.00
		y3: 2,048.00
		z3: 0.00
		x4: -2,048.00
		y4: -2,048.00
		z4: 4,096.00
[10:38:28][WorldDir] ChunkDef: Pos: (x: 100, y: 89)
		ChunkName: 5_09_0000259802_opt.worldMap
		Unknown: 0.00 Unknown2: 26,356.00
		ChunkName1: 5.00
		ChunkName2: 9.00
		ChunkName3: 259,802.00
		x2: -1,024.00
		y2: -1,024.00
		z2: 0.00
		x3: 1,024.00
		y3: 1,024.00
		z3: 0.00
		x4: -1,024.00
		y4: -1,024.00
		z4: 2,048.00
[10:38:28][WorldDir] ChunkDef: Pos: (x: 100, y: 89)
		ChunkName: 5_07_0000014042_opt.worldMap
		Unknown: 0.00 Unknown2: 45,008.00
		ChunkName1: 5.00
		ChunkName2: 7.00
		ChunkName3: 14,042.00
		x2: -4,096.00
		y2: -4,096.00
		z2: 0.00
		x3: 4,096.00
		y3: 4,096.00
		z3: 0.00
		x4: -4,096.00
		y4: -4,096.00
		z4: 8,192.00
```