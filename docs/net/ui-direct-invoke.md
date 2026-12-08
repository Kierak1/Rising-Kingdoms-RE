# Driving the UI by invoking button handlers

Replaces mouse/keyboard synthesis with direct calls into the game's own UI
dispatch. This lived in the retired loopback mod (`RK_DeterminismMod` before
2026-12-08); the current desync-only mod does not implement it.

## Why

Booting two instances and clicking through menus is slow and fragile: the game
creates a borderless D3D8 window at desktop size, moving or resizing it can blank
the surface, and synthetic clicks depend on window focus. Posting a message and
running the handler on the game's own thread removes all of that.

## Mechanism

The mod subclasses every visible top-level window of its own process
(`SetWindowLongPtrA(GWLP_WNDPROC)`, rescanned at 1 Hz because the game recreates
its window on screen changes) and handles a private message:

```
WM_APP + 100  (0x8064)   wParam = control id   -> invoke that button
WM_APP + 101  (0x8065)   (no args)             -> dump the UI tree to the log
```

Any external tool can drive it with `PostMessageA(hwnd, 0x8064, id, 0)`. No
cursor, no focus, no screen space.

## Dispatch recipe (verified against the binary)

```c
frame = *(void**)0x903B0C;             // front-end frame, null outside the menu
// walk the tree: first child +0x20, siblings +0x18, parent +0x0C, id +0x34
// every screen implements OnEvent at vtable slot 20 (offset 0x50)
UIEvent ev = { 0, 0, 0, ctrl, 0x12345604, id };
((int (__thiscall *)(void*, void*))screen->vtbl[20])(screen, &ev);
```

`UIEvent` is 24 bytes: `+0x0C pControl`, `+0x10 type` (`0x12345604` = click),
`+0x14 id`. `FindControlByID` exists at `0x69F440` but only searches direct
children, so the mod does its own depth-first walk.

### Selecting the right dialog

Control ids are reused across screens. `0x1004` is **Options** on the main menu
and **Select** on the profile dialog. The front-end frame keeps the main menu
mounted as a permanent child, and later dialogs sit at the same depth, so a plain
"first match" or "deepest match" rule picks the wrong screen and opens Options by
accident.

The mod therefore prefers any candidate whose owning dialog is **not** the main
menu (`vtable 0x7D9950`), then the deepest, then the last.

## Control ids used

| screen | button | id |
|---|---|---|
| main menu (`0x6631A0`) | Multiplayer | `0x1002` |
| main menu | Custom Game (multiplayer) | `0x100F` |
| profile dialog (`PROFILE.INI`) | SelBtn | `0x1004` (bound to **Enter**) |
| MP lobby (`0x66FC60`, vtable `0x7DA618`) | HostLan | `0x1003` |
| MP lobby | Join | `0x1002` |
| MP lobby | Refresh | `0x1004` |

## Working chain (verified)

From a cold start to a **hosted LAN lobby, with zero mouse input**:

```
0x1002   -> multiplayer submenu
0x100F   -> profile "Players" dialog
Enter    -> profile selected (PROFILE.INI binds Enter = SelBtn)
0x1003   -> MP lobby Join/HostLan handler (0x66FC60) -> hosting
```

Log evidence from a real run:

```
invoke 0x1002: depth=2 dlg=0F764410 ctrl=0F210090 fn=006631A0 dispatched
invoke 0x100F: depth=2 dlg=0F764410 ctrl=0F20F678 fn=006631A0 dispatched
invoke 0x1003: depth=2 dlg=0F764410 ctrl=0F24F7A8 fn=0066FC60 dispatched
armed 40447 transport: obj=... (host can now accept joins)
broadcast lines: 9        <- the host is announcing on 40445
```

Screen verified: the "Custom Game" host lobby with a **Start** button.

## The profile dialog is a separate UI root

It appears when `0x100F` is dispatched, but it is **not reachable from
`dword_903B0C`** - a full tree dump after opening it showed no new subtree and no
second `0x1004`. Its own screen object could not be located from the front-end
frame, so `Enter` is used for that one step. This is why `0x1004` kept opening
Options instead of selecting the profile.

## Remaining gap: selecting a server in the list

