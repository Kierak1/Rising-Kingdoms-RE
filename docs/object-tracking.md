# Object tracking — units, buildings, owners, positions (verified)

Read-only memory contract for the overlay/probe. Everything marked **VERIFIED** was
confirmed with at least two independent sources: IDA disassembly/decompiler plus a
live read from `RK.exe` pid 14292 (Custom Game match, 2026-11-02), or two unrelated
code paths. Anything not confirmed is marked **UNVERIFIED** or **OPEN**.

`RK.exe` links at `0x00400000` with no ASLR (verified live: module base == `0x400000`).
Still add `moduleBase - 0x400000` to every address below; do not hard-code the base.

---

## 1. TL;DR

| what | value |
|---|---|
| Global object table | `0x00895128`, **50000** (`0xC350`) slots × 4 bytes = `0x30D40` bytes |
| Table entry | `obj = *(uint32*)(0x00895128 + 4*id)`; `0` = empty |
| Entity id | table index; also mirrored at object `+0x08` (uint16) for most objects |
| Game screen object | `game = *(uint32*)0x008F3730` (null outside a match) |
| Local player | `local = *(uint32*)(game + 0x4BC)` |
| Player slots | `game + 0x4C0 + i*0x5FC`, `i = 0..15` |
| Object vtable | object `+0x00` |
| Position (map units) | object `+0x24` (X, int32), `+0x28` (Y, int32), 1 tile = 16 units |
| Owner player pointer | object `+0x78` |
| Owner player id | `*(int32*)(owner + 0x08)` |
| Owner bit mask | object `+0x2C` low 16 bits (`1 << ownerId`) |
| Class mask | `+0x2C`: `0x400000` = unit, `0x800000` = building, `0x1000000` = hero |
| Health | object `+0x244` (int32); dead when `<= 0` |
| Class definition | object `+0x3C` → `CXMLClassDefinition*`; name std::string at `+0x04` |
| CVXUnit vtable | `0x007CD6E8` |
| CVXBuilding vtable | `0x007C3608` |

There is **no per-player unit linked list** in this build. `CVXUnit+0x390`, which
`Engine_Classes.h` / `structs.h` call `m_pNextUnit`, is a lazily allocated
`std::string*` holding the icon name (proof in §7). The global object table is the
only complete list the game itself uses (it is what the lockstep state dump walks).

---

## 2. The object table (the real "list head")

```
0x00895128   void* g_objects[50000]     ; 0xC350 dwords, null = empty slot
```

**Evidence A — the game's own traversal** (`CVXGame_DumpAllObjects`, `0x0050F100`):

```c
for ( i = 0; i < 0x30D40; i += 4 )          // 0xC350 = 50000 entries
{
    v2 = *(_DWORD **)((char *)&dword_895128 + i);
    if ( v2 != nullptr )
        serialize_and_dump(v2);              // calls object vtable slot 1
}
```

This is the state dump used for lockstep/desync hashing, i.e. "every live registered
object".

**Evidence B — register / unregister by entity id**:

* `0x00600680` — `if (!g_objects[id]) g_objects[id] = obj;` (register)
* `0x00600600` — `g_objects[id] = 0;` plus a free-list (`word_875120`, heads
  `dword_8D512C`/`dword_8D5128`), with the literal bound `0xC350`.
* `0x005A6FF0` (unit replace/clone) — `v14 = *(uint16*)(src+8); unregister(*(uint16*)(dst+8));
  *(uint16*)(dst+8) = v14; if (!g_objects[v14]) g_objects[v14] = dst;`

**Evidence C — every object-typed script command** resolves `(id, offset)` refs as
`g_objects[id] + offset` (e.g. `Obj::player` `0x587AF0`, `Obj::pos` `0x593CA0`,
`Obj::health` `0x593C20`, `Obj::IsEnemy` `0x5874B0`, `Army::MoveTo` `0x42E0A0`).

Live: **3920** non-null slots in the running match; the same slots hold units,
buildings, props and foliage — the table is the whole world, not just combat objects.

### What is in the table (live histogram, pid 14292)

| vtable | count | what |
|---|---|---|
| `0x007CF580` | 3090 | map decoration (`Bulrush 2`, `Bush 4`, `Bush 2`, …), flags `0x80000000` |
| `0x007C7B50` | 481 | bare `CVXBaseObject`-derived props |
| `0x007CD6E8` | 143 | `CVXUnit` |
| `0x007C3608` | 91 | `CVXBuilding` |
| `0x007CB3A8` | 54 | bare `CVXScriptObj` |
| others | 61 | projectiles/markers/items |

