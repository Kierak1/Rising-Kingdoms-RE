# Desync Teardown Path — NET-06

**Subject:** exactly what Rising Kingdoms does after `byte_8F35C9` is raised, i.e. what happens after a
lockstep hash mismatch is reported.
**Binary:** `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe`, image base `0x400000`.
**Method:** IDA 9.4 headless, Hex-Rays + disassembly. Read-only, nothing renamed, nothing patched.

---

## 0. TL;DR

A desync is **local only**. `LogDesync_WriteNetworkDesync` (`0x408270`) writes a log file, appends one line to
the in-game network console, shows a **blocking Win32 `MessageBoxA` captioned "DESYNC"**, and sets
`byte_8F35C9`. It sends **no packet** — there is no "you desynced" notification on the wire.

The flag is consumed by the screen-run loop `sub_7281C0` at `0x728E6B`. When set, the loop **does not**
special-case a desync: it clears the flag (`0x72916A`), calls `sub_726EC0` (`0x728EF1`) — *the same*
`App_CloseCurrentScreen` helper used by "quit to menu", "load game" and "change map" — and returns to the
app loop. `sub_726EC0` calls the current screen's `vtable+0x74` (shutdown), `vtable+0x6C`, then the
scalar-deleting destructor `vtable+0x40(1)`, nulls `dword_8F3730` and calls `sub_726DA0(1)`.

For a network match the screen object is a `CVXGameMultiplayer` (`0x6518` bytes, ctor `sub_539240`), whose
`vtable+0x74` = `sub_539D20` **frees the network session object `dword_8F35CC` (0x3F4 bytes)** and nulls it.
The app loop (`0x729990`) then re-enters the front-end with the *same* game-settings object
(`dword_914790`, still `TVXGameMultiSettings`), builds a menu frame (`sub_727A70`, `menuini/menuback.ini`)
and dispatches the multiplayer lobby dialog (`CVXUIMultiplayerLobby`, via `off_80A61C → sub_66F280`).
**That is the "back to lobby".**

No confirmation dialog, no "return to lobby" function with a lobby-specific name: the desync reuses the
generic screen-close path and lets the app state machine rebuild the lobby.

---

## 1. Every reference to `byte_8F35C9` (re-verified)

| address | function | instruction | meaning |
|---|---|---|---|
| `0x4081AF` | `sub_407D70` (`Network_ProcessPacket`) | `mov byte_8F35C9, 1` | **raise**: received `packetType == 3` ("peer left game") |
| `0x40846C` | `sub_408270` (`LogDesync_WriteNetworkDesync`) | `mov byte_8F35C9, 1` | **raise**: local hash != peer hash |
| `0x508540` | `sub_5082B0` (`CVXGameScreen_ctor`) | `mov byte_8F35C9, 0` | **clear** when a game screen is constructed |
| `0x50CE08` | `sub_50CD70` (`CVXGameScreen_StartMatch`) | `mov byte_8F35C9, 0` | **clear** when the map/player slots are initialised |
| `0x728E6B` | `sub_7281C0` | `cmp byte_8F35C9, bl` | **consume** (test) |
| `0x72916A` | `sub_7281C0` | `mov byte_8F35C9, bl` (`bl == 0`) | **consume** (clear, then tear down) |

There are exactly **two raisers** and **one consumer**:
* local hash mismatch (`sub_408270`, called from a single site `0x407D60` in `Net_AdvanceSimulationTick`);
* remote "player has left the game" packet, type 3 (`0x4081AF`), which first calls `sub_406F30` to relay the
  quit to the remaining peers.

Both funnel into the identical teardown. Nothing else in the binary reads the flag.

---

## 2. The consumer — `sub_7281C0` at `0x728E6B`

`sub_7281C0` (`0x7281C0`–`0x7291F8`, 4152 bytes) is the **current screen's run loop**. It is called from
exactly one place, the application loop `0x729990` at `0x729C06`, and it loops `while(1)`, driving the screen
object `dword_8F3730` through `vtable+0x78` (`0x728EB9`) each iteration. It only returns when the screen
reports a "next state" string, or when it is torn down.

