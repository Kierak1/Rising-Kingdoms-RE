# Arch.EXE Reverse Engineering Notes

## Overview
`Arch.EXE` is an MFC application used as an archive manager for Rising Kingdoms `.pak` files.

## Key Discovered Structures

### Archive Manager VTable
Base Address: `0x419D5C` (or similar depending on inheritance).
This vtable contains the core logic for manipulating `.pak` files.

| VTable Offset | Function Address | Name / Description |
|---------------|------------------|--------------------|
| `+64` (16 * 4) | `0x409E80` | `ReadAndDecompress` (wrapper to `this+12` on `CFileEntry`) |
| `+68` (17 * 4) | `0x409EA0` | `CompressAndWrite` (wrapper to `this+20` on `CFileEntry`) |
| `+80` (20 * 4) | `?` | `GetFileSize` |
| `+84` (21 * 4) | `0x40A1F0` | `ExtractFile` - Reads from archive and writes to `HANDLE hFile`. |
| `+88` (22 * 4) | `0x40A270` | `ImportFile` - Reads from `LPCSTR lpFileName` and writes to archive. |
| `+92` (23 * 4) | `0x409F40` | `AddDirectory` - Recursively adds a directory via `FindFirstFileA`. |
| `+96` (24 * 4) | `0x40A490` | Destructor / Cleanup |

## Key Functions
- `sub_40A3F0`: Magic number checker for `"LZSS"` and `"LZIS"`.
- `sub_401710`: GUI extraction loop, calls `ExtractFile` (`+84`).
- `sub_403370`: Archive updater, checks if an extracted file was modified and calls `ImportFile` (`+88`) to update the archive.
- `sub_40B1A0`: Header writer, writes the 40-byte `HMMSYS PackFile` header.
- `sub_4093C0`: Header reader/validator.