Joining needs a *selected* row. Invoking the Join control (`0x1002` on the MP
lobby, confirmed against `MPMENU.INI`) reaches the handler (`fn=0066FC60`) but
produces **no join traffic** when nothing is selected. Tried and did not work:

* `VK_DOWN` then `VK_SPACE` on the list
* `VK_RETURN` (MPMENU binds `Enter = Join`)
* invoking the list control itself (`0x1006`)
* one real click on the row followed by invoking Join

### The decisive comparison

With a row visibly selected (focus rect on "noname 1/4 [LAN]"):

| trigger | connect frames emitted |
|---|---|
| `invoke 0x1002` (handler call) | **0** |
| real mouse click on the Join button | **22** |

So the Join handler is not equivalent to a plain `OnEvent` with type
`0x12345604`. It must read state that a synthetic event does not carry - most
likely the control's own pressed/armed state, or a preceding selection event on
the list control. Navigation (Multiplayer / Custom Game / HostLan) *does* work
purely by handler call, so the difference is specific to Join.

Next step: decompile the `0x1002` branch of `0x66FC60` and list which fields of
the control or dialog it reads before it starts the handshake, then set those
before dispatching.

## Socket fix that came out of this

While testing, the host was advertising its real LAN IP (`100.99.239.2`) rather
than the loopback alias, and the join client validates the reply's **source
address** against whatever it targeted (`sub_6CBB70`, memcmp at `0x6CCA31`).
Redirecting delivery to `127.0.0.1` therefore broke the match.

Fixed generally: the retired loopback mod recorded the destination the game actually asked
for, per game port, in the `sendto` hook, and rewrote the `recvfrom` source back
to it. That keeps the memcmp happy for both the server browser (queried
`255.255.255.255`) and the join handshake (targets the advertised IP).

## Fast driver (`Tools/NetDebug/rk_ui.ps1`)

The whole run is now about **5 seconds** instead of ~32. Verified sequence:

```
start P
wait ~1 s            # window must exist
bring to front      # verified, see below
ESC                 # skips the intro
200 ms between every subsequent action
0x1002 -> 0x100F -> Enter -> 0x1003
```

`rk_ui.ps1` wraps this:

```powershell
.\rk_ui.ps1 -TargetPid 1234 -Key 0x1B          # ESC, skip intro
.\rk_ui.ps1 -TargetPid 1234 -Id 0x1002        # invoke a button
.\rk_ui.ps1 -TargetPid 1234 -Click 487,709    # real click
.\rk_ui.ps1 -TargetPid 1234 -Dump             # dump the UI tree
```

**The window must be verified in front before any click.** `SetForegroundWindow`
is allowed to fail when another process owns the foreground, and a click then
lands on whatever window is on top - this caused several wrong-screen results
during development. The script restores the window if minimised, retries the
raise, checks `GetForegroundWindow()` against the handle, and aborts rather than
clicking blind. It also re-fetches `MainWindowHandle` each call, because the game
recreates its window when the intro ends (the handle changed between ESC and the
first invoke in a real run).

Note `-TargetPid`, not `-Pid`: PowerShell's `$PID` is a read-only automatic
variable and the script silently failed with "Cannot overwrite variable Pid".

## Where it still breaks

Two copies do reach the same lobby (verified: host list showing `noname` and
`dsda`), but the client then **hangs** - `Get-Process ... Responding = False` -
and the session dies.

Attempted and did not work: calling the host transport's read loop directly
(`sub_6CC8B0`, `__usercall(int transport@<esi>)` returning "more data" in AL) on
a 30 ms timer. The pump runs and finds the transport
(`pump tick: sock=02AB8818 transport=0F347EC0`) but every call returns 0, so
nothing is consumed. That function reads through a **connection** object which
does not exist on the host until a peer has been accepted, so a blind timer is
the wrong place - the drain has to happen once a connection exists.

## Caveats

* Handlers are only safe on the game's own thread - hence the message, never a
  direct call from the mod's threads.
* Controls are rebuilt on every screen entry and nothing validates a stale
  pointer, so the tree is re-walked on every invocation; no caching.
* `0x66FC60` does not null-check `pControl`; a missing control crashes.
* These are diagnostic hooks. The mod still carries nine debug hooks and should
  be trimmed before it is anything but a test rig.
