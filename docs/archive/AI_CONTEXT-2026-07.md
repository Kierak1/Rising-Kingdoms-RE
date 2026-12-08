# AI Context: Rising Kingdoms Modding Tool Kit

## Project State
We are building a modding toolkit for Rising Kingdoms (2004). The goal is to allow runtime pak swapping, custom troops, custom UI, and multiplayer networking via reverse engineering the engine's original C++ structure.

## Achievements
- **VFS & Pak Loading**: Documented `CArchiveManager`, `ExtractFile`, and `VFS_OpenFile`. The original mod loader successfully intercepts `.pak` extraction at `0x0040A1F0`.
- **XML Class Factory**: Mapped `CXMLClassDef_ParseNode` and the object instantiation factory `CXMLClassDef_CreateObject` (`0x005728B0`). The engine maps XML strings (e.g. `CVXUnit`) to constructors via a hardcoded string comparison pipeline.
- **Unit Structures**: Fully populated `CVXUnit` and `CVXBuilding` structs in `SDK/structs.h` with exact byte offsets.
- **UI Rendering**: Verified the Custom UI parsing of `MPMENU.INI` and located key hook points for injecting mod-manager buttons (`0x0065F140`).
- **GameSpy & Networking**: Decompiled the GameSpy network stack and port-blocking routines (`Net_StartupPortCheck` at `0x004057E0`).
- **Network Stack (multiplayer lockstep)**: Fully reversed. RUDP framing (`0x53` magic, flag byte, u32 tick, ≤420 B), 3-generation per-peer ring, NACK/retransmit, adaptive tick duration, nine-field `GameHashes` checksum, and the complete desync → MessageBox → lobby teardown chain. See `SDK/docs/network.md` and `SDK/docs/net/`. 110 functions renamed in the IDB.
- **Organization**: Project is actively maintained by AI subagents running autonomous RE tasks, storing discoveries in `SDK/` and `arch/`.

## Active Goals
- Reverse engineer Unit Production/Training Queues.
- Map the Resource Management (Gold, Glory) system.
- Map the Level Loading / Map parsing logic.
