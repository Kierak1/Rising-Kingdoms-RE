# docs/format_pak.md — HMMSYS PackFile Architecture

## Overview
Rising Kingdoms packages its assets (XML scripts, textures, sounds) into proprietary `.pak` archives. The Virtual File System (VFS) mounts these archives at startup and provides unified file access to the game engine, abstracting away whether a file is in a `.pak` or loose on the disk.

## Pak File Format
The file format uses a simple directory-at-the-front structure with a magic header.

### Header
The unpacker reads **32 bytes** before the count; the count is at `+0x20`,
not immediately after the 16-byte magic (reading it at `+0x10` gives garbage).

```c
struct PakHeader {
    char magic[16];    // "HMMSYS PackFile\n"
    uint8_t reserved[16]; // bytes 16..31; first dword is often 0x1A
    uint32_t count;    // at +0x20; e.g. 2969 in data.pak
    uint32_t unknown;  // at +0x24; e.g. 68563 in data.pak
};
```

### File Table
Immediately following the header is the file table, which uses prefix-compression for file paths to save space:
```c
struct PakEntry {
    uint8_t tl;       // Total length of the filename string
    uint8_t sl;       // Shared length (number of characters identical to the previous filename)
    char name_suffix[]; // The remaining characters (length = tl - sl)
    uint32_t offset;  // Absolute file offset to the file data
    uint32_t size;    // Size of the file data in bytes
};
```

## VFS Loading Pipeline
The game initializes its VFS via `InitVFS` (`0x724E50`), which executes the following pipeline:

1. **Initialization (`0x724E50`)**
   - Parses the command line for `-packs=` overrides.
   - Loads paths from `vxSettings.ini`.
   - Iterates over prioritized directories: `Patches/`, `Local/`, and finally `Packs/`.

2. **Directory Scanning (`sub_724A80`)**
   - Takes a directory path (e.g., `Packs/`) and scans for files ending in `.pak`.
   - Adds discovered `.pak` files to an internal `std::vector` of pack descriptors (`sub_4289E0`).

3. **Pak Mounting (`CVFSNode_Pak_Mount` - `0x6C0AD0`)**
   - Opens the `.pak` file using the generic file stream interface (which uses memory-mapped files under the hood via `0x72F1F7`).
   - Reads the first 18 (`0x12`) bytes and compares them against `HMMSYS PackFile\n`.
   - Reads the file count and the compressed file table.
   - Allocates an internal VFS Node tree (`sub_6A1500`) to hold the resolved file entries in memory.

## Hooking Strategy for File Swapping
To achieve runtime file swapping without modifying `.pak` files on disk, we have two primary hook vectors:

1. **VFS File Open Hook (`0x6E2FB0` or VFS high-level open)**
   - Intercept requests for specific filenames before the VFS queries the mounted pak nodes.
   - Redirect the request to a loose file on disk (e.g., in a `Mods/` folder).

2. **Pak Mount Interception (`0x724A80` or `0x724E50`)**
   - Force the engine to mount an additional `Mods/` directory BEFORE `Patches/` or `Packs/`.
   - Because the VFS mounts directories in priority order, files in directories mounted first will shadow/override files in directories mounted later.

## Loose Files Already Override Archives (No Mod Needed)

The VFS root mount list starts with a physical-directory node (`0x7E04A0`,
vtable slot 3 = `0x6E2FB0`, which calls `CreateFileA` with the VFS path). It is
inserted before the archive nodes, so a loose file in the game folder is served
instead of the same path inside a `.pak`. The shipped install already relies on
this for `assets/Interface` and `assets/Particles`.

Unpack the archives into the folder that contains `RK.exe`:

| Archive | Produces |
|---|---|
| `Packs/data.pak` | `Data/` |
| `Packs/assets.pak` | `Assets/` |
| `Local/<language>.pak` | `Assets/` and `Local/` |
| `Patches/*.pak` | paths stored in the patch |

Keep the `.pak` files: anything not unpacked falls back to them. Priority is
loose file > `Patches/` > `Local/<language>` > `Packs/`.

`Tools/RK_Packer/rk_unpack.py` does this in one step:

```powershell
python Tools\RK_Packer\rk_unpack.py "C:\path\to\Rising Kingdoms"
```

Existing loose files are kept unless `--force` is passed, so a re-run does not
clobber edits; use `--force` when a new/updated patch should overwrite them.
`--dry-run` only lists the archives. `Local/` archives for languages other than
`vxSettings.ini [Language] Default` are skipped.

After the extraction has been verified, the `.pak` files can be moved out of
`Packs/`, `Local/` and `Patches/`; the game then runs entirely from the loose
tree. `TestGame` was converted this way: 10,385 entries checked by SHA-256, the
paks moved to `TestGame/_pak_backup_20261206/TestGame/`, and the game
booted into an in-game save with no paks and no mods
(`ReverseEngineering/evidence/shots/pure_files_ingame.png`).

Verified live on a clean `TestGame` copy with no mods loaded: extracting only
`DATA/INTERFACE/MENU/MAINMENU.INI` to `data/interface/menu/mainmenu.ini` and
changing `[SinglePlayer] Text` to `LOOSEFILE` changed the main-menu button,
while every other asset still came from `assets.pak`/`english.pak`
(`ReverseEngineering/evidence/shots/loose_vfs_mainmenu.png`).

Also verified on the pak-only `TestGame/instances/P1` copy: adding only a loose
`DATA/INTERFACE/MENU/MAINMENU.INI` (plus the ModLoader's own loose files) shows
the ModLoader button and menu while `P1/Packs/data.pak` keeps its original
timestamp.

## In-place patching (same-size entries)

HMMSYS entries are stored **raw** (the unpacker reads `size` bytes directly at
`offset`; only whole archives may start with the separate `LZISR>` container).
Changing an entry in place is therefore possible **if the new content has
exactly the same size**, because the table's offset/size fields and every later
entry stay unchanged.

`Packs/data.pak` example (2969 entries):

| | |
|---|---|
| entry | `DATA\INTERFACE\MENU\MAINMENU.INI` |
| offset | `1,959,549` |
| size | `6,345` |
| storage | raw |

The ModLoader's patched INI is 6,325 bytes; adding a 20-byte INI comment
(`;modloader-pak-pad\r\n`) pads it to 6,345. Overwriting those bytes on a
**copy** of `data.pak`:

* the file table stayed identical (2969 entries, same names/offsets/sizes);
* the patched entry contains the `[News]` ModLoader block;
* the next entry (`MAINMENU_MULTIPLAYERDEMO.INI`, offset 1,965,894) was
  byte-identical;
* the archive size stayed 3,400,246.

Caveats: a different size, a compressed/`LZISR>` archive, or a higher-priority
`Patches/`/`Local/` copy requires rewriting the table/offsets (a repack).
`RK_ModLoaderButton` does **not** patch paks; its installer drops the patched
file as a loose override, which the VFS serves first and is safer.