One sample counted **144** objects with the unit flag but only **143** with the
`CVXUnit` vtable — at least one unit-class object uses a different vtable. Test the
`+0x2C` class mask, **never** `vtable == 0x7CD6E8`.

Filter with the class mask (`+0x2C`) before touching anything else; do not assume
"in table" means "gameplay object".

---

## 3. Object layout (verified offsets)

`CVXUnit` is `0x3A8` bytes, `CVXBuilding` is `0x410`; both embed `CVXScriptObj`
(size `0x308`) at offset 0 (`CXMLClassDefinition_CreateObject`, `0x005728B0`,
allocates `0x3A8` / `0x410`; ctors `0x005A0A10` / `0x004CF7A0`).

```c
struct CVXScriptObj {                 // +0x000 .. +0x307  (base of units & buildings)
    void*       vtable;               // +0x000  CVXUnit 0x7CD6E8 / CVXBuilding 0x7C3608
    void*       secVtable;            // +0x004  secondary/interface table (0x7CD6D4 / 0x7C35F8)
    uint16_t    entityId;             // +0x008  usually == table index
    uint8_t     pad0C[0x1A];          // +0x00A .. +0x023
    int32_t     mapX;                 // +0x024  map coordinate, 1/16 tile units
    int32_t     mapY;                 // +0x028  map coordinate, 1/16 tile units
    uint32_t    flags;                // +0x02C  class mask | owner mask | state bits
    void*       visibility;           // +0x030  per-player vision tracker
    uint8_t     pad34[8];             // +0x034 .. +0x03B
    CXMLClassDefinition* classDef;    // +0x03C
    uint8_t     pad40[0x38];          // +0x040 .. +0x077
    CPlayer*    owner;                // +0x078  NULL for ownerless objects
    uint8_t     pad7C[0x1C8];         // +0x07C .. +0x243
    int32_t     health;               // +0x244  dead when <= 0
};                                    // 0x308 bytes
```

Field proofs:

| offset | proof |
|---|---|
| `+0x08` id | ctor `0x5784D0`; register `0x600680`; `0x5A6FF0` (`*(uint16*)(obj+8)`); `0x639060`; live: unit 7950 has `+8 == 7950` |
| `+0x24/+0x28` | `Obj::pos` `0x593CA0` returns `*(o+36), *(o+40)`; `GetPosition` vtable slot 16 `0x6AC9C0`; `Army::MoveTo` `0x42E0A0` divides by 16 to index the tile grid; ctor sets both to `-1` (sentinel `dword_815248/4C`) |
| `+0x2C` flags | ctor `0x5A0A10` `*(o+44) |= 0x400000`; building ctor calls `0x4D08E0(o, 0x800000)` at `0x4CF99C`; `Obj::AsUnit` `0x587540` tests `0x400000`; `Obj::AsBuilding` `0x5875A0` tests `0x800000`; live values below |
| `+0x3C` classDef | `0x5784D0` `*(obj+60) = classdef`; `Obj::class` `0x5894E0`; `Obj::race` `0x587B30` reads `+0x804` of it; live class names resolve |
| `+0x78` owner | `0x57F310` `obj[30] = &players[id]`; `0x5A1CC0`; `Obj::player` `0x587AF0` `*(*(o+120)+8)+1`; `Obj::IsEnemy` `0x5874B0`; live: `0x397AF6D0` (player 3) on a local worker, `0x397B38A4` (player 14) on neutral buildings |
| `+0x244` health | `Obj::health` `0x593C20`; unit `IsDead` vtable slot 49 `0x57D1E0` (`*(this+145) <= 0`); building `IsDead` slot 49 `0x4D1370` (`*(this+580) <= 0`); live values match class HP |

Class masks in `+0x2C` (all tested by the script VM casts):

| bit | meaning | proof |
|---|---|---|
| `0x00400000` | unit | `Obj::AsUnit` `0x587540`; `0x5A0A10`; `Army::MoveTo` `0x42E0A0` |
| `0x00800000` | building | `Obj::AsBuilding` `0x5875A0`; `0x4CF99C` push `800000h` |
| `0x01000000` | hero | `Obj::AsHero` `0x587600` |
| `0x80000000` | base-object default | `0x5784D0` `*(obj+44) = 0x80000000` |
| `0x0000FFFF` | owner player mask | `0x40AD70` ORs `1<<id`, `0x40AD90` clears `0xFFFF`; live: bit set == owner id |

