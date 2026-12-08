# Live UI dialog, control enumeration, and the minimal click recipe

Binary `RK.exe`, image base `0x400000`, addresses are VA. Read-only analysis of
`D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64`; nothing was renamed, patched or saved.

`VERIFIED` = read out of the disassembly/decompiler at the cited address.
`UNVERIFIED` = inferred, or traced through a layer the decompiler models badly.

Companion to `ui-invoke-event.md` (which covers the event handlers themselves and the
threading story). This file answers: *where the live dialog lives, how to reach a control from
it, what the object layouts are, and what a mod may cache.*

---

## 0. Summary

* The live UI root is the global **`dword_903B0C` (`0x903B0C`)** — the front-end frame.
* Every screen registers itself in its constructor as a **direct child** of that frame. Newest
  child is `*(void**)(frame + 0x20)`; siblings are `+0x18`.
* The LAN multiplayer menu is **`CVXUIMultiplayerLobby`**, vtable **`0x7DA618`**, OnEvent
  **`0x66FC60`** (vtable slot 20, offset `0x50`), built from `menuini/mpmenu.ini`.
  It is *not* `0x65F140` — that is the GameSpy **login** screen (see `ui-invoke-event.md` §0).
* Control lookup by id exists: **`0x69F440`** — `FindControlByID(UIDialog*, int id)`,
  virtual slot 8 (offset `0x20`). Direct children only, singly-linked on `+0x18`.
* `GetID()` is **`0x6066C0`**, `mov eax,[ecx+34h]; ret` — vtable slot 7 (`+0x1C`), id at
  **`+0x34`**. The existing doc is **correct** on this point.
* Minimal invocation: resolve `frame -> lobby -> control(0x1003)`, then call
  `0x66FC60(lobby, &event)` with `event = {0,0,0, control, 0x12345604, 0x1003}`.

---

## 1. Where the live dialog is stored

### 1.1 The global

`dword_903B0C` (`0x903B0C`, BSS) holds the **front-end frame** — a `UIDialog`-derived container
that is the root of the menu window tree.

| what | address | instruction |
|---|---|---|
| created | `0x727A70` `App_CreateMenuFrame` | `mov dword_903B0C, eax` at **`0x727ACD`** |
| object allocated | `0x727A86` | `operator new(0x80)` → `sub_6534F0` (`0x6534F0`) |
| torn down | `0x727E38` and `0x727E8E` (in `App_RunFrontEnd`) | `mov dword_903B0C, 0` |

`App_CreateMenuFrame` then loads the frame background with
`vtable+0x84` (= **`0x6DB910`**, "parse INI into this object") and the literal
`"menuini/menuback.ini"` (`0x727AC6`) with the control-class registry `off_80A0A0`.

So the global is **non-NULL only while the front end is up**; it is zero during a match and
before the menu frame is created. A mod must null-check it and re-read it every time.

### 1.2 How a screen gets in

Every screen constructor links itself into that frame. Two verified examples, same pattern:

```
sub_65EDD0 (generic dialog ctor)
0x65EE02  mov edi, dword_903B0C     ; parent
0x65EE0A  mov ecx, esi              ; this
0x65EE0E  call sub_6533F0           ; -> sub_69ED90(this, parent)

sub_66EEC0 (CVXUIMultiplayerLobby ctor)
0x66EEF8  mov edi, dword_903B0C     ; parent
0x66EF00  mov ecx, esi
0x66EF02  call sub_6533F0
```

`sub_6533F0` (`0x6533F0`) forwards to the `UIWindow` base constructor **`0x69ED90`**, which does
the actual list insertion (see §2.1). There is no separate registry lookup needed for the
common case — the dialogs are **children of `dword_903B0C`**, pushed at the head.

Secondary route (left `UNVERIFIED` by the earlier doc, now partly resolved):
`sub_653720` (`0x653720`) reads `[dword_903B0C + 0x6C]` and queries it by class-name key
`off_80A400` (`"CVXUIMainMenu"`). That is a name-keyed container of screens, but the exact key
type/API was not traced and is **not needed** — the child list is simpler and verified.

