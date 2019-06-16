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

| Payload field | Bytes | SM addr | SMZ3 addr | offsets |
| - | - | - | - | - |
| **Main sprite data** |
| DMA bank 1 | $7D80 | $E0000 | $440000 |
| DMA bank 2 | $7E00 | $E8000 | $450000 |
| DMA bank 3 | $7D80 | $F0000 | $460000 |
| DMA bank 4 | $7F00 | $F8000 | $470000 |
| DMA bank 5 | $7EC0 | $3A8000 | $480000 |
| DMA bank 6 | $7E80 | $3B0000 | $490000 |
| DMA bank 7 | $7F80 | $3B8000 | $4A0000 |
| DMA bank 8 | $8000 | $3C0000 | $4B0000 |
| DMA bank 9 | $8000 | $3C8000 | $540000 |
| DMA bank 10 | $7F00 | $3D0000 | $550000 |
| DMA bank 11 | $7F00 | $3D8000 | $560000 |
| DMA bank 12 | $7F00 | $3E0000 | $570000 |
| DMA bank 13 | $7D40 | $3E8000 | $580000 |
| DMA bank 14 | $7D80 | $3F0000 | $590000 |
| DMA bank 15 | $C00 | $D8200 | $5A0000 |
| **Death sprite poses** |
| Death left | $4000 | $3F8000 | $5B0000|
| Death right | $4000 | $3FC000 | $5B4000 |
| **Other sprite data** |
| Gun port data | $3C0 | $D1A00 | $1A9A00 |
| File select sprites | $600 | $1B5A00 | $36DA00 |
| File select missile | $20 | $1B5900 | $36D900 |
| File select missile head | $20 | $1B5980 | $36D980 |
| **Palettes** |
| Power Standard | 30 | $D9402 | $1B9402 |
| Varia Standard | 30 | $D9522 | $1B9522 |
| Gravity Standard | 30 | $D9802 | $1B9802 |
| Power Loader | 30 x9 = 270 | $6DB6D | $DDB6D | (1) |
| Varia Loader | 30 x9 = 270 | $6DCD3 | $DDCD3 | (1) |
| Gravity Loader | 30 x9 = 270 | $6DE39 | $DDE39 | (1) |
| Power Heat | 30 x16 = 480 | $6E468 | $DE468 | $22\*i |
| Varia Heat | 30 x16 = 480 | $6E694 | $DE694 | $22\*i |
| Gravity Heat | 30 x16 = 480 | $6E8C0 | $DE8C0 | $22\*i |
| Power Charge | 30 x8 = 240 | $D9822 | $1B9822 | $20\*i |
| Varia Charge | 30 x8 = 240 | $D9922 | $1B9922 | $20\*i |
| Gravity Charge | 30 x8 = 240 | $D9A22 | $1B9A22 | $20\*i |
| Power Speed boost | 30 x4 = 120 | $D9B22 | $1B9B22 | $20\*i |
| Varia Speed boost | 30 x4 = 120 | $D9D22 | $1B9D22 | $20\*i |
| Gravity Speed boost | 30 x4 = 120 | $D9F22 | $1B9F22 | $20\*i |
| Power Speed squat | 30 x4 = 120 | $D9BA2 | $1B9BA2 | $20\*i |
| Varia Speed squat | 30 x4 = 120 | $D9DA2 | $1B9DA2 | $20\*i |
| Gravity Speed squat | 30 x4 = 120 | $D9FA2 | $1B9FA2 | $20\*i |
| Power Shinespark | 30 x4 = 120 | $D9C22 | $1B9C22 | $20\*i |
| Varia Shinespark | 30 x4 = 120 | $D9E22 | $1B9E22 | $20\*i |
| Gravity Shinespark | 30 x4 = 120 | $DA022 | $1BA022 | $20\*i |
| Power Screw attack | 30 x4 = 120 | $D9CA2 | $1B9CA2 | $20\*i |
| Varia Screw attack | 30 x4 = 120 | $D9EA2 | $1B9EA2 | $20\*i |
| Gravity Screw attack | 30 x4 = 120 | $DA0A2 | $1BA0A2 | $20\*i |
| Crystal flash | 30 x6 = 180 | $D96C2 | $1B96C2 | $20\*i |
| Death | 30 x9 = 270 | $DA122 | $1BA122 | $20\*i |
| Hyper beam | 30 x10 = 300 | $DA242 | $1BA242 | $20\*i |
| Sepia | 30 | $6656B, $DA3A2 | $CE56B, $1BA3A2 |
| Sepia hurt | 30 | $DA382 | $1BA382 |
| Xray | 6 | $DA3C6 | $1BA3C6 |
| Door Visor | 2 | $1652C | $2E52C |
| File select | 30 | $765E2 | $EE5E2 |
| Ship Intro | 30 | $6668B | $CE68B |
| Ship Outro | 30 x16 = 480 | $6D6C2 | $DD6C2 | $24\*i |
| Ship Standard | 28 | $1125A0 | 0x22A5A0 |
| Ship Glow | 2 x14 = 28 | $6CA54 | $DCA54 | $6\*i |

1\) Loader offsets: [$0,$24,$4F,$73,$9E,$C2,$ED,$111,$139]
