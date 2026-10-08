Static Database, `clientdb.sd2` located in `system/db` is the database file that contains the stats and item info for the items and entities in the game.

It replaced the older [[SDB]] format. The biggest practical difference between the two is that
`.sdb` stores table and column *names*, while `.sd2` stores only 32 bit hashes of them, which
is why a name cracker like [Brutus](https://github.com/themeldingwars/Brutus) exists.

## Implementations

- Reader and Writer have been implemented in FauFau: [StaticDB.cs](https://github.com/themeldingwars/FauFau/blob/master/FauFau/Formats/StaticDB.cs). It was checked against the 1297, 1623 and 1962 databases and the 1962 client.

## Tools

- [Brutus](https://github.com/themeldingwars/Brutus) - A SDB table & field name cracker
- [SDBrowser](https://github.com/themeldingwars/SDBrowser) - Browser for Firefalls Static Database

## Known File Info

* Magic is `0xDA7ABA5E`, "DATABASE" in leetspeak. Read as a signed `int32` that is `-629,491,106`
* The most recent file version is `12`, see [Version History](#version-history)
* The payload is zlib deflate, and is additionally obfuscated, see [Obfuscation](#obfuscation)

## Structure

A `.sd2` is a 128 byte header followed by a single obfuscated, compressed payload. Everything
else, all the tables, rows and pooled values, lives inside that one payload.

```
Header               128 bytes
  Payload            obfuscated with MT19937, then:
    Compression header
    zlib stream, which inflates to:
      Memory version + table count
      TableInfo   [tableCount]
      FieldInfo   [numFields] per table
      RowInfo     [tableCount]
      Pool offset
      Row data
      Pool data
```

### Header

Always 128 bytes long.

| Field           | Type        | Notes                                                    |
| --------------- | ----------- | -------------------------------------------------------- |
| `magic`         | `uint32`    | `0xDA7ABA5E`                                             |
| `version`       | `uint32`    | File version, `7` to `12`                                |
| `payloadSize`   | `uint32`    | Size of everything after the header                      |
| `flags`         | `uint32`    | See [Flags](#flags)                                      |
| `timestamp`     | `uint64`    | Unix epoch in **micro**seconds                           |
| `firefallPatch` | `char[104]` | e.g. `beta-1869`, ascii, null terminated and zero padded |

### Flags

| Bit | Value  | Name             | Notes                                                                |
| --- | ------ | ---------------- | -------------------------------------------------------------------- |
| 0   | `0x01` | `ObfuscatedPool` | The whole payload is XOR obfuscated, see [Obfuscation](#obfuscation) |
| 1   | `0x02` | `BigEndian`      | Not seen set                                                         |
| 2   | `0x04` | `Compressed`     |                                                                      |
| 3   | `0x08` | `Client`         | Every pool entry is XOR obfuscated with its key, see [Pool](#pool)   |
| 4   | `0x10` | `Server`         |                                                                      |

Note that the names are misleading. `ObfuscatedPool` covers the whole payload, while the pool
entries are encrypted because of `Client`, which is what the 1962 client checks before it
decrypts an entry.

The value `13` seen in shipped client files is `ObfuscatedPool | Compressed | Client`.

### Obfuscation

When the `ObfuscatedPool` flag is set, the whole payload is XORed with a keystream from a
Mersenne Twister seeded with the FNV hash of the patch name from the header, e.g. `beta-1869`.

The generator is a stock MT19937: init constant `0x6C078965`, twist constant `0x9908B0DF`, and
the standard tempering. The part that is easy to get wrong is how the output is *consumed*.
For a payload of length `L`:

* `L >> 2` full 32 bit outputs are written to the keystream little endian, four bytes each.
* The remaining `L & 3` bytes each take the **low** byte of one further output.

The seed hash is FNV-1a over the ascii patch name with two extra mixing steps:

```csharp
uint FFnv32(byte[] name)
{
    uint hash = 0x811C9DC5U;
    for (var i = 0; i < name.Length; i++)
        hash = 0x1000193U * (hash ^ name[i]);

    hash = 9U * (8193U * hash ^ ((8193U * hash) >> 7));
    return 33U * (hash ^ (hash >> 17));
}
```

The same hash is used for the table and column ids, see [Name hashing](#name-hashing).

### Compression

After deobfuscation the payload starts with a small compression header, except on file
version `7` (build 1297) where the zlib stream starts immediately and the inflated size is not
recorded anywhere.

| Field          | Type      | Notes                                               |
| -------------- | --------- | --------------------------------------------------- |
| `inflatedSize` | `uint32`  | Size of the inflated data                           |
| `padding`      | `uint32`  | Always `0`, possibly the high half of a 64 bit size |
| `zlibHeader`   | `byte[2]` | `78 01`, zlib deflate with low/no compression       |

The deflate data follows the zlib header and the stream ends with the usual 4 byte Adler-32.
It was written with zlib's level 1. SharpCompress' `CompressionLevel.BestSpeed` produces the
exact same deflate bytes for the 1962 payload, so a read and write round trip with it gives
back the original file. `System.IO.Compression` inflates about twice as fast, but its deflate
output differs from the original on every level.

Everything below is an offset into the inflated buffer.

### Info sections

| Field           | Type     | Notes                       |
| --------------- | -------- | --------------------------- |
| `memoryVersion` | `uint32` | `1000` or `1002`, see below |
| `tableCount`    | `uint16` | Number of tables            |

Then `tableCount` `TableInfo` records:

| Field               | Type     | Notes                                                                                   |
| ------------------- | -------- | --------------------------------------------------------------------------------------- |
| `id`                | `uint32` | Hash of the table name                                                                  |
| `numBytes`          | `uint16` | Row stride. Always divisible by 4, and covers `numUsedBytes` plus the nullable bitfield |
| `numFields`         | `uint16` | Number of columns                                                                       |
| `numUsedBytes`      | `uint16` | Bytes actually used by the field data of one row                                        |
| `nullableBitfields` | `uint8`  | Number of bitfield bytes appended to each row, so `1` allows up to 8 nullable columns   |

Then, for every table in order, `numFields` `FieldInfo` records:

| Field           | Type     | Notes                                                                    |
| --------------- | -------- | ------------------------------------------------------------------------ |
| `id`            | `uint32` | Hash of the column name                                                  |
| `start`         | `uint16` | Byte offset of this field inside a row                                   |
| `nullableIndex` | `uint8`  | Which bit of the row bitfield covers this field, `255` when not nullable |
| `type`          | `uint8`  | See [Types](#types)                                                      |

`start` is not always the sum of the preceding field widths. Where there is a gap, treat it as
padding and skip it, it is most likely a column that was removed without repacking the table.

Then `tableCount` `RowInfo` records:

| Field       | Type     | Notes                                 |
| ----------- | -------- | ------------------------------------- |
| `rowOffset` | `uint32` | Offset of the first row of this table |
| `rowCount`  | `uint32` | Number of rows                        |

And finally a `uint32` `poolOffset`, the offset of the pool data, followed by 33 bytes that
appear to be padding.

### Rows

Row `n` of a table starts at `rowOffset + (numBytes * n)`, and each field within it at its own
`start`. When `nullableBitfields` is non-zero, that many bytes sit at
`rowOffset + (numBytes * n) + numUsedBytes`. Note that `numUsedBytes` can end after the last
field, so the bitfield doesn't necessarily follow the field data directly. A bit that is
**set** means the corresponding field is null. The bits are used in `nullableIndex` order,
least significant bit first.

Each table's block of rows is padded so it ends on a 128 byte boundary. The padding starts
right after the data of the last row, the last row doesn't take up the full `numBytes`.

### Pool

Variable length values are not stored in the row. The row holds a key into the pool that
begins at `poolOffset`, and the pool entry is itself XOR obfuscated. How the key is encoded
depends on `memoryVersion`:

**`1002`**, the key is a `uint32`:

* `address = key >> 1`
* If the low bit of the key is set, seek to `address` and read a `uint16` length, the data
  follows it.
* Otherwise the length is the high byte of the key, and `address &= 0x7FFFFF`.
* When the `Client` flag is set, the entry data is XORed with an MT19937 keystream seeded with
  the **key**, consumed exactly as described in [Obfuscation](#obfuscation). Without the flag
  the entry is stored as is.

**`1000`**, the key is a `uint64`:

* `address = key & 0xFFFFFFFF`
* `length  = key >> 32`
* The keystream is seeded with the **row index** instead of the key.

The types that live in the pool are `String`, `Blob`, `ByteArray`, `UShortArray`,
`UIntArray`, `Vector2Array`, `Vector3Array` and `Vector4Array`. Everything else is stored
inline in the row.

A key with a length of `0` reads as null. FauFau writes empty values that way, without a pool
entry: the key in the row is all zero bytes and, for a nullable column, the null bit is set.
It also writes identical values only once and every key in the length prefixed form, with the
low bit set.

### Types

| Id  | Type            | Size (mv 1000) | Size (mv 1002) | Notes                              |
| --- | --------------- | -------------- | -------------- | ---------------------------------- |
| 0   | `Unknown`       | -              | -              |                                    |
| 1   | `Byte`          | 1              | 1              |                                    |
| 2   | `UShort`        | 2              | 2              |                                    |
| 3   | `UInt`          | 4              | 4              |                                    |
| 4   | `ULong`         | 8              | 8              |                                    |
| 5   | `SByte`         | 1              | 1              |                                    |
| 6   | `Short`         | 2              | 2              |                                    |
| 7   | `Int`           | 4              | 4              |                                    |
| 8   | `Long`          | 8              | 8              |                                    |
| 9   | `Float`         | 4              | 4              |                                    |
| 10  | `Double`        | 8              | 8              |                                    |
| 11  | `String`        | 8              | 4              | Pool reference                     |
| 12  | `Vector2`       | 8              | 8              |                                    |
| 13  | `Vector3`       | 12             | 12             |                                    |
| 14  | `Vector4`       | 16             | 16             |                                    |
| 15  | `Matrix4x4`     | 64             | 64             |                                    |
| 16  | `Blob`          | 8              | 4              | Pool reference                     |
| 17  | `Box3`          | 24             | 24             | Two `Vector3`, min and max         |
| 18  | `Vector2Array`  | 8              | 4              | Pool reference                     |
| 19  | `Vector3Array`  | 8              | 4              | Pool reference                     |
| 20  | `Vector4Array`  | 8              | 4              | Pool reference                     |
| 21  | `AsciiChar`     | 1              | 1              |                                    |
| 22  | `ByteArray`     | 8              | 4              | Pool reference, added by beta-1475 |
| 23  | `UShortArray`   | 8              | 4              | Pool reference, added by beta-1475 |
| 24  | `UIntArray`     | 8              | 4              | Pool reference, added by beta-1475 |
| 25  | `HalfMatrix4x3` | 24             | 24             | Added by beta-1869                 |
| 26  | `Half`          | 2              | 2              | Added by beta-1869                 |

The type ids are **not** the same as the ones used by the older [[SDB]] format, which has a
shorter list with `Char` and `Box3` at 17 and 18.

### Name hashing

Table ids and column ids are `FFnv32` (see [Obfuscation](#obfuscation)) of the name, so
looking a table up by name is just hashing the name and searching the table ids. Table names
look like `dbitems::Weapons`, i.e. the namespace and the table joined with `::`.

The hash is not reversible, which is what [Brutus](https://github.com/themeldingwars/Brutus)
is for, and why [[SDB Table Contents]] is worth keeping up to date.

## Historical: the MT decryption in C++

This snippet predates the working implementation and is kept for reference only. It does
**not** produce an inflatable stream, because it takes one byte per 32 bit generator output
(`r >> 1`) rather than four bytes per output as described in
[Obfuscation](#obfuscation). The `fnv` function in it is correct.

```cpp
#include <iostream>
#include <fstream>
#include <vector>
#include <iterator>

unsigned int fnv(char* a1)
{
  char v1;
  int i;

  v1 = *a1;
  for(i = 0x811C9DC5; *a1; v1 = *a1)         // FNV hash function
  {
    ++a1;
    i = 0x1000193 * (i ^ (unsigned int)v1);
  }
  unsigned int res = 33 * (9 * (8193 * i ^ ((unsigned int)(8193 * i) >> 7)) ^ (9 * (8193 * i ^ ((unsigned int)(8193 * i) >> 7)) >> 17));
  return res;
}

struct MT {
  uint32_t *next;
  uint32_t items;
  uint32_t mt[624];
};

static uint8_t MT_getnext(struct MT *MT) {
  uint32_t r;

  if (!--MT->items) {
    uint32_t *mt = MT->mt;
    unsigned int i;

    MT->items = 624;
    MT->next = mt;

    for (i=0; i<227; i++)
      mt[i] = ((((mt[i] ^ mt[i+1])&0x7ffffffe)^mt[i])>>1)^((0-(mt[i+1]&1))&0x9908b0df)^mt[i+397];
    for (; i<623; i++)
      mt[i] = ((((mt[i] ^ mt[i+1])&0x7ffffffe)^mt[i])>>1)^((0-(mt[i+1]&1))&0x9908b0df)^mt[i-227];
    mt[623] = ((((mt[623] ^ mt[0])&0x7ffffffe)^mt[623])>>1)^((0-(mt[0]&1))&0x9908b0df)^mt[i-227];
  }

  r = *(MT->next++);
  r ^= (r >> 11);
  r ^= ((r & 0xff3a58ad) << 7);
  r ^= ((r & 0xffffdf8c) << 15);
  r ^= (r >> 18);
  return (uint8_t)(r >> 1);
}

static void MT_decrypt(unsigned char *buf, unsigned int size, uint32_t seed) {
  struct MT MT;
  unsigned int i;
  uint32_t *mt = MT.mt;

  *mt=seed;
  for(i=1; i<624; i++)
    mt[i] = i+0x6c078965*((mt[i-1]>>30)^mt[i-1]);
  MT.items = 1;
  MT.next = MT.mt;

  while(size--)
    *buf++ ^= MT_getnext(&MT);
}

int main()
{
    unsigned int hash = fnv("stabilization-1350");

    std::ifstream is ("db.sdb", std::ios::binary);
    if(is)
    {
        // get length of file:
        is.seekg (0, is.end);
        int length = is.tellg();
        is.seekg (0, is.beg);

        std::vector<char> buffer(length, 0);

        //std::cout << "Reading " << length << " characters... \n";
        // read data as a block:
        is.read(buffer.data(), length);

        if (!is)
            std::cout << "error: only " << is.gcount() << " could be read\n";
        is.close();

        MT_decrypt(reinterpret_cast<unsigned char*>(buffer.data()), buffer.size(), hash);

        std::ofstream os ("out.zip", std::ios::binary);

        if(os)
        {
            std::copy(buffer.begin(), buffer.end(), std::ostream_iterator<char>(os));
            os.close();
        }
        else
            std::cerr << "Couldn't open out.zip\n";
    }
}
```

## 010 Template

```
struct FILE
{
    struct HEADER // size 128b
    {
        uint magic;        // 0xDA7ABA5E
        uint version;
        uint payloadSize;
        uint flags;        // bitmask, 13 = ObfuscatedPool | Compressed | Client
        uint64 timestamp;  // unix epoch in microseconds
        char firefallPatch[104]; // beta-XXXX, null terminated and zero padded
    } header;

    byte payload[header.payloadSize];

} file;
```

## Useful Tools

* [vbindiff - comparing binary files](http://www.cjmweb.net/vbindiff/)
* [signsrch - Search a file for compressed streams](http://aluigi.altervista.org/mytoolz/signsrch.zip)


## Version History

### sd2 - Version 12
* Latest: prod-1962
* Earliest: prod-1931

### sd2 - Version 11
* Latest: beta-1869
* Earliest: beta-1475

### sd2 - Version 9
* Latest: beta-1460
* Earliest: beta-1384

### sd2 - Version 7
* Latest: beta-1297
* Earliest: beta-1297
* No compression header, the zlib stream starts at the beginning of the payload