### 1.3 Which screen owns the LAN menu

| screen | ini | vtable | OnEvent | slot 34 |
|---|---|---|---|---|
| Login (GameSpy) | `menuini/ob_login.ini` | `0x7D90C0` | `0x65F140` | `0x65EEC0` |
| Main menu | `menuini/mainmenu.ini` | `0x7D9950` | `0x6631A0` | — |
| **MP lobby (LAN/HostLan)** | `menuini/mpmenu.ini` | **`0x7DA618`** | **`0x66FC60`** | `0x66EFE0` |

`0x7DA618` slot 20 (offset `0x50`) = `0x66FC60` (VERIFIED at `0x7DA668`), slot 33
(offset `0x84`) = `0x6DB910` (LoadIni), slot 34 = `0x66EFE0` (no-GameSpy variant wrapper).
`0x66EFE0` chooses `menuini/mpmenu.ini` vs `menuini/mpmenuNoGS.ini` on `byte_80E601`
(`0x66EFE0`–`0x66F003`).

`0x7DA618` slot 8 (`0x7DA638`) is `0x69F440`, i.e. the lobby itself answers
`FindControlByID`, which is what makes §2.2 usable on it directly.

---

## 2. `UIDialog` / `UIWindow` layout and child enumeration

### 2.1 Container offsets

The header is set by `UIWindow` ctor **`0x69ED90`** and is shared by the frame, every dialog and
every control.

| offset | type | meaning |
|---|---|---|
| `+0x00` | `void*` | vtable |
| `+0x04` | `void*` | RTTI / second-base helper |
| `+0x08` | `void*` | UI manager (owns the event queue at manager`+0x34`) |
| `+0x0C` | `void*` | **parent** window/dialog |
| `+0x10` | `dword` | copy of ctor arg `a2[0]` |
| `+0x14` | `dword` | copy of ctor arg `a2[1]` |
| `+0x18` | `void*` | **next sibling** |
| `+0x1C` | `void*` | **prev sibling** |
| `+0x20` | `void*` | **first child** |
| `+0x24` | `void*` | **last child** |
| `+0x28` | `dword` | flags (`a7` of the ctor) |

Insertion is **push-front**, verified in `0x69ED90`:

```
v8 = this->parent;                      // a6[3]
a6[6] = v8[8];                          // new->next   = parent->firstChild
a6[7] = 0;                              // new->prev   = 0
if (old_head) old_head->prev = new;     // *(v10+28) = a6
else          parent->lastChild = new;  // v8[9] = a6
parent->firstChild = new;               // v8[8] = a6
```

There is **no `count` field**. Enumerate by walking `+0x20` then `+0x18`; the walk goes
**newest → oldest**.

The message router `0x6D0350` (`UIWindow::OnEvent` base) iterates exactly this way —
`i = *(this+8 DWORDS)` = `+0x20`, then `i = i[6]` = `+0x18` — and calls slot 20 on each child
(`0x6D04C0`–`0x6D04D4`). That is independent confirmation of both offsets.

### 2.2 Lookup by id — yes, it exists

```c
// 0x69F440, 0x30 bytes, __thiscall
UIControl* FindControlByID(UIWindow* this /*ECX*/, int id /*[esp+4]*/);
```

```c
v2 = *(void**)((char*)this + 0x20);          // first child
while (v2 && (*(int(**)(void*))(*(void**)v2 + 0x1C))(v2) != id)   // slot 7 = GetID
    v2 = *(void**)((char*)v2 + 0x18);        // next sibling
return v2;
```

* Returns the control or `NULL`.
* **Direct children only** — no recursion. The MP lobby's buttons are direct children, so one
  call is enough. For a nested id, recurse on `+0x20` yourself.
