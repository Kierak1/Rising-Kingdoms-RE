# Rising Kingdoms — Custom UI Pipeline & Hook Architecture Specification

## 1. Overview & Architectural Scope

This specification documents the User Interface (UI) subsystem, Virtual File System (VFS) UI resource loading pipeline, object hierarchy, event dispatch mechanism, control ID mappings, and verified binary hook points in the Rising Kingdoms executable (`RK.exe`, MSVC 2003 target, default ImageBase `0x00400000`).

The primary objective of this architecture is to enable the Mod Loader proxy DLL (`d3d8.dll` / `RKModLoader`) to:
1. Intercept UI button clicks and event dispatches seamlessly without altering original game binaries on disk.
2. Route custom UI control IDs (such as a Mod Manager or Custom Lobby button defined in `MPMENU.INI` / `MAINMENU.INI`) to proxy DLL handler callbacks.
3. Bypass engine network port binding locks (`0x00663428` patch) to ensure LAN and custom multiplayer menus remain accessible across modern OS and network configurations.
4. Inject frame-based overlay rendering (`UIWindow::Render` at `0x006DBB00`) for custom UI windows, mod status badges, and interactive developer options.

---

## 2. UI Pipeline & VFS Loading Flow

### 2.1 File System Organization & VFS Resolution
Rising Kingdoms utilizes a Virtual File System (VFS) archive loader managed by `Engine.exe` and `RK.exe`. Game assets are stored inside proprietary `.pak` archives (e.g., `DATA.PAK`) mounted at startup.

UI menu structures are defined via INI configuration files stored under the VFS path:
`DATA/INTERFACE/MENU/`

Key menu definition files:
- **`MAINMENU.INI`**: Defines the main title screen buttons (Singleplayer, Multiplayer, Options, Credits, Exit).
- **`MPMENU.INI`**: Defines the multiplayer menu screen (Host GameSpy, Join, Host LAN, Refresh, Cancel, Server List, Server Info).

### 2.2 INI Parsing & UI Control Construction
When a menu screen is initialized (e.g. entering the multiplayer lobby), the engine follows a structured initialization sequence:
1. **Archive Lookup**: `CArchive` queries the mounted `.pak` files or loose working files under `DATA/INTERFACE/MENU/<NAME>.INI`.
2. **Section Parsing**: The INI parser iterates through sections defining UI elements (e.g., `[HostGS]`, `[Join]`, `[HostLan]`, `[Refresh]`, `[Cancel]`, `[List]`).
3. **Property Extraction**: Attributes are extracted for each section:
   - `Type`: Control type string (e.g., `Button`, `Edit`, `List`, `Text`, `Window`).
   - `Pos`: Screen coordinates `(X, Y)`.
   - `Size`: Control dimensions `(Width, Height)`.
   - `Id`: 32-bit integer control identifier (e.g., `0x1001` / `4097`).
   - `Text`: String label or localization table key.
   - `Texture`: Background bitmap or sprite sheet resource path.
   - `Font` / `Sound`: Associated typography and audio feedback resource IDs.
4. **Control Instantiation**: The engine allocates C++ heap objects derived from `UIControl` matching the specified `Type`, assigns the `Id`, attaches event listeners, and appends the object to the active `UIDialog` tree.

---

## 3. UI Control Hierarchy & Event Dispatch Architecture

### 3.1 Object Hierarchy
The UI system uses an object-oriented C++ hierarchy:

```
UIWindow (Base class for all renderable UI nodes)
 └── UIControl (Base class for interactive elements)
      ├── UIButton (Clickable push buttons & toggles)
      ├── UIEdit (Single-line and multi-line text input fields)
      ├── UIList (Scrollable selection lists, e.g. LAN server list)
      └── UIText (Static text labels and localized description blocks)
 └── UIDialog (Container object managing child controls and event distribution)
      └── CMPMenuDialog (Multiplayer and Main Menu dialog controller)
```

### 3.2 UIEvent Structure Layout
When a user interacts with a UI control (such as clicking a button), the source `UIControl` creates a `UIEvent` instance on the stack and dispatches it to its parent `UIDialog`.

```cpp
// UIEvent structure layout (24 bytes total)
struct UIEvent {
    uint32_t nUnk00;          // +0x00: Sequence counter / Timestamp
    uint32_t nUnk04;          // +0x04: Event Flags / State mask
    uint32_t nUnk08;          // +0x08: Internal reserved / Context pointer
    UIControl* pControl;      // +0x0C: Pointer to source UIControl instance
    uint32_t nEventType;      // +0x10: Event Type Magic (0x12345604 = Button Click / Control Action)
    uint32_t nParam1;         // +0x14: Event Parameter / Control ID (e.g. 0x1001)
};
```

