# Rising Kingdoms SDK Functions & Reverse Engineering Reference

This document lists reverse engineered functions identified in Rising Kingdoms (`RK.exe` / `Arch.EXE`) and the exported Mod Loader C++ API functions.

## 1. Engine / Archive Functions

### `ExtractFile` (`0x0040A1F0`)
- **Address**: `0x0040A1F0`
- **Class**: `CArchiveManager` (VTable `0x00419D5C`, Slot 21 / Offset `+0x54`)
- **Calling Convention**: `__thiscall` (MSVC x86; `pThis` in `ECX`)
- **Fastcall Hook Signature**:
  ```cpp
  int __fastcall Hooked_ExtractFile(void* pThis, void* edx_dummy, HANDLE hFile, int fileIndex);
  ```
- **Parameters**:
  - `pThis` (`ECX`): Pointer to `CArchiveManager` instance.
  - `edx_dummy` (`EDX`): Alignment register dummy parameter for `__fastcall` wrapper.
  - `hFile` (`[ESP+0x04]`): Win32 handle opened for writing extracted asset data.
  - `fileIndex` (`[ESP+0x08]`): Zero-based index of entry inside `.pak` directory.
- **Description**: Reads compressed/uncompressed file entry from `.pak` archive in 100 KB chunks (`0x186A0` bytes) and writes to `hFile`.

### `ImportFile` (`0x0040A270`)
- **Address**: `0x0040A270`
- **Class**: `CArchiveManager` (Slot 22 / Offset `+0x58`)
- **Calling Convention**: `__thiscall`
- **Description**: Reads loose file from disk (`LPCSTR lpFileName`) and inserts/updates entry in archive.

### `AddDirectory` (`0x00409F40`)
- **Address**: `0x00409F40`
- **Class**: `CArchiveManager` (Slot 23 / Offset `+0x5C`)
- **Calling Convention**: `__thiscall`
- **Description**: Recursively scans disk directory using `FindFirstFileA` and imports all contents into archive.

### `VFS_OpenFile` (`0x006A7500`)
- **Address**: `0x006A7500`
- **Calling Convention**: `__cdecl` or `__stdcall`
- **Description**: The main entry point for the engine to request a file. Searches through mounted VFS nodes (directories and `.pak` archives) to find and open the requested file.

### `CVFSNode_Pak_Mount` (`0x006C0AD0`)
- **Address**: `0x006C0AD0`
- **Class**: `CVFSNode_Pak` (`vtable 0x007DEEC4`)
- **Calling Convention**: `__thiscall`
- **Description**: Mounts a `.pak` archive into the VFS. Reads the 20-byte file header, verifies the `HMMSYS PackFile\n\x1a` magic string, and loads the entire directory table into memory.

### `InitVFS` (`0x00724E50`)
- **Address**: `0x00724E50`
- **Calling Convention**: `__cdecl`
- **Description**: Initializes the game's Virtual File System (VFS). Reads the `-packs=` command line argument and mounts default game directories (`Packs/`, `Local/`, `Patches/`) using `LoadPaksInDir`.

### `LoadPaksInDir` (`0x00724A80`)
- **Address**: `0x00724A80`
- **Calling Convention**: `__cdecl`
- **Prototype**: `void __cdecl LoadPaksInDir(const char *dirName, void *vfsObject, const char *prefix)`
- **Description**: Enumerates files in a given directory (`dirName`), filtering for `.pak` files, and mounts them into the specified VFS object.

### `CXMLClassDef::CreateMethod` (`0x005685F0`)
- **Address**: `0x005685F0`
- **Description**: Creates a new method dynamically in the XML definition based on parsed attributes.

### GameSpy Initialization (`0x0070E090`)
- **Address**: `0x0070E090`
- **Description**: Initializes the GameSpy `ServerBrowser` struct (`v16`). Sets the Master Server domains, reads the Game Name (e.g. "Rising Kingdoms") and Secret Key for validation.

### UI Multiplayer Event Handler (`0x0065F140`)
- **Address**: `0x0065F140`
- **Description**: Handles button clicks in `MPMENU.INI` / `OB_LOGIN.INI`. Hardcoded checks for Control IDs: 4097 (`HostGS`), 4098 (`Join`), 4099 (`HostLan`), handling login validations and executing multiplayer logic.