* Virtual: slot 8, offset **`0x20`** of the dialog vtable (present on `0x7D90C0`, `0x7DA618`,
  `0x7D9950`, `0x7DF620` …). So `call [*(void**)lobby + 0x20]` is the ABI-stable form.

Related helper: **`0x6D0EE0`** = vtable slot 31 (offset `0x7C`) =
`GetControl(id, classDesc)` — it calls slot 8 and then performs a second-base adjustment plus a
class-descriptor query. Use `0x69F440` unless you deliberately want the interface cast
(`off_80DA58` = `"CUIButton"`, `off_80DA58` at `0x80DA58`).

---

## 3. `UIControl` layout

Same `UIWindow` header as §2.1, then (set by `sub_6D0150` = `UIControl` base ctor `0x6D0150`):

| offset | type | meaning | evidence |
|---|---|---|---|
| `+0x00` | `void*` | vtable (`CUIButton` = `0x7DF620`, generic control = `0x7DF750`) | `0x6CEA53`, `0x6D01xx` |
| `+0x08` | `void*` | UI manager | `0x69ED90` |
| `+0x0C` | `void*` | **parent** (the dialog that owns it) | `0x69ED90` |
| `+0x18` | `void*` | next sibling | `0x69ED90` |
| `+0x1C` | `void*` | prev sibling | `0x69ED90` |
| `+0x20` | `void*` | first child | `0x69ED90` |
| `+0x34` | `int32` | **control ID** | `0x6D0150` (`*(a2+52)=a4`), `0x6D6870` parses INI key `"Id"` into `v9+52` |
| `+0x38` | `int32` | TargetId | `0x6D0150` (`+56`), INI key `"TargetId"` |
| `+0x3C` | `int32` | UserData | `0x6D0150` (`+60`), INI key `"UserData"` |
| `+0x78` | `int32` | mouse-down latch used by `UIButton::OnEvent` | `0x6CEC70` |
| `+0x5C` | `int16` | button style (== 3 for normal push button) | `0x6CEC70` |

### 3.1 `GetID()` — confirmed

```
0x6066C0:  8B 41 34    mov eax, [ecx+34h]
0x6066C3:  C3          ret
```

It is **vtable slot 7 (offset `0x1C`)** on the control vtables (`0x7DF620+0x1C = 0x7DF63C`,
`0x7DF750+0x1C = 0x7DF76C`, both `0x6066C0`). It returns `int32` at `+0x34`.

Note the *screen* vtables have a different slot 7 (`0x4E9A70` on `0x7DA618`) — that is the
window's own getter, not the control id. Slot 7 only means "GetID" on `UIControl`-derived
objects.

### 3.2 What the event path depends on

`0x66FC60` reads only `ev+0x0C` (control), dereferences `*(void**)pControl` for the vtable,
calls slot 7, then `ev+0x10` (type). It reads **no other field of the control**. So a stack
stub with `vtbl[7] = 0x6066C0` and `id` at `+0x34` is sufficient (see `ui-invoke-event.md`
§2.4) — but a real control from §2.2 is safer and gives the right `+0x38`/`+0x34` for the
`Notify` variant in §5.2.

---

## 4. Lifecycle — may a mod cache a control pointer?

**No, not across a screen change.**

* Screens are heap objects re-created on every transition. `CVXUIMultiplayerLobby` ctor
  `0x66EEC0` is invoked from `new` sites at `0x66417F`, `0x666A4C`, `0x668A4D`, `0x66A4F2`,
  `0x66BB57` and `0x727BC1` — i.e. each time the lobby is entered.
* Each construction re-parses the INI (slot 33 = `0x6DB910`) and rebuilds every child control,
  then pushes the screen onto the frame's child list (`0x66EF02`).
* `FindControlByID` re-walks the live list on every call; there is **no handle, no generation
  counter, no validity flag** anywhere in the path. `0x66FC60` calls `GetID()` on whatever
  pointer it is given, with no null check (`0x66FD89` dereferences `[ev+0x0C]` unconditionally).
