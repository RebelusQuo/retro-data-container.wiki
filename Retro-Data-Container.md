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

## Z3 Player Sprite

| Block list field | Data |
| - | - |
| Type | 1 |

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
| Type | 2 |

| Payload field | Bytes | Data/Comment |
| - | - | - |
| Sprite Data | 127 ($7F) |

## Z3 Player Shields

| Header field | Data |
| - | - |
| Type | 3 |

| Payload field | Bytes | Data/Comment |
| - | - | - |
| Pixel Data | 95 ($5F) |

## SM Player Sprite

Also includes file select sprites and ship palette

| Header field | Data |
| - | - |
| Type | *TBD* |

| Payload field | Bytes | SMZ3 offset | Data/Comment |
| - | - | - |
| **Main sprite data** |
| DMA bank 1 | $7D80 |
| DMA bank 2 | $7E00 |
| DMA bank 3 | $7D80 |
| DMA bank 4 | $7F00 |
| DMA bank 5 | $7EC0 |
| DMA bank 6 | $7E80 |
| DMA bank 7 | $7F80 |
| DMA bank 8 | $8000 |
| DMA bank 9 | $8000 |
| DMA bank 10 | $7F00 |
| DMA bank 11 | $7F00 |
| DMA bank 12 | $7F00 |
| DMA bank 13 | $7D40 |
| DMA bank 14 | $7D80 |
| DMA bank 15 | $C00 |
| **Death sprite poses** |
| Death left | $4000 |
| Death right | $4000 |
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
| Power Heat | 30 x16 = 420 |
| Varia Heat | 30 x16 = 420 |
| Gravity Heat | 30 x16 = 420 |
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
| Ship Outro | 30 x16 = 420 |
| Ship Standard | 28 |
| Ship Glow | 2 x14 = 28 |