### `CVFSFile_Pak_Read` (`0x006C09A0`)
- **Address**: `0x006C09A0`
- **Class**: `CVFSFile_Pak` (`vtable 0x007DEE78`)
- **Calling Convention**: `__thiscall`
- **Description**: Reads an uncompressed file from a `.pak` archive by proxying the read call directly to the OS file handle at the file's specific data offset.

### `CXMLClassDef_ParseNode` (`0x00569A40`)
- **Address**: `0x00569A40`
- **Class**: `CXMLClassDefinition`
- **Calling Convention**: `__thiscall`
- **Description**: The master XML callback parser for `.SC.XML` class definitions. Extracts `<class>`, `<method>`, `<behavior>`, `<static_int>`, and `<static_str>` attributes and structures them in memory.

### `CXMLClassDef_CreateObject` (`0x005728B0`)
- **Address**: `0x005728B0`
- **Class**: `CXMLClassDefinition`
- **Calling Convention**: `__thiscall`
- **Description**: The factory function that takes a populated `CXMLClassDefinition` (with its `cpp_class` string) and instantiates the corresponding C++ game object (e.g. `CVXUnit`, `CVXScriptObj`, `CVXBuilding`). Returns the allocated pointer.

### `CStaticIntMap_GetPtr` (`0x0051E7F0`)
- **Address**: `0x0051E7F0`
- **Class**: `std::map<std::string, int>` (Custom MSVC implementation)
- **Calling Convention**: `__thiscall`
- **Description**: Performs a map lookup for an integer stat/property in a custom troop class definition.

### `CStaticStrMap_GetPtr` (`0x004F90E0`)
- **Address**: `0x004F90E0`
- **Class**: `std::map<std::string, std::string>`
- **Calling Convention**: `__thiscall`
- **Description**: Performs a map lookup for a string property in a custom troop class definition.

### `CVXScriptObj::CVXScriptObj` (`0x005784D0`)
- **Address**: `0x005784D0`
- **Class**: `CVXScriptObj` (VTable `0x007CB3A8`)
- **Calling Convention**: `__thiscall` (`pThis` in `ECX`)
- **Description**: Base object constructor for all game entities (units, buildings, settlements). Stores `CXMLClassDefinition*` at `this + 0x3C` and allocates 776 bytes (`0x308`).

### `CVXUnit::CVXUnit` (`0x005A0A10`)
- **Address**: `0x005A0A10`
- **Class**: `CVXUnit` (VTable `0x007CD6E8`)
- **Calling Convention**: `__thiscall` (`pThis` in `ECX`)
- **Description**: Unit constructor. Inherits `CVXScriptObj`, allocates 936 bytes (`0x3A8`), initializes health stats (`this + 0x348`/`0x34C`), mana (`this + 0x31C`), energy (`this + 0x324`), and behavior containers (`this + 0x374`).

### `CVXBuilding::CVXBuilding` (`0x004CF7A0`)
- **Address**: `0x004CF7A0`
- **Class**: `CVXBuilding` (VTable `0x007C3608`)
- **Calling Convention**: `__thiscall` (`pThis` in `ECX`)
- **Description**: Building constructor. Inherits `CVXScriptObj`, allocates 1040 bytes (`0x410`), initializes build state (`this + 0x31C`), production queue (`this + 0x340`), and destructor flag (`this + 0x40C`).

---

## 2. RKModLoader Exported API Functions (`RKModLoaderAPI.h`)

The Mod Loader proxy DLL (`d3d8.dll`) exports the following C-linkage functions for external plugins and modders:

### `RKModLoader_RegisterFileOverrideCallback`
```cpp
void RKModLoader_RegisterFileOverrideCallback(FileOverrideCallback cb);
```
Registers a custom callback function `bool (*FileOverrideCallback)(const char* relativePath, char* outOverridePath, size_t maxLen)` that can dynamically intercept asset queries.

### `RKModLoader_GetModCount`
```cpp
int RKModLoader_GetModCount(void);
```
Returns the total number of active, enabled mods loaded by the Mod Manager.

### `RKModLoader_GetModInfo`
```cpp
bool RKModLoader_GetModInfo(int index, RKModInfo* outInfo);
```
Retrieves manifest metadata for a mod by priority rank (0 = highest priority).

