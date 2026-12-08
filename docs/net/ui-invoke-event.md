# Invoking a UI button handler directly (no synthetic mouse input)

Binary `RK.exe`, image base `0x400000`. Read-only analysis of
`D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64`; nothing was renamed, patched or saved.

`VERIFIED` = read out of the disassembly/decompiler at the cited address.
`UNVERIFIED` = inferred, or traced through a layer the decompiler models badly.

---

## 0. Answer in one paragraph, and a correction to the premise

**`0x65F140` is not the multiplayer-menu dialog.** It is the OnEvent of the **GameSpy login
screen** — the class whose constructor loads `menuini/ob_login.ini`
(vtable `0x7D90C0`, slot 34 = `0x65EEC0`; the matching class-name string `CVXUILogin` sits in
the name table at `0x7D9558`, referenced from `0x80A3B8` — there is no RTTI in the EXE, so the
name binding is inferred from the ini, not proven). It happens to use control ids
`0x1001..0x1003`, which is why it was mistaken for the MP menu.

The screen the brief means — `MPMENU.INI`, Join / HostLan / Refresh / Cancel / List — is
**`CVXUIMultiplayerLobby::OnEvent` at `0x66FC60`** (vtable `0x7DA618`, slot 34 =
`0x66EFE0` loads `menuini/mpmenu.ini`). That matches `join-host-path.md`
(`sub_66FC60  … ids 4097 host, 4099 host w/o GP, 4098 join, 4100 refresh, 4101 back`).

A third screen, the main menu (`menuini/mainmenu.ini`, vtable `0x7D9950`), has its own
OnEvent at `0x6631A0` and also carries `0x1002`/`0x1003` branches with different behaviour.
Three dialogs, three `0x1002` meanings — the id alone does not identify the action.

| screen | ini | vtable | OnEvent | ids it acts on |
|---|---|---|---|---|
| Login | `menuini/ob_login.ini` | `0x7D90C0` | **`0x65F140`** (asked) | `0x1001`,`0x1002`,`0x1003` |
| Main menu | `menuini/mainmenu.ini` | `0x7D9950` | `0x6631A0` | `0x1001`…`0x1017` |
| MP lobby | `menuini/mpmenu.ini` | `0x7DA618` | **`0x66FC60`** (target) | `0x1001`…`0x1006`, list via event 14 |

All three are `__thiscall(this in ECX, UIEvent* at [esp+4])`, `retn 4`, UIEvent = 24 bytes.

---

## 1. `0x65F140` — which event fields it reads, in what order

Signature (verified from the prologue, not from Hex-Rays' `__userpurge` guess, which invents
`ebp`/`edi` arguments that are really callee-saved registers):

```c
int __thiscall CVXUILogin_OnEvent(void* this /*ECX*/, UIEvent* ev /*[esp+4]*/);
```
`mov esi, ecx` at `0x65F15E`; `mov edi, [esp+0D90h+arg_0]` at `0x65F16F` (so `ev` is the only
stack argument); `retn 4` at `0x65F878`.

| order | address | read | value | action |
|---|---|---|---|---|
| 1 | `0x65F176` | `[ev+10h]` | `0x2BABDE4` | `return 0` immediately |
| 2 | `0x65F184` | `[ev+10h]` | `0x1953A52C` | self-timer branch: creates buttons `0x1002`/`0x1003` with `CreateControl` (vtbl `+0x7C`, `0x65F1C8`/`0x65F1EA`) and re-posts itself after `0x1388` = 5000 ms (`0x65F1FD`) |
| 3 | `0x65F21C` | `[ev+0Ch]` | `pControl` | if non-NULL → `mov ecx,eax; mov edx,[ecx]; call [edx+1Ch]` = `GetID()` (`0x65F227`); if NULL → id = 0 (`0x65F22C`) |
| 4 | `0x65F22E` | `[ev+10h]` | `0x12345604` | `sub eax,1001h` (`0x65F23B`) → case `0x1001` → `sub_660220`; case `0x1002` → `new 0x6C` + `sub_65F880` + `sub_653720`; case `0x1003` → GameSpy login (below) |
| 5 | `0x65F858` | — | anything else | `sub_6DBEE0(this, ev)` — the base `UIDialog::OnEvent` |

**Fields never read: `+0x00`, `+0x04`, `+0x08`, `+0x14`.** `nParam1` is not touched anywhere in
`0x65F140` (full-function scan for `[edi+14h]`: zero hits).