```
00728E6B  38 1D C9 35 8F 00        cmp     byte_8F35C9, bl        ; bl == 0 everywhere in this function
00728E71  0F 85 F3 02 00 00        jnz     loc_72916A
...
0072916A  88 1D C9 35 8F 00        mov     byte_8F35C9, bl        ; clear the flag
00729170  E9 6C FD FF FF           jmp     loc_728EE1
...
00728EE1  A1 C0 50 8E 00           mov     eax, dword_8E50C0
00728EE6  50                       push    eax
00728EE7  B9 ...                   mov     ecx, offset aWait      ; "wait"
00728EEC  E8 ...                   call    sub_64A700             ; profiler scope enter
00728EF1  E8 CA DF FF FF           call    sub_726EC0             ; <-- App_CloseCurrentScreen
00728EF6  A1 C0 50 8E 00           mov     eax, dword_8E50C0
00728EFC  50                       push    eax
00728EFD  B9 ...                   mov     ecx, offset aDefault   ; "default"
00728F02  8B F0                    mov     esi, eax
00728F04  E8 ...                   call    sub_64A700             ; profiler scope leave
00728F09  8B C6                    mov     eax, esi
00728F0B  ...                      ; epilogue -> retn
```

**So the answer to "what does the loop do":** it *abandons the match and returns to the caller*
(`labelled LABEL_151`), after calling `sub_726EC0` to destroy the current screen object. It does **not**
post a UI event, does **not** loop again, and does **not** call any lobby-specific routine.

`sub_726EC0` is *not* desync specific — it is the generic "close the current screen" path, shared with:

* `sub_727160` (`0x727341`) — leave a standalone game back to the menu (`byte_9141D0 = 0`);
* `sub_727500` (`0x727501`) — (re)enter a standalone game (`byte_9141D0 = 1`);
* `sub_7276C0` (`0x727967`) — change map / restart after a map change;
* `sub_7281C0` — save-game (`0x72822F`), save-scenario (`0x7283E1`), load-game (`0x72897E`), desync/quit
  (`0x728EF1`).

### 2.1 `sub_726EC0` (`App_CloseCurrentScreen`)

```c
int sub_726EC0()
{
  if ( dword_903B50 != 0 )
    (**(void (__thiscall ***)(int,int))dword_903B50)(dword_903B50, 1);   // stop the app timer/sound object
  if ( dword_8F3730 == 0 )
    goto LABEL_8;
  if ( (*(vtable+0x74))(dword_8F3730) != 0 ) return r;   // 116: Shutdown
  if ( (*(vtable+0x6C))(dword_8F3730) != 0 ) return r;   // 108: Unload/Reset
  (*(vtable+0x40))(dword_8F3730, 1);                     //  64: scalar deleting destructor
  dword_8F3730 = 0;
LABEL_8:
  sub_726DA0(1);                                          // restore camera / 2D world view
  return 0;
}
```

`dword_8F3730` is the **current screen object**. `sub_726F20` (`App_CreateScreenFromSettings`) decides which
class to build from `dword_914790` (`g_Settings`):

| settings class (`vtable+4` name check) | allocation | constructor | object |
|---|---|---|---|
| `TVXGameMultiSettings` (`off_809554` = `0x7CD654`) | `0x6518` | `sub_539240` | `CVXGameMultiplayer` |
| `TVXGameSingleSettings` (`off_809550` = `0x7CD66C`) | `0x650C` | `sub_50DBB0` | `CVXGameSingle` |
| `TVXGameAdvSettings` (`off_80954C` = `0x7CD684`) | `0x653C` | `sub_4C51A0` | `CVXGameAdv` |
| `byte_9141D0 != 0` (standalone/direct launch) | `0x7120` | `sub_484470` | `CVXBasicGame` |

Class identity of the `0x6518` object is confirmed twice: `sub_539240` is reached only from the
`TVXGameMultiSettings` branch at `0x726FE6`, and `sub_507760` ("more than one human player") identifies the
live screen with `(vtable+4)(dword_8F3730, off_809490)` where `off_809490 -> "CVXGameMultiplayer"`
(`0x7C8534`).

For the multiplayer screen the embedded screen sub-object lives at `obj+0x14`; `dword_8F3730 = obj + 0x14`
computed in `sub_726F20` from the vbtable field at `0x726F5A`/`0x72705A` (`dword_8F3730 = obj + *(*(DWORD*)obj+4)`,
and `unk_7C841C[1] == 0x14`). Its vtable is `off_7C8428`.

`off_7C8428` slots used by the teardown:

| slot | target | role |
|---|---|---|
| `+0x40` (64) | `sub_539C90` | scalar deleting destructor |
| `+0x68` (104) | `sub_539CF0` | — |
| `+0x6C` (108) | `sub_539D00` | unload/reset slot (called second) |
| `+0x70` (112) | `sub_539D10` → `jmp sub_539380` | **StartGame** |
| `+0x74` (116) | `sub_539D20` | **Shutdown — frees the NetSession** |
| `+0x78` (120) | `sub_539D30` → `jmp sub_5396B0` | **per-frame Update (pumps the network)** |

For the standalone `CVXBasicGame` (`off_7BEAB0`) the same slots are
`+0x40 = sub_484560` (dtor), `+0x68 = sub_484620`, `+0x6C = sub_484650`, `+0x74 = sub_485210`,
`+0x78 = sub_4852C0`.