### 3.3 Event Dispatch Loop (`CMPMenuDialog::OnEvent`)
The event dispatch mechanism operates via virtual method calls:

1. **Virtual Table Entry**: Virtual table slot 0 (`vtable[0]`) of `UIDialog` / `CMPMenuDialog` points to `OnEvent` (located at VA `0x0065F140`).
2. **Calling Convention**: `__thiscall`
   - `ECX`: Pointer to active `CMPMenuDialog` instance.
   - `[ESP+0x04]`: Pointer to `UIEvent` structure.
3. **Execution Flow**:
   - `CMPMenuDialog::OnEvent` checks `pEvent->nEventType`.
   - If `nEventType == 0x12345604`, it retrieves the control ID by calling `pControl->GetID()` (virtual slot 7, offset `0x1C` in `UIControl` vtable).
   - `CMPMenuDialog` passes the control ID to internal handler `UI_HandleLANMenu` (`0x006631A0`) or executes the designated switch branch.

---

## 4. MPMENU.INI Control ID Mappings & Jump Table Specification

### 4.1 Control ID Reference Table
The control IDs declared in `Extracted_Data/data/DATA/INTERFACE/MENU/MPMENU.INI` map directly to internal event branches inside `RK.exe`:

| INI Section Header | Control ID (Hex) | Control ID (Dec) | Target Function / Action Description | Switch Target VA in RK.exe |
| :--- | :--- | :--- | :--- | :--- |
| `[HostGS]` | `0x1001` | 4097 | Calls `0x00660220` (Initialize GameSpy Host Lobby) | `0x0065F84F` / `0x00663412` |
| `[Join]` | `0x1002` | 4098 | Checks `byte_80E5E6`; calls `0x0065F880` (Join Game Dialog) | `0x0065F7FE` / `0x00663421` |
| `[HostLan]` | `0x1003` | 4099 | Calls `0x00660120` & `0x005D6D00` (Create LAN Lobby) | `0x0065F254` / `0x00663656` |
| `[Refresh]` | `0x1004` | 4100 | Calls `0x00673220` (Trigger LAN / GS Server Query Refresh) | `0x00663791` |
| `[Cancel]` | `0x1005` | 4101 | Calls `0x006ADFE0` (Close menu / Return to Main Menu) | `0x006634F2` |
| `[List]` | `0x1006` | 4102 | Calls `0x00409B40` & `0x00409AB0` (Select Server from List) | `0x006632BE` |
| `[InfoText]` | `0x1007` | 4103 | Sets description text view pointer | `0x006637A0` |
| `[Gamespy]` | `0x100F` | 4111 | Allocates `0x140` bytes, calls `0x0076B750` (GameSpy init) | `0x006633C8` |

### 4.2 Jump Table Analysis (`0x006642B4`)
Inside `UI_HandleLANMenu` at VA `0x006631A0`, control dispatch is implemented via a compiler-generated jump table:

```assembly
0x006632A6: call dword ptr [eax + 0x1C]  ; Calls UIControl::GetID()
0x006632A9: add eax, 0xFFFFEFFF         ; eax = nControlID - 0x1001
0x006632AE: cmp eax, 0x16               ; Check index bounds (0 to 22)
0x006632B1: ja  0x00664290              ; Default / Unhandled branch
0x006632B7: jmp dword ptr [eax*4 + 0x006642B4] ; Indirect jump table dispatch
```

**Jump Table Memory Map at `0x006642B4`**:
- Index 0 (`0x1001` HostGS): `0x00663412`
- Index 1 (`0x1002` Join): `0x00663421`
- Index 2 (`0x1003` HostLan): `0x00663656`
- Index 3 (`0x1004` Refresh): `0x00663791`
- Index 4 (`0x1005` Cancel): `0x006634F2`
- Index 5 (`0x1006` List): `0x006632BE`
- Index 6 (`0x1007` InfoText): `0x006637A0`
- Index 7 (`0x1008`): `0x006637C5`

---

## 5. Verified Proxy DLL Hook Points Specification

### 5.1 Hook 1: Button Click Interceptor Hook (`CMPMenuDialog::OnEvent`)

