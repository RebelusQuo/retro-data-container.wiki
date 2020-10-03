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

| Block list field | Data |
| - | - |
| Type | 0 |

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

## Zelda: A Link to the Past

### Player Sprite

| Block list field | Data |
| - | - |
| Type | 1 |

| Field | Bytes |
| - | - |
| Sprite data | $7000 |
| Palette data - Green | 30 |
| Palette data - Blue | 30 |
| Palette data - Red | 30 |
| Palette data - Bunny | 30 |
| Palette data - Gloves | 4 |

### Player Swords

| Header field | Data |
| - | - |
| Type | 2 |

| Payload field | Bytes |
| - | - |
| Sprite Data | $7F |

### Player Shields

| Header field | Data |
| - | - |
| Type | 3 |

| Payload field | Bytes |
| - | - |
| Pixel Data | $5F |

## Super Metroid

### Player Sprite

[[SNES addressing|Super Metroid player sprite SNES addressing]]

Also includes file select sprites and ship palette

| Header field | Data |
| - | - |
| Type | 4 |

| Payload field | Bytes |
| - | - |
| **Main sprite data** |
| DMA bank 1 | $8000 |
| DMA bank 2 | $8000 |
| DMA bank 3 | $8000 |
| DMA bank 4 | $8000 |
| DMA bank 5 | $8000 |
| DMA bank 6 | $8000 |
| DMA bank 7 | $8000 |
| DMA bank 8 | $8000 |
| DMA bank 9 | $8000 |
| DMA bank 10 | $8000 |
| DMA bank 11 | $8000 |
| DMA bank 12 | $8000 |
| DMA bank 13 | $8000 |
| DMA bank 14 | $7880 |
| **Death sprite poses** |
| Death left | $3F60 |
| Death right | $3F60 |
| **Other sprite data** |
| Gun port data | $3C0 |
| File select sprites | $600 |
| File select missile | $20 |
| File select missile head | $20 |
| **Palettes** |
| Power Standard | 30 |
| Varia Standard | 30 |
| Gravity Standard | 30 |
| Power Loader | 30 x9 = 270 |
| Varia Loader | 30 x9 = 270 |
| Gravity Loader | 30 x9 = 270 |
| Power Heat | 30 x16 = 480 |
| Varia Heat | 30 x16 = 480 |
| Gravity Heat | 30 x16 = 480 |
| Power Charge | 30 x8 = 240 |
| Varia Charge | 30 x8 = 240 |
| Gravity Charge | 30 x8 = 240 |
| Power Speed boost | 30 x4 = 120 |
| Varia Speed boost | 30 x4 = 120 |
| Gravity Speed boost | 30 x4 = 120 |
| Power Speed squat | 30 x4 = 120 |
| Varia Speed squat | 30 x4 = 120 |
| Gravity Speed squat | 30 x4 = 120 |
| Power Shinespark | 30 x4 = 120 |
| Varia Shinespark | 30 x4 = 120 |
| Gravity Shinespark | 30 x4 = 120 |
| Power Screw attack | 30 x4 = 120 |
| Varia Screw attack | 30 x4 = 120 |
| Gravity Screw attack | 30 x4 = 120 |
| Crystal flash | 30 x6 = 180 |
| Death | 30 x9 = 270 |
| Hyper beam | 30 x10 = 300 |
| Sepia | 30 |
| Sepia hurt | 30 |
| Xray | 6 |
| Door Visor | 2 |
| File select | 30 |
| Ship Intro | 30 |
| Ship Outro | 30 x16 = 480 |
| Ship Standard | 28 |
| Ship Glow | 2 x14 = 28 |