---

## 3. Call chain, hash mismatch → lobby

```
Net_AdvanceSimulationTick  sub_407500            local hash != peer hash for a finished tick
  └─ 0x407D60  call sub_408270(tick, localHash, peerHash)
       ├─ writes  logs/<player>/desync.txt   "[DESYNC]\nTick=..Hash=..ComparedTo=.."
       ├─ appends "\r\n " + "Desync detected."  to the net console (dword_903B90)
       ├─ sub_50A610(dword_8F3730, file)      appends "[GAMETIME] gamespeed/gametime/paused"
       ├─ sub_729EF0(0, path)                 copies the log to the DEBUG dump folder (file I/O only)
       ├─ sub_60C2C0  -> Locale_TranslateString("The game instances have become inconsistent.")
       ├─ 0x408459  sub_6CB650(caption="DESYNC", text, 0)  -> MessageBoxA(NULL, text, "DESYNC", MB_OK|MB_TOPMOST)
       └─ 0x40846C  byte_8F35C9 = 1                                  ** raise **
            │
            │  (main thread returns; the modal box has already been dismissed)
            ▼
App_RunCurrentScreen  sub_7281C0   next iteration
  ├─ 0x728E6B  cmp byte_8F35C9, 0
  ├─ 0x728E71  jnz 0x72916A
  ├─ 0x72916A  byte_8F35C9 = 0                                        ** clear **
  ├─ 0x72916F  jmp 0x728EE1  (LABEL_151)
  ├─ 0x728EE1  Prof_Scope("wait")
  ├─ 0x728EF1  call sub_726EC0                        App_CloseCurrentScreen
  │     ├─ (*(dword_903B50+0))(dword_903B50, 1)
  │     ├─ (vtable+0x74)(dword_8F3730)  = sub_539D20  CVXGameMultiplayer_Shutdown
  │     │      ├─ sub_406BA0(dword_8F35CC); free(dword_8F35CC); dword_8F35CC = 0   <-- NetSession (0x3F4) destroyed
  │     │      ├─ frees dword_903B4C, dword_903B7C (MP UI extras)
  │     │      └─ returns sub_50A580(...) == 0
  │     ├─ (vtable+0x6C)(dword_8F3730)  = sub_539D00  unload/reset
  │     ├─ (vtable+0x40)(dword_8F3730, 1) = sub_539C90  destructor + free
  │     ├─ dword_8F3730 = 0
  │     └─ sub_726DA0(1)                              restore camera / 2D view
  └─ returns 0 to the app loop
       │
       ▼
App_Run  sub_729990  (0x729990, the WinMain-level loop)
  ├─ 0x729B61  byte_9141D0 = 0                        force front-end/shell mode
  ├─ 0x729B73  sub_727B60(&dword_914790)              run the front-end
  │     ├─ sub_727A70  -> new(0x80) + sub_6534F0(frame, &g_Settings, 1)
  │     │                loads "menuini/menuback.ini"
  │     └─ modal loop until dword_903B0C->112 != -1; dispatch on dialog class,
  │         e.g. off_80A61C -> "CVXUIMultiplayerLobby" -> sub_66F280
  ├─ (returns dialog id; 0 => quit application)
  └─ only then 0x729C06 sub_7281C0() again, with a screen rebuilt by sub_726F20
                                          (0x726FE6 -> new CVXGameMultiplayer for the same settings)
```

Note the ordering: `byte_9141D0` is forced to `0` at the top of every app-loop iteration
(`0x729B61`), so the loop always returns to the *front-end* after a screen ends. `dword_914790`
(`g_Settings`) is **not** cleared on this path — it is only released in the application-exit branch
(`0x729C2B` area) — which is what makes the front-end re-open the multiplayer lobby rather than the
main menu.

*Confidence on the final UI: high for "front-end frame built from the surviving `TVXGameMultiSettings`"
(verified code); medium for "the dialog shown is the multiplayer lobby dialog" (verified dispatch table,
not verified by running the game) → see §11.*

---

## 4. Q2 — what receives `"The game instances have become inconsistent."`

`sub_60C2C0` is **not** a UI element. It is the **localisation/`[[id]]` string resolver**
(`Locale_TranslateString`):

* it searches the source string for `"[[` and `"]]"` (`sub_422960(&a3,"[[",2)` / `"]]"`), takes the numeric
  id between them, and looks the text up in the current language table; if no table is loaded it copies the
  source string unchanged;
* it is called from roughly 300 sites, always immediately around a UI caption;
* the object behind it (`dword_8E2934`) is the text manager created once at start-up
  (`sub_600F20` at `0x601038: push offset dword_8E2934; call sub_600E80`) and destroyed at shutdown
  (`sub_7257E0`).

