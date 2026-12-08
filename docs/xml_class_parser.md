# XML Class Definition Parser (`.SC.XML`)

## Overview
Rising Kingdoms defines units, buildings, and other game entities using proprietary XML files with the `.SC.XML` extension (found in `DATA/CLASSES/`). The engine parses these files at startup to construct internal descriptor objects that act as factories or blueprints for game entities.

## Main Parser: `CXMLClassDef_ParseNode` (`0x00569A40`)
This massive 0x322C-byte function is the core of the XML class parser. It acts as a callback or visitor for XML nodes and populates a heavily structured `CXMLClassDefinition` object (`this` pointer passed in `ecx`). 

The parser iterates through the node tags and extracts specific attributes:

### 1. Tag: `<class>`
If the node is a `<class>` tag, it reads the following core attributes directly into the `CXMLClassDefinition` object (which allocates `std::string` fields of 28 bytes each):
- `id` (stored at `this + 0x04`) — e.g., `"Human_Swordsman"`
- `altid` (stored at `this + 0x20`)
- `parent` (stored at `this + 0x3C`) — e.g., `"Military"`
- `cpp_class` (stored at `this + 0x58`) — e.g., `"CVXUnit"`
- `entity` (stored at `this + 0x74`) — e.g., `"assets/entities/units/Human_Swordsman/Human_Swordsman.ent.xml"`

### 2. Tag: `<method>`
If the node is a `<method>`, it calls `CXMLClassDef_CreateMethod` (`0x005685F0`) which allocates a 112-byte `MethodDefinition` struct consisting of four `std::string` objects:
- `sig`
- `vs`
- `verify`
- `onfinish`
These structs are then appended to a `std::vector<MethodDefinition>` located at `this + 0x19C`.

### 3. Tag: `<behavior>`
If the node is a `<behavior>`, it extracts the `script` attribute. Behaviors are stored in a static array at `this + 0xAC`. The engine enforces a hard limit of **7 behaviors per class**. The current behavior count is stored at `this + 0x170`.

### 4. Tag: `<static_int>`
Handles integer properties (like `maxhealth="420"`, `initial_damage="23"`).
- It iterates through all attributes on the tag.
- Extracts the property name and passes it to `CStaticIntMap_GetPtr` (`0x0051E7F0`).
- This function performs a lookup inside a `std::map<std::string, int>` located at `this + 0x1AC`.
- The engine then converts the string value via `atol()` and stores it directly in the map.

### 5. Tag: `<static_str>`
Handles string properties (like `damage_type="blade"`, `rollover_description="..."`).
- Iterates through all attributes.
- Calls `CStaticStrMap_GetPtr` (`0x004F90E0`) to lookup the property in a `std::map<std::string, std::string>` located at `this + 0x1B8`.
- Assigns the string value into the map.

### 6. Tag: `<sounds>`
Parses an extensive list of hardcoded sound animation attributes (e.g., `AnimWalk`, `AnimAttack1`, `AnimDie1`, `AnimSpecial7`) to map specific animation states to sound effects.

## Extensibility for Modding
The dynamic map-based storage for `static_int` and `static_str` is a massive advantage for custom troops:
- The engine does **not** hardcode a struct for stats. Instead, it places them in generic string-keyed dictionaries (`std::map`).
- This implies you could inject entirely new properties (e.g., `custom_stat="99"`) into the XML, and they will be successfully parsed and stored in memory!
- To utilize custom properties, one simply needs to reverse the `CXMLClassDefinition::GetStaticInt` function, hook it, and query the map at runtime.

## Summary of Identified Functions
| Function Name | Address | Description |
|---|---|---|
| `CXMLClassDef_ParseNode` | `0x00569A40` | Main XML node parser callback for `.SC.XML` classes. |
| `CXMLClassDef_CreateMethod` | `0x005685F0` | Constructs a 112-byte `MethodDefinition` struct. |
| `CStaticIntMap_GetPtr` | `0x0051E7F0` | Map lookup for integer stats (`this + 0x1AC`). |
| `CStaticStrMap_GetPtr` | `0x004F90E0` | Map lookup for string stats (`this + 0x1B8`). |
