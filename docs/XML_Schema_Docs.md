# Rising Kingdoms XML Schema Documentation

The core of Rising Kingdoms' data is defined in `data/CLASSES/*.xml`. These files use a proprietary object-oriented XML schema parsed by the engine (specifically by `CXMLClassDefinition`).

## The `<class>` Element
Every file defines a single class inheritance node:
```xml
<class id="Darkling_DarkRider" cpp_class="CVXUnit" parent="BaseDarklingUnit" entity="...">
```
- **id**: The unique identifier for this class (e.g., `Darkling_DarkRider`).
- **cpp_class**: The C++ engine class that manages this object (e.g., `CVXUnit` for units, `CVXBuilding` for buildings).
- **parent**: The parent XML class it inherits from. All properties not explicitly defined here are inherited from the parent.
- **entity**: The visual/3D model configuration file for this unit.

## Static Properties
The engine parses static variables into memory using these tags:
- `<static_int key="value"/>`: Integer variables (e.g., `maxhealth`, `speed`, `initial_damage`).
- `<static_str key="value"/>`: String variables (e.g., `damage_type`, `display_name`).

### Notable `static_int` Properties for Units
- `maxhealth`: Total hitpoints.
- `speed`: Movement speed in game units.
- `initial_damage`: Base attack damage.
- `initial_armor`: Base armor.
- `range`: Attack range.
- `sight`: Fog of war reveal radius.
- `max_energy` / `initial_energy`: Used for casters.

### String Localization
Notice strings like `[[4235562]]Dark Rider[[]]`. The numbers inside the brackets correspond to string IDs in the translation tables (likely `.csv` or `.txt` localization files). The game replaces these at runtime.

## Visual Scripting (`.vs`)
```xml
<behavior script="data/subai/darkling_darkrider_behavior.vs" />
<method sig="spawn" vs="data/subai/darkling_unit_spawn.vs"/>
```
Logic flows and AI are handled by Haemimont's proprietary `.vs` Visual Scripting language. Modding these requires either hex editing the `.vs` bytecode or writing a compiler.