`+0x2C` also carries transient state bits (observed flipping on the same object
between reads: `0x10000000`, `0x20000`, `0x80000`; `0x20000000` on a fresh clone).
`0x20000` was set on every AI-owned unit in both samples and cleared on the local
player's units in the later one — meaning OPEN, but it is *not* part of the class
test. **Never compare `+0x2C` for equality — mask only.**

---

## 4. Position

* `+0x24` = X, `+0x28` = Y, signed int32, unit = **1/16 tile** (`tile = coord >> 4`).
* Accessor: vtable slot 16 (`+0x40`) = `0x006AC9C0` for units, buildings and the base
  class — returns `{ *(o+0x24), *(o+0x28) }` into an 8-byte out buffer.
* `Obj::exact_pos` (`0x58F240`) calls vtable slot 17 (`+0x44` = `0x00521100`) which
  interpolates between the previous position (`+0x60/+0x64`) and the current one
  while a path is running. Use slot 16 for boxes, slot 17 if you want smooth motion.
* **Z is not stored on the object.** `Obj::GetHeight` (`0x5888E0`) returns
  `classDef->?` (`sub_5694A0(classDef)+84`, a per-type model height); ground
  elevation comes from the map (`dword_8F35DC`). Screen/minimap projection only
  needs X/Y — see `SDK/docs/screen-projection.md` and the minimap doc.
* `-1,-1` means "unplaced" (ctor default).

**Do not use `+0x3C/+0x40/+0x44` as floats.** `structs.h` labels them world X/Y/Z;
`+0x3C` is the `CXMLClassDefinition*` (live: `0x39BAB460` → `Human_Worker`), `+0x40`
and `+0x44` are unrelated fields. That mistake is what makes a probe read garbage
positions.

Live sample (pid 14292):

| object | `+0x24/+0x28` | tile |
|---|---|---|
| Human_Worker (local, id 7950) | `10728, 9320` | `670, 582` |
| Trolls_Settlement (neutral, id 7228) | `4749, 776` | `296, 48` |
| Shades_Settlement (neutral, id 7260) | `13106, 918` | `819, 57` |

---

## 5. Ownership, local player, enemy/ally/neutral

### CPlayer (stride `0x5FC`, 16 slots at `game+0x4C0`)

```c
struct CPlayer {                      // VERIFIED offsets only
    uint8_t   pad00[0x08];
    int32_t   id;                     // +0x008  == slot index (0..15)
    uint32_t  selfBit;                // +0x00C  1 << id
    uint32_t  warMask;                // +0x010  bit set = at war with that player
    uint32_t  visionMask;             // +0x014  share-vision mask
    uint32_t  visionBack;             // +0x018  reverse share-vision mask
    uint8_t   pad1C[4];
    uint32_t  controlMask;            // +0x020  share-control mask
    int32_t   stance[16];             // +0x024  diplomacy bits vs each player
    uint8_t   pad64;                  // +0x064
    uint8_t   pad65[0x33];
    int32_t   type;                   // +0x098  0=local human,1=AI/other,2=neutral,3=rescue,4=empty
    uint8_t   pad9C[0xC8];
    std::string name;                 // +0x164  (28-byte MSVC string)
};
```

Proof: initialised in `0x54CE70` (id from record+168, type from record+0x10, name at
`+0x164`); masks and stance written by `0x549520` (diplomacy setter: `stance[id]`,
`warMask`, `visionMask`, `visionBack`, `controlMask`); `ClearDiplomacy` `0x54A0E0`
walks `1216 .. 25728` step `1532` (the capacity check is the same array);
`Obj::player` returns `ownerId + 1` (script ids are 1-based, `Obj::Select` converts
back with `1532*(p-1)+1216`).

`stance` bit values (`0x549520`): `1` = ceasefire in force, `0x10` = share vision,
`0x20` = share control. **`0` = at war** (the default set by `ClearDiplomacy`).

### Rules the game itself uses

* **Local player**: `local = *(game + 0x4BC)`, `localId = *(int32*)(local + 8)`
  (live: player 3, `selfBit 0x0008`).
* **Owner of an object**: `owner = *(void**)(obj + 0x78)`, `ownerId = *(int32*)(owner + 8)`.
  The low 16 bits of `+0x2C` usually carry exactly one bit for the owner
  (`1 << ownerId`); use it as a cross-check, not as the primary source.