The actual sink is `0x408459`:

```
0040843A  mov  ecx, dword_8E2934     ; text manager
00408440  push ecx
00408441  lea  edi, [esp+498h+var_464]   ; destination std::string (translated)
00408445  call sub_60C2C0
0040844E  mov  edi, [esp+478h+var_460]   ; translated text (SSO-aware)
00408458  push ebx                        ; uType = 0
00408459  mov  ecx, offset aDesync        ; "DESYNC"  (caption)
0040845E  call sub_6CB650                 ; MessageBoxA(NULL, text, "DESYNC", 0x2000)
```

`sub_6CB650` is a `MessageBoxA`/`MessageBoxW` wrapper (`GetVersionExA`, `MultiByteToWideChar` with CP 0xFDE9,
`MessageBoxW` on NT platforms, else `MessageBoxA`), and ORs `0x2000` (`MB_TOPMOST`) into the type.

**Answer: a modal, blocking, top-most system message box** — caption `DESYNC`, body
"The game instances have become inconsistent.", single OK button, no owner window (`hWnd = NULL`).
It is not a chat line, not an event-queue entry, and not the game's own dialog system.

Two secondary sinks exist on the same path:
* `sub_404060("\r\n ")` + `sub_404090("Desync detected.")` (`0x40840B`) — a line in the in-game **network
  console**, the 0x40A8-byte ring-buffer object `dword_903B90` (`sub_403F50` ctor, 132-byte text ring at
  `+0x4008`, "enabled" byte at `+0x40A3` = 16547). This is the *only* sink that is skipped when the console is
  disabled.
* `sub_50A610` writes a `[GAMETIME]` block into the same `desync.txt` handle before it is closed.

Because `MessageBox` runs on the main thread, the simulation is frozen while it is up. The dedicated
receive thread (`Net_RecvLoop`, `0x70E550`) is unaffected and can keep filling the RUDP queues.

---

## 5. Q3 — is the teardown broadcast? **No.**

* `sub_408270`'s complete body is: file open → `sprintf` → write → `vtable+0x90` dump → close →
  `sub_729EF0` (copy to debug folder) → console line → `Locale` → `MessageBox` → `byte_8F35C9 = 1`.
  There is **no call to `sub_404CA0` (`Net_QueuePacket`), `sub_407130` (`Net_BroadcastQueuePacket`),
  `sub_406F30`, `sendto`, or any `ws2_32` import** anywhere on this path.
* `Net_AdvanceSimulationTick` (`sub_407500`) calls `sub_408270` at `0x407D60` and immediately `return 0`
  (`0x408270` is its only call site in the binary).
* Therefore **each client tears down independently**. Both sides of a divergence compute the same
  disagreement (the hash exchange is symmetric), so in practice both peers log and both tear down at
  roughly the same tick — but neither tells the other.

There *is* a broadcast for a different event, and it must not be confused with desync:

* `packetType == 5` — `sub_407D70` at `0x40809E` (`cmp eax, 5`): prints
  `"------ Attempt to split the network ------"`, and either declares the split (`sub_4084C0`, which drops
  the player from the peer bitmask, sets `byte_8F35C8 = 1`, and calls `sub_407D70(...,3,...)`) or
  re-broadcasts the split notice with `sub_407130` and bumps the retry counter at `NetSession+0x39C` (924).
  This is the *timeout / silent-peer* detector, not the hash check.
* It is fed by a timer callback `sub_4081D0`: when the timer payload matches (`*(a2+16) == 421703126`,
  `*(a2+20) == 2`) it calls `sub_407D70(dword_8F35CC, ..., 5, -1, -1, -1)` — i.e. it injects a synthetic
  type-5 packet.
* `packetType == 3` — a *remote* peer telling us it left: `sub_406F30` relays the quit to the others via
  `sub_404CA0`, then `0x4081AF` raises `byte_8F35C9`, i.e. **the receiving side tears itself down exactly the
  same way**. This is the only network-driven route into this teardown.

Consequence for a "keep the match alive" mod: after the desyncing client silently destroys its
`NetSession`, the peers do *not* get a leave packet. They will hit either their own hash mismatch (same
tick) or, if the simulation stalls waiting for commands, the type-5 timeout path: `0x4080B7`–`0x4080D6`
compares `now - *(session+0x3A0)` against `dword_8091C8` = **90 000 ms** when `*(session+0x54) <= 5`
players, and `dword_8091CC` = **30 000 ms** when there are more than 5.

---

## 6. Q4 — the objects destroyed / reset

