# docs/ui_subsystem.md — UI & Menu Architecture

## Overview
Rising Kingdoms uses a heavily data-driven UI engine initialized through custom `.ini` and `.tml` files (found inside `Packs/data.pak` -> `DATA/INTERFACE`). The UI engine handles macro expansion, object instancing, and layout positioning entirely through text parsing.

## Key Engine Functions

### UI Layout Parser (`0x6D5660`)
This function parses the `.INI` layout files for UI elements (like `RectWH`, `Template`, `Type`, `ButtonSpace`, etc.).
It converts string numbers into integer coordinates, and parses layout directions like `left`, `right`, `bottom`, `width`, `height`. 

### UI Template Loader (`0x483D40`)
Loads UI layout template files from the virtual file system.
- Constructs the path as `interface/<name>.tml`.
- Uses the VFS `Open()` method (via the vtable at `off_80D7A0`).
- Parses the template data using `sub_483660`.

### UI Menu Parser (`0x6DB910`)
Parses `.ini` layout files directly into the UI objects.
- Wraps `XMLParser_ParseFile` (`0x6AD860`).
- Found parsing `mainmenu.ini` (at `0x662A80`) and `editorini/BuildingImport.ini` (at `0x470AC0`).
- Instantiates an XML reader to traverse UI sections.

### INI Macro Engine (`0x6D53B0`)
The engine features a custom macro string expander. When parsing strings from the `.ini` files, it checks for `%` and `#` symbols.
- **`%VarName%`**: Uses `sub_6ADF80` to do a hash/string lookup to replace the variable with its value (e.g., `%ButtonXStart%`).
- **`#...#`**: Encapsulates mathematical expressions or concatenations based on those variables (e.g., `#%ButtonYStart% + 35#`).

### UI Template Loader (`0x483D40`)
Loads UI layout template files from the virtual file system.
- Constructs the path as `interface/<name>.tml`.
- Uses the VFS `Open()` method (via the vtable at `off_80D7A0`).
- Parses the template data using `sub_483660`.

## UI Element Definition
UI elements are defined in sections within INI files (e.g., `MPGAMEMENU.INI`, `TEMPLATE.INI`). 
Example from `GAMEMENU.INI`:
```ini
[Button1]
Template = %TmplIni%, ImgButton240
RectWH = %Button1Rect%
```
The `Template` system heavily relies on `TEMPLATE.INI` which defines base classes like `[StdDlg]`, `[CloseButton]`, etc.

## UI Event Handling
UI interaction events (like `OnButtonClick`) are bound to native C++ engine code.
- **`OnButtonClick` binding (`0x664E00`)**: This function references the global `OnButtonClick` event string (`0x7D9A50`) and sets up the event trigger loop.
- **Master UI Event Dispatcher (`0x6631A0`)**: This massive function (over 4000 bytes) handles UI event dispatching using hashed IDs. It routes clicks, drags, and hover states to the appropriate engine subsystems.

## Modding Strategy (Matchmaking Mod)
Currently, `MatchmakingMod` injects custom `3v3` and `4v4` buttons by hooking memory directly (Code Cave at `0x657004`). By understanding the `MPGAMEMENU.INI` and macro engine, it may be possible to inject these buttons natively via XML/INI file swapping (utilizing the VFS hook) rather than risky x86 stack manipulation.