* **Enemy**: `Obj::IsEnemy(A, B)` (`0x5874B0`) is
  `(*(uint8_t*)(ownerB + 0x24 + 4*idA) & 1) == 0`. So from the local player's view:
  `atWar = (localStance[ownerId] & 1) == 0`.
* **Ally**: shared vision `(local->stance[ownerId] & 0x10) != 0`, shared control
  `& 0x20`. There is **no team field** — alliances *are* the stance matrix.
* **Neutral / Gaia**: player slot **14**, `name = "Neutral Player"`, `type == 2`
  (live). Script constant `PlayerIndexNeutral` is `15` because script ids are
  1-based (`0x005944B3` in the script registration function). Rescue player = slot
  15 (`PlayerIndexRescue` 16, type 3).

The live `warMask` for the local player was `0xFFF7` — everyone except itself is at
war by default, so "enemy" alone is not enough to colour an overlay; use
`local == owner` first, then neutral slot 14, then `stance & 1`.

Live relation sample (same match):

| object | owner | relation |
|---|---|---|
| Human_Worker id 7950 | 3 | LOCAL |
| Human_Worker id 8073 | 4 | ENEMY |
| Trolls_SmallTroll id 8489 | 14 | NEUTRAL |
| Trolls_Settlement id 7228 | 14 | NEUTRAL |

---

## 6. Alive / dead

* `health = *(int32*)(obj + 0x244)`.
* Unit `IsDead` = vtable slot 49 (`+0xC4`) `0x0057D1E0`: `return health <= 0;`
* Building `IsDead` = vtable slot 49 `0x004D1370`: same `+0x244` test, plus
  construction/destruction gates (`+0x388 cannot_die`, `+0x2B5`, `+0x68`, `+0x904`).
* `Obj::IsDead` / `Obj::IsAlive` (`0x587800` / `0x587780`) add
  `(flags & 0x01000000) && (unitFlags & 0x10000000)` → dead.
* Dead objects **stay in the table** (live: a neutral unit with `hp == 0` still
  listed). Always test health, not presence.
* `CVXUnit+0x354` = unit flags (`dwUnitFlags` in the serializer `0x5A2550`);
  `CVXUnit+0x358` = visual flags.

---

## 7. Type / class id

* Coarse type: the `+0x2C` mask (`0x400000` unit, `0x800000` building, `0x1000000` hero).
* Exact type: `classDef = *(void**)(obj + 0x3C)`, then the class name is a 28-byte
  MSVC `std::string` at `classDef + 0x04`:

```c
nameString = classDef + 4;                 // std::string object
chars = (*(uint32*)(nameString+24) < 16) ? nameString+4 : *(char**)(nameString+4);
len   = *(uint32*)(nameString+20);
```

  Live: `Human_Worker`, `Trolls_Settlement`, `Shades_Bowman`, `Nomad_Townhall`, …
  `Obj::class` (`0x5894E0`) uses exactly this; `Obj::race` (`0x587B30`) reads
  `classDef+0x804`; `Obj::GetHeight` (`0x5888E0`) reads `sub_5694A0(classDef)+0x54`.
* `classDef` is per type, so it doubles as a cheap type key: cache
  `classDef -> name` once per match.

### What `CVXUnit+0x390` really is

`Engine_Classes.h` (and `structs.h:283`) claim `m_pNextUnit` at `0x390`. It is not.
Serializer `0x5A2550` (vtable slot 1) registers `+0x390` as the `icons` string;
`0x494FC0` lazily allocates a `0x20`-byte `std::string` there and stores an icon
handle at `+0x1C`; destructor `0x5A0BF0` frees it with the standard MSVC string
sequence (`cap = *(p+24); if (cap >= 16) free(*(p+4)); free(p)`). The same serializer
shows `+0x36C` is `"hero"` (a hero entity id, not a player id) and `+0x394` is
`"walkanim"` (not a unit type id).

**There is no unit linked list at all.** All players share the global table; the
game's own dump and every script command walk that. A per-player list is not needed
(the `+0x68` "active unit count" in `docs/resources.md` reads 0 in this build).

---

## 8. Traversal pseudocode (what the overlay should do)