* The click handler itself may destroy the screen (`0x1003` → `sub_6712E0(0,0,0)`; `0x1005` →
  new main menu), so even a pointer resolved immediately before the call must be dropped after.

Practical rule:

* **Re-resolve `dword_903B0C → screen → control` on every invocation.** It is three pointer
  chases; the cost is irrelevant next to a UI transition.
* Caching is only safe within one UI-thread callback where no pump iteration happens in
  between.
* Whether the old screen is *destroyed* or merely unlinked on transition was **not** traced to a
  free() call — `UNVERIFIED`. The stale-pointer rule holds either way.

---

## 5. Minimal safe recipe

### 5.1 Direct `OnEvent` (what the task asks for)

Runs the handler synchronously on the calling thread. Verified handler contract:
`__thiscall`, `ECX` = screen, one stack arg = `UIEvent*`, `retn 4`.

```c
#define FRAME_GLOBAL 0x903B0C
#define VTBL_MP_LOBBY 0x7DA618u
#define FN_FIND_CTRL  0x69F440u
#define FN_LOBBY_ONEVENT 0x66FC60u

struct UIEvent { uint32_t u00, u04, u08; void* pControl; uint32_t nType; uint32_t nParam1; };

void InvokeHostLan(void)
{
    void* frame = *(void**)FRAME_GLOBAL;          // NULL outside the front end
    if (!frame) return;

    // newest first: frame->firstChild(+0x20), then ->next(+0x18)
    void* lobby = nullptr;
    for (void* c = *(void**)((char*)frame + 0x20); c; c = *(void**)((char*)c + 0x18))
        if (*(void**)c == (void*)VTBL_MP_LOBBY) { lobby = c; break; }
    if (!lobby) return;

    typedef void* (__thiscall *FindFn)(void*, int);
    void* ctrl = ((FindFn)FN_FIND_CTRL)(lobby, 0x1003);   // HostLan
    if (!ctrl) return;

    UIEvent ev = { 0, 0, 0, ctrl, 0x12345604u, 0x1003u };
    ((int (__thiscall *)(void*, UIEvent*))FN_LOBBY_ONEVENT)(lobby, &ev);
}
```

Field notes (VERIFIED against `0x66FC60`):

| field | value | note |
|---|---|---|
| `u00`,`u04`,`u08` | `0` | never read by `0x66FC60`; the engine's own queue message uses `+0x04` as "target" but a direct call never touches it |
| `pControl` | real control or stub | **must be non-NULL** — `0x66FD89` dereferences it |
| `nType` | `0x12345604` | button click |
| `nParam1` | `0x1003` | not read by `0x66FC60`; `.+0x14` *is* read by the base handler `0x6DBEE0` on unhandled ids, so set it to the same id |

Must be non-zero: `dword_903B0C`, the lobby, `pControl`, `nType`. Nothing else.

The 24-byte `UIEvent` is correct for a **direct** call. The engine's internal queue message is
`0x28` bytes (`sub_69F9F0`, `0x69F9F0`: 10 dwords, `+0x1C` tick, `+0x20` tick+delay, `+0x24`
sequence) — the handler-visible prefix is the same `0x18` bytes.

### 5.2 Alternative: the engine's own button path (queued, no null-deref risk)

`CUIButton::OnEvent` (`0x6CEC70`) turns a real click into exactly:

```c
btn->Notify(btn, *(int*)(btn+0x38) /*TargetId*/, 0x12345604, *(int*)(btn+0x34) /*ID*/, *(int16*)(btn+0x5C), 0);
```

`UIControl::Notify` = **`0x6D02B0`**, **vtable slot 27 (offset `0x6C`)**:

```c
typedef int (__thiscall *NotifyFn)(void*, int targetId, int type, int param, int a5, int a6);
void* v = *(void**)ctrl;
((NotifyFn)((void**)v)[27])(ctrl, *(int*)((char*)ctrl + 0x38), 0x12345604, *(int*)((char*)ctrl + 0x34), 0, 0);
```