**`nParam1` is not a fallback for a NULL `pControl`.** With `pControl == NULL` the derived
handler computes id 0, no case matches, control falls to instruction 5 and the *base* handler
`0x6DBEE0` runs — and the base dispatches on `nParam1`, not on `GetID()`:

```c
// sub_6DBEE0 (0x6DBEE0, 306 bytes)
v2 = a2[4];                       // +0x10, event type
case 0x12345604: v4 = a2[5];      // +0x14, nParam1
    if (v4 >= 0x10080 && v4 <= 0x100FF) this->vtbl[27](this, v4 - 0x10080);
    else if ((v4 & 0xFF0000) == 0x20000) sub_6DBE60(this);
    else if ((v4 & 0xFF0000) == 0x30000) sub_6DBCD0(this, (uint16)v4);
    else sub_6D0C90(a2);          // 0x6D0C90
```
(`a2[3]` = `+0x0C` is only used in its `0x2BABDE1` case, which calls `GetID()`.)

So the two layers use **different id channels**: derived `OnEvent` = `pControl->GetID()`;
base `OnEvent` = `nParam1`. A synthetic click should fill **both** with the same id — that is
free and keeps the fall-through consistent.

---

## 2. `pControl` dereferences, and the stub-control question

### 2.1 `0x65F140`
Exactly **one** read of `[ev+0Ch]` in the whole function (`0x65F21C`), followed by exactly one
indirect call, vtable slot 7:

```
mov  eax, [edi+0Ch]     ; 0x65F21C
test eax, eax
jz   ...
mov  ecx, eax           ; this = pControl
mov  edx, [ecx]         ; vtable
call dword ptr [edx+1Ch]; slot 7 = GetID
```
Nothing else. No field of the control is read, no other method is called.

### 2.2 `0x66FC60` (the real MP lobby) — important difference
```
; event pointer in ECX (loaded from [esp+arg_0] earlier)
0x66FD89  mov  ecx, [ecx+0Ch]   ; pControl — NO null check
0x66FD8C  mov  edx, [ecx]
0x66FD8E  call dword ptr [edx+1Ch] ; GetID, used as the switch expression
```
`pControl` is dereferenced **unconditionally**. Passing NULL crashes here.

A second use exists on the main-menu handler `0x6631A0`: it calls `GetID` twice (`0x663295`,
`0x6632A6`) and, when the id is non-zero, calls `sub_664E00` with the control still in `ECX`
(`0x66329C`). `sub_664E00` is the click-sound player — it reads `ConfigIni [GamePlay]
OnButtonClick` and **never reads `ECX`**, so a stub is harmless there.

### 2.3 `GetID` is vtable slot 7 = `[this+0x34]`
Slot 7 of both the `UIControl` vtable `0x7DF750` and the button vtable `0x7E0170` is
`sub_6066C0`, 4 bytes:

```c
int __thiscall UIControl_GetID(void* this) { return *(int*)((char*)this + 0x34); }
```

### 2.4 Viable stub

Yes — **viable and verified**. Minimum object:

```c
// id at +0x34, vtable pointer at +0, nothing else is read.
#pragma pack(push,1)
typedef struct { void** vtbl; char pad[0x30]; int32_t id; } StubControl; // 0x38 bytes
#pragma pack(pop)

static void* g_stubVtbl[8];          // slots 0..6 unused, never called
g_stubVtbl[7] = (void*)0x6066C0;     // the engine's own UIControl::GetID

StubControl ctl = {0};
ctl.vtbl = g_stubVtbl;
ctl.id   = 0x1003;
```

* Table must have **at least 8 entries**; only index 7 is ever read.
* `0x6066C0` is `mov eax,[ecx+34h]; retn` — calling the game's own getter avoids any
  `__thiscall` thunk of your own. A hand-written `int __thiscall StubGetId(void*)` returning a
  constant works equally well (same convention: `ECX` = object, result in `EAX`, callee pops
  nothing).
* Stub may live on the stack; it only has to outlive the call.
* `0x65F140` tolerates `pControl == NULL` (no action); `0x66FC60` and `0x6631A0` **require**
  non-NULL.

---

## 3. What runs after the handler, and what it assumes about the caller

`0x65F140` does **not** touch the renderer, a HUD pointer, `SetCapture`, `GetCursorPos`,
`GetAsyncKeyState`, or any mouse-position/button-mask global. Full list of memory it reads:

| global | role (evidence) |
|---|---|
| `dword_913E58` | GameSpy session object — `vtbl+8` status, `vtbl+4` pump, `vtbl+16` state, `vtbl+36` login, `vtbl+40` username (`0x65F18F`…`0x65F726`) |
| `dword_903B0C` | app/UI singleton — used by `sub_653720` to look up the `"CVXUIMainMenu"` dialog (`0x653738`) |
| `dword_903B04` | control manager — `vtbl+0x78` "select control" (`0x65F2xx`) |
| `dword_9141C4` | engine singleton — error dialog `sub_6DAA60` (`0x65F5xx`) |
| `dword_8E2934` | locale table |
| `dword_8E50C0` | profiler scope (`Prof_Scope`) |
| `dword_80A3C0` | = `0x2710` = **10000 ms** GameSpy login timeout |

(Feature flags `byte_80E601` / `byte_80E5E6` / `byte_9141D0` are read by the other two dialogs,
not by `0x65F140`; `sub_660120`, which `0x65F140` calls, reads the GameSpy-availability flag.)

The function makes **no Win32 calls at all** (only the SEH handler at `0x7A58D5`), so nothing
about it requires an active render pass or a live device. But it *does* call engine code that
assumes the UI frame:

* `0x1003` branch: up to **10 s busy-wait** pumping GameSpy
  (`while (state==2||3||4) { vtbl[4](); if (engine_tick() - start > dword_80A3C0) … }`,
  `0x65F4xx`; `engine_tick` = `dword_9141C4->vtbl[0x5C]`), then `new 0xD4` + `sub_65AFB0`
  (Online Battle lobby, `menuini/ob_lobby.ini`) + `sub_653720`.
* `0x1002` branch: `new 0x6C` + `sub_65F880` (registration screen) + `sub_653720`.
* `sub_653720` (0x653720) resolves `"CVXUIMainMenu"` through the dialog container at
  `[dword_903B0C+0x6C]`, writes `dword_80A380`, and **posts** a message with
  `sub_69F9F0(manager, 0x35430000, 0)` — the screen change completes later, on the next
  message-pump iteration, not when `OnEvent` returns.

So: no frame/render-pass dependency, but a hard dependency on the UI thread and on the
dialog/manager objects being live.

---

## 4. Threading

**The UI path is entered only from the thread that runs the game loop.** Evidence:

1. Window input is pumped by `sub_6E4B90` (`0x6E4B90`): `PeekMessageA` → `TranslateMessage` →
   `DispatchMessageA`; it is a virtual method of the app object (slots `0x7CF27C`, `0x7E05CC`),
   i.e. called from the frame loop.
2. A real button click does not call `OnEvent` synchronously from the control: the control's
   `vtbl+0x6C` (`sub_6D02B0`, `0x6D02B0`) builds a 16-byte message and hands it to the app's
   queue (`sub_69F9F0`), or `sub_69FA80` for the other entry point. The queue is drained during
   the UI update on the same thread.
3. Neither `0x65F140` nor `0x66FC60` contains any `EnterCriticalSection`/`Interlocked*`
   (the executable imports `EnterCriticalSection` at `0x7AA264` but neither handler reaches
   it). The dialog graph is unsynchronised, single-threaded state.
4. `RK.exe` creates at most three worker threads (the three `CreateThread` call sites live in
   `0x409980`, `0x6A41A0`, `0x6BD400` → start `0x6BDA60`); none of them is a UI entry point.
   *(No path from those start routines back into the dialog vtables was found; the
   single-threaded conclusion for the UI is static-evidence only — **UNVERIFIED** dynamically.)*

**Consequence:** call `OnEvent` only on the game/UI thread. A `DllMain` thread, a network
thread, or a `timeSetEvent`/`SetTimer` callback that runs on another thread will race the
dialog list, the GameSpy session and `operator new` and will eventually crash or corrupt UI
state. There is no mouse state to fabricate — the event carries everything the click handler
reads.

---

## 5. Return value and re-entrancy

* `0x65F140` **always returns 0** (`xor eax,eax` on every exit; the base-handler path returns
  `sub_6DBEE0` → `sub_6D0C90` → 0). `retn 4`.
