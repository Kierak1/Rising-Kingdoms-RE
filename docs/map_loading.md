# Rising Kingdoms Map & Level Loading Reverse Engineering Specification

## 1. Overview & Architecture

Rising Kingdoms uses a structured scenario/map loading architecture centered around container archives (`.bfhp`), virtual file system (VFS) mounting (`CurrentGame/` and `CurrentMap/`), and dedicated sub-parsers for terrain, pre-placed objects, and scenario metadata.

The primary map container file extension is **`.bfhp`** (Haemimont Pack File Scenario). Internally, these containers use the **`HPFS`** (Haemimont Pack File Scenario) binary signature header. When a level is launched, the engine parses the `.bfhp` container, mounts its embedded assets into the engine's VFS virtual directories (`CurrentGame/` and `CurrentMap/`), and executes a multi-stage loading pipeline to populate terrain grids, object hierarchies, player spawn points, fog of war, and ambient lighting environments.

---

## 2. File Formats & Search Strings

### 2.1 Discovered Strings & References
- **`.BFHP` / `.bfhp`**: The primary level/scenario file extension (Addresses: `0x007BEC28`, `0x007C00A8`).
- **`HPFS`**: 4-byte ASCII magic signature header (`0x53465048` in Little-Endian) located at byte offset `0x00` of `.bfhp` files (Checked at `0x0050790B`).
- **`scenarios/`**, **`Scenarios/DeoMap`**, **`Scenarios/`**: Default scenario search directories (Addresses: `0x007BC3E8`, `0x007D46BC`, `0x007D4914`).
- **`exported.map.terrain.grid`**: Binary terrain grid and heightmap data file (Address: `0x007D48D8`).
- **`exported.map.obj.xml`**: Pre-placed entities, units, buildings, and doodads XML file (Address: `0x007D48F4`).
- **`CurrentGame/`**, **`CurrentMap/`**: VFS virtual root mount points for loaded map resources (Addresses: `0x00507A92`, `0x0050AA5A`).
- **`CurrentGame/env.42`**: Environment, skybox, and lighting configuration table (Address: `0x0050A375`).

### 2.2 `.bfhp` / HPFS Container Structure
```
+-------------------------------------------------------------------------+
| HPFS Container Header (4 Bytes: "HPFS" / 0x53465048)                   |
+-------------------------------------------------------------------------+
| Directory Table & File Allocation Index                                 |
|   - Entry 1: CurrentMap/map.xml                                         |
|   - Entry 2: exported.map.terrain.grid                                  |
|   - Entry 3: exported.map.obj.xml                                       |
|   - Entry 4: CurrentGame/env.42                                         |
+-------------------------------------------------------------------------+
| Embedded Data Payload Chunks                                            |
+-------------------------------------------------------------------------+
```

### 2.3 Inner Map Files & Sections
1. **`CurrentMap/map.xml` (Map Manifest & Player Setup)**:
   - Contains map display string (`name`), scenario random seed (`seed`), fog of war settings (`fogvisible`, `explvisible`), checksum hashes (`hashes`), and player slot arrays (16 slots, 192 bytes per slot).
2. **`exported.map.terrain.grid` (Terrain Grid & Heightmap)**:
   - Structured in 64x64 cell blocks. Encodes tile height elevations, tile texture indices, collision/pathfinding flags, and settlement terrain mutability masks.
3. **`exported.map.obj.xml` (Pre-Placed Object Manifest)**:
   - XML definitions parsed by `CXMLClassDef_ParseNode` (`0x00569A40`) and instantiated via `CXMLClassDef_CreateObject` (`0x005728B0`). Instantiates `CVXUnit` (`0x005A0A10`), `CVXBuilding` (`0x004CF7A0`), settlements, resources, and triggers.

---

## 3. Map Loading Pipeline Execution Flow

