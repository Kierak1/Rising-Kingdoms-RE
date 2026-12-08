# Rising Kingdoms Resource Management & Player Architecture

This document details the internal memory structures, global pointers, array layouts, resource representation, function prototypes, and code cave strategies for resource management in **Rising Kingdoms** (`RK.exe`).

---

## 1. Global Player Manager & Player Array Architecture

The engine manages all active players (up to 16 slots: Human players, AI players, and Gaia/Neutral slots) via a global `CPlayerManager` singleton instance.

### Global Addresses & Memory Pointers

| Identifier | Absolute Virtual Address | Type | Description |
|---|---|---|---|
| `ADDR_g_PlayerManager` | `0x008F3730` | `CPlayerManager*` | Pointer to global Player Manager object instance |
| `ADDR_g_MaxPlayerCount` | `0x0086C6F4` | `uint32_t` | Global active player count cap (default `16` / `0x10`) |
| `VTABLE_CPlayer` | `0x007C8FAC` | `void*` | Primary VTable for `CPlayer` object instance |

### Player Indexing & Access Formula
- **Local Player Pointer**:
  ```cpp
  CPlayer* pLocalPlayer = *(CPlayer**)(*(uintptr_t*)0x008F3730 + 0x4BC);
  ```
- **Player Array Base**:
  - Located at offset `+0x4C0` within `CPlayerManager` (`*(uintptr_t*)0x008F3730 + 0x4C0`).
  - Stride per `CPlayer` object: **`0x5FC` bytes** (1532 bytes).
- **Player Slot N Pointer (0-indexed, N = 0..15)**:
  ```cpp
  CPlayer* pPlayerN = (CPlayer*)(*(uintptr_t*)0x008F3730 + 0x4C0 + (N * 0x5FC));
  ```

---

## 2. `CPlayer` Structure & Resource Layout

Each player slot is represented by a `CPlayer` structure of size `0x5FC` (1532 bytes).

### C/C++ Struct Definition (`SDK/structs.h`)

```cpp
#pragma pack(push, 1)
typedef struct CPlayer {
    void* pVTable;                   // +0x000 (VTable 0x007C8FAC)
    uint8_t m_pad0[0x34];            // +0x004 - +0x037
    uint32_t m_nPlayerID;            // +0x038 (Player Slot Index: 0 to 15)
    uint8_t m_pad1[0x2C];            // +0x03C - +0x067
    uint32_t m_nActiveUnitCount;     // +0x068 (Number of active units owned)
    uint8_t m_pad2[0x0C];            // +0x06C - +0x077
    int32_t* m_pCurrentResources;    // +0x078 (Pointer to dynamically allocated current resource array [4])
    uint8_t m_pad3[0x0C];            // +0x07C - +0x087
    int32_t* m_pMaxResourceCaps;     // +0x088 (Pointer to dynamically allocated max resource cap array [4])
    uint8_t m_pad4[0x24];            // +0x08C - +0x0AF
    uint8_t m_resDeductionBuf[0x10]; // +0x0B0 - +0x0BF (Sub-resource deduction lock state buffer)
    uint8_t m_resCapacityBuf[0x10];  // +0x0C0 - +0x0CF (Sub-resource capacity limits buffer)
    uint8_t m_padEnd[0x52C];         // +0x0D0 - +0x5FB (Remaining player state, AI data, diplomacy)
} CPlayer;
#pragma pack(pop)
```

### Resource Indexing (`m_pCurrentResources` & `m_pMaxResourceCaps`)

`m_pCurrentResources` (`+0x078`) and `m_pMaxResourceCaps` (`+0x088`) point to integer arrays containing 4 resource types:

| Resource ID | Resource Name | Internal String | `m_pCurrentResources` Offset | `m_pMaxResourceCaps` Offset | Description |
|---|---|---|---|---|---|
| **0** | **Gold** | `ResGold` | `+0x00` (`[pCurrent + 0]`) | `+0x00` (`[pMax + 0]`) | Primary currency for unit/building construction |
| **1** | **Gems** | `ResGems` | `+0x04` (`[pCurrent + 1]`) | `+0x04` (`[pMax + 1]`) | Secondary resource for advanced upgrades |
| **2** | **Support/Food** | `ResSupport` | `+0x08` (`[pCurrent + 2]`) | `+0x08` (`[pMax + 2]`) | Unit population supply capacity |
| **3** | **Glory** | `ResGlory` | `+0x0C` (`[pCurrent + 3]`) | `+0x0C` (`[pMax + 3]`) | Path to Glory milestone points (0 - 7) |

---

## 3. Resource Functions & Call Specifications

### 3.1 `CPlayer::SetResource` (`0x00549440`)

The central function for updating, adding, or deducting player resources. Handles boundary checks (0 to MaxCap), buffer synchronizations, and UI notification events.

- **Address**: `0x00549440`
- **Calling Convention**: Custom `__stdcall` hybrid (Registers + Stack, pops 4 bytes on return).
  - `EDI`: `pPlayer` (`CPlayer*`)
  - `EAX`: `resourceID` (`0` = Gold, `1` = Gems, `2` = Support, `3` = Glory)
  - `[ESP+0x04]`: `newAmount` (`int32_t` absolute target value)
- **Stack Cleanup**: Callee cleans 4 bytes (`ret 4`).