This posts into the UI queue (`sub_69F9F0`) and the click is delivered on the next pump
iteration. It is byte-for-byte the engine's own path and does not require the caller to know
any handler address, so it survives a handler being overridden.

`Notify` is gated by `byte_913E48` (`0x6D02B0` prologue): if that flag is set (transient
modal/busy state — set/cleared around blocking UI loops at `0x45C989`, `0x45D219`, `0x47BB50`,
`0x48A87E`, `0x495B1B`, `0x686554`, `0x687CDB`, …) the event is dropped. In the normal menu it
is 0.

### 5.3 Preconditions / hazards

1. **Game/UI thread only** (see `ui-invoke-event.md` §4).
2. `dword_903B0C` is null outside the front end.
3. `0x1003` on the lobby leaves the menu chain — after the call, discard `frame`, `lobby` and
   `ctrl`; the screen may already be gone by the time the next pump runs.
4. Do not call `0x65F140`/`0x66FC60` from inside a Render hook while the dialog list is being
   iterated.

---

## 6. Corrections to `SDK/docs/ui_rendering.md`

1. **§3.3 "vtable[0] points to OnEvent"** — wrong. `OnEvent` is vtable **slot 20, offset
   `0x50`** (`0x7D90C0+0x50 = 0x7D9110` → `0x65F140`; `0x7DA618+0x50 = 0x7DA668` → `0x66FC60`).
   Independent confirmation: the router `0x6D0350` calls `[vtbl+0x50]` on each child.
2. **`0x65F140` is the GameSpy *login* screen**, not the MP menu. The MP menu handler is
   `0x66FC60` (`CVXUIMultiplayerLobby`). The id table in §4.1 is right for `0x66FC60`.
3. **`UIEvent` is not 24 bytes internally**; the queued message is `0x28` bytes. The first 24
   are what handlers read, so a mod-built 24-byte struct is fine for a direct call.
4. **`GetID()` = slot 7 / `+0x1C`, id at `+0x34`** — this part of the doc is **correct and
   verified** (`0x6066C0`).
5. `0x006642B4` jump table belongs to the **main-menu** handler `0x6631A0` (vtable `0x7D9950`),
   not to `0x65F140`.

---

## 7. Evidence index

| claim | address |
|---|---|
| frame global store / clear | `0x727ACD`, `0x727E38`, `0x727E8E` |
| `App_CreateMenuFrame`, `operator new(0x80)` | `0x727A70`, `0x727A86` |
| generic dialog ctor reads frame as parent | `0x65EE02`, `0x65EE0E` |
| MP lobby ctor reads frame as parent | `0x66EEF8`, `0x66EF02` |
| `UIWindow` base ctor / list insertion | `0x69ED90` |
| child-list iteration in router | `0x6D04B7`, `0x6D04CC`, `0x6D04CF` |
| `FindControlByID` (+8 / `+0x18` walk) | `0x69F440` |
| `GetControl(id, classDesc)` = slot 31 | `0x6D0EE0` |
| `GetID` = `[ecx+0x34]` | `0x6066C0` |
| id / TargetId / UserData fields | `0x6D0150` (`+0x34`,`+0x38`,`+0x3C`), `0x6D6870` |
| `UIControl::Notify` = slot 27 | `0x6D02B0`, `0x7DF68C`, `0x7DF7BC` |
| button click -> Notify | `0x6CEC70` |
| MP lobby vtable / OnEvent / LoadIni | `0x7DA618`, `0x7DA668` = `0x66FC60`, `0x7DA69C` = `0x6DB910` |
| MP lobby ini selection | `0x66EFE0` |
| lobby `new` sites | `0x66417F`, `0x666A4C`, `0x668A4D`, `0x66A4F2`, `0x66BB57`, `0x727BC1` |
| queued message layout | `0x69F9F0` |
