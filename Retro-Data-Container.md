Integer fields are aligned by little-endian. "~" denotes a variable number of bytes.

## Header

| Fields | Bytes | Data/Comment |
| - | - | - |
| Format | 18 | "RETRODATACONTAINER" |
| Version | 1 | $01 |
| Author credits text | ~ | UTF-8, null terminated. To be displayed as part of credits during gameplay |
| Block list length | 4 | Number of block list entries |
| - Type | 4 | Block type identifier |
| - Offset | 4 | Offset from file start to block * |

\* Most blocks will have a fixed known byte length so it will not be included in the block list.

## Meta data

| Block list field | Data |
| - | - |
| Type | $0000 |

| Field | Bytes | Data/Comment |
| - | - | - |
| Length | 4 | Byte size of the Json field |
| Json | ~ | UTF-8, JSON formatted string data | 

### JSON content

``` json
{
    "title": "mandated title of the resource",
    "author": "mandated full author name"
}
```

## Z3 Player Sprite

| Block list field | Data |
| - | - |
| Type | $0001 |

| Field | Bytes | Data/Comment |
| - | - | - |
| Sprite data | 28672 ($7000) | Raw 4bpp planar snes format |
| Palette data - Green | 30 | BGR 5:5:5 |
| Palette data - Blue | 30 | BGR 5:5:5 |
| Palette data - Red | 30 | BGR 5:5:5 |
| Palette data - Bunny | 30 | BGR 5:5:5 |
| Palette data - Gloves | 4 | BGR 5:5:5 |

## Z3 Player Swords

| Header field | Data |
| - | - |
| Type | $0002 |

| Payload field | Bytes | Data/Comment |
| - | - | - |
| Sprite Data | 127 ($7F) |

## Z3 Player Shields

| Header field | Data |
| - | - |
| Type | $0003 |

| Payload field | Bytes | Data/Comment |
| - | - | - |
| Pixel Data | 95 ($5F) |