```
[UI / Game Start] (sub_66B250 / sub_66A2B0)
        │
        ▼
[Map Archive Mount & Opener] sub_5077F0 (0x005077F0)
        │  ├── Append ".BFHP" if missing
        │  ├── Open file via VFS (off_80D7A0)
        │  ├── Verify magic signature "HPFS" (0x53465048) at 0x0050790B
        │  └── Mount embedded files into "CurrentGame/" VFS path (0x00507A92)
        │
        ▼
[Level Load & Validation Setup] sub_50A000 (0x0050A000)
        │  ├── Initialize player slots (16 players)
        │  ├── Validate map checksum & missing map message
        │  └── Load environment config "CurrentGame/env.42" (0x0050A375)
        │
        ▼
[Map Section Parser] sub_50A6F0 (0x0050A6F0)
        │  ├── Parse "CurrentMap/map.xml"
        │  ├── Set fog of war & exploration flags (fogvisible, explvisible)
        │  ├── Parse seed, player indices, briefing text (lastgamemsg)
        │  └── Trigger object and terrain subsystem loads
        │
        ├──► [Terrain Grid Loader] sub_639780 (0x00639780)
        │      └── Load & decode "exported.map.terrain.grid" (64x64 cell blocks)
        │
        └──► [Object XML Parser] sub_534130 (0x00534130) / sub_625C60 (0x00625C60)
               └── Parse "exported.map.obj.xml" via XML Class Factory
```

---

## 4. Primary Function Signatures & Calling Conventions

### 4.1 `Map_OpenArchive` (`sub_5077F0` at `0x005077F0`)
Primary function responsible for opening map `.bfhp` containers, checking magic headers, and mounting VFS directories.

- **Address**: `0x005077F0`
- **Calling Convention**: `__fastcall` (ECX = `pOutFlag`, EDX = `szMapPath`, Stack = `pOutArchiveObj`, `pOutVFSFile`, `pOutStream`, `bMountCurrentGame`)
- **Prototype**:
  ```cpp
  char* __fastcall Map_OpenArchive(
      _BYTE *pOutFlag,        // ECX: Pointer to byte flag (0 = scenario, 1 = custom map)
      char *szMapPath,        // EDX: Map file relative path (e.g. "scenarios/Crossroads")
      _DWORD *pOutArchiveObj, // [ESP+0x04]: Output pointer to allocated HPFS archive reader object
      _DWORD *pOutVFSFile,    // [ESP+0x08]: Output pointer to VFS file descriptor
      _DWORD *pOutStream,     // [ESP+0x0C]: Output pointer to data stream handle
      int bMountCurrentGame   // [ESP+0x10]: Mounting flag (1 = mount to "CurrentGame/")
  );
  ```
- **Return Value**: Returns `NULL` (`0`) on success, or a pointer to an error string constant on failure.

### 4.2 `Map_LoadLevel` (`sub_50A000` at `0x0050A000`)
Master game world level loading routine.

- **Address**: `0x0050A000`
- **Calling Convention**: `__fastcall` (ECX = `pGameWorld`, EDX = `pMapName`, Stack = `pMapConfig`)
- **Prototype**:
  ```cpp
  int __fastcall Map_LoadLevel(
      int *pGameWorld,        // ECX: Pointer to CGameWorld instance
      int pMapName,           // EDX: Pointer to map name string
      int pMapConfig          // [ESP+0x04]: Pointer to map configuration object
  );
  ```
- **Return Value**: Returns `1` on successful level initialization, `0` on load error or missing map file.

### 4.3 `Map_ParseSections` (`sub_50A6F0` at `0x0050A6F0`)
Parses `map.xml` manifest tags and initializes player spawn locations and fog settings.

- **Address**: `0x0050A6F0`
- **Calling Convention**: `__userpurge` (ECX = `pWorld`, EBX = `mapId`, EBP = `pConfig`, EDI = `pState1`, ESI = `pState2`, Stack = `pXMLParser`)
- **Prototype**:
  ```cpp
  void __userpurge Map_ParseSections(
      _DWORD *pWorld,         // ECX: Pointer to CGameWorld instance
      int mapId,              // EBX: Zero-based map ID index
      int pConfig,            // EBP: Config pointer
      int pState1,            // EDI: State flags 1
      int pState2,            // ESI: State flags 2
      _DWORD *pXMLParser      // Stack: XML parser context pointer
  );
  ```