### 6.1 `dword_8F35CC` — the network session (this is `a1` in `sub_407500`/`sub_407D70`)

Allocated in `CVXGameMultiplayer::StartGame` (`sub_539380`) at `0x539433`:
`operator new(0x3F4)` → `sub_406230(...)` → `dword_8F35CC`, and freed in `sub_539D20` at `0x539680`
(`sub_406BA0(dword_8F35CC); free(...); dword_8F35CC = 0`).

**Correction to the task brief:** this object is **0x3F4 bytes**, not 0x40A8. The 0x40A8 allocation the
brief refers to is the network-console object `dword_903B90` (`sub_403F50`), which is *allocated lazily by
the net session constructor* (`sub_406230` at `0x406370`) and never freed by the teardown — it is a global
that lives for the whole process.

Fields observed on the NetSession (offsets used by `sub_407D70` / `sub_407500`):

| offset | contents |
|---|---|
| `+0x00` | vtable |
| `+0x20` | "all players' commands present for this tick" flag (`*(a1+32) == 1`) |
| `+0x24` | command queue object (`*(a1+36)`, the list walked at `sub_407500` LABEL_73) |
| `+0x50` | peer table pointer (`*(a1+80)`; `+0x108` inside it = active-player bitmask) |
| `+0x7C` | local state hash of the finished tick (`*(a1+124)`, 2nd argument of `sub_408270`) |
| `+0x9C` | start of the 8×3 retransmit ring (`a1+156`, 32 bytes per slot) |
| `+0x39C` (924) | split-notification retry counter |
| `+0x3A0` (928) | timestamp of the last split notification |
| `+0x3E4` (996) | "session is dead" flag, tested first in `sub_407D70` (`0x407D76`) |

### 6.2 The screen object `dword_8F3730`

Destroyed by `sub_726EC0` as described in §2.1 (`vtable+0x74`, `+0x6C`, `+0x40(1)`, `dword_8F3730 = 0`).
For a network match this is the `CVXGameMultiplayer` object (`0x6518`), which embeds a `CVXGameScreen`
base at `+0x14` holding the 16 player slots (`+0x4C0`, 16 × `0x5FC`) and the peer/session references.

### 6.3 Is there a "return to lobby" function?

**No dedicated one.** The return is emergent: `sub_726EC0` returns 0, `sub_7281C0` returns 0, and
`sub_729990`'s loop re-runs the front-end (`sub_727B60`) with the surviving `dword_914790` settings.
The closest thing to a named "go to lobby" is `sub_727A70` (`App_CreateMenuFrame`), which builds the
front-end frame from `&dword_914790` and loads `menuini/menuback.ini`; the lobby dialog itself is
`CVXUIMultiplayerLobby` (class-name pointer `0x80A61C` → string `0x7DA8F4`), dispatched from
`sub_727B60` into `sub_66F280`.

---

## 7. Q5 — what resets the flag and the session so a new match can start

| state | who resets it | when |
|---|---|---|
| `byte_8F35C9` | `0x72916A` (`sub_7281C0`) | first thing the teardown does |
| `byte_8F35C9` | `0x508540` (`CVXGameScreen_ctor`) | any new screen object |
| `byte_8F35C9` | `0x50CE08` (`CVXGameScreen_StartMatch`) | every map start / restart |
| `dword_8F35CC` (NetSession) | `sub_539D20` (`0x539680`) | on screen close — freed and nulled |
| `dword_8F3730` (screen) | `sub_726EC0` (`0x726F03`) | on screen close — nulled |
| `byte_8F35C8` | **nobody** | sticky, see §9 |
| `dword_8F3704` ("data/commands") | `sub_5081D0` | *not* on this path |
| `dword_914790` (settings) | `0x729C2B` app-exit branch only | survives the desync by design |
| RUDP queues, retransmit ring, peer bitmask | implicit | they live inside `dword_8F35CC` and die with it |

Because the NetSession is destroyed and rebuilt from `dword_914790`, a **new match starts clean** as far as
the network layer is concerned: no stale peer table, no stale retransmit ring, no stale tick counters.
The only thing carried over is the *game settings* (map, players, options), which is exactly what puts the
player back in the same lobby configuration.

---

## 8. Q6 — where a mod should hook

### 8.1 Recommended: `LogDesync_WriteNetworkDesync` @ `0x408270`

| property | value |
|---|---|
| address | `0x00408270` |
| calling convention | `__stdcall` — epilogue is `retn 0Ch` (`0x4084BD`) |
| arguments | `int tick` `[esp+4]`, `int localHash` `[esp+8]`, `int peerHash` `[esp+0xC]` |
| return | `void` (EAX undefined) |
| call site | exactly one: `0x407D60`, inside `Net_AdvanceSimulationTick` |
| SEH | installs its own frame (`SEH_408270` at `0x408278`) — a detour must not assume `fs:[0]` layout |

