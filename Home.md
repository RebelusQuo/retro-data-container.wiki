# Current ZSPR format

Integer fields are aligned by little-endian. "~" denotes a variable number of bytes.

## Header

| Field | Bytes | Data/Comment |
| - | - | - |
| Format | 4 | "ZSPR" |
| Version | 1 | $01 |
| Checksum | 4 | 2 bytes + complement 2 bytes (same nonsense as snes rom, sum up all the bytes, etc. should total FFFF) |
| Pixel data offset | 4 | Offset from file start to pixel data |
| Pixel data length | 2 | Length of pixel data |
| Palette data offset | 4 | Offset from file start to palette data |
| Palette data length | 2 | Length of the palette data |
| Sprite type | 2 |
| Reserved | 6 | Zero fill |
| Display text | ~ | UTF-16, null terminated |
| Author | ~ | UTF-16, null terminated |
| Author rom display | ~ | Ascii, null terminated |
| **Payload** | ~ | Depends on Sprite type, see below |

## Player Sprite

| Header field | Data |
| - | - |
| Pixel length | $7000 |
| Palette length | $7C |
| Sprite type | 2 | $0001 |

| Payload field | Bytes | Data/Comment |
| - | - | - |
| Pixel data | 28672 ($7000) | Raw 4bpp planar snes format |
| Palette data - Green | 30 | BGR 5:5:5 |
| Palette data - Blue | 30 | BGR 5:5:5 |
| Palette data - Red | 30 | BGR 5:5:5 |
| Palette data - Bunny | 30 | BGR 5:5:5 |
| Palette data - Gloves | 4 | BGR 5:5:5 |

## Player Swords

| Header field | Data |
| - | - |
| Pixel length | $7F |
| Palette offset | 0 |
| Palette length | 0 |
| Sprite type | 2 | $0002 |

| Payload field | Bytes | Data/Comment |
| - | - | - |
| Pixel Data | 127 ($7F) |

## Player Shields

| Header field | Data |
| - | - |
| Pixel length | $5F |
| Palette offset | 0 |
| Palette length | 0 |
| Sprite type | 2 | $0003 |

| Payload field | Bytes | Data/Comment |
| - | - | - |
| Pixel Data | 95 ($5F) |

# Extendable ZSPR format

This version takes from the reserved field to store an offset to a list of extensions. It is used when the sprite type takes the value zero. Other offsets and lengths are set to zero which enable old parsers to "soft fail" by retrieving empty data.

| Fields | Bytes | Data/Comment |
| - | - | - |
| Format | 4 | "ZSPR" |
| Version | 1 | $02 |
| Checksum | 4 |
| Pixel data offset | 4 |
| Pixel data length | 2 |
| Palette data offset | 4 |
| Palette data length | 2 |
| Sprite type | 2 | $0000 - extension list, other values for version 1 payloads
| Extension list offset | 4 | Zero fill, or offset from file start to extension block
| Reserved | 2 | Zero fill |
| Display text | ~ |
| Author | ~ |
| Author rom display | ~ |
| **Payload** / **Extension list** | ~ |

## Extension list

| Header field | Data |
| - | - |
| Pixel offset | 0 |
| Pixel length | 0 |
| Palette offset | 0 |
| Palette length | 0 |
| Sprite type | $0000 |

| Fields | Bytes | Data/Comment |
| - | - | - |
| List length | 4 | Number of list entries |
| - Type | 2 | Extension block type identifier |
| - Offset | 4 | Offset from file start to extension block |
| - Length | 4 | Length of extension block |

[[Retro Data Container]]
