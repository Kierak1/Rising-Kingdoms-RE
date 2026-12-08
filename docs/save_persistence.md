# docs/save_persistence.md — Save Games & Persistence Architecture

## Overview
Rising Kingdoms uses a unified, virtualized persistence engine for save games, relying heavily on a custom serialization class called `CVXPersistent`. Game state objects can stream themselves into this persistence engine, which is then backed by the same VFS (Virtual File System) architecture used for loading assets.

## The CVXPersist Architecture
Every game object that needs to be serialized inherits from (or implements) the `CVXPersistent` interface.
Serialization streams are handled through the `CVXPersistStream` base class, with specific implementations for different serialization strategies:
- `CVXPersistStreamLoad`: Used for deserialization (loading).
- `CVXPersistStreamSave`: Used for binary serialization (saving).
- `CVXPersistStreamSaveXML`: Supports exporting the game state into an XML-like hierarchical format.
- `CVXPersistStreamHashSave`: Used to hash the game state (very likely used by the multiplayer lockstep `Net_AdvanceSimulationTick` to verify determinism!).

Objects are loaded/saved using a structured virtual call (e.g., `(*(int (__thiscall **)(_DWORD *, int, const char *, _DWORD))(v13[0] + 84))(v13, buffer, "game_settings", 0)`). 

## Save Game VFS Mounting
Save games are not treated as flat files, but as entire virtual file systems.
- When an Adventure Mode save is created (`SaveGame_WriteAdvArchive` at `0x4C4AC0`), the game creates a new `CVFSNode_HPFS` node mounted at the virtual path `AdvSaveGame/`.
- The actual state is written as a `.bfhp` file (e.g., `currentadv.bfhp`), which is a proprietary Haemimont Pack File System (HPFS) archive. 
- When loading a save (`SaveGame_LoadAdvArchive` at `0x4C4840`), the `.bfhp` file is dynamically mounted back onto `AdvSaveGame/`, and the engine reads internal nodes like `game_settings` using the `CVXPersistStreamLoad` pipeline.

## Error Handling
The serialization engine uses C++ exceptions heavily.
- Throwing `.?AVCVXPersistException@@` / `.PAVCVXPersistException@@` when reading out-of-bounds or encountering corrupted data.
- Global UI catchers in the Crash Logger and UI Alert system map these failures to specific string keys, such as:
  - `[[3414943]]Cannot open file. This may be caused by a corrupt savegame file.[[]]`
  - `[[3401964]]Bad file format. This may be caused by a corrupt savegame file.[[]]`
  - `[[3388979]]Seek fail. This may be caused by a corrupt savegame file.[[]]`

## Crash Logs
If a fatal error occurs during serialization (or lockstep desync), `Crash_WriteLog` (`0x726400`) writes out a `.log` file detailing the specific savegame version loaded, the active map, and the game time/tick count.