```c
game  = *(uint32*)0x008F3730;          if (!game) -> not in a match
local = *(uint32*)(game + 0x4BC);
lid   = *(int32*)(local + 0x08);
tab   = 0x00895128;                    // 50000 dwords, read in one call

for (id = 0; id < 0xC350; id++) {
    obj = tab[id];
    if (!obj) continue;
    if (!read(obj, 0x3A8, &buf)) continue;         // one read per candidate
    flags = buf.flags;                              // +0x2C
    if (flags & 0x400000)      kind = UNIT;         // includes heroes
    else if (flags & 0x800000) kind = BUILDING;
    else                       continue;            // foliage/props/effects

    if (buf.health <= 0) continue;                  // corpses stay listed
    if (buf.mapX < 0 || buf.mapY < 0) continue;     // unplaced

    ownerId = (buf.owner ? *(int32*)(buf.owner + 8) : -1);
    if (ownerId < 0 || ownerId > 15) relation = UNKNOWN;   // 7 objects in the live
    else relation = ownerId == lid ? LOCAL                 // sample had scribbled
             : ownerId == 14       ? NEUTRAL               // owner pointers
             : (*(int32*)(local + 0x24 + 4*ownerId) & 1) == 0 ? ENEMY : ALLY;

    draw(buf.mapX, buf.mapY, kind, relation, buf.classDef, buf.health);
}
```

Cost: one 200 KB read for the table + one ~0.9 KB read per non-null slot
(~400 in the live match → ~400 syscalls). That is cheaper than any per-player
walk and gives the complete world. Cache `classDef -> name` and skip
foliage by the class mask before reading the rest where latency matters.

---

## 9. Live sample (pid 14292, 2026-11-02)

```
RK.exe pid=14292 base=0x400000 game=0x397AE01C localPlayer=0x397AF6D0 id=3
local player: selfBit=0x0008 warMask=0xFFF7 visionMask=0x0008 controlMask=0x0008 type=0
stance[0..15] = 0,0,0,49,0,0,0,0,0,0,0,0,0,0,0,0

slot 0  ptr=0x397AE4DC id= 0 self=0x0001 war=0xFFFE type=4 name=''
slot 3  ptr=0x397AF6D0 id= 3 self=0x0008 war=0xFFF7 type=0 name='[[]]noname[[]]'
slot 4  ptr=0x397AFCCC id= 4 self=0x0010 war=0xFFEF type=1 name='[[27749211]]Sir Yvor[[]] (AI)'
slot 14 ptr=0x397B38A4 id=14 self=0x4000 war=0xBFFF type=2 name='Neutral Player'
slot 15 ptr=0x397B3EA0 id=15 self=0x8000 war=0x7FFF type=3 name='Rescue Player'

[bldg] idx=7228 id=7228 vt=0x7C3608 flags=0x80804000 pos=(4749,776)   tile=(296,48)  owner=14 NEUTRAL hp=6000 cls='Trolls_Settlement'
[unit] idx=7950 id=7950 vt=0x7CD6E8 flags=0x80400008 pos=(10728,9320) tile=(670,582) owner=3  LOCAL   hp=260  uflags=0x00000002 cls='Human_Worker'
[unit] idx=8073 id=8073 vt=0x7CD6E8 flags=0x80420010 pos=(9417,10772) tile=(588,673) owner=4  ENEMY   hp=260  uflags=0x00000107 cls='Human_Worker'
[unit] idx=8489 id=8489 vt=0x7CD6E8 flags=0x80404000 pos=(4886,690)   tile=(305,43)  owner=14 NEUTRAL hp=750  uflags=0x00081000 cls='Trolls_SmallTroll'

counts: units=143 buildings=99 other=3673 total=3920
```

`flags` decompose exactly as documented: `0x80000000` base | `0x400000` unit |
owner bit (`0x8` = p3, `0x10` = p4, `0x4000` = p14). Buildings: `0x80000000 |
0x800000 | ownerBit`.

The screen/minimap projection work consumes `+0x24/+0x28` directly (vtable slot 16);
see `SDK/docs/screen-projection.md`.

---

## 10. Verification commands

Static (IDA, read-only — no saves):

