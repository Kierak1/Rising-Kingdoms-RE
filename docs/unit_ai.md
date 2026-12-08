# arch/unit_ai.md — Rising Kingdoms Unit AI & Pathfinding

## Overview

Rising Kingdoms uses a multi-class pathfinding hierarchy rooted at `CVXPathfinder`,
with specializations for smart (hierarchical A*), tile-based, cooperative, and retry
pathfinding. Unit movement is driven by the `Army::MoveTo` script command, which
resolves individual unit path requests through a **path type factory** function.

---

## Pathfinding Class Hierarchy

| Class Name          | XML/String Ref | Notes                                         |
|---------------------|----------------|-----------------------------------------------|
| `CVXPathfinder`     | `0x7b8734`     | Base pathfinder class                         |
| `CVXSmartPathfinder`| `0x7b8b40`     | Hierarchical A* pathfinder (main AI pathing)  |
| `CVXTilePathfinder` | `0x7b8e50`     | Grid-tile based pathfinder                    |
| `CVXPath`           | `0x7b8744`     | Individual path instance                      |
| `CVXPathCoop`       | `0x7b8c80`     | Cooperative path (formation movement)         |
| `CVXPathRetry`      | `0x7b8dc0`     | Retry logic on path failure                   |

Class registration table for `CVXPathfinder` is at `0x8091E4`.

---

## Key Functions

### `Army::MoveTo` — 2-Argument Overload (`0x42E0A0`)
- **Calling Convention**: `__usercall` (`ESI` = script VM state, `a2` = stack pointer)
- **Description**: Iterates over all units in the Army. For each unit, reads its
  current tile position and issues a path request via `CVXUnit_RequestPath`. Checks
  tile occupancy at destination against the `dword_A6EEE0` tile array before
  committing the move.
- **Move Command Debug Flag**: Reads global string flag `"move_cmd"` at `0x41A1E0`
  to enable debug move-command logging.

### `Army::MoveTo` — 3-Argument Overload (`0x42E2B0`)
- **Calling Convention**: `__usercall` (`ESI` = script VM state, `a2` = stack pointer)
- **Description**: Extended overload that accepts a minimum range argument.
  Checks map boundary clamp values from `dword_8F3768 + 256/260/264/268`.
  Issues path via `CVXUnit_RequestPath` (`sub_57DB50`) then calls vtable slot 59
  (`*unit_vtable + 236`) to assign the path to the unit.

### `CVXUnit_RequestPath` / Path Type Factory (`0x57DB50`)
- **Address**: `0x57DB50`
- **Calling Convention**: `__cdecl`
- **Prototype**:
  ```cpp
  int __cdecl CVXUnit_RequestPath(int pUnit, int pathType, int destX, int destY, int scriptState);
  ```
- **Description**: Path type factory. Selects the appropriate pathfinder based on
  `pathType` enum (0–6), allocates the path object, and calls the pathfinder
  constructor. This is the **primary hook point** for intercepting all unit movement.

#### Path Type Enum

| Value | Allocator | Size    | Constructor Called | Notes                         |
|-------|-----------|---------|--------------------|-------------------------------|
| 0     | `new(0x8C)` | 140 B | `sub_578170`       | Default/basic path            |
| 1     | `new(0x94)` | 148 B | `sub_567760`       | Point-to-point (main AI move) |
| 2     | `new(0x90)` | 144 B | `sub_5781D0`       | Area path                     |
| 3     | `new(0x90)` | 144 B | `sub_578240`       | Range path                    |
| 4     | `new(0x98)` | 152 B | `sub_5782C0`       | Formation path                |
| 5     | `new(0x98)` | 152 B | `sub_5680C0`       | Cooperative path               |

### `Army` Script Command Table (`0x42E4A0`)
Registers all `Army::*` commands into the scripting VM. Includes:

| Command                  | Handler Address |
|--------------------------|-----------------|
| `Army::MoveTo` (2-arg)   | `0x42E0A0`      |
| `Army::MoveTo` (3-arg)   | `0x42E2B0`      |
| `Army::SetCurrentAction` | `0x42D500`      |
| `Army::current_action`   | `0x42D540`      |
| `Army::SetNextAction`    | `0x42D480`      |
| `Army::next_action`      | `0x42D4C0`      |
| `Army::StartMicromanager`| `0x42D060`      |
| `Army::StopMicromanager` | `0x42D0A0`      |
| `StartAIBehavior`        | `0x42DA00`      |
| `StopAIBehavior`         | `0x42DA50`      |
| `AICreateArmy`           | `0x42D890`      |
| `StartAIHelper`          | `0x42BAE0`      |
| `StopAIHelper`           | `0x42BED0`      |

---

## Unit Movement on CVXUnit

The unit's current path object is stored at `CVXUnit + 0x180` (vtable slot 59,
`*vtable + 236` = path assignment method).

### Key Tile Lookups
- Map tile array: `dword_A6EEE0` — indexed as `[tileX/16 + tileY/16 * mapWidth]`
- Map width: `*(*dword_8F35DC + 4)` (dwords, from map config)
- Map tile data pointer: `*(*dword_8F35DC + 12)`

### Path Debug Strings
| String               | Address    | Purpose                      |
|----------------------|------------|------------------------------|
| `"Unit::PathTo"`     | `0x7CE180` | Script command name          |
| `"Unit::PathLeft"`   | `0x7CE154` | Query remaining path length  |
| `"Unit::HasPath"`    | `0x7CE400` | Query if unit has active path|
| `"pathretrytime"`    | `0x7CE7C8` | XML property for retry delay |
| `"onfinishpath"`     | `0x7CE848` | Callback event on path end   |
| `"Pathlen: %d/%d"`   | `0x7B8860` | Debug path length logging    |

---

## Hook Points

| Purpose                        | Address    | Method                        |
|--------------------------------|------------|-------------------------------|
| Intercept ALL unit moves       | `0x57DB50` | Hook entry, read/modify dest  |
| Teleport unit (bypass path)    | vtable+236 | Skip `CVXUnit_RequestPath`   |
| Force-stop unit movement       | `sub_57E320` | Call with `(pUnit, 0)`      |
| Read unit's active path type   | `0x57DB7F` | Read `pathType` switch arg   |