- **Virtual Address (VA)**: `0x0065F140`
- **Relative Virtual Address (RVA)**: `0x0025F140`
- **File Offset**: `0x0025F140`
- **Calling Convention**: `__thiscall` (`ECX` = `this` pointer to `CMPMenuDialog`, `[ESP+0x04]` = `UIEvent* pEvent`)
- **Stack Cleanup**: Callee pops 4 bytes (`retn 4`). Stack delta = `+4`.
- **Original Bytes (16 bytes)**:
  `6A FF 64 A1 00 00 00 00 68 D5 58 7A 00 50 64 89`
- **Purpose**: Intercept all UI button clicks and event dispatches globally before standard game processing.

#### Written Stack Delta Trace for Hook 1 Code Cave:
```
Instruction               | ESP Delta | Running Total
--------------------------|-----------|---------------
[Entry at 0x0065F140]     | 0         | 0
push [ESP+0x04] (pEvent)  | -4        | -4
push ECX (pThis)          | -4        | -8
call Hooked_OnEvent       | +8        | 0
retn 4                    | +4        | +4 (Restores caller stack)
```

#### C++ Proxy Implementation Code:
```cpp
#include <windows.h>
#include <cstdint>

struct UIControl;

struct UIEvent {
    uint32_t nUnk00;
    uint32_t nUnk04;
    uint32_t nUnk08;
    UIControl* pControl;
    uint32_t nEventType; // 0x12345604 = Control Event / Button Click
    uint32_t nParam1;    // Control ID
};

// Fastcall prototype for MSVC __thiscall wrapper
// ECX = pThis, EDX = dummy, [ESP+4] = pEvent
typedef int (__fastcall* CMPMenuDialog_OnEvent_t)(void* pThis, void* edx_dummy, UIEvent* pEvent);
CMPMenuDialog_OnEvent_t g_Original_OnEvent = (CMPMenuDialog_OnEvent_t)0x0065F140;

int __fastcall Hooked_CMPMenuDialog_OnEvent(void* pThis, void* edx_dummy, UIEvent* pEvent) {
    if (pEvent && pEvent->nEventType == 0x12345604) { // Control Event / Button Click
        if (pEvent->pControl) {
            // Retrieve Control ID via vtable slot 7 (offset 0x1C / 4 = 7)
            typedef int (__fastcall* GetID_t)(void* pControl, void* edx_dummy);
            void** vtable = *(void***)pEvent->pControl;
            GetID_t GetID = (GetID_t)vtable[7];
            int nControlID = GetID(pEvent->pControl, NULL);
            
            // Handle custom Mod Manager button (ID 0x1099 defined in MPMENU.INI)
            if (nControlID == 0x1099) {
                // Trigger Mod Manager GUI modal dialog
                // Return 1 to indicate event handled (prevent game fallback)
                return 1;
            }
        }
    }
    // Fall back to original game event handler
    return g_Original_OnEvent(pThis, edx_dummy, pEvent);
}
```

---

### 5.2 Hook 2: Port Lock Check Bypass & LAN Menu Unlock

- **Virtual Address (VA)**: `0x00663421`
- **Relative Virtual Address (RVA)**: `0x00263421`
- **File Offset**: `0x00263421`
- **Original Code**:
  ```assembly
  0x00663421: A0 E6 E5 80 00       mov al, ds:0x80E5E6  ; Port check status flag
  0x00663426: 84 C0                test al, al          ; Was port binding successful?
  0x00663428: 75 7A                jne 0x006634A4       ; Jump to LAN menu dialog if OK
  ```
- **Original Bytes (10 bytes)**:
  `A0 E6 E5 80 00 84 C0 75 7A 6A`
- **Patch Location**: `0x00663428` (RVA `0x00263428`, File Offset `0x00263428`)
- **Patch Target**: Replace `75 7A` (`jne 0x006634A4`) with `EB 7A` (`jmp 0x006634A4`).
- **Effect**: Unconditionally bypasses port binding error dialogs caused by occupied UDP ports (40445/40447) or firewalls, ensuring LAN multiplayer host and join options remain permanently unlocked.

