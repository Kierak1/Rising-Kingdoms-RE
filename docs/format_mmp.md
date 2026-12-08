# Rising Kingdoms .MMP Format Specification

The `.mmp` format in Rising Kingdoms is a split-file asset structure used primarily for sprites and textures. The files exist in two forms:
1. `rle.mmp` — The monolithic 417MB payload archive containing raw RLE stream data and row offset tables.
2. `[name].rle.mmp` — Metadata files mapping to sprites (typically 2KB - 40KB).

## Top-Level Metadata (`[name].rle.mmp`)

The metadata file describes one or more animation frames (or directions) and maps them into the payload archive.

### IMGRLE Header (26 bytes)
| Offset | Type | Description |
|--------|------|-------------|
| 0x00 | `char[6]` | Magic string `"IMGRLE"` |
| 0x06 | `uint32` | Version (Typically `0x06`) |
| 0x0A | `uint32` | Unknown 1 (0) |
| 0x0E | `uint32` | Unknown 2 (0) |
| 0x12 | `uint32` | Number of Directions (`dirs`) |
| 0x16 | `uint32` | Number of Frames (`frames`) |

*Total Frames = `dirs` × `frames`*

### Frame Descriptors (`Total Frames` × 16 bytes)
Immediately following the IMGRLE Header are the frame boundary descriptors. 
For each frame:
| Offset | Type | Description |
|--------|------|-------------|
| 0x00 | `int32` | `left` (X offset on canvas) |
| 0x04 | `int32` | `top` (Y offset on canvas) |
| 0x08 | `int32` | `right` (X end boundary) |
| 0x0C | `int32` | `bottom` (Y end boundary) |

*Canvas Width = `max(width, right + 1)`*
*Canvas Height = `max(height, bottom + 1)`*

### RLE3 Frame Data Blocks (`Total Frames` blocks)
For each frame, there is an `RLE3` header describing the payload and palette.

| Offset | Type | Description |
|--------|------|-------------|
| 0x00 | `char[4]` | Magic string `"RLE3"` |
| 0x04 | `uint32` | Image Width |
| 0x08 | `uint32` | Image Height |
| 0x0C | `uint16` | Bits Per Pixel (`bpp`) |
| 0x0E | `uint32` | `payload_size` (bytes in `rle.mmp`) |
| 0x12 | `uint16` | Unknown Padding (0) |
| 0x14 | `uint32` | `payload_offset` (absolute offset in `rle.mmp`) |
| 0x18 | `uint32` | Unknown (0) |

Following the RLE3 Header, the file contains the offset for the row offset tables and the `mmap` block.
| Offset | Type | Description |
|--------|------|-------------|
| 0x1C | `uint16` | `row_offsets_offset` (16-bit) or `uint32` (if > 65535, taking 4 bytes) - Points to Row Offset Table in `rle.mmp` |
| 0x?? | `char[4]` | Magic string `"mmap"` (Little-Endian `0x6D6D6170`) |
| 0x?? | `uint32` | Unknown (0) |
| 0x?? | `uint32` | `row_offsets_size` (Size of the Row Offset Table) |
| 0x?? | `uint32` | `palette_size` (Number of RGBA colors) |
| 0x?? | `RGBA[]` | Palette Data (`palette_size` × 4 bytes). `[B, G, R, A]`. |

---

## Payload Decoding (`rle.mmp`)

The payload data in `rle.mmp` consists of a **Row Offset Table** and the **RLE Stream Data**.

### Row Offset Table
Located at `row_offsets_offset` (absolute byte offset in `rle.mmp`).
It consists of `height` × `uint16` values.
Each value is an offset relative to `payload_offset`.
`Stream Pointer = payload_offset + row_offsets[y]`

### Custom RLE3 Stream Decoding
#### RLE Stream Parsing Logic

The game supports both 8bpp and 16bpp image streams. In 8bpp mode, it uses an alpha-blending sequence for complex transparency, while in 16bpp it uses raw RGB565.

The stream is decoded row by row. Each row begins with a `transparent_skip` byte.
1. Read `transparent_skip` byte (adds to X coordinate).
2. Read `cmd` byte.
3. Calculate `solid_count = cmd & 0x7F`.
4. Check the MSB of `cmd`:
   - If `cmd < 0x80` (`cmd & 0x80 == 0`): This is a **Raw Palette Run**. 
     Read `solid_count` bytes of palette indices from the stream.
   - If `cmd >= 0x80` (`cmd & 0x80 != 0`): This is an **Alpha Blended Palette Run**.
     Read `solid_count * 2` bytes from the stream. Each pixel uses 2 bytes: `(palette_index, alpha_value)`.
5. Repeat from Step 1 until the row width is satisfied.

**NOTE**: Row streams often **overlap** in `rle.mmp` to save space! Row `y+1` might start in the middle of Row `y`'s stream. This is why the `row_offsets` table is crucial.
   - Each `uint16` is an RGB565 pixel (`R = (p & 0xF800) >> 8`, `G = (p & 0x07E0) >> 3`, `B = (p & 0x001F) << 3`).
8. If `is_16bit` is false (8-bit Palette Mode):
   - Read `solid_count` × `uint8` values.
   - Each `uint8` is an index into the Palette Data.
9. Advance `x` by `solid_count`.
