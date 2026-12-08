# arch/tech_tree.md — Rising Kingdoms Technology Tree & Upgrade System

## Overview

Rising Kingdoms does not have a traditional "research queue" separate from the
building queue. Instead, **upgrades are treated as unit-like items** in the
building's production queue (`CVXBuilding + 0x340`). An upgrade is a special
XML class entry whose `upgrade_local` or `building_upgrade` properties trigger
stat modifications on the owning building or nearby units upon completion.

The upgrade system is XML-data-driven via the game's class definition factory
(`CXMLClassDef_CreateObject` at `0x005728B0`). Upgrade classes are defined in
the game's data XML files and can be modded directly.

---

## Upgrade XML Properties

Upgrades are XML class objects with specific flag properties. The following XML
property names are used by the engine:

| XML Property Name          | Effect                                           |
|----------------------------|--------------------------------------------------|
| `upgrade_local`            | Upgrade applies stat changes locally to building |
| `building_upgrade`         | Upgrade is a building-type upgrade               |
| `upgrade_soulbond`         | Soul bond upgrade modifier                       |
| `upgrade_LifeBond`         | Hero upgrade: LifeBond ability                   |
| `upgrade_Afterlife`        | Hero upgrade: Afterlife ability                  |
| `upgrade_AetherBlade`      | Hero upgrade: AetherBlade ability                |
| `upgrade_Nightweb`         | Hero upgrade: Nightweb ability                   |
| `upgrade_FearStrike`       | Hero upgrade: FearStrike ability                 |
| `upgrade_Thundercall`      | Hero upgrade: Thundercall ability                |
| `upgrade_StrengthOfFaith`  | Hero upgrade: StrengthOfFaith ability            |
| `upgrade_Leadership`       | Hero upgrade: Leadership ability                 |
| `upgrade_DeathBlow`        | Hero upgrade: DeathBlow ability                  |
| `upgrade_Weaken`           | Hero upgrade: Weaken ability                     |
| `upgrade_HolyShield`       | Hero upgrade: HolyShield ability                 |
| `upgrade_Exorcism`         | Hero upgrade: Exorcism ability                   |
| `upgrade_LifeSteal`        | Hero upgrade: LifeSteal ability                  |
| `upgrade_GoldenShield`     | Hero upgrade: GoldenShield ability               |
| `upgrade_Ferocity`         | Hero upgrade: Ferocity ability                   |
| `upgrade_Fatigue`          | Hero upgrade: Fatigue ability                    |
| `upgrade_Vitalize`         | Hero upgrade: Vitalize ability                   |
| `upgrade_CallOfTheWild`    | Hero upgrade: CallOfTheWild ability              |
| `upgrade_Moon_Blade`       | Hero upgrade: Moon_Blade ability                 |
| `upgrade_Clodhopper_Strength_Training` | Clodhopper unit upgrade            |
| `upgrade_WeakPoints`       | Hero upgrade: WeakPoints ability                 |

---

## Key Functions

### `CVXUnit_StatInit` / Upgrade Stat Initializer (`0x431090`)
- **Address**: `0x431090`
- **Calling Convention**: `__fastcall`
- **Description**: Master stat initialization routine called after an upgrade
  completes. Reads XML class properties (`stun_time`, `max_energy`, `maxhealth`,
  `speed`, `max_gray_wolves_upgraded`, etc.) via `sub_56D270` and writes them to
  the unit/building struct offsets. Applies or removes ability flags based on
  vtable flag bits `0x200000` (expand), `0x100000` (expand2), `0x8000000` (flag3),
  `0x4000` (flag4). Also writes build time (`this + 0x28` = `5000 * cost / gameSpeed`).

  Key struct writes:
  - `a3 + 40` = `5000 * xmlProp[147] / gameSpeed` (build time ticks)
  - `a3 + 44` = `max_energy` (from XML)
  - `a3 + 48` = `maxhealth` (from XML)
  - `a3 + 64` = `speed` (from XML)
  - `a3 + 112` = `stun_time` (from XML)

### `CVXBuilding_IsUpgradeLocal` (`0x4DAD90`)
- **Address**: `0x4DAD90`
- **Calling Convention**: `__usercall` (`ESI` = `pBuilding`)
- **Prototype**:
  ```cpp
  BOOL __usercall CVXBuilding_IsUpgradeLocal(CVXBuilding* pBuilding@<ESI>);
  ```
- **Description**: Returns `TRUE` if the building at `pBuilding` is in upgrade state
  (`pBuilding + 0x110` / `+ 272` == 3), AND the global flags `upgrade_local` or
  `building_upgrade` are not set. This is the **prerequisite gate** that determines
  whether upgrades apply locally or globally.

### `Building::HasUpgradeInQueue` Script Handler
- **String**: `0x7CC328`
- **Description**: Script-callable function. Checks if the building's production
  queue (`CVXBuilding + 0x340`) contains any upgrade-type item.
  Use xrefs from `0x7CC328` to find the implementation address.

---

## Upgrade State on CVXBuilding

Upgrade/research state is stored in the standard `CVXBuilding` production queue
(documented in `arch/unit_production.md`). The upgrade's completion fires
`BuildingProduction_OnItemComplete` (`0x004D0E20`), which calls `CVXUnit_StatInit`
(`0x431090`) to apply the stat changes.

The upgrade "researched" flag for a specific upgrade is tracked as a **byte** in a
per-player, per-upgrade bitfield, stored relative to the `CPlayer` struct.
Specific offset TBD (requires deeper `CPlayer` struct analysis — cross-reference
`DiplCeaseFire` → `sub_45B500` → `CPlayer` upgrade bitfield).

---

## Upgrade Costs & Prerequisites

Upgrade costs (Gold, Glory, etc.) are defined as XML class properties using the
same lookup system as unit training costs (`CStaticIntMap_GetPtr` at `0x0051E7F0`,
`CStaticStrMap_GetPtr` at `0x004F90E0`).

Prerequisites are enforced at the **queue insertion point** (`QueueUnitCommand` at
`0x0043C620`), which calls `CPlayer::CanAfford` (`0x00549A90`) and checks building
upgrade prerequisite flags before enqueuing.

---

## Moddability

Upgrades are fully XML-data-driven. To add a new upgrade:
1. Add a new class entry in the relevant data XML file (extracted from `data.pak`).
2. Set `upgrade_local` or `building_upgrade` property.
3. Define the stat delta properties (`maxhealth`, `speed`, etc.).
4. Hook `BuildingProduction_OnItemComplete` (`0x004D0E20`) to intercept completion.
