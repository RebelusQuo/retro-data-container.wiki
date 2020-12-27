| Payload field | Bytes | SM Snes | SMZ3 Snes | Offsets |
| - | - | - | - | - |
| **Main sprite data** |
| DMA bank 1 | $8000 | $9C8000 | $440000 |
| DMA bank 2 | $8000 | $9D8000 | $450000 |
| DMA bank 3 | $8000 | $9E8000 | $460000 |
| DMA bank 4 | $8000 | $9F8000 | $470000 |
| DMA bank 5 | $8000 | $F58000 | $480000 |
| DMA bank 6 | $8000 | $F68000 | $490000 |
| DMA bank 7 | $8000 | $F78000 | $4A0000 |
| DMA bank 8 | $8000 | $F88000 | $4B0000 |
| DMA bank 9 | $8000 | $F98000 | $540000 |
| DMA bank 10 | $8000 | $FA8000 | $550000 |
| DMA bank 11 | $8000 | $FB8000 | $560000 |
| DMA bank 12 | $8000 | $FC8000 | $570000 |
| DMA bank 13 | $8000 | $FD8000 | $580000 |
| DMA bank 14 | $7880 | $FE8000 | $590000 |
| **Death sprite poses** |
| Death left | $3F60 | $FF8000 | $5A0000 |
| Death right | $3F60 | $FFC000 | $5A4000 |

| Payload field | Bytes | Snes | Offsets |
| - | - | - | - |
| **Other sprite data** |
| Gun port data | $3C0 | $9A9A00 |
| File select sprites | $600 | $B6DA00 |
| File select missile | $20 | $B6D900 |
| File select missile head | $20 | $B6D980 |
| **Palettes** |
| Power Standard | 30 | $9B9402 |
| Varia Standard | 30 | $9B9522 |
| Gravity Standard | 30 | $9B9802 |
| Power Loader | 30 x9 = 270 | $8DDB6D | (1) |
| Varia Loader | 30 x9 = 270 | $8DDCD3 | (1) |
| Gravity Loader | 30 x9 = 270 | $8DDE39 | (1) |
| Power Heat | 30 x16 = 480 | $8DE468 | $22\*i |
| Varia Heat | 30 x16 = 480 | $8DE694 | $22\*i |
| Gravity Heat | 30 x16 = 480 | $8DE8C0 | $22\*i |
| Power Charge | 30 x8 = 240 | $9B9822 | $20\*i |
| Varia Charge | 30 x8 = 240 | $9B9922 | $20\*i |
| Gravity Charge | 30 x8 = 240 | $9B9A22 | $20\*i |
| Power Speed boost | 30 x4 = 120 | $9B9B22 | $20\*i |
| Varia Speed boost | 30 x4 = 120 | $9B9D22 | $20\*i |
| Gravity Speed boost | 30 x4 = 120 | $9B9F22 | $20\*i |
| Power Speed squat | 30 x4 = 120 | $9B9BA2 | $20\*i |
| Varia Speed squat | 30 x4 = 120 | $9B9DA2 | $20\*i |
| Gravity Speed squat | 30 x4 = 120 | $9B9FA2 | $20\*i |
| Power Shinespark | 30 x4 = 120 | $9B9C22 | $20\*i |
| Varia Shinespark | 30 x4 = 120 | $9B9E22 | $20\*i |
| Gravity Shinespark | 30 x4 = 120 | $9BA022 | $20\*i |
| Power Screw attack | 30 x4 = 120 | $9B9CA2 | $20\*i |
| Varia Screw attack | 30 x4 = 120 | $9B9EA2 | $20\*i |
| Gravity Screw attack | 30 x4 = 120 | $9BA0A2 | $20\*i |
| Crystal flash | 30 x6 = 180 | $9B96C2 | $20\*i |
| Death | 30 x9 = 270 | $9BA122 | $20\*i |
| Hyper beam | 30 x10 = 300 | $9BA242 | $20\*i |
| Sepia | 30 | $8CE56B, $9BA3A2 |
| Sepia hurt | 30 | $9BA382 |
| Xray | 6 | $9BA3C0, $9BA3C6 |
| Door Visor | 2 | $82E52C |
| File select | 30 | $8EE5E2 |
| Ship Intro | 30 | $8CE68B |
| Ship Outro | 30 x16 = 480 | $8DD6C2 | $24\*i |
| Ship Standard | 28 | $A2A5A0 |
| Ship Glow | 2 x14 = 28 | $8DCA54 | $6\*i |

1\) Loader offsets: [$0,$24,$4F,$73,$9E,$C2,$ED,$111,$139]