This is the single choke point for *hash-mismatch* desyncs. Replacing it with a no-op
* prevents the modal `MessageBox` (the one thing that hard-blocks the match),
* prevents `byte_8F35C9` from ever being raised by the hash check,
* leaves the type-3 "peer left" teardown intact (which is correct behaviour — the peer really is gone).

**What a safe no-op must preserve**
* identical `__stdcall` signature and `ret 0Ch` stack discipline (MinHook restores the original prologue;
  if you hand-roll a 5-byte `jmp`, you must emit `ret 0Ch` yourself);
* must not touch `byte_8F35C9` (`0x8F35C9`) — the whole point;
* must not call `sub_6CB650` (`0x6CB650`, blocks the main thread) or `sub_729EF0` (writes dump files);
* must not rely on or corrupt the SEH chain the original installs;
* preserve the caller's expectation that `sub_407500` returns `0` straight after (`0x407D66`), i.e. no
  exceptions may escape the detour;
* if you want to keep the audit trail, re-implement the log yourself — do **not** call the original and then
  clear the flag, because the original also shows the box.

### 8.2 Code sketch (x86 / Win32 / MinHook)

```c
// rk_keepalive.c -- keeps the match running after a lockstep hash mismatch.
#include <windows.h>
#include <stdio.h>
#include <stdint.h>
#include "MinHook.h"

#define ADDR_DESYNC_REPORT 0x00408270u   // LogDesync_WriteNetworkDesync, __stdcall (3 dword args)
#define ADDR_DESYNC_FLAG   0x008F35C9u   // byte_8F35C9

typedef void (__stdcall *DesyncReportFn)(int tick, int localHash, int peerHash);
static DesyncReportFn g_origReport = NULL;

static void __stdcall Detour_DesyncReport(int tick, int localHash, int peerHash)
{
    /* Deliberately does not call g_origReport: that is what raises the modal
       "DESYNC" box and sets byte_8F35C9. */
    FILE *f = NULL;
    if (fopen_s(&f, "desync_keepalive.log", "a") == 0 && f) {
        fprintf(f, "tick=0x%08x local=0x%08x peer=0x%08x  (match kept alive)\n",
                tick, localHash, peerHash);
        fclose(f);
    }
}

BOOL RK_KeepaliveInstall(void)
{
    if (MH_Initialize() != MH_OK) return FALSE;
    if (MH_CreateHook((LPVOID)ADDR_DESYNC_REPORT,
                      (LPVOID)&Detour_DesyncReport,
                      (LPVOID*)&g_origReport) != MH_OK) return FALSE;
    return MH_EnableHook((LPVOID)ADDR_DESYNC_REPORT) == MH_OK;
}
```

Optional belt-and-braces (covers the type-3 packet route, or any future raiser). Call it from your own
per-frame hook (end-scene / `Present`), **not** from a separate thread, to stay on the main thread:

```c
static void DesyncFlagWatchdog(void)
{
    volatile unsigned char *flag = (volatile unsigned char *)ADDR_DESYNC_FLAG;
    if (*flag) *flag = 0;   /* swallow before sub_7281C0 tests it at 0x728E6B */
}
```

Caveat: the watchdog races the loop's own test (`0x728E6B`); the `0x408270` detour is the reliable fix.

### 8.3 Alternative: suppress *all* teardowns (including "peer left")

Patch the consumer's conditional jump at `0x728E71`:

```
0x728E71:  0F 85 F3 02 00 00     jnz loc_72916A      ; 6 bytes
        -> 90 90 90 90 90 90     nop x6
```

Effect: the loop falls through to the ordinary frame path at `0x728E77`, and the flag is never consumed or
cleared (`0x72916A` becomes unreachable). Nothing else reads `byte_8F35C9`, so a permanently-set flag is
harmless — but note that a peer who genuinely leaves will no longer end the match, and the removed player
slot/bitmask is then never cleaned up. Prefer §8.1 unless you specifically want that.

---

## 9. Q7 — state the game does not clean up on this path

1. **`byte_8F35C8` is write-only and sticky.** Set to `1` only by `sub_4084C0` at `0x408635` (network-split
   handler). There are no other references to it anywhere in the binary — nothing clears it, nothing reads
   it. `UNVERIFIED` whether some future code path was meant to consume it; as shipped it is dead state.
