# XML Class Factory Pipeline

## Overview
Rising Kingdoms uses an XML-driven class registry. Every troop, building, and object in the game is defined in an `.SC.XML` file located in `DATA/CLASSES/`. The engine parses these XML files to construct a `CXMLClassDefinition` for each class type.

At runtime, when the engine needs to spawn an entity (e.g., an Elven Archer), it uses the corresponding `CXMLClassDefinition` to instantiate the appropriate underlying C++ object.

## The Pipeline

1. **XML Parsing (`CXMLClassDef_ParseNode` - `0x00569A40`)**
   - The engine iterates through the XML file.
   - For every `<class>` node, `CXMLClassDef_ParseNode` extracts key attributes:
     - `id`: The semantic ID of the class (e.g., `"Elves_Archer"`).
     - `cpp_class`: The internal C++ class string (e.g., `"CVXUnit"`).
     - `parent`: The inherited base class ID.
     - `entity`: The 3D model/entity path.
   - These properties are written into a `CXMLClassDefinition` struct. The `cpp_class` string is stored at offset `0x58`.

2. **Node Parser Array (`0x008094C0`)**
   - The engine uses a static array of node parser structures starting at `0x007CA55C` and pointed to by `0x008094C0`.
   - Each element in this array maps an XML tag (like `"class"`, `"method"`, `"behavior"`) to its corresponding parser function (like `0x00569A40`).

3. **Object Instantiation (`CXMLClassDef_CreateObject` - `0x005728B0`)**
   - When it's time to instantiate a class, the engine calls the factory function `CXMLClassDef_CreateObject` (at `0x005728B0`).
   - This function takes the parsed `CXMLClassDefinition` struct as input (`this`).
   - It performs a series of string comparisons (`strcmp`) on `this->cpp_class` (offset `0x58`) against known C++ class types.
   - Example matches:
     - `"CVXScriptObj"` -> Allocates `0x308` bytes, calls constructor `0x005784D0`.
     - `"CVXUnit"` -> Allocates `0x3A8` bytes, calls constructor `0x005A0A10`.
     - `"CVXBuilding"` -> Allocates `0x410` bytes, calls constructor `0x004CF7A0`.

## Modding Application (Mod_Engineer)

### Runtime Hooking Opportunities
- **Custom Classes**: By hooking `CXMLClassDef_CreateObject` (`0x005728B0`), a modder can intercept the instantiation process. If `this->cpp_class` matches a custom string added by the modder (e.g., `"CVXCustomUnit"`), the hook can allocate a custom C++ structure and bypass the original factory logic.
- **VTable Overrides**: Alternatively, since `CVXUnit`, `CVXBuilding`, etc., are instantiated via standard `operator new` and their constructors initialize their `vftables`, a modder can hook the constructors (e.g., `0x005A0A10` for `CVXUnit`) to overwrite the virtual table pointers with custom vtables, thereby injecting new behaviors into existing units.
- **XML Modification**: If a modder creates a new `.SC.XML` file in `DATA/CLASSES/` and adds it to a `.pak` via `RKPacker`, the engine will automatically parse it, provided `cpp_class` uses one of the original valid strings. No hooks are strictly necessary unless introducing completely new C++ side logic.