### `RKModLoader_AddVirtualAsset`
```cpp
bool RKModLoader_AddVirtualAsset(const char* relativePath, const char* diskPath);
```
Dynamically registers a virtual asset redirection (`relativePath` -> `diskPath`).

### `RKModLoader_InterceptFileLoad`
```cpp
bool RKModLoader_InterceptFileLoad(const char* relativePath, char* outOverridePath, size_t maxLen);
```
Queries the asset redirection pipeline directly for a given relative file path.

---

## 3. GameSpy Network Functions (LAN & Multiplayer)

### `Net_BindSocket` (`0x0070E370`)
- **Address**: `0x0070E370`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  SOCKET __cdecl Net_BindSocket(unsigned long ip, unsigned short port, int max_retries);
  ```
- **Parameters**:
  - `ip` (`unsigned long`): Target IPv4 address in network byte order. If set to `127.0.0.1` (`0x7F000001`), the engine automatically coerces it to `INADDR_ANY` (`0.0.0.0`).
  - `port` (`unsigned short`): Base UDP port number in host byte order (e.g. `40445` or `40447`).
  - `max_retries` (`int`): Maximum sequential port increment retries (+100 port retry loop).
- **Return Type**: `SOCKET` (`SOCKET` descriptor handle on success, or `INVALID_SOCKET` / `(SOCKET)-1` on binding error).
- **Description**: Creates a UDP socket (`SOCK_DGRAM`) and attempts to bind to the specified port. If `bind` fails due to port conflict, it repeatedly increments the port by 1 up to `max_retries` times.

### `Net_RecvLoop` (`0x0070E550`)
- **Address**: `0x0070E550`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl Net_RecvLoop(SOCKET s, char* buf, int len, struct sockaddr_in* from);
  ```
- **Parameters**:
  - `s` (`SOCKET`): Active, bound UDP socket handle to poll.
  - `buf` (`char*`): Target memory buffer to receive inbound packet payload.
  - `len` (`int`): Maximum byte capacity of `buf`.
  - `from` (`struct sockaddr_in*`): Pointer to `sockaddr_in` struct populated with sender's IPv4 address and port.
- **Return Type**: `int` (Number of payload bytes received, `0` on socket disconnect, or `-1` on error / `WSAEWOULDBLOCK`).
- **Description**: Main `recvfrom` execution loop for game network packets. Receives raw UDP datagrams and routes them to the packet decoding subsystem.

### `Net_PacketHandler` (`0x0070F290`)
- **Address**: `0x0070F290`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  void __cdecl Net_PacketHandler(SOCKET s, char* packet, int packetLen, struct sockaddr_in* senderAddr);
  ```
- **Parameters**:
  - `s` (`SOCKET`): Socket descriptor from which the packet was received.
  - `packet` (`char*`): Pointer to the raw incoming packet payload.
  - `packetLen` (`int`): Length of the incoming packet in bytes.
  - `senderAddr` (`struct sockaddr_in*`): Pointer to sender address structure.
- **Return Type**: `void`
- **Description**: Master network packet parser. Inspects lead byte token. If the packet starts with `\` (GameSpy query prefix), dispatches the packet payload to `Net_HandleQueryPacket`.

### `Net_HandleQueryPacket` (`0x0070F130`)
- **Address**: `0x0070F130`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl Net_HandleQueryPacket(SOCKET s, const char* query, int queryLen, struct sockaddr_in* clientAddr);
  ```