2. **`dword_8F3704` ("data/commands") is not freed.** The lockstep command stream is created by
   `sub_508100` → `sub_4DAEC0("data/commands")` and destroyed only by `sub_5081D0` (`dword_8F3704` at
   `0x5081D0`), which is called from the *load-game* path inside `sub_7281C0` and from application
   shutdown (`sub_7257E0`). A mod that only neutralises the flag keeps whatever was queued for the failing
   tick in that stream; clear it (`sub_5081D0(); sub_508100();`) after suppressing a desync if you see the
   same command replayed.
3. **Torn-down RUDP state is freed, not drained.** `dword_8F35CC` is `free()`d with pending sends still in
   the queue object at `+0x24` and un-acked frames in the 8×3 retransmit ring at `+0x9C`. No FIN, no
   leave packet — peers must time out (type-5 path) before they drop the slot.
4. **Peer hash table is discarded with the session.** The per-tick expected hashes live in the `v84` array
   inside `sub_407500` (fed from the NetSession peer table at `+0x50`). If you keep the match alive, the
   *first* mismatch is not remembered: the next tick compares afresh against the diverged peer, so you will
   get one `Detour_DesyncReport` call per tick for the rest of the match. Rate-limit your logging.
5. **`byte_9141F6` / `byte_9141D5` / `byte_9141D8`** (UI request latches) are cleared inside
   `sub_50A580` (part of `vtable+0x74` for the standalone object) and by the teardown itself, but a
   suppression mod that bypasses `sub_726EC0` must clear them itself, otherwise a queued "quit" or
   "change map" request will fire on the next frame and close the match anyway.
6. **The desync log handle** is opened/closed inside `sub_408270` (no leak); but `desync.txt` is appended on
   every desync, so a suppressed desync that is still logged by a mod will grow unbounded — rotate it.
7. **`dword_903B90`** (net console) survives every teardown by design; its text ring is fixed at 132 bytes,
   so it cannot leak.

---

## 10. Sequence summary (one line per step)

`hash mismatch` → `sub_408270` (log + console + **MessageBox "DESYNC"** + flag) → `sub_7281C0 @ 0x728E6B`
(flag seen) → `0x72916A` clear → `sub_726EC0` → `vtable+0x74` = `sub_539D20` (NetSession `0x3F4` freed) →
`vtable+0x6C` → `vtable+0x40(1)` (CVXGameMultiplayer `0x6518` freed) → `dword_8F3730 = 0` →
`sub_726DA0(1)` → `sub_7281C0` returns `0` → `sub_729990` `0x729B61` (`byte_9141D0 = 0`) →
`sub_727B60` / `sub_727A70` (menu frame from `dword_914790`) → `CVXUIMultiplayerLobby` dialog.

---

## 11. Unverified / open

* **`UNVERIFIED`** — that the dialog actually presented is the multiplayer lobby rather than a generic
  "multiplayer" page. Verified: the dispatch table entry (`off_80A61C` → `CVXUIMultiplayerLobby` →
  `sub_66F280`) and that `dword_914790` survives as `TVXGameMultiSettings`. Not verified by running the
  game.
* **`UNVERIFIED`** — whether `sub_539C90` frees the object base or `obj+0x14`. `sub_508670` (the standalone
  analogue) frees its `this` directly; the virtual-base layout (`vbtable unk_7C841C`, offset `0x14`) suggests
  an adjustment somewhere in `sub_539C90`/`sub_50E160` that was not traced line by line.
* **`UNVERIFIED`** — the exact ms constants in the type-5 split timeout (`dword_8091CC` / `dword_8091C8`);
  they are runtime-initialised from `Config.ini`/`vxSettings.ini`, not present as immediates.
* `sub_4084C0` calls `sub_407D70(a1, v3, 0, a2, -1, -1)`, i.e. re-enters the *DATA* (`packetType 0`)
  handler with `a2` as the tick after dropping a peer. Why the DATA path is used there was not investigated;
  it does not touch the desync path.

---

## Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x408270` | `LogDesync_WriteNetworkDesync` | Writes `logs/<player>/desync.txt` with `[DESYNC] Tick/Hash/ComparedTo` (0x408326–0x40833C) | Sets `byte_8F35C9` at 0x40846C and is called only from the hash-compare at 0x407D60 | high |
| `0x60C2C0` | `Locale_TranslateString` | Locates `[[` / `]]` markers and numeric ids (`sub_422960(&a3,"[[",2)` / `"]]"`) at 0x60C2xx | Called with every UI caption in the binary (~300 sites) and returns a `std::string`; manager created at 0x601038, freed in `sub_7257E0` | high |
| `0x6CB650` | `UI_MessageBox` | Calls `MessageBoxW` (NT) / `MessageBoxA` (9x) with `type \| 0x2000` (MB_TOPMOST) | Only call from the desync path passes caption `"DESYNC"` at 0x408459 | high |
| `0x403F50` | `NetConsole_ctor` | Initialises the 0x40A8-byte block: text ring at `+0x4008`, enabled byte at `+0x40A3` = 16547 | Every `new(0x40A8)` + this call is followed by `dword_903B90` assignment and `+16547` checks | medium |
| `0x404090` | `NetConsole_Printf` | `vsprintf(a1+8, fmt, ...)` then `sub_403FC0(a1)` at 0x4040xx | Receives `"Desync detected."` at 0x40840B on `dword_903B90` | medium |
| `0x726EC0` | `App_CloseCurrentScreen` | Called from all seven screen-exit paths (0x727341, 0x727501, 0x727967, 0x72822F, 0x7283E1, 0x72897E, 0x728EF1) | Body calls `vtable+0x74`, `+0x6C`, then scalar-deleting dtor `vtable+0x40(1)`, nulls `dword_8F3730`, restores the view | high |
| `0x726F20` | `App_CreateScreenFromSettings` | Switches on class names `TVXGameMultiSettings` / `TVXGameSingleSettings` / `TVXGameAdvSettings` (0x726FB6, 0x727008, 0x727091) | Allocates 0x6518/0x650C/0x653C (or 0x7120 when `byte_9141D0`) and stores the result into `dword_8F3730` (0x726F6C, 0x727062, 0x7270D9) | high |
| `0x7281C0` | `App_RunCurrentScreen` | Only caller is the app loop 0x729990 (0x729C06) | Drives `dword_8F3730->vtable+0x78` every iteration (0x728EB9) and is the only consumer of `byte_8F35C9` (0x728E6B) | high |
| `0x729990` | `App_Run` | `CreateMutexA(...,"Rising Kingdoms")` + `GetLastError()==183` single-instance guard at the top of 0x729990 | Alternates front-end frame (0x729B73) and current screen (0x729C06) until quit, then tears down every subsystem (0x729D60, 0x7257E0) | high |
| `0x727A70` | `App_CreateMenuFrame` | Loads `"menuini/menuback.ini"` (0x7Dxxxx) | Wraps `&dword_914790` in a new 0x80-byte frame via `sub_6534F0` before the modal loop in `sub_727B60` | high |
| `0x727B60` | `App_RunFrontEnd` | Runs the modal loop until `dword_903B0C+0x70` (112) becomes non-`-1` | Returns `dialog_result != 0`; `0` makes `sub_729990` break out and exit the process | medium |
| `0x539240` | `CVXGameMultiplayer_ctor` | Chosen in `sub_726F20`'s `TVXGameMultiSettings` branch, allocating 0x6518 (0x726FC6) | `sub_507760` identifies the running screen by `(vtable+4)(dword_8F3730, "CVXGameMultiplayer")` (`off_809490`) | high |
| `0x539380` | `CVXGameMultiplayer_StartGame` | Requires `TVXGameMultiSettings` and creates the 0x3F4 NetSession into `dword_8F35CC` (0x53941B) | Calls `sub_50CD70`, which posts `"Initializing Minimap..."` / `"Waiting for other players..."` and clears `byte_8F35C9` | high |
| `0x5396B0` | `CVXGameMultiplayer_Update` | Occupies `vtable+0x78` (thunk `sub_539D30` at 0x7C84A0) — the per-frame slot `App_RunCurrentScreen` calls | Pumps the network via `sub_407240` → `sub_407370` → `sub_407D70` | high |
| `0x539D20` | `CVXGameMultiplayer_Shutdown` | Occupies `vtable+0x74` (0x7C849C), the slot `App_CloseCurrentScreen` calls first | Frees `dword_8F35CC` (NetSession) and nulls it (0x539680) | high |
| `0x5082B0` | `CVXGameScreen_ctor` | Base ctor called from both `sub_484470` (0x7120 `CVXBasicGame`) and `sub_539240` (+0x14, `CVXGameMultiplayer`) | Creates the 16 player slots at `+0x4C0` (0x5FC each) and clears `byte_8F35C9` (0x508540) | high |
| `0x50CD70` | `CVXGameScreen_StartMatch` | Posts `"Initializing Minimap..."` and `"Waiting for other players..."` (0x50CF..) | Clears `byte_8F35C9` (0x50CE08) and initialises the minimap/player containers | high |
| `0x726DA0` | `App_ResetView` | Restores camera/world coordinates via `sub_725A60(1, dword_80E5F0/4)` and `sub_5F9400` | Called with `1` at the end of every screen close and with `0` from `App_CreateScreenFromSettings` | medium |
| `0x64A700` | `Prof_Scope` | Takes a literal scope name (`"wait"`, `"default"`) and compares it with the current marker before early-out | Operates on the global profiler object `dword_8E50C0` around every heavy call; never affects game state | medium |
