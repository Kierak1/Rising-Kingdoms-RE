# docs/xml_class_factory.md — Rising Kingdoms `cpp_class` → C++ Constructor Mapping

## Overview

When the engine loads XML data files from `.pak` archives, each `<class>` node has
a `cpp_class="..."` attribute that identifies which C++ class should be instantiated.
The engine's **class factory** function `CXMLClassDef_CreateObject` at `0x5728B0`
reads this attribute and dispatches to the correct C++ constructor.

This document contains the **complete mapping table** of all `cpp_class` values
recognized by the engine, their C++ constructor addresses, allocation sizes, and
class hierarchy position.

---

## XML Class Definition Processing

### XML Attribute: `cpp_class`
- **String at**: `0x7CB208`
- **Read by**: `CXMLClassDef_ParseNode` at `0x569A40`, at offset `0x569D50`
- **Stored at**: `CXMLClassDef + 0x58` (offset 88) as an `std::string`

### Factory Dispatch: `CXMLClassDef_CreateObject`
- **Address**: `0x5728B0`
- **Calling Convention**: `__thiscall` (`ECX` = `CXMLClassDef*`)
- **Description**: Reads `this + 0x58` (the `cpp_class` string), compares it
  against a hardcoded list of known class names, allocates the correct object size,
  and calls the appropriate constructor. Returns via `a2` (output pointer).

---

## Complete `cpp_class` → Constructor Mapping Table

| # | `cpp_class` Value       | Alloc Size | Size (dec) | Constructor Address | Notes                        |
|---|-------------------------|------------|------------|---------------------|------------------------------|
| 1 | `CVXScriptObj`          | `0x308`    | 776 B      | `0x5784D0`          | Base script object           |
| 2 | `CVXUnit`               | `0x3A8`    | 936 B      | `0x5A0A10`          | Game unit (soldiers, etc.)   |
| 3 | `CVXBuilding`           | `0x410`    | 1040 B     | `0x4CF7A0`          | Buildings                    |
| 4 | `CSSHero`               | `0x434`    | 1076 B     | `0x6369D0`          | Hero unit (extends CVXUnit)  |
| 5 | `CVXArea`               | `0x33C`    | 828 B      | `0x4CAAF0`          | Map area / region trigger    |
| 6 | `CVXAdvArea`            | `0x378`    | 888 B      | `0x4CBFF0`          | Advanced area (campaign)     |
| 7 | `CVXDecorObj`           | `0x80`     | 128 B      | `0x5CBA00`          | Decorative map object        |
| 8 | `CSSParticleObj`        | `0x348`    | 840 B      | `0x5FD660`          | Particle emitter object      |
| 9 | `CSSParticleFloorObj`   | `0x3AC`    | 940 B      | `0x5FB5F0`          | Floor-level particle         |
| 10| `CSSParticleFeedbackObj`| `0x360`    | 864 B      | `0x5FA7F0`          | Particle feedback/VFX        |
| 11| `CVXFeedback`           | `0x98`     | 152 B      | `0x503710`          | General feedback object      |
| 12| `CVXMapObj`             | `0x80`     | 128 B      | `0x51FE10`          | Map object (trees, rocks)    |
| 13| `CVXGate`               | `0x444`    | 1092 B     | `0x5161E0`          | Gate structure               |
| 14| `CVXFlyingUnit`         | `0x3BC`    | 956 B      | `0x505070`          | Flying unit (birds, etc.)    |
| 15| `CVXRiverRotatingObj`   | `0xC0`     | 192 B      | `0x52D760`          | Animated river object        |
| 16| `CVXRiverObj`           | `0xBC`     | 188 B      | `0x52C8E0`          | River/water object           |
| 17| `CVXPlaceFeedback`      | `0xA4`     | 164 B      | `0x547880`          | Building placement feedback  |
| 18| `CForesterBuilding`    | `0xE8`     | 232 B      | `0x6355D0`          | Forester-type building       |
| 19| `CVXDyingBuilding`     | `0x30C`    | 780 B      | `0x4D2920`          | Building destruction anim    |
| 20| `CVXMutableSettlement`  | `0x424`    | 1060 B     | `0x53A840`          | Settlement (can upgrade)     |
| 21| `CVXRallyObject`       | `0x31C`    | 796 B      | `0x562AD0`          | Rally point object           |

---

## Class Hierarchy (by size / inheritance)

```
CVXScriptObj (776 B) ← base class for all game objects
├── CVXUnit (936 B) ← standard game unit
│   └── CSSHero (1076 B) ← hero unit (+140 B for hero abilities)
│   └── CVXFlyingUnit (956 B) ← flying unit variant
├── CVXBuilding (1040 B) ← standard building
│   └── CVXMutableSettlement (1060 B) ← upgradeable settlement
│   └── CVXGate (1092 B) ← gate structure
│   └── CVXDyingBuilding (780 B) ← dying/destroyed building
│   └── CForesterBuilding (232 B) ← forester hut (lightweight)
├── CVXArea (828 B) ← map trigger area
│   └── CVXAdvArea (888 B) ← campaign area
├── CSSParticleObj (840 B) ← particle emitter
│   └── CSSParticleFloorObj (940 B)
│   └── CSSParticleFeedbackObj (864 B)
├── CVXMapObj (128 B) ← static map object
│   └── CVXDecorObj (128 B) ← decorative object
│   └── CVXRiverObj (188 B) ← water object
│   └── CVXRiverRotatingObj (192 B) ← animated water
├── CVXFeedback (152 B) ← generic feedback
│   └── CVXPlaceFeedback (164 B) ← placement preview
└── CVXRallyObject (796 B) ← rally point marker
```

---

## How XML Maps to C++ at Runtime

```
data.pak → XML file
  <class id="Warrior"
         cpp_class="CVXUnit"           ← Selects C++ class
         parent="Military"             ← Inherits properties from parent class
         entity="assets/entities/units/warrior">
    <property name="maxhealth" value="100"/>
    <property name="speed" value="120"/>
  </class>

1. Engine reads XML → calls CXMLClassDef_ParseNode (0x569A40)
2. Parser stores cpp_class="CVXUnit" at CXMLClassDef+0x58
3. Parser stores all <property> values in property tables
4. On object creation → CXMLClassDef_CreateObject (0x5728B0)
5. Factory matches "CVXUnit" → allocates 0x3A8 bytes
6. Calls CVXUnit constructor (0x5A0A10)
7. Constructor reads properties from CXMLClassDef via CStaticIntMap/CStaticStrMap
```

---

## Moddability

### Adding New Classes
The factory is a hardcoded if/else chain — **you cannot add new `cpp_class` types
without binary patching**. However, you can:

1. **Reuse existing classes** with different XML properties (most common approach).
2. **Hook `CXMLClassDef_CreateObject`** via DLL injection to intercept the factory
   and redirect specific `cpp_class` strings to your own allocators.
3. **Extend via XML inheritance** — use `parent="..."` to inherit from any existing
   class definition.

### Hook Points

| Purpose                           | Address    | Method                         |
|-----------------------------------|------------|--------------------------------|
| Intercept ALL object creation     | `0x5728B0` | Hook `CXMLClassDef_CreateObject` entry |
| Read the `cpp_class` attribute    | `0x569D50` | Inside `ParseNode`, after `_stricmp` |
| Override specific class creation  | See table  | Hook individual constructors   |
| Read XML properties on new object | `0x56D270` | Hook property lookup function  |