* `0x66FC60` returns `sub_6DBEE0(a2)` (also 0) after every handled case.
* Re-entrancy: **yes, the screen changes inside the call.**
  * `0x65F140` `0x1003`: blocks up to 10 s on GameSpy, then creates the Online Battle lobby.
  * `0x66FC60` (`0x1005` Cancel): `new 0x1BC` + `sub_6628A0` (main menu) + `sub_653720` +
    `sub_665650` — the lobby is replaced.
  * `0x66FC60` (`0x1002` Join, `0x1003` HostLan): `sub_66FF90` / `sub_6712E0(0,0,0)` — the
    lobby leaves the menu chain.
  * `0x6631A0` `0x1003`: reads `[Editor] LastMap`, calls `sub_59EFC0(map, …, 2)`, which raises
    `"Not a multiplayer map"` / `"Can't create game of invalid type"` and **starts the match**.

After the call the caller must:

* **not** reuse `this` — the dialog may be destroyed by the screen transition;
* **not** touch `ev.pControl` or any control pointer captured before the call;
* **not** assume the new screen exists yet — the switch is posted via `sub_69F9F0` and happens
  on the next pump;
* re-acquire the dialog pointer before any second call.

---

## 6. Exact events

`UIEvent` layout (confirmed by every reader):

```c
struct UIEvent {            // 24 bytes
    uint32_t u00, u04, u08; // never read
    void*    pControl;      // +0x0C  source control (GetID slot 7)
    uint32_t nEventType;    // +0x10  0x12345604 = button click
    uint32_t nParam1;       // +0x14  id; only the base handler 0x6DBEE0 reads it
};
```

### 6.1 MP lobby (`MPMENU.INI`) — the target screen: `0x66FC60`

```
+00  0
+04  0
+08  0
+0C  &stub            -> stub.id = 0x1002 (Join) / 0x1003 (HostLan)
+10  0x12345604
+14  0x1002 / 0x1003
```

```c
StubControl* s = &ctl;                 // ctl.id = 0x1003
UIEvent ev = {0, 0, 0, s, 0x12345604u, 0x1003u};
((int (__thiscall*)(void*, UIEvent*))0x66FC60)(lobby, &ev);
```

Branch map inside `0x66FC60` (VERIFIED):

| id | target | action |
|---|---|---|
| `0x1001` | `sub_6712E0(0,0,1)` | host GameSpy game |
| `0x1002` | `sub_66FF90` | **Join** |
| `0x1003` | `sub_6712E0(0,0,0)` | **HostLan** |
| `0x1004` | `sub_6701B0` | refresh |
| `0x1005` | `new 0x1BC`+`sub_6628A0` | cancel / back to main menu |
| `0x1006` | event type `0x0E` only | list selection |

### 6.2 Main menu `0x6631A0` (same ids, different meaning — do not confuse)

* Precondition `this+0x64 == 0` (`0x6631D1`); otherwise the whole dispatch is skipped.
* `0x1002` → `0x663421`: `byte_80E5E6` check, error
  `"Couldn't open port 40445 or 40447, probably in use by another application."`, join path.
* `0x1003` → `0x663656`: `byte_9141D0 = 1`, loops the `"id1".."idN"` server-list keys through
  `sub_6AE280`, reads `[Editor] LastMap`, calls `sub_59EFC0(map,…,2)` — starts a game.
* Unknown id → `0x664290` → `sub_6DBEE0(this, ev)` (base, uses `nParam1`).

### 6.3 Login `0x65F140` (asked, but **not** Join/HostLan)

`0x1001` → `sub_660220` (back: `new 0x1BC` main-menu dialog);
`0x1002` → `new 0x6C` + `sub_65F880` — the **registration** screen (`menuini/ob_register.ini`);
`0x1003` → GameSpy login + Online Battle lobby. Calling this with `0x1003` logs in; it does
not host a LAN game.

---

## 7. Calling it from a DLL

**Convention.** `__thiscall`: `this` in `ECX`, `UIEvent*` at `[ESP+4]`, callee pops 4 bytes.
C++ declaration:

```cpp
typedef int (__thiscall *OnEventFn)(void* dialog, UIEvent* ev);
```

The IDB contains no relocation segment and the module loads at its preferred base in practice;
still, resolve addresses as `GetModuleHandle(NULL) + (addr - 0x400000)` rather than hard-coding
the VA if you want to survive a rebased image.

**Thread / timing.** Do not call from `DllMain`, and do not call from a thread you created.
Run it on the game thread. The least invasive way is to subclass the game window and handle a
private message that any thread can post:

