# arch/save_load.md — Rising Kingdoms Save & Load System

## Overview

Rising Kingdoms uses the `.bfhp` (HPFS archive) container format for save files,
the same container used for map files. Save games are stored in `AdvSaveGame/`
relative to the game's working directory. The save system is implemented via
`CVXPersistStream*` classes and the HPFS archive writer/reader.

---

## Save File Format

| Property       | Value                                    |
|----------------|------------------------------------------|
| Container      | HPFS archive (same as `.bfhp` map files)|
| Magic Header   | `0x53465048` = `"HPFS"` (big-endian)    |
| Save Directory | `AdvSaveGame/`                           |
| Quick Save     | `AdvSaveGame/currentadv.bfhp`            |
| Named Saves    | `AdvSaveGame/<savename>.bfhp`            |
| Profile Saves  | `pfsave.sav` (player profile data)      |

The save container is a standard HPFS archive (see `arch/format_pak.md` for the
HPFS format). Inside the archive, game state is serialized as an XML stream
via the `CVXPersistStream` class family.

---

## Persist Stream Classes

| Class Name                  | String Address | Purpose                         |
|-----------------------------|----------------|---------------------------------|
| `CVXPersistStreamSave`      | `0x7D2688`     | Main game state serializer      |
| `CVXPersistStreamSaveXML`   | `0x7D2670`     | XML-format state serializer     |
| `CVXPersistStreamHashSave`  | `0x7D25BC`     | Checksum/hash verifier for save |

Class registration at `0x80992C` (xref of `CVXPersistStreamSave` string).

---

## Key Functions

### `Game_SaveAdventure` (`0x4C1A90`)
- **Address**: `0x4C1A90`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl Game_SaveAdventure(_DWORD* pScriptArgs);
  ```
- **Description**: Script-callable save entry point (registered as `"SaveAdventure"`
  in the world script table at `0x4C2570`). Checks save-allowed flag at
  `dword_8F3730 + 80`. If the save is a "quick save" (`v2` flag), builds a path
  via `sub_4090C0` from `dword_90378C + 272` and delegates to `sub_726B30` (the
  HPFS stream writer). Sets the save cooldown timer at `dword_903ACC = 500`.

### `SaveGame_WriteArchive` (`0x4C4840`)
- **Address**: `0x4C4840`
- **Calling Convention**: `__thiscall` (`ECX` = save manager object)
- **Prototype**:
  ```cpp
  char* __thiscall SaveGame_WriteArchive(SaveManager* this, char* filename);
  ```
- **Description**: Core save-to-disk function. Allocates an HPFS archive object
  (`0x68` bytes, constructor at `sub_6C5540`), resolves the save path in the VFS
  (`off_80D7A0` = VFS path resolver at slot 207), builds the path
  `"AdvSaveGame/" + filename`, then calls `sub_4C45E0` to write the final
  `"AdvSaveGame/currentadv.bfhp"` quick-save file.

### `LoadGame_ReadArchive` (`0x4C4A10`)
- **Address**: `0x4C4A10`
- **Calling Convention**: `__thiscall` (`ECX` = save manager object)
- **Prototype**:
  ```cpp
  char* __thiscall LoadGame_ReadArchive(SaveManager* this, char* filename);
  ```
- **Description**: Complementary load function. Uses the same path resolution and
  `"AdvSaveGame/"` prefix pattern. Opens the `.bfhp` archive and mounts it to
  the VFS, then triggers `Map_LoadLevel` (`0x0050A000`) to restore game state.

### HPFS Archive Constructor (`0x6C5540`)
- **Address**: `0x6C5540`
- Already documented in `arch/format_pak.md` and `SDK/addresses.h`.

---

## Save Flow

```
Player presses Save
  → Game_SaveAdventure (0x4C1A90)          [script entry, checks save-allowed flag]
    → SaveGame_WriteArchive (0x4C4840)     [creates HPFS archive object]
      → VFS path resolver (off_80D7A0)    [resolves "AdvSaveGame/<name>"]
      → sub_4C45E0 (HPFS stream writer)   [writes currentadv.bfhp]
        → CVXPersistStreamSave            [serializes game state to XML stream]
        → HPFS_Constructor (0x6C5540)     [packs stream into .bfhp archive]
```

## Load Flow

```
Player selects Load Game
  → LoadGame_ReadArchive (0x4C4A10)        [opens .bfhp archive]
    → Map_OpenArchive (0x005077F0)         [mounts HPFS to VFS at "CurrentGame/"]
      → Map_LoadLevel (0x0050A000)         [restores world state]
        → Map_ParseSections (0x0050A6F0)  [restores player slots, entities]
          → CVXPersistStreamSave          [deserializes XML state]
```

---

## Hook Points

| Purpose                         | Address     | Method                             |
|---------------------------------|-------------|------------------------------------|
| Intercept all save operations   | `0x4C1A90`  | Hook entry before path resolution  |
| Intercept all load operations   | `0x4C4A10`  | Hook entry, redirect save path     |
| Inject custom save data section | `0x4C45E0`  | Hook HPFS stream writer            |
| Read/write quick-save path      | `0x4C49D0`  | Modify `"AdvSaveGame/currentadv.bfhp"` pointer |

---

## Notes

- Save-allowed flag: `*(dword_8F3730 + 80)` — if `0`, saves are blocked (campaign
  scripting can disable saving in specific mission sections).
- Save cooldown: `dword_903ACC` is set to `500` after each save to throttle rapid
  re-saves.
- The `"sequence from savegame does not compile"` error string at `0x7CD130`
  indicates save files embed compiled VM script sequences that are re-compiled on
  load. This is a potential modding hook for injecting custom scripted events into
  save states.
