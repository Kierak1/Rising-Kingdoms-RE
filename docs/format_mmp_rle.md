# Format: RLE3 MMP (Rising Kingdoms)

## General Structure
The `.mmp` files in Rising Kingdoms (and generally the Haemimont Haemimont 3 engine used here) are container formats. The most common use case for these files is to store metadata, while pointing to an external massive archive (`rle.mmp`) that stores the actual pixel data and RLE opcodes.

## External Data Tag (`pamm`)
When a frame inside the `.mmp` file does not contain its pixel data inline, it uses the `pamm` (Mapped Memory) tag immediately following the frame header.

### Frame Header (RLE3)
| Offset | Type | Description |
|---|---|---|
| 0x00 | `char[4]` | Magic string `"RLE3"` |
| 0x04 | `uint32` | Frame Width (`w`) |
| 0x08 | `uint32` | Frame Height (`h`) |
| 0x0C | `uint16` | Bits Per Pixel (`bpp`, usually 8) |
| 0x0E | `uint32` | Size of pixel data |
| 0x12 | `uint32` | Unknown 1 (Often 0) |
| 0x16 | `uint32` | Unknown 2 (Often related to centering) |
| 0x1A | `uint32` | Unknown 3 (Often 0) |
| 0x1E | `char[4]` | Magic string `"pamm"` (if external) |
| 0x22 | `uint32` | `AssetID_1`: Offset into `rle.mmp` for Row Offsets array |
| 0x26 | `uint32` | `AssetID_2`: Offset into `rle.mmp` for Pixel Data block (always `AssetID_1 + h * 2`) |

## Embedded 256-Color Palette
Crucially, most `.mmp` files contain an embedded 1024-byte RGBQUAD palette appended at the very end of the file.
This palette is used to colorize both the 8-bit solid body pixels and the 16-bit edge pixels.
It can be found by looking for the 4-byte marker `0x00 0x01 0x00 0x00` (representing 256 in 32-bit unsigned integer format).
The 1024 bytes following this marker constitute the `BGRA` (Blue, Green, Red, Alpha/Reserved) palette block. 

## RLE Algorithm
The pixel data inside `rle.mmp` starts with a 16-bit integer array containing row offsets.
Each offset corresponds to the byte distance from the start of the pixel data block to the beginning of that row's RLE opcodes.

Row rendering strictly alternates between a **skip command** and a **draw command**, repeating until the pixel count equals the frame width (`w`).

1. **Skip Command (1 byte)**: Read 1 byte. It represents the number of transparent pixels to skip. The first command in a row is ALWAYS a skip command (even if it is `0`).
2. **Draw Command (1 byte)**: Read 1 byte. The highest bit (`0x80`) is a flag indicating the pixel format:
   - **If MSB is set (`cmd & 0x80`)**: It's a 16-bit color sequence (Palette Index + Alpha).
     - Count `N` = `cmd & 0x7F`.
     - Read `N * 2` bytes for `N` 16-bit pixels.
   - **If MSB is clear (`!(cmd & 0x80)`)**: It's an 8-bit palette sequence (Palette Index, fully opaque).
     - Count `N` = `cmd & 0x7F`.
     - Read `N` bytes. 

This sequence repeats (Skip -> Draw -> Skip -> Draw) until the row width is filled.

## Color Encoding (256-Color Palette Engine)
Unlike typical RGB game formats, Rising Kingdoms uses a **256-color palette index** even within its 16-bit pixel definitions! This allows the game to apply team-colors and global palettes while still supporting smooth anti-aliased shadows and edges via a per-pixel alpha channel.

### 16-bit Pixels (Smooth Edges)
When the `0x80` flag is set on the draw command, the sequence reads two bytes per pixel:
- `Byte 1`: **Palette Index** (`0` to `255`)
- `Byte 2`: **Alpha Channel** (`0` to `255`), representing transparency.
This provides anti-aliasing along the sprite's outlines and smooth semi-transparent shadows.

### 8-bit Pixels (Opaque Core)
When the `0x80` flag is clear, the sequence reads one byte per pixel:
- `Byte 1`: **Palette Index** (`0` to `255`)
The pixel is treated as fully opaque (Alpha = 255). This saves 50% of the storage space for the solid body of the sprite.
