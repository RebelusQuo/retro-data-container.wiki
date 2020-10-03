Integer fields are aligned by little-endian. "~" denotes a variable number of bytes.

## Header

| Fields | Bytes | Data/Comment |
| - | - | - |
| Format | 18 | "RETRODATACONTAINER" |
| Version | 1 | $01 |
| Block list length | 4 | Number of block list entries |
| - Type | 4 | Block type identifier |
| - Offset | 4 | Offset from file start to block * |
| Author in-game text | ~ | UTF-8, null terminated. For use such as credits |

\* Most blocks will have a fixed known byte length so it will not be included in the block list.

## Meta data

| Block Type | Total length |
| - | - |
| 0 | ~ |

| Field | Bytes | Data/Comment |
| - | - | - |
| Length | 4 | Byte size of the Json field |
| Json | ~ | UTF-8, JSON formatted string data | 

### JSON content

``` json
{
    "title": "required title of the resource",
    "author": "required full author name"
}
```

## Zelda: A Link to the Past

[[Player sprite, swords, shields block|Zelda ALttP player sprite swords shields]]

| Block | Block Type | Total length |
| - | - | - |
| Player Sprite | 1 | $707C |
| Player Swords | 2 | $7F |
| Player Shields | 3 | $5F |

## Super Metroid

### Player Sprite

Also includes file select sprites and ship palette

[[Player sprite block|Super Metroid player sprite]]

| Block Type | Total length |
| - | - |
| 4 | $7985A |
