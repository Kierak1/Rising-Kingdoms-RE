# Rising Kingdoms - VFS Reverse Engineering Status

## Current Findings (As of latest session)

### 1. Proxy DLL & Injection
*   **Success:** We successfully created a d3d8.dll proxy that loads reliably on game startup.
*   **Hooking:** MinHook is successfully initialized inside the proxy, and we are successfully hooking 0x6B2C50 (VFS_OpenFile).

### 2. VFS Hook Behavior (0x6B2C50)
*   **Success:** The hook successfully intercepts file requests. We implemented a dummy CVFSPhysicalFile vtable that successfully forces the game to load files from disk (Mods\ActiveMod\...) instead of the default behavior.
*   **Observation:** We successfully intercepted and loaded data/vxConst.ini physically from disk.

### 3. The Core Issue (Why MainMenu.ini isn't changing)
*   By logging all requests passing through 0x6B2C50, we observed the following sequence of file loads: vxSettings.ini, Config.ini, Local/english.pak, Packs/data.pak, Packs/assets.pak, data/vxConst.ini
*   **Crucial Finding:** MainMenu.ini is **NEVER** requested through 0x6B2C50. 
*   **Hypothesis:** The game loads the .pak files entirely, and UI files like MainMenu.ini are accessed through a different internal subsystem that reads directly from the memory-mapped .pak or uses a different VFS_OpenStream function that bypasses 0x6B2C50.

---

## Future RE Tasks (Next Steps)

To achieve runtime replacement of MainMenu.ini and other UI assets, we need to adjust our approach:

### 1. Trace UI / INI Parsing
*   Search the executable in IDA/Ghidra for the string "MainMenu.ini" or "UI\\MainMenu.ini".
*   Trace the cross-references (XREFs) to find the exact function responsible for parsing UI definitions.
*   Determine how that specific function requests its data stream from the VFS.

### 2. Deeper VFS Architecture Analysis
*   0x6B2C50 seems to be an external/high-level open function.
*   We need to find the function that resolves a path (like UI/MainMenu.ini) to a specific entry in the .pak file table. Hooking *that* resolution function might be the most robust way to intercept everything.

### Immediate Next Action
Next time, boot up IDA Pro / Ghidra, locate the string "MainMenu.ini", and trace it backwards to find the specific loading mechanism for UI files.
