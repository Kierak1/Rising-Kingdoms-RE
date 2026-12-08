# Rising Kingdoms — Unit Production & Training Queues Architecture

## 1. Overview

In Rising Kingdoms (Engine version 1.0/Arch.EXE), unit production, training queues, building upgrades, and research are managed primarily by `CVXBuilding` (VTable `0x007C3608`, Constructor `0x004CF7A0`).

Buildings maintain internal production queues to track queued units and technologies, process per-tick training progress, check player resource requirements (Gold, Glory, Food/Population), verify prerequisites, and spawn unit entities (`CVXUnit`) upon completion.

---

## 2. CVXBuilding Data Layout & Production Queue Offsets

`CVXBuilding` inherits `CVXScriptObj` (0x308 bytes) and has a total size of 1040 bytes (`0x410`).

```
+-------------------------------------------------------------------------------+
|                        CVXBuilding Object Layout (0x410)                     |
+--------+--------+-------------------------------------------------------------+
| Offset | Hex    | Field & Description                                         |
+--------+--------+-------------------------------------------------------------+
| +0x000 | 0x000  | base CVXScriptObj (0x308 bytes, VTable 0x007CB3A8)          |
| +0x308 | 0x308  | int32_t m_nBuildingState (Idle=0, Build=1, Res=2, Train=3)  |
| +0x30C | 0x30C  | float m_vRallyPoint[3] (World XYZ rally position coordinates)|
| +0x318 | 0x318  | uint8_t m_bIsConstructed (1 if finished building, 0 if sub) |
| +0x31C | 0x31C  | void* m_pBuildSubstate (Construction substate queue vector) |
| +0x320 | 0x320  | uint32_t m_nConstructionTime (Total build ticks)           |
| +0x324 | 0x324  | uint32_t m_nConstructionElapsed (Elapsed construction ticks)|
| +0x340 | 0x340  | void* m_pProductionQueue (Unit training & research queue)   |
| +0x348 | 0x348  | int32_t m_nHealth (Current HP)                              |
| +0x34C | 0x34C  | int32_t m_nMaxHealth (Max HP)                               |
| +0x350 | 0x350  | int32_t m_nArmor (Base Armor rating)                        |
| +0x354 | 0x354  | uint32_t m_nBuildingFlags (Bitmask: Constructed, Producing)|
| +0x358 | 0x358  | uint16_t m_nArmorType (Fortified=4)                         |
| +0x36C | 0x36C  | uint32_t m_nOwnerPlayerID (Player slot 0-7, Gaia=-1)        |
| +0x380 | 0x380  | float m_fBuildingRadius (Collision grid bounding radius)    |
| +0x398 | 0x398  | CXMLClassDefinition* m_pXMLClassDef (Parsed SC.XML class)   |
| +0x40C | 0x40C  | int32_t m_nDtorFlag (Destructor sentinel / secondary VTable)|
+--------+--------+-------------------------------------------------------------+
```

### Production Queue Container (`+0x340`)
The field `m_pProductionQueue` at offset `+0x340` (832 decimal bytes) is initialized in `CVXBuilding::CVXBuilding` (`0x004CF7A0`) via:
```cpp
sub_550BA0(this + 0x340, 0);
```
`sub_550BA0` sets the VTable of the queue container to `0x007C9384`.

### Queue Item Struct Layout (`CVXProductionQueueItem`)
Each item inside the production queue vector occupies 16 bytes:

```cpp
#pragma pack(push, 1)
struct CVXProductionQueueItem {
    uint16_t unitTypeID;       // +0x00: Internal unit SC.XML class type ID
    uint16_t padding0;         // +0x02: Alignment padding
    uint32_t elapsedTicks;     // +0x04: Current training progress ticks
    uint32_t totalBuildTicks;  // +0x08: Total build time ticks required (from XML build_time * BuildTimeFactor)
    uint32_t statusFlags;      // +0x0C: Queue status flags (0x01 = active, 0x02 = paused, 0x04 = completing)
};
#pragma pack(pop)
```

