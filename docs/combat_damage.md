# docs/combat_damage.md — Combat & Damage System

## Overview

Rising Kingdoms handles damage and health through the `CVXScriptObj` base class, meaning everything from units to buildings and destructible map objects uses the same underlying health system.

Damage is applied by calling the `TakeDamage` virtual function (slot 47), which calculates the new health and calls `SetHealth` (slot 41). If health drops to zero, the object is killed via `OnDeath` (slot 48).

## Key Virtual Functions (`CVXScriptObj` and derived classes)

All offsets are relative to the start of the object's VTable.

| Slot | VTable Offset | Method | Signature | Description |
|------|---------------|--------|-----------|-------------|
| 41 | `+ 164` (`0xA4`) | `SetHealth` | `void __thiscall(CVXScriptObj* this, int new_health)` | Updates `m_nHealth` (offset 0x244) directly. Clamps to >= 0. Triggers UI/healthbar updates via slot 24 & 25. |
| 47 | `+ 188` (`0xBC`) | `TakeDamage` | `bool __thiscall(CVXScriptObj* this, int damage, CVXScriptObj* attacker)` | Subtracts `damage` from `m_nHealth`. If dead, calls `OnDeath`. Returns true if the unit died from this damage. |
| 48 | `+ 192` (`0xC0`) | `OnDeath` / `Kill` | `void __thiscall(CVXScriptObj* this, CVXScriptObj* killer)` | Triggers death animations, drops loot/experience, fires script triggers, and queues the object for cleanup. |
| 49 | `+ 196` (`0xC4`) | `IsDead` | `bool __thiscall(CVXScriptObj* this)` | Returns `this->m_nHealth <= 0`. |

## Scripting Integration

Scripts deal damage via the XML script VM command `Obj::Damage`.

- **Script Function**: `Obj::Damage` (string mapped at `0x7CC104`)
- **Handler Address**: `0x588130`
- **Behavior**:
  1. Pops 3 arguments from the script stack: target, attacker, damage.
  2. Resolves entity handles to `CVXScriptObj*` pointers.
  3. Calls `TakeDamage` (Slot 47) on the target: `target->vtable[47](damage, attacker)`.
  4. Returns true (1) if the target died, false (0) otherwise, pushing the result back to the script stack.

## Structure Offsets

Health is stored in the base `CVXScriptObj` class, making it available to all entities.

- **`CVXScriptObj + 0x244` (580)**: `m_nHealth` (int32). The current health of the object.
- **Max Health**: Not stored as a direct field in the object. Instead, `maxhealth` is loaded from the XML `<class>` definition and stored in a shared static property map (`CStaticIntMap`). When health needs to be bounded, the engine queries the map.

## Hooking the Damage System

To intercept ALL damage in the game (for mods like invincibility, damage multipliers, or lifesteal):
1. **Hook `TakeDamage`**: Patch the vtables of `CVXUnit` (`0x7CD6E8 + 188`), `CVXBuilding` (`0x7C3608 + 188`), etc., to point to your custom function.
2. **Hook `Obj::Damage`**: Intercept `0x588130` to modify damage amounts originating from script triggers/spells.
