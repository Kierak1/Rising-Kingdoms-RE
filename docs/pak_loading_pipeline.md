# Rising Kingdoms `.pak` Loading Pipeline & Runtime Interception

## 1. Overview
This document details how Rising Kingdoms loads game resources from `.pak` archives (`ASSETS.pak`, `DATA.pak`, `LOCAL/english.pak`) and how `RK_ModLoader` intercepts asset extraction at runtime to serve loose files from active mod directories without altering original game files.

---

## 2. Execution Pipeline

```
+-----------------------------------------------------------------------------------+
| 1. Game Startup & Proxy DLL Loading                                              |
|    - RK.exe launches and imports system d3d8.dll.                                 |
|    - Proxy d3d8.dll intercepts initialization via DllMain (DLL_PROCESS_ATTACH).  |
|    - Spawns asynchronous initialization thread (ModLoader_InitThread).            |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| 2. Mod Framework & Directory Scanning                                             |
|    - Scans `mods/` directory for subfolders containing `mod.json`.                |
|    - Parses manifest properties (id, name, version, priority, enabled, author).   |
|    - Filters out disabled mods and sorts active mods by `priority` (descending).  |
|    - Initializes logger writing to `hook_log.txt`.                                 |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| 3. MinHook Inline Detour Application                                              |
|    - Places inline detour hook at address `0x0040A1F0` (`ExtractFile`).          |
|    - Uses `__fastcall` signature handling `ECX` (`pThis`) and `EDX` dummy.        |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| 4. Runtime Asset Interception & Redirection                                       |
|    When an asset extraction request occurs:                                      |
|    a. Path Normalization: Converts '/' to '\', removes leading `.\`, canonicalizes. |
|    b. Precedence Lookup Order:                                                    |
|       1) Custom Callback registered via `RKModLoader_RegisterFileOverrideCallback` |
|       2) Virtual Asset registered via `RKModLoader_AddVirtualAsset`               |
|       3) Priority-Sorted Mod Folders (`mods/<ModID>/<AssetPath>`)                 |
|       4) Fallback to original `.pak` extraction at 0x40A1F0                        |
|    c. All queries, hit statuses, and file paths are logged to `hook_log.txt`.    |
+-----------------------------------------------------------------------------------+
```

---

## 3. Redirection Sequence Diagram

```
[Engine / Subsystem] ----(Request File)----> [Hooked_ExtractFile 0x40A1F0]
                                                     |
                                                     v
                                          [ModManager::InterceptFileLoad]
                                                     |
                                   +-----------------+-----------------+
                                   |                                   |
                             (File Found on Disk)             (Not Found in Mods)
                                   |                                   |
                                   v                                   v
                       [Serve Loose Mod Asset]            [Call Original ExtractFile]
                       [Write to hFile Handle]            [Read from .pak Payload Area]
                                   |                                   |
                                   +-----------------+-----------------+
                                                     |
                                                     v
                                           [Log to hook_log.txt]
```

---

## 4. Path Normalization & Lookup Rules

1. **Slash Normalization**: All forward slashes `/` are converted to standard Windows backslashes `\`.
2. **Case Insensitivity**: String lookups in disk folders use standard Windows case-insensitive filesystem matching.
3. **Prefix Category Matching**: Relative paths retain subfolder category prefixes (e.g., `DATA\AI\AIBASE.INI`, `ASSETS\CURSORS\ARROW.BMP`).
