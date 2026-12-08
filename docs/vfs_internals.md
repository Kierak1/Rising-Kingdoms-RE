# Rising Kingdoms Virtual File System (VFS) Internals

This document details the internal workings of the VFS architecture found during static analysis of the game executable. It covers how the engine mounts, maps, and reads resources transparently from both the disk and `.pak` archives.

## Core Components

### 1. VFS Initialization and Mounting (`sub_724E50`)
- **Address:** `0x00724E50`
- **Role:** Sets up the initial VFS environment during game startup.
- **Process:** It calls `sub_724A80` for directories like `Patches/`, `Local/`, and `Packs/`.

### 2. Directory Mounter (`sub_724A80`)
- **Address:** `0x00724A80`
- **Role:** Scans a specific path (e.g., `Packs/`) for `.pak` files.
- **Process:** 
  - Iterates over files using a VFS native `FindFirstFile` equivalent (`VFS_FindFirstFile_sub_6A7750` at `off_80D7AC`).
  - Matches the `.pak` extension.
  - Registers the discovered `.pak` archives into a list.

### 3. VFS Configuration Interperter (`sub_6B8890`)
- **Address:** `0x006B8890`
- **Role:** Reads VFS mount configurations (processing instructions like `Pack`, `HPFS`, `Trans`, `Multi`).
- **Process:** When a `Pack` instruction is encountered, it triggers the `.pak` mounting process via `sub_6C12F0`.

### 4. `.pak` Mount Handler (`CVFSNode_Pak_Mount_sub_6C0AD0`)
- **Address:** `0x006C0AD0`
- **Role:** Mounts a specific `.pak` archive and loads its directory table.
- **Process:**
  - Reads the first 40 bytes.
  - Verifies the magic header: `HMMSYS PackFile\n\x1a`.
  - Extracts the **number of entries** (DWORD at offset 32) and the **directory table size** (DWORD at offset 36).
  - Allocates memory and issues a read for the entire directory table into memory, allowing O(1) lookups later.

---

## File Resolution & Reading

### 1. Main File Request Gateway (`VFS_OpenFile` / `sub_6A7500`)
- **Address:** `0x006A7500`
- **Role:** The primary function the engine calls when it needs a file (e.g., `DATA/SETTINGS.XML`).
- **Process:** Traverses the mounted VFS nodes (both loose folders and `.pak` files) and calls their virtual `OpenFile` methods.

### 2. `CVFSNode_Pak::OpenFile` (`sub_6C0CD0`)
- **Address:** `0x006C0CD0`
- **Role:** Resolves a file path against the loaded `.pak` directory table.
- **Process:**
  - If the file exists in the directory, it allocates a `CVFSFile_Pak` object (`0x20` bytes, vtable at `0x7DEE78`).
  - Initializes it with the specific file's offset and size within the archive.

### 3. `CVFSFile_Pak::Read` (`sub_6C09A0`)
- **Address:** `0x006C09A0`
- **Role:** Reads the actual file data.
- **Process:** 
  - The game **does not decompress** files on the fly. 
  - It proxies the read request to the underlying OS file handle for the `.pak`, shifted by the file's start offset (`this + 20`) and constrained by the file size (`this + 24`).
  - This confirms that files inside `.pak` archives are stored contiguously in their raw, uncompressed form.