#### C++ Binary Patch Snippet:
```cpp
void ApplyPortLockBypassPatch() {
    DWORD dwOldProtect;
    BYTE* pPatchAddr = (BYTE*)0x00663428; // VA of jne 0x006634A4
    
    VirtualProtect(pPatchAddr, 2, PAGE_EXECUTE_READWRITE, &dwOldProtect);
    pPatchAddr[0] = 0xEB; // Change JNE (0x75) to JMP (0xEB)
    pPatchAddr[1] = 0x7A;
    VirtualProtect(pPatchAddr, 2, dwOldProtect, &dwOldProtect);
    FlushInstructionCache(GetCurrentProcess(), pPatchAddr, 2);
}
```

---

### 5.3 Hook 3: UI Frame Render & Overlay Injection Hook (`UIWindow::Render`)

- **Virtual Address (VA)**: `0x006DBB00`
- **Relative Virtual Address (RVA)**: `0x002DBB00`
- **File Offset**: `0x002DBB00`
- **Calling Convention**: `__thiscall` (`ECX` = `this` pointer to `UIWindow`)
- **Stack Cleanup**: Callee cleans 0 bytes (`retn 0`). Stack delta = `0`.
- **Original Bytes (16 bytes)**:
  `81 EC 00 01 00 00 56 8B F1 6A 01 56 E8 BF 01 00`
- **Purpose**: Intercept per-frame UI rendering pass to render custom overlay elements, active mod indicators, and Mod Loader GUI components over the game interface.

#### C++ Overlay Proxy Implementation Code:
```cpp
typedef void (__fastcall* UIWindow_Render_t)(void* pThis, void* edx_dummy);
UIWindow_Render_t g_Original_UIWindow_Render = (UIWindow_Render_t)0x006DBB00;

void __fastcall Hooked_UIWindow_Render(void* pThis, void* edx_dummy) {
    // 1. Render standard game UI components
    g_Original_UIWindow_Render(pThis, edx_dummy);
    
    // 2. Render Mod Loader custom UI overlay elements (Direct3D 8 / ImGui overlay pass)
    // RKModLoader_RenderCustomUIOverlay(pThis);
}
```

---

## 6. Binary Verification Audit Log

The addresses, RVAs, file offsets, and byte sequences were verified directly against `Rising Kingdoms_WORK/RK.exe` using `scratch/verify_ui_hooks.py`.

### Verification Output:
```
Verifying RK.exe at: c:\Users\FentFeinOG\Desktop\RK Modding Tool Kit\Rising Kingdoms_WORK\RK.exe

[OK] Hook 1 (CMPMenuDialog::OnEvent):
     VA: 0x0065F140 | RVA: 0x0025F140 | File Offset: 0x0025F140
     Bytes (16): 6A FF 64 A1 00 00 00 00 68 D5 58 7A 00 50 64 89

[OK] Hook 2 (Port Lock Check):
     VA: 0x00663421 | RVA: 0x00263421 | File Offset: 0x00263421
     Bytes (10): A0 E6 E5 80 00 84 C0 75 7A 6A

[OK] Hook 2 Patch Point (jne 0x006634A4):
     VA: 0x00663428 | RVA: 0x00263428 | File Offset: 0x00263428
     Bytes (2): 75 7A

[OK] Hook 3 (UIWindow::Render):
     VA: 0x006DBB00 | RVA: 0x002DBB00 | File Offset: 0x002DBB00
     Bytes (16): 81 EC 00 01 00 00 56 8B F1 6A 01 56 E8 BF 01 00

[OK] Jump Table (UI_HandleLANMenu):
     VA: 0x006642B4 | RVA: 0x002642B4 | File Offset: 0x002642B4
     Bytes (32): 12 34 66 00 21 34 66 00 56 36 66 00 91 37 66 00 F2 34 66 00 BE 32 66 00 A0 37 66 00 C5 37 66 00

ALL VERIFICATIONS PASSED SUCCESSFULLY!
```

---

## 7. Summary & Implementation Recommendations

1. **Proxy Hook Installation**: `d3d8.dll` should install Hook 1 (`0x0065F140`) on startup to intercept all button events before standard dispatch.
2. **Port Lock Patching**: Apply the 2-byte patch (`75 7A` -> `EB 7A`) at `0x00663428` during DLL initialization to permanently unlock multiplayer menus.
3. **Custom UI Integration**: Insert custom controls into `MPMENU.INI` / `MAINMENU.INI` with unique IDs (e.g. `0x1099`), which will be handled cleanly in `Hooked_CMPMenuDialog_OnEvent`.
4. **Overlay Rendering**: Hook 3 (`0x006DBB00`) provides per-frame synchronization for custom Direct3D rendering passes over the game's native UI.
