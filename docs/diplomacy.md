# arch/diplomacy.md — Rising Kingdoms Diplomacy & Faction Relations

## Overview

Rising Kingdoms implements diplomacy as a **flat matrix** embedded inside the
global player array. Diplomatic state between any two players (up to 16) is stored
as byte flags relative to each player's slot in the player array, with a fixed
stride of **1532 bytes** per player.

---

## Diplomatic State Storage

### Global Player Array
- **Base Address**: `dword_8F3730` (same global as `g_PlayerManager`/`ADDR_g_PlayerManager`)
- **Player Stride**: `1532` bytes (`0x5FC`)
- **Max Players**: 16
- **Diplomatic Data Offset in Player Slot**: `+1216` (`0x4C0`)

### Player Slot Layout (Diplomacy Relevant Fields)

```
CPlayer (stride = 1532 bytes from dword_8F3730):
  +0x000  ... (base CPlayer fields — see SDK/structs.h)
  +0x078  m_pCurrentResources[4]   // Gold, Gems, Support, Glory
  +0x088  m_pMaxResourceCaps[4]
  +0x4C0  m_diplomacy[16]          // Diplomatic stance bytes vs each other player
                                   // (offset 1216 = 0x4C0)
```

Each `m_diplomacy[i]` byte encodes the stance of this player towards player `i+1`.

### Stance Values

| Value | Meaning          |
|-------|------------------|
| `0`   | Hostile (War)    |
| `49`  | Neutral / Self   |
| (other)| Custom stance values (alliance, shared vision, etc.) |

`ClearDiplomacy` (`0x54A0E0`) initializes the entire matrix: sets all
`m_diplomacy[i][j]` to `0` (hostile), except diagonal entries `m_diplomacy[i][i]`
which are set to `49` (neutral/self).

---

## Key Functions

### Diplomacy Script Command Table (`0x54A900`)
Registers all diplomacy-related script commands into the VM.

| Command              | Handler Address | Prototype                           |
|----------------------|-----------------|-------------------------------------|
| `DiplCeaseFire`      | `0x549C90`      | `void, int player1, int player2, bool state` |
| `DiplGetCeaseFire`   | `0x549D40`      | `bool, int player1, int player2`    |
| `DiplShareView`      | `0x549E00`      | `void, int player1, int player2, bool state` |
| `DiplGetShareView`   | `0x549ED0`      | `bool, int player1, int player2`    |
| `DiplShareControl`   | `0x549F80`      | `void, int player1, int player2, bool state` |
| `DiplGetShareControl`| `0x54A030`      | `bool, int player1, int player2`    |
| `ClearDiplomacy`     | `0x54A0E0`      | `void`                              |
| `RecreateExploration`| `0x54A2B0`      | `void`                              |
| `SetRes`             | `0x54A4B0`      | `void, int playerID, int resID, int amount` |
| `GetRes`             | `0x54A510`      | `int, int playerID, int resID`      |
| `IncRes`             | `0x54A580`      | `void, int playerID, int resID, int amount` |
| `DecRes`             | `0x54A5E0`      | `void, int playerID, int resID, int amount` |
| `IncResNoLimit`      | `0x54A640`      | `void, int playerID, int resID, int amount` |
| `SetResLimit`        | `0x54A6C0`      | `void, int playerID, int resID, int limit` |
| `GetResLimit`        | `0x54A710`      | `int, int playerID, int resID`      |
| `GetCost`            | `0x54A7C0`      | `int, int playerID, int resID`      |
| `SetNoFog`           | `0x54A8A0`      | `void, int playerID, bool noFog`    |

### `DiplCeaseFire` (`0x549C90`)
- **Calling Convention**: `__cdecl` (pops script VM stack)
- **Description**: Sets or clears the ceasefire flag between two players.
  Validates player IDs (1–16). If setting (`v2 != 0`), calls `sub_45B4E0(1)`.
  If clearing, calls `sub_45B500` with the diplomatic stance pointers for both players:
  ```
  pPlayer1_stance = dword_8F3730 + 1532 * (player1 - 1) + 1216
  pPlayer2_stance = dword_8F3730 + 1532 * (player2 - 1) + 1216
  ```
  Address formula confirms `m_diplomacy` is at offset `+1216` into each player slot.

### `ClearDiplomacy` (`0x54A0E0`)
- **Address**: `0x54A0E0`
- **Calling Convention**: `__cdecl`
- **Description**: Resets all diplomatic stance entries. Iterates over all 16 player
  slots using the stride formula `i = 1216; i < 25728; i += 1532`. For each player
  pair, calls `sub_549520` with `0` (hostile) or `49` (neutral/self). 

### `CVXDiplomacyChange` Handler (`0x4DB9A0`)
- **Address**: `0x4DB9A0`
- **Calling Convention**: `__fastcall`
- **Size**: `0x6EE` bytes
- **Description**: Event handler for the `CVXDiplomacyChange` XML class. Processes
  diplomatic change events from the scripting system. This is registered at `0x8093C0`.

---

## Diplomatic Stance Matrix Formula

To compute the address of player A's stance towards player B:

```cpp
// playerA and playerB are 1-indexed (1..16)
uint8_t* stance = (uint8_t*)(dword_8F3730 + 1532 * (playerA - 1) + 1216)
                  + (1532 * (playerB - 1)); // offset within the matrix row
// More precisely (from ClearDiplomacy loop):
// Row start = dword_8F3730 + 1532 * (playerA - 1) + 1216
// Column offset = 1532 * (playerB - 1)  [one byte per opponent]
```

---

## AI Diplomacy

The AI priority for diplomacy upgrades is referenced at `0x7B92E0`
(`"AIPriorityUpgrade"` string), indicating the AI system uses upgrade priority
weights to drive diplomatic decisions.

---

## Hook Points

| Purpose                               | Address    | Method                        |
|---------------------------------------|------------|-------------------------------|
| Intercept ALL stance changes          | `0x549C90` | Hook `DiplCeaseFire` entry    |
| Reset diplomacy to all-war            | `0x54A0E0` | Call `ClearDiplomacy`         |
| Force-ally two players via hook       | `0x45B500` | Hook stance setter             |
| Intercept `CVXDiplomacyChange` events | `0x4DB9A0` | Hook XML event handler         |
| Shared vision between players         | `0x549E00` | Hook `DiplShareView`           |