### 4.4 `Terrain_LoadGrid` (`sub_639780` at `0x00639780`)
Reads and decodes the binary terrain grid mesh and heightmap elevations.

- **Address**: `0x00639780`
- **Calling Convention**: `__stdcall`
- **Prototype**:
  ```cpp
  int __stdcall Terrain_LoadGrid(
      int pTerrainContext,    // Pointer to CTerrainContext structure
      _DWORD *pTileBounds,    // Pointer to tile bounding box array [minX, minY, maxX, maxY]
      int flags               // Load flags
  );
  ```

---

## 5. Memory Data Structures

### 5.1 Player Slot VFS Structure (`192` bytes / `0xC0`)
Used during UI setup and level initialization (`sub_50A000`):
```cpp
struct PlayerSlotVFS {
    uint32_t dwPlayerClass;     // +0x00: Player class / race ID
    uint32_t dwTeam;            // +0x04: Team index (0..15)
    uint8_t  bIsActive;         // +0x08: Player active flag (1 = active)
    uint8_t  pad[47];           // +0x09: Reserved state
    char     szPlayerName[136]; // +0x38: Player display name string
    uint8_t  bColorId;          // +0xC0: Player color ID
};
```

### 5.2 World Player State Structure (`1532` bytes / `0x5FC`)
Populated during `sub_50A6F0` (Array offset `383 * player_idx + 304` DWORDs):
```cpp
struct WorldPlayerState {
    uint32_t dwPlayerId;        // +0x000: Player index (0..15)
    uint32_t dwRaceId;          // +0x004: Race/Faction ID (Human, Forester, Darkling)
    uint32_t dwTeamId;          // +0x008: Team ID
    uint32_t dwStartingGold;    // +0x00C: Starting gold resources
    uint32_t dwStartingGems;    // +0x010: Starting glory/gems resources
    float    fSpawnX;           // +0x014: Player spawn point X coordinate
    float    fSpawnY;           // +0x018: Player spawn point Y coordinate
    float    fSpawnZ;           // +0x01C: Player spawn point Z coordinate
    uint8_t  bIsAI;             // +0x020: Computer AI control flag
    uint8_t  pad[1499];         // +0x021: Extended player state
};
```

---

## 6. Hook Points for Custom Map Injection & Level Modding

To enable custom map formats, loose directory map loading, or custom level injection, the following four hook points are available:

1. **Hook Point 1: Map Path Interception (`Map_OpenArchive` entry at `0x005077F0`)**:
   - **Target**: `0x005077F0`
   - **Interception**: Modify EDX (`szMapPath`) to redirect map open queries from standard `Scenarios/` to custom mod subdirectories or loose map folders.
2. **Hook Point 2: Magic Signature & Format Bypass (`0x0050790B`)**:
   - **Target**: `0x0050790B` (`cmp v22, 'HPFS'`)
   - **Interception**: Replace `HPFS` check with custom format validation (e.g., zip archive magic or loose directory marker), enabling custom uncompressed map archives.
3. **Hook Point 3: VFS Directory Redirection (`0x00507A92`)**:
   - **Target**: `0x00507A92` (`sub_6A7250("CurrentGame/", ...)`)
   - **Interception**: Intercept the virtual directory mounting call to redirect `CurrentGame/` and `CurrentMap/` queries to loose asset paths on disk.
4. **Hook Point 4: Post-Map Load Entity Injection (`0x0050AA5A`)**:
   - **Target**: `0x0050AA5A` (Right after `CurrentMap/map.xml` loading)
   - **Interception**: Hook after XML parsing completes to inject custom game objects, custom script triggers, or modify player starting resources prior to world initialization.