---

## 3. Production Loop & Update Execution Flow

Unit production execution progresses through several key stages in the engine tick loop:

```
[ Game Engine Frame Tick ]
           │
           ▼
[ CVXBuilding::UpdateAIState / UpdateTick ]  (0x004D1890 - VTable Slot 28)
           │
           ▼
[ BuildingState_Tick ]                      (0x004D11D0)
           │
           ▼
[ BuildingProduction_ProcessQueue ]         (0x004D0C40)
           │  ├─ Ticks current item: elapsedTicks++
           │  └─ Checks if elapsedTicks >= totalBuildTicks
           │
           ├─── YES ──► [ CVXUnit::OnSpawn ] (0x005A6FF0)
           │                 │
           │                 ▼
           │           [ CXMLClassDef_CreateObject ] (0x005728B0)
           │                 │  (Allocates CVXUnit, size 0x3A8)
           │                 ▼
           │           [ Set Position & Rally Point ]
           │                 ▼
           │           [ Play Particle & FX ] (0x004D0E20)
           │                 ▼
           │           [ Remove Item from m_pProductionQueue ] (0x00550C50 / sub_4D5540)
           │
           └─── NO ───► Retain in queue for next tick
```

### Key Function Addresses

| Function Name | Address | Calling Convention | Description |
|---|---|---|---|
| `CVXBuilding::UpdateTick` | `0x004D1890` | `__thiscall` (`ECX=this`) | Master per-tick update method (VTable Slot 28). |
| `CVXBuilding::ExecuteAction` | `0x004D1450` | `__thiscall` (`ECX=this`) | Action & state execution handler (VTable Slot 29). |
| `BuildingState_Tick` | `0x004D11D0` | `__usercall` (`EAX=this`) | Checks construction/upgrade status and calls `sub_4D0C40`. |
| `BuildingProduction_ProcessQueue` | `0x004D0C40` | `__userpurge` (`EDI=this`) | Main queue tick processing loop; spawns finished units and removes them. |
| `BuildingProduction_OnItemComplete` | `0x004D0E20` | `__stdcall` | Triggers spawn particle effects and updates queue state upon item completion. |
| `BuildingQueueContainer_Ctor` | `0x00550BA0` | `__thiscall` | Initializes queue vector at `this + 0x340` (VTable `0x007C9384`). |
| `QueueItem_Push` | `0x00550C50` | `__userpurge` | Pushes new item into production queue container. |
| `QueueUnitCommand` | `0x0043C620` | `__cdecl` | Dispatches enqueue unit production command for player/AI building. |
| `CVXUnit::OnSpawn` | `0x005A6FF0` | `__cdecl` | Allocates and spawns a new unit on map, linking XML class & stats. |
| `CXMLClassDef_CreateObject` | `0x005728B0` | `__thiscall` | Factory function instantiating C++ game object (`CVXUnit`, `CVXBuilding`). |

---

## 4. Build Costs, Build Times, and Prerequisites

Unit costs, production times, and prerequisites are defined inside `.SC.XML` class files for each unit/troop type and parsed into `CXMLClassDefinition` at runtime by `CXMLClassDef_ParseNode` (`0x00569A40`).

### Property Maps in `CXMLClassDefinition`
Each parsed `CXMLClassDefinition` instance stores static integer and string properties in custom MSVC `std::map` containers:

- **`static_int_props`** (Offset `+0x1AC` / 428 bytes): `std::map<std::string, int>`
  - Stores numeric attributes: `"build_time"`, `"gold"`, `"glory"`, `"food"`, `"population"`, `"health"`, `"armor"`, `"attack"`.
- **`static_str_props`** (Offset `+0x1B8` / 440 bytes): `std::map<std::string, std::string>`
  - Stores text attributes: `"prereq"`, `"prerequisites"`, `"display_name"`, `"icon"`, `"sound"`.

### Property Lookup APIs