```cpp
static WNDPROC g_oldWndProc;
static LRESULT CALLBACK WndProc(HWND h, UINT m, WPARAM w, LPARAM l) {
    if (m == WM_APP + 0x51) {          // posted by the mod when it wants the click
        InvokeHostLan();               // runs on the game thread, inside DispatchMessage
        return 0;
    }
    return CallWindowProc(g_oldWndProc, h, m, w, l);
}
```
Install with `SetWindowLongPtrW(hwnd, GWLP_WNDPROC, (LONG_PTR)WndProc)` from a frame hook, and
`PostMessage(hwnd, WM_APP + 0x51, 0, 0)` from anywhere. This lands in the same
`PeekMessageA`/`DispatchMessageA` loop (`sub_6E4B90`) that produces real clicks, so ordering
against normal input is preserved.

Do **not** call it directly from inside a `Render`/`EndScene` hook if that hook runs at a point
where the dialog list is being iterated; and never call it twice without re-checking the
screen, because the first call may destroy the dialog.

**Getting the dialog pointer.** UNVERIFIED accessor: `dword_903B0C + 0x6C` is a container that
`sub_653720` queries by class-name key (`off_80A400` → `"CVXUIMainMenu"`), so it presumably
also holds `CVXUIMultiplayerLobby`. The exact key type/API was not traced. The reliable route
is to capture `this` once — hook the vtable slot at `0x7DA668` (vtable `0x7DA618` + slot 20),
hook `0x66FC60` itself, or hook the constructor `0x66EEC0` — and store it until the screen
closes.

**Checklist before the call**

1. Right thread (game/UI thread).
2. `dialog` is the live `CVXUIMultiplayerLobby` instance, not a stale pointer.
3. Stub `pControl` non-NULL, `vtbl[7]` valid, id at `+0x34`.
4. `nEventType = 0x12345604`.
5. After the call: drop every pointer you had, re-acquire before the next action.

---

## 8. Corrections to existing documents

* `SDK/docs/ui_rendering.md:77` — "Virtual table slot 0 (`vtable[0]`) … points to `OnEvent`
  (VA `0x0065F140`)" is wrong twice: `OnEvent` is **slot 20** (offset `0x50`), and `0x65F140`
  is the **login** screen, not `CMPMenuDialog`.
* `SDK/docs/ui_rendering.md:83-84` — the `GetID()` description is correct for `0x65F140`, but
  the LAN actions listed there belong to `0x66FC60` (MP lobby) / `0x6631A0` (main menu).
* `SDK/docs/ui_rendering.md:95-102` id table is correct **for `0x66FC60`** (verified against the
  switch at `0x66FD89`), not for `0x65F140`.

---

## 9. Evidence index

| claim | address |
|---|---|
| login `OnEvent` prologue / arg / `retn 4` | `0x65F15E`, `0x65F16F`, `0x65F878` |
| login reads type, then control, then type | `0x65F176`, `0x65F184`, `0x65F21C`, `0x65F22E` |
| `GetID` call site (slot 7) | `0x65F227` |
| login dispatch `id-0x1001` | `0x65F23B` |
| login timer 5000 ms | `0x65F1FD` |
| login GameSpy 10 s loop | `0x65F4FA` (`dword_80A3C0 = 0x2710`) |
| base handler, `nParam1` dispatch | `0x6DBEE0` |
| `GetID` implementation (`[ecx+0x34]`) | `0x6066C0` |
| MP lobby vtable / ini loader | `0x7DA618`, `0x66EFE0` |
| MP lobby `OnEvent` switch | `0x66FC60`, `0x66FD89` |
| MP lobby `pControl` deref without null check | `0x66FD89`, `0x66FD8E` |
| main-menu vtable / ini loader | `0x7D9950`, `0x662A80` |
| main-menu `OnEvent` / gate / jump table | `0x6631A0`, `0x6631D1`, `0x6642B4` |
| main-menu unknown id → base handler | `0x664290` |
| login vtable / ini loader | `0x7D90C0`, `0x65EEC0` (`ob_login.ini`) |
| register dialog (login `0x1002`) | `0x7D9028`, `0x65F920` (`ob_register.ini`) |
| Online Battle lobby (login `0x1003`) | `0x7D8BA0`, `0x65B520` (`ob_lobby.ini`) |
| main-menu dialog (login `0x1001`, lobby Cancel) | ctor `0x6628A0`, `0x1BC` bytes |
| control click → queue (`vtbl+0x6C`) | `0x6D02B0`, `0x69F9F0` |
| window message pump | `0x6E4B90` |
| dialog registration + posted screen switch | `0x653720` |