#### Assembly Decompilation Summary (`0x00549440`):
```assembly
0x549440: push ebx
0x549441: mov ebx, eax               ; ebx = resourceID
0x549443: mov eax, [edi + 0x78]      ; eax = m_pCurrentResources pointer
0x549446: shl ebx, 2                 ; ebx = resourceID * 4
0x549449: mov ecx, [eax + ebx]       ; ecx = current resource value
0x54944c: push ebp
0x54944d: mov ebp, [esp + 0x0C]      ; ebp = newAmount parameter
...
0x5494eb: mov [eax], ecx             ; store updated resource amount back into array
0x5494ed: mov ecx, [edi + 0x78]
0x5494f0: lea eax, [ebx + ecx]
0x5494f3: mov ecx, [eax]
0x5494f5: cmp ebp, ecx               ; check against max cap bounds
...
0x549514: ret 4                      ; pop stack parameter (4 bytes)
```

### 3.2 `CPlayer::CanAfford` (`0x00549A90`)

Verifies whether a player has sufficient resources to construct a unit, building, or research tech.

- **Address**: `0x00549A90`
- **Calling Convention**: `__thiscall`
  - `ECX`: `pPlayer` (`CPlayer*`)
  - `[ESP+0x04]`: `pCostReq` (`void*` pointer to cost definition struct)
- **Return**: `EAX = 1` if player can afford cost; `EAX = 0` if insufficient resources.

### 3.3 Engine Cheat Handler Functions

The engine includes built-in cheat functions that manipulate resources using `CPlayer::SetResource` (`0x00549440`):

- **`Cheat_GiveGoldGems` (`0x00642AB0`)**:
  - Adds current Gold and Gems to local player.
  - Calls `0x00549440` with `EAX=0` (Gold) and `EAX=1` (Gems).
- **`Cheat_GiveGlory` (`0x00642B00`)**:
  - Adds 1 Glory point to local player (`EAX=3`).

---

## 4. Recommended Hook Points & Code Cave Strategies

### 4.1 Cheat / Free Cost Strategy (Zero Resource Cost)

To make all unit production, building construction, and technology research cost **0 resources**, hook `CPlayer::SetResource` (`0x00549440`) or intercept call sites:

#### Recommended Interception Point: `0x00549440` (`CPlayer::SetResource`)

Inject a hook at `0x00549440` to intercept resource updates for the local human player.

```cpp
// Example C++ Hook Logic
void __declspec(naked) Hook_SetResource() {
    __asm {
        // EDI = pPlayer, EAX = resourceID, [ESP+4] = newAmount
        push eax
        push ebx
        mov ebx, dword ptr ds:[0x008F3730]     // g_PlayerManager
        mov ebx, dword ptr ds:[ebx + 0x4BC]    // Local Player Pointer
        cmp edi, ebx
        jne original_code                      // Only apply zero-cost / cheat to local player

        // If local player is deducting resource (newAmount < currentAmount)
        // Keep current resource value or set high value
        mov ebx, dword ptr ds:[edi + 0x78]     // m_pCurrentResources
        mov ebx, dword ptr ds:[ebx + eax*4]    // Current amount
        cmp dword ptr ds:[esp + 0x0C], ebx    // Compare newAmount with current amount
        jge original_code                      // If gaining resources, proceed normally

        // Block deduction: override newAmount with current amount (or current + 50000)
        mov dword ptr ds:[esp + 0x0C], ebx

    original_code:
        pop ebx
        pop eax
        // Original function prelude
        push ebx
        mov ebx, eax
        mov eax, dword ptr ds:[edi + 0x78]
        jmp dword ptr ds:[g_Target_SetResource + 6]
    }
}
```

### 4.2 Stack Balance Audit Table for Code Cave

```
Instruction                      | ESP Delta | Running Total | Notes
---------------------------------|-----------|---------------|-----------------------------------------
pushad                           | -32       | -32           | Save all GP registers
mov ebx, [0x008F3730]            | 0         | -32           | Read PlayerManager ptr
mov ebx, [ebx + 0x4BC]           | 0         | -32           | Read Local Player ptr
cmp edi, ebx                     | 0         | -32           | Check if target is Local Player
jne skip_mod                     | 0         | -32           | Skip if AI / Remote player
mov ebx, [edi + 0x78]            | 0         | -32           | Read m_pCurrentResources
mov ebx, [ebx + eax*4]           | 0         | -32           | Read current resource value
cmp [esp + 36], ebx              | 0         | -32           | Compare [ESP+36] (pushed param + pushad)
jge skip_mod                     | 0         | -32           | Allow resource gain
mov [esp + 36], ebx              | 0         | -32           | Override newAmount parameter (zero cost)
skip_mod:                        | 0         | -32           |
popad                            | +32       | 0             | Restore registers (Total MUST be 0)
```

---

## 5. Summary Table of Key Addresses & Signatures

| Component / Function | Virtual Address | Calling Convention | Parameter / Register Usage | Notes |
|---|---|---|---|---|
| `g_PlayerManager` | `0x008F3730` | Pointer | N/A | Global Singleton (`CPlayerManager*`) |
| `m_pLocalPlayer` | `[0x008F3730]+0x4BC` | Pointer | N/A | Pointer to local human player |
| `m_playerArray` | `[0x008F3730]+0x4C0` | Array Base | Stride `0x5FC` | Player slots 0 to 15 |
| `CPlayer::SetResource` | `0x00549440` | Custom `__stdcall` | `EDI` = `pPlayer`, `EAX` = `resID`, `[ESP+4]` = `val` | Cleans 4 bytes (`ret 4`) |
| `CPlayer::CanAfford` | `0x00549A90` | `__thiscall` | `ECX` = `pPlayer`, `[ESP+4]` = `costStruct*` | Returns `1` (true) or `0` (false) |
| `Cheat_GiveGoldGems` | `0x00642AB0` | `__cdecl` | None | Cheat command for Gold/Gems |
| `Cheat_GiveGlory` | `0x00642B00` | `__cdecl` | None | Cheat command for Glory |