#### `CStaticIntMap_GetPtr` (`0x0051E7F0`)
```cpp
// Returns pointer to integer value for key inside static_int_props map
int* __thiscall CStaticIntMap_GetPtr(void* pMap, const char** ppKey);
```
- Called during queueing and resource checks (e.g. `sub_43BF10`, `sub_43C0F0`, `sub_5A19C0`).
- If `"build_time"` is queried, the raw XML value is scaled by global `BuildTimeFactor` (`0x0091430C`).

#### `CStaticStrMap_GetPtr` (`0x004F90E0`)
```cpp
// Returns pointer to std::string for key inside static_str_props map
std::string* __thiscall CStaticStrMap_GetPtr(void* pMap, const char** ppKey);
```
- Used to retrieve prerequisite building requirements (`"prereq"` / `"prerequisites"`) before enqueuing unit production.

---

## 5. Example C++ Definitions & Hook Points

### C++ Header Definitions (`RKUnitProduction.h`)

```cpp
#ifndef RK_UNIT_PRODUCTION_H
#define RK_UNIT_PRODUCTION_H

#include <stdint.h>

// CVXBuilding State Machine Enum
typedef enum CVXBuildingState {
    BUILDING_STATE_IDLE         = 0,
    BUILDING_STATE_CONSTRUCTING = 1,
    BUILDING_STATE_RESEARCHING   = 2,
    BUILDING_STATE_TRAINING     = 3,
    BUILDING_STATE_UPGRADING    = 4
} CVXBuildingState;

#pragma pack(push, 1)

// Queue item structure stored in m_pProductionQueue (+0x340)
typedef struct CVXProductionQueueItem {
    uint16_t unitTypeID;       // +0x00: Unit class type ID
    uint16_t padding0;         // +0x02
    uint32_t elapsedTicks;     // +0x04: Current build ticks elapsed
    uint32_t totalBuildTicks;  // +0x08: Total required build time ticks
    uint32_t statusFlags;      // +0x0C: Status flags (1=active)
} CVXProductionQueueItem;

// Production Queue Container Header at CVXBuilding + 0x340
typedef struct CVXProductionQueueHeader {
    void* pVtable;                        // +0x00: VTable 0x007C9384
    void* pSecondaryVtable;               // +0x04: VTable 0x007C937C
    CVXProductionQueueItem* pItemsBegin;  // +0x08: Vector begin pointer
    CVXProductionQueueItem* pItemsEnd;    // +0x0C: Vector end pointer
    CVXProductionQueueItem* pItemsCapacity;//+0x10: Vector capacity end pointer
    uint32_t maxQueueSize;                // +0x14: Max queue size limit
} CVXProductionQueueHeader;

#pragma pack(pop)

// Function prototypes for production interception
typedef void (__thiscall *fnCVXBuilding_UpdateTick)(void* pBuilding, int tickDelta);
typedef char (__userpurge *fnBuildingProduction_ProcessQueue)(void* pBuilding, void* pUnk);
typedef void* (__cdecl *fnCVXUnit_OnSpawn)(int ownerID, void* pClassDef, int x, int y, int bUnk);
typedef int* (__thiscall *fnCStaticIntMap_GetPtr)(void* pMap, const char** ppKey);

#endif // RK_UNIT_PRODUCTION_H
```

### Mod Hook Points for Runtime Interception

1. **Custom Build Time & Cost Interception**:
   Hook `CStaticIntMap_GetPtr` (`0x0051E7F0`). When `ppKey` equals `"build_time"`, `"gold"`, `"glory"`, or `"food"`, return custom values to dynamically adjust unit costs or speed up training.

2. **Training Queue Interception**:
   Hook `BuildingProduction_ProcessQueue` (`0x004D0C40`). Intercept queue processing per-tick to implement instant unit training, multi-unit training queues, or custom training callbacks.

3. **Unit Spawning Redirection**:
   Hook `CVXUnit::OnSpawn` (`0x005A6FF0`). Intercept newly trained unit instances right after `CXMLClassDef_CreateObject` allocates them to inject custom buffs, alter unit stats, or reroute spawn positions to custom rally points.