```
decompile 0x0050F100   CVXGame_DumpAllObjects   (table + bound 0x30D40)
decompile 0x00600600 / 0x00600680               (unregister / register by id)
decompile 0x005728B0                            (factory: 0x3A8 unit, 0x410 building)
decompile 0x005A0A10 / 0x004CF7A0               (ctors; flags, fields)
disasm    0x004CF99C                            (push 800000h -> CVXBuilding class bit)
decompile 0x0057F310                            (SetOwner: obj+0x78 = &players[id])
decompile 0x0040AD70 / 0x0040AD90               (owner mask set/clear in +0x2C)
decompile 0x00587AF0 / 0x00593CA0 / 0x00593C20  (Obj::player / pos / health)
decompile 0x005894E0 / 0x00587B30               (Obj::class / race)
decompile 0x00587540 / 0x005875A0 / 0x00587600  (AsUnit / AsBuilding / AsHero)
decompile 0x00587780 / 0x00587800 / 0x005874B0  (IsAlive / IsDead / IsEnemy)
decompile 0x0057D1E0 / 0x004D1370               (IsDead unit / building, +0x244)
decompile 0x00549520 / 0x0054A0E0               (stance setter / ClearDiplomacy)
decompile 0x0054CE70                            (player init: id +0x08, type +0x98, name +0x164)
```

Live (PowerShell, `PROCESS_VM_READ` only — never write):

```powershell
$p = Get-Process RK
$base = ($p.Modules | Where-Object ModuleName -eq 'RK.exe').BaseAddress.ToInt64()  # 0x400000
# game = *(uint32*)0x8F3730 ; local = *(uint32*)(game+0x4BC)
# table: read 0x30D40 bytes at 0x895128, iterate dwords
# object: 0x3A8 bytes; fields at +0x08 id, +0x24/+0x28 pos, +0x2C flags,
#         +0x3C classDef, +0x78 owner, +0x244 health
# owner:  *(int32*)(owner+0x08) ; stance: *(int32*)(local+0x24+4*ownerId)
```

The read-only probe being built in `Tools/RK_Bot/tools/object_probe.ps1` should be
fixed to this layout (see §11).

---

## 11. Corrections to existing SDK/probe assumptions

| existing claim | reality |
|---|---|
| `CVXUnit.m_pNextUnit` at `+0x390` (`structs.h:283`, `Engine_Classes.h:62`) | `std::string*` icon name; no next pointer exists |
| `CVXUnit.m_nPlayerOwnerID` at `+0x36C` | `"hero"` entity id (uint16, `0xFFFF` = none) |
| `CVXUnit.m_nUnitTypeID` at `+0x394` | `"walkanim"` (uint16); type = classDef at `+0x3C` |
| `CVXScriptObj.m_fPosX/Y/Z` at `+0x3C/+0x40/+0x44` | `+0x3C` is `CXMLClassDefinition*`; position is `+0x24/+0x28` |
| `CVXScriptObj.m_nEntityID` at `+0x18` | entity id is `+0x08` |
| `CVXScriptObj.m_pOwnerPlayer` at `+0x30` | owner is `+0x78`; `+0x30` is a vision tracker pointer |
| `CVXBuilding.m_nOwnerPlayerID` at `+0x36C` | `+0x36C` is the building's cancel-command list; owner is `+0x78` |
| `CPlayer+0x68` = active unit count (`resources.md`) | reads 0; no per-player list exists |
| `CPlayer.m_nPlayerID` at `+0x38` | player id is `+0x08` |
| damage/max-health offsets in `structs.h` | health is `+0x244` for units *and* buildings |
| `structs.h` vtable slot table | slots 4/5/… point at unrelated functions; do not trust it |

---

## 12. OPEN / UNVERIFIED

* `CVXScriptObj+0x08` matched the table index for every unit sampled, but ~10 table
  objects (mostly placed buildings) had scribble (`0x0A09xxxx`) there. Use the
  **table index** as the object id/identity; treat `+0x08` as a hint.
* Entity ids `>= 0xC350`: `0x600600` treats them specially (a second free-list head
  at `0x8D5128`) and the dump loop never scans them. Their storage is not verified.
* `CPlayer+0x64` byte (1 for the local player at match creation) — meaning OPEN.
* `CPlayer+0x94` (copied from lobby record+12) — meaning OPEN (probably race/class).
* `+0x2C` transient bits (`0x10000000`, `0x20000`, `0x20000000`, `0x80000`) — their
  exact meaning is OPEN; mask them out.
* World **Z**: not stored on the object. Per-type model height via
  `Obj::GetHeight`; ground height from the map — needs its own verification before
  drawing 3D boxes.
* `Obj::exact_pos` (vtable `+0x44` = `0x521100`) interpolation was read, not sampled
  live; verify before using it for smooth motion.
* A few live objects had a non-player pointer at `+0x78` (owner ids 4307936 /
  1050142328, 7 objects in the sample). Bounds-check `ownerId` before indexing the
  stance array or reading `owner+8`; treat out-of-range as unknown/neutral.