- **Parameters**:
  - `s` (`SOCKET`): Socket descriptor to use for responding.
  - `query` (`const char*`): Incoming query text string (e.g., `\status\`, `\basic\`).
  - `queryLen` (`int`): Length of query string in bytes.
  - `clientAddr` (`struct sockaddr_in*`): Address of the remote querying client.
- **Return Type**: `int` (`1` on successful response dispatch, `0` on malformed/unrecognized query).
- **Description**: Server-side GameSpy query handler. Parses request keys (`\status\`, `\basic\`), calls `Net_FormatServerStatus`, and transmits the formatted response to `clientAddr` via `sendto`.

### `Net_FormatServerStatus` (`0x0070F560`)
- **Address**: `0x0070F560`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl Net_FormatServerStatus(char* outBuf, int maxLen, int queryType);
  ```
- **Parameters**:
  - `outBuf` (`char*`): Output buffer to receive formatted GameSpy status key-value string.
  - `maxLen` (`int`): Maximum byte capacity of `outBuf`.
  - `queryType` (`int`): Query filter type (`0` for basic info, `1` for full server status).
- **Return Type**: `int` (Total length of the formatted status string in characters).
- **Description**: Server-side response builder. Formats standard GameSpy keys (`\hostname\`, `\gamename\`, `\gamever\`, `\numplayers\`, `\maxplayers\`) and appends `localip%d` entries using local IPs cached at `ADDR_LocalIPList` (`0x008F0EA0`).

### `SB_ServerBrowserLanUpdate` (`0x0070E4C0`)
- **Address**: `0x0070E4C0`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl SB_ServerBrowserLanUpdate(void* pServerBrowser, unsigned short port, int flags);
  ```
- **Parameters**:
  - `pServerBrowser` (`void*`): Pointer to GameSpy `ServerBrowser` instance structure (280 bytes).
  - `port` (`unsigned short`): Target LAN discovery UDP port (typically `40445`).
  - `flags` (`int`): Browser update state flags.
- **Return Type**: `int` (`1` on successful LAN socket initialization, `0` on binding error).
- **Description**: CLIENT: Initializes LAN server browsing mode, allocating and binding a new UDP socket for broadcasting query requests.

### `SB_ServerBrowserNew` (`0x0070E090`)
- **Address**: `0x0070E090`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  void* __cdecl SB_ServerBrowserNew(const char* gameName, const char* secretKey, int version);
  ```
- **Parameters**:
  - `gameName` (`const char*`): GameSpy registered game string (e.g., `"risingkingdoms"`).
  - `secretKey` (`const char*`): GameSpy secret key string for query authentication.
  - `version` (`int`): Engine network protocol version identifier.
- **Return Type**: `void*` (Pointer to newly allocated 280-byte `ServerBrowser` struct instance, or `NULL` on allocation failure).
- **Description**: Master GameSpy client/server SDK allocator. Allocates 280-byte browser struct, populates host/game metadata, and queries `gethostname`/`gethostbyname` to populate `ADDR_LocalIPList` (`0x008F0EA0`) and `ADDR_LocalIPCount` (`0x00913F78`).

### `SB_ServerBrowserThinkLAN` (`0x00712620`)
- **Address**: `0x00712620`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  void __cdecl SB_ServerBrowserThinkLAN(void* pServerBrowser);
  ```
- **Parameters**:
  - `pServerBrowser` (`void*`): Pointer to active `ServerBrowser` instance.
- **Return Type**: `void`
- **Description**: CLIENT: Per-frame processing routine. Polling loop that listens on the LAN query socket for incoming server replies, parses response datagrams, and invokes UI callbacks to update the multiplayer server list.

### `SB_SendQuery` (`0x0070FED0`)
- **Address**: `0x0070FED0`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl SB_SendQuery(SOCKET s, unsigned long destIP, unsigned short destPort, const char* queryStr);
  ```
- **Parameters**:
  - `s` (`SOCKET`): Active socket handle for outbound transmission.
  - `destIP` (`unsigned long`): Target IPv4 address in network byte order (`0xFFFFFFFF` / `255.255.255.255` for LAN broadcast).
  - `destPort` (`unsigned short`): Target UDP port number in host byte order (e.g. `40445`).
  - `queryStr` (`const char*`): Query payload string (e.g., `\status\`, `\basic\`).
- **Return Type**: `int` (Number of bytes transmitted, or `SOCKET_ERROR` / `-1` on failure).
- **Description**: CLIENT: Sends a GameSpy query datagram to the specified destination via `sendto`.

### `SB_SendQueryLoop` (`0x007103E0`)
- **Address**: `0x007103E0`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  void __cdecl SB_SendQueryLoop(void* pServerBrowser);
  ```
- **Parameters**:
  - `pServerBrowser` (`void*`): Pointer to active `ServerBrowser` instance.
- **Return Type**: `void`
- **Description**: CLIENT: Iterates over all known server entries in the browser list and periodically triggers `SB_SendQuery` to keep server pings and player counts up to date.

### `SB_RecvQueryLoop` (`0x007102B0`)
- **Address**: `0x007102B0`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl SB_RecvQueryLoop(void* pServerBrowser);
  ```
- **Parameters**:
  - `pServerBrowser` (`void*`): Pointer to active `ServerBrowser` instance.
- **Return Type**: `int` (Total number of processed server query response packets).
- **Description**: CLIENT: Drains the incoming socket response queue, matching arriving datagrams to pending server queries and updating server metadata in memory.

### `Net_StartupPortCheck` (`0x004057E0`)
- **Address**: `0x004057E0`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl Net_StartupPortCheck(void);
  ```
- **Parameters**: `void`
- **Return Type**: `int` (`1` if both ports `40445` and `40447` are available and successfully bound/released; `0` if either port binding fails).
- **Description**: Startup port verification routine. Temporarily creates sockets and attempts binding to UDP ports `40445` (GameSpy query) and `40447` (Host listen). If either port is occupied, returns `0`, causing `Net_InitSubsystems` (`0x007245B0`) to set `byte_80E5E6` (`0x0080E5E6`) to `0`, permanently blocking the multiplayer UI menu (`0x00663428`).

### `Net_InitSubsystems` (`0x007245B0`)
- **Address**: `0x007245B0`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  bool __cdecl Net_InitSubsystems(void);
  ```
- **Parameters**: `void`
- **Return Type**: `bool` (`true` if network subsystem initialization succeeds; `false` on failure).
- **Description**: Master engine networking initialization. Calls `WSAStartup`, executes `Net_StartupPortCheck` (`0x004057E0`), and sets global flag `byte_80E5E6` (`0x0080E5E6`) to `1` on success or `0` on failure.

### `UI_HandleLANMenu` (`0x006631A0`)
- **Address**: `0x006631A0`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl UI_HandleLANMenu(void* pUIContext, int eventId);
  ```
- **Parameters**:
  - `pUIContext` (`void*`): Pointer to active UI controller instance.
  - `eventId` (`int`): UI action/button event identifier.
- **Return Type**: `int` (`0` if blocked by `byte_80E5E6 == 0`, `1` if LAN menu entry is allowed).
- **Description**: Handles button events in the multiplayer LAN menu. Checks `byte_80E5E6` at `0x0080E5E6`. At conditional jump `0x00663428`, if `byte_80E5E6 == 0` (jne instruction `75 7A`), jumps to error handler at `0x006634A4` and displays "Couldn't open port 40445 or 40447".

---

## 5. Unit Production & Queue Functions

### `CVXBuilding::UpdateTick` (`0x004D1890`)
- **Address**: `0x004D1890`
- **Class**: `CVXBuilding` (VTable `0x007C3608`, Slot 28)
- **Calling Convention**: `__thiscall` (`ECX=this`)
- **Description**: Master per-tick update method for buildings. Executes building state checks and triggers unit training queue processing.

### `BuildingProduction_ProcessQueue` (`0x004D0C40`)
- **Address**: `0x004D0C40`
- **Class**: `CVXBuilding`
- **Calling Convention**: `__userpurge` (`EDI=this`)
- **Description**: Main training queue tick loop. Increments progress ticks on queued items, checks completion against `totalBuildTicks`, and spawns finished unit entities.

### `CVXUnit::OnSpawn` (`0x005A6FF0`)
- **Address**: `0x005A6FF0`
- **Class**: `CVXUnit` (VTable `0x007CD6E8`)
- **Calling Convention**: `__cdecl`
- **Description**: Spawns unit entity. Calls `CXMLClassDef_CreateObject` (`0x005728B0`), sets unit position near rally point, links XML class properties, and initializes health/mana.

### `QueueUnitCommand` (`0x0043C620`)
- **Address**: `0x0043C620`
- **Calling Convention**: `__cdecl`
- **Description**: Enqueues unit training command from player UI or AI controller into building's `m_pProductionQueue` (`+0x340`).


## 4. Map & Level Loading Functions

### `Map_OpenArchive` (`0x005077F0`)
- **Address**: `0x005077F0`
- **Calling Convention**: `__fastcall` (ECX = `pOutFlag`, EDX = `szMapPath`, Stack parameters)
- **Prototype**:
  ```cpp
  char* __fastcall Map_OpenArchive(_BYTE *pOutFlag, char *szMapPath, _DWORD *pOutArchiveObj, _DWORD *pOutVFSFile, _DWORD *pOutStream, int bMountCurrentGame);
  ```
- **Description**: Opens `.bfhp` scenario archive, verifies 4-byte `HPFS` magic signature (`0x53465048`), instantiates HPFS parser object (`0x006C5540`), and mounts embedded map files to VFS path `CurrentGame/`.

### `Map_LoadLevel` (`0x0050A000`)
- **Address**: `0x0050A000`
- **Calling Convention**: `__fastcall` (ECX = `pGameWorld`, EDX = `pMapName`)
- **Prototype**:
  ```cpp
  int __fastcall Map_LoadLevel(int *pGameWorld, int pMapName, int pMapConfig);
  ```
- **Description**: Master level load dispatcher and validation handler. Initializes player slots array (16 slots), verifies map checksum, loads environment settings (`CurrentGame/env.42`), and executes `Map_ParseSections` (`0x0050A6F0`).

### `Map_ParseSections` (`0x0050A6F0`)
- **Address**: `0x0050A6F0`
- **Calling Convention**: `__userpurge`
- **Prototype**:
  ```cpp
  void __userpurge Map_ParseSections(_DWORD *pWorld, int mapId, int pConfig, int pState1, int pState2, _DWORD *pXMLParser);
  ```
- **Description**: Parses `CurrentMap/map.xml`, sets fog of war (`fogvisible`/`explvisible`), random seed, player spawn positions, and triggers `Terrain_LoadGrid` (`0x00639780`) and `exported.map.obj.xml` entity loading.

### `Terrain_LoadGrid` (`0x00639780`)
- **Address**: `0x00639780`
- **Calling Convention**: `__stdcall`
- **Prototype**:
  ```cpp
  int __stdcall Terrain_LoadGrid(int pTerrainContext, _DWORD *pTileBounds, int flags);
  ```
- **Description**: Decodes binary heightmap elevations, tile textures, and collision grid data from `exported.map.terrain.grid`.

---

## 6. Player & Resource Management Functions

### `CPlayer::SetResource` (`0x00549440`)
- **Address**: `0x00549440`
- **Calling Convention**: Custom `__stdcall` (`EDI` = `pPlayer`, `EAX` = `resourceID`, `[ESP+0x04]` = `newAmount`)
- **Prototype**:
  ```cpp
  void __stdcall CPlayer_SetResource(int newAmount);
  ```
- **Parameters**:
  - `EDI`: Pointer to target `CPlayer` structure instance.
  - `EAX`: `resourceID` (`0` = Gold, `1` = Gems, `2` = Support/Population, `3` = Glory).
  - `newAmount` (`[ESP+0x04]`): Absolute target resource amount to set.
- **Description**: Sets, adds, or deducts a player's resource amount. Performs bounds checks against 0 and `maxResourceCap` (`m_pMaxResourceCaps`), updates buffer states, and notifies UI listeners.

### `CPlayer::CanAfford` (`0x00549A90`)
- **Address**: `0x00549A90`
- **Calling Convention**: `__thiscall` (`ECX` = `pPlayer`)
- **Description**: Verifies if player's current resources meet the required costs for unit training, building construction, or technology research. Returns `1` (true) if affordable, `0` (false) otherwise.

### `Cheat_GiveGoldGems` (`0x00642AB0`)
- **Address**: `0x00642AB0`
- **Calling Convention**: `__cdecl`
- **Description**: Engine cheat command handler. Obtains `m_pLocalPlayer` from `[0x008F3730] + 0x4BC`, reads `maxGold` and `maxGems` from `m_pMaxResourceCaps` (`+0x88`), and invokes `CPlayer::SetResource` (`0x00549440`).

### `Cheat_GiveGlory` (`0x00642B00`)
- **Address**: `0x00642B00`
- **Calling Convention**: `__cdecl`
- **Description**: Engine cheat command handler. Obtains `m_pLocalPlayer` and sets Glory (`resourceID = 3`) to maximum via `CPlayer::SetResource` (`0x00549440`).



