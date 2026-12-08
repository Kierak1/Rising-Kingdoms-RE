# RK Packer Architecture & Technical Implementation

This document provides a technical breakdown of the Rising Kingdoms proprietary `.pak` format and how `rk_packer.py` integrates with the game's internal data structures, referencing the reverse-engineered `Arch.EXE` (Base Address `0x00400000`).

## 1. The `HMMSYS PackFile` Format

Rising Kingdoms bundles its runtime assets (over 7,000 files in `ASSETS.pak`) using a custom, uncompressed archive format. The archive is composed of three contiguous segments: the **Header**, the **Prefix-Compressed Directory**, and the **Raw File Data**.

### 1.1 The File Header
At offset `0x00`, the file begins with a 40-byte header, handled internally by `ValidatePakHeader` at `0x4093C0`. 
Our SDK maps this structure as follows:

```c
#pragma pack(push, 1)
struct PakHeader {
    char magic[32];      // "HMMSYS PackFile\n\x1a" + padding
    uint32_t count;      // Number of entries in the directory
    uint32_t data_start; // Offset where the file data begins
};
#pragma pack(pop)
```

### 1.2 The Prefix-Compressed Directory
Immediately following the `PakHeader` (starting at offset `0x28`), the game stores a sequential file directory. To reduce memory footprint during initialization, the developers implemented **prefix compression** on file paths.

Instead of storing full literal strings (e.g., `Units\Elf\Archer.txt` followed by `Units\Elf\Sword.txt`), the engine stores logical chunks defined by `PakDirectoryEntry`:

```c
struct PakDirectoryEntry {
    uint8_t total_length;   // Length of the final reconstructed string
    uint8_t shared_length;  // Number of characters shared with the previous entry
    // char suffix[total_length - shared_length]; // The remaining string characters
    uint32_t offset;        // Absolute offset in the .pak file where the file data begins
    uint32_t size;          // Size of the file data (compressed or uncompressed)
};
```
The game engine's `ExtractFile` routine (located at `0x40A1F0`) relies heavily on this structure to seek (`0x40A3F0`) and extract file handles into memory.

---

## 2. Unpacking Workflow (`unpack_pak`)

When reverse-engineering `ExtractFile` (`0x40A1F0`), we observed the extraction pipeline iterates sequentially over the `PakDirectoryEntry` structures. 

Our tool mirrors this runtime behavior:
1. **Validation**: Reads the 32-byte magic string and the 8-byte metadata block (`count`, `data_start`).
2. **Decompression Table**: Loops `count` times. For each entry, it reads `total_length` and `shared_length`. It slices the string from the *previous* iteration up to `shared_length`, appends the new `suffix`, and reconstructs the absolute virtual path.
3. **Extraction**: Reads the `offset` and `size` fields (8 bytes total), seeks to the physical offset in the `.pak`, and dumps the byte chunk directly to disk.

---

## 3. Packing Workflow (`pack_pak`)

To allow for runtime file swapping and asset modification, the packer must reconstruct an archive that passes the engine's strict `CheckMagicNumber` (`0x40A3F0`) and `ValidatePakHeader` (`0x4093C0`) routines.

1. **Deterministic Sorting**: The game’s internal `ArchiveManager` vtable (`0x419D5C`) relies on binary search for file lookup. Therefore, the packer must sort all injected file paths alphabetically prior to building the directory structure.
2. **Prefix-Compression Rebuilding**: The packer iterates through the sorted files, compares the current path against the previous string buffer, and mathematically derives the `shared_length` to synthesize the `PakDirectoryEntry` struct.
3. **Data Appending**: The packer generates a valid 40-byte `PakHeader`, injects the compressed bytearray using `WritePakHeader` (`0x40B1A0`) methodologies, and sequentially dumps the raw file binaries into the `.pak` payload area, perfectly aligning with the `offset` pointers written in step 2.
