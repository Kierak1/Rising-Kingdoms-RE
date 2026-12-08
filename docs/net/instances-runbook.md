# Two-instance LAN test rig: loader, menus, desync capture

Status: both instances have been verified running concurrently, side by side at
`1280x720`, each loading its own per-instance mod (`tag=P1`/`tag=P2`). Menu
driving is still **manual**: the click coordinates are not calibrated, and the
guarded script refuses to click until a human confirms them. This page is the
runbook for a two-instance desync capture on one machine.

Related: [`desync-logs.md`](desync-logs.md), [`match-start.md`](match-start.md),
[`determinism.md`](determinism.md).

---

## 1. Why a d3d8 proxy

`RK.exe` statically imports exactly one function from `d3d8.dll`:

```
SDK/docs/imports.txt:39   d3d8.dll
SDK/docs/imports.txt:47   0 Direct3DCreate8
```

The Windows loader resolves that import before `WinMain`, searching the
application directory first. A `d3d8.dll` placed next to `RK.exe` therefore runs
before any game code, with no launcher and no EXE patch. The system DLL is loaded
by full path from `GetSystemDirectoryA`, so there is no recursion.

All four real system exports resolve against `C:\Windows\SysWOW64\d3d8.dll`
(`verify_exports.ps1`): `DebugSetMute`, `Direct3DCreate8`, `ValidatePixelShader`,
`ValidateVertexShader`. `RK.exe` uses only `Direct3DCreate8`; the other three are
forwarded for completeness.

Each copy has its own `rk_instance.ini` next to `RK.exe`, so P1 and P2 load
different mods and tags independently.

The single-instance guard is **not** handled by this DLL. `launch_both.ps1`
strictly rewrites the jump at VA `0x7299DF` (file offset `0x3299DF`) from
`75 28` to `EB 28`, which jumps to the same normal-startup target (`0x729A09`)
without the `ERROR_ALREADY_EXISTS` exit. The step is idempotent: `EB` is accepted,
`75 28` is patched, anything else aborts. Both copies were verified running
concurrently with unique process IDs and windows.

## 2. Install the loader

```powershell
cd D:\Dev\RK\Tools\RK_InstanceLoader
.\build.bat
.\verify_exports.ps1
.\deploy.ps1 -ModDll 'Mods\rk_determinism.dll' -ModSource 'D:\Dev\RK\path\to\rk_determinism.dll'
```

`deploy.ps1` writes into every `D:\Dev\RK\TestGame\instances\P1|P2`:

| file | content |
|---|---|
| `d3d8.dll` | the proxy |
| `rk_instance.ini` | `[loader] Tag=P1/P2`, `Mod=Mods\rk_determinism.dll` |
| `Mods\rk_determinism.dll` | the RNG/log desync fix (copied only with `-ModSource`; the loopback relay was removed 2026-12-08) |

The loader appends one line per launch to `<instance>\rk_loader.log`:

```
[2026-11-01 22:40:00] tag=P1 loaded D:\Dev\RK\TestGame\instances\P1\Mods\probe.dll at 0x6B430000
```

Do **not** put this log under `logs\`: the game wipes that directory at startup,
so a loader log written during `DllMain` disappears before the main menu.

A missing mod is logged as `ERROR LoadLibraryA(...) failed: 126` and the game
still starts. Check this file first if the net hook appears inactive.

The proxy also sets `RK_INSTANCE_TAG` and `RK_INSTANCE_DIR` in the process
environment before loading the mod, so the mod can write per-instance files
without hard-coded paths.

## 3. Cold start

```powershell
D:\Dev\RK\TestGame\instances\launch_both.ps1
```

This patches the single-instance guard if needed, starts `P1\RK.exe` and
`P2\RK.exe`, and pins each to CPU 0. Wait for both windows titled `Rising
Kingdoms` (class `OSWndClass`).

Then, **after the main menu is visible**, place them side by side:

```powershell
D:\Dev\RK\TestGame\instances\arrange_windows.ps1
```

It moves P1 to `0,0` and P2 to `1280,0`, each `1280x720`. Do not run it during
the intro video: the game destroys and recreates its window during startup, and
an early move is discarded. Re-run it any time; it is idempotent. Both windows
were captured after this resize showing the full menu and returning to
`1280x720` client size.

> If an intro video pauses because the window is not foreground, click once
> inside that window. Both processes were observed sitting non-responding with
> an empty title until a real mouse click; after the click both reached the main
> menu. This is a focus/video behaviour, not a mutex failure.

> Historical note: Defender ASR previously blocked unsigned launches from
> PowerShell (event 1121). ASR was disabled by the operator for this rig; if it
> is re-enabled, `Start-Process` will return *Access is denied* and the launcher
> cannot start the game. Do not patch around that policy.

## 4. Drive to the LAN lobby — manual today

The menu positions are **not calibrated**. The real UI at `1280x720` is not a
simple stretch of the 1024x768 INI design: per-window captures show the menu
content leaving wide black margins, and the `Multiplayer` button does not sit
where a design-space scale predicts. The guarded script
`Tools\RK_InstanceLoader\scripts\RK-AutoLAN.ps1` exists, but its layout ships
with `"confirmed": false` and it will **not click** until a human verifies a dry
run and sets `"confirmed": true`. Treat it as a scaffold, not a working driver.

Do this by hand in each window:

| instance | sequence |
|---|---|
| P1 host | **Multiplayer** -> **Host in LAN** -> wait for the lobby -> **Start** |
| P2 join | **Multiplayer** -> select the first entry in the server list -> **Join** |

The host presses Start only after P2 has joined. If the game list is empty on
P2, press **Refresh**; the host must already be in its LAN lobby.

`UI_HandleLANMenu` (`0x6631A0`) is a vtable callback whose only xref is the
`.rdata` slot `0x7D99A0`; calling it needs the live screen object and event
record. The INI button IDs (`HostLan=0x1003`, `Join=0x1002`,
`Start=0x9006`) bind to native handlers, not to an exposed "click id" call.
No clean programmatic menu entry point was found, so manual clicks are the
honest path until the overlay is calibrated.

## 5. Run the match and capture

1. Both windows at the main menu, arranged -> drive both by hand per §4.
2. Host clicks **Host in LAN**, then **Start**. Join clicks **Multiplayer**, the
   first server row, then **Join**.
3. Play for about two minutes: move units, queue production, use abilities.
   Do not pause.
4. If the desync modal appears, click it only after both machines have written
   their report; then close both games.

Artifacts, per instance (paths relative to the instance root):

| file | when | notes |
|---|---|---|
| `rk_loader.log` | every launch | proxy load result, tag; **not** under `logs\` |
| `logs\transport.log` | match start | only if `Config.ini [Network] Log != 0`; re-created per match |
| `logs\<HH-MM-SS>-<localIP>\desync.txt` | desync | boot time + local IP; always attempted, needs `logs\` |
| `logs\<LogPacketsFile>- <localIP> -.log` | match | only if `[Network] LogPackets != 0` |

> The shipped `config.ini` is LZIS-encoded and current provisioning writes plain
> text. If the game ignores it, `[Network] Log=1` never takes effect and
> `transport.log` will be absent even though `desync.txt` is written. Confirm
> `logs\transport.log` exists after the first match; if not, fix config loading
> first (see the provisioning notes), not the capture procedure.

## 6. Diff the two reports

`desync.txt` is large (full object dump). Compare the two small blocks first:

```powershell
$d1 = Get-ChildItem D:\Dev\RK\TestGame\instances\P1\logs -Recurse -Filter desync.txt |
      Sort-Object LastWriteTime | Select-Object -Last 1
$d2 = Get-ChildItem D:\Dev\RK\TestGame\instances\P2\logs -Recurse -Filter desync.txt |
      Sort-Object LastWriteTime | Select-Object -Last 1

foreach ($f in $d1.FullName, $d2.FullName) {
    "=== $f ==="
    Select-String -Path $f -Pattern '^\[(SEEDS|HASHES)\]' -Context 0,11
}
```

Compare in this order:

1. `[SEEDS]` - `cmdidseed`, `syncseed`. A mismatch means the divergence started
   at match setup, before any tick.
2. `[HASHES]` - `hashofthehashes` first, then `slots`, `threads`, `pathfinder`,
   `extrahash`, `aihash`. A different aggregate with equal sub-hashes points at a
   subsystem outside this block; use the object dump tail.
3. `[HASHHISTORY]` - find the first tick where the two histories disagree; the
   `[DESYNC]` header tick is only where it was detected.

`logs\transport.log` is line-oriented; correlate the divergence tick with
lines 5 and 9-12 (frame send/NACK/retransmit) per `desync-logs.md` section 2.

## 7. Shut down

Close both game windows, then confirm no stray processes:

```powershell
Get-Process RK -ErrorAction SilentlyContinue
```

If one refuses to exit, `Stop-Process -Name RK -Force` is acceptable after the
logs are flushed; do not leave either instance running between captures.

---

## Status after the first end-to-end attempt (2026-11-01)

### Verified working
- Two copies run **concurrently** from `instances\P1` and `instances\P2`. The single-instance
  mutex is bypassed by a one-byte patch at file offset `0x3299DF` (`75 28` -> `EB 28`); the
  launcher re-applies it idempotently.
- Each copy binds its own loopback alias: P1 `127.0.0.1`, P2 `127.0.0.2`, on ports
  40445/40446/40447. Confirmed in `RK_DeterminismMod.log`.
- LAN discovery works: P2's game list shows **"noname 1/4 [LAN]"**.
- P2 can **join** P1's lobby (host shows two players, red and yellow).
- P1 can **start** the match and the game runs.

### Bug fixed during this run
`RK_DeterminismMod` originally rewrote the source address of **every** datagram from the peer alias,
including gameplay traffic on 40447. `Net_ResolvePeerByAddress` (0x404B90) identifies a peer by the
datagram source, so every RUDP frame became unattributable and was dropped - the host started and the
client was told "the game was canceled by the host". The `recvfrom` hook now returns early for
`kGamePortHigh` (40447) and only rewrites discovery traffic.

### Still broken
P2 does not stay in the match: it returns to the multiplayer lobby while P1 plays (and wins by
default). The RUDP session between the two aliases is not establishing.

### Next diagnostic step
The RUDP layer sends to `255.255.255.255:40447` and relies on the mirror to reach the peer, but
`Net_ResolvePeerByAddress` (0x404B90) scores a port match 2000 and an IP-only match 1000 against
`conn+32*i+20`. Log what address/port actually arrives on P1's 40447 socket (`recvfrom` already logs
it) and compare with the peer table entry built during the lobby handshake - if the handshake recorded
`127.0.0.1` but the datagram arrives with a different source port, the score can drop to the IP-only
match or to -1 and the frame is discarded.

### Operational notes
- `logs\transport.log` is held **exclusively** by the game and cannot be read or copied while it runs.
  Only read it after the process exits.
- The engine re-packs `config.ini` on exit. Keep display settings identical to the original
  (`Fullscreen = 1`, `WindowX/Y = 1024/768`) - `Fullscreen = 0` makes the game present the 1024x768
  canvas at the wrong size and offset, which also breaks mouse hit-testing.

---

## Second pass - where the join actually dies (2026-11-02)

Three separate faults were found; two are fixed.

1. **Alias race (fixed).** Aliases were chosen by racing a mutex, and on one run *both* instances
   claimed alias 1 and bound `127.0.0.1`, leaving P2 with no usable game socket. Fixed by setting
   `RK_INSTANCE=1|2` at launch; the mod logs `instance id N from RK_INSTANCE`. This must be in
   `launch_both.ps1`.

2. **Connect target was the broadcast address (fixed).** The discovery hook rewrites a LAN reply's
   source to `255.255.255.255` so `SB_Think` (0x7102B0) accepts it, and the browser then stores that
   address. The connect path aimed at `255.255.255.255:40447`. Fixed by redirecting game-port sends
   to the peer alias instead of broadcasting.

3. **The host receives but never reads (open).** After fix 2 the frames arrive:

   ```
   P2  sendto connect:40447 len=25 -> 127.0.0.1:40447=25(err=0)
   P1  WSAEnumNetworkEvents port 40447 events=0x1     (FD_READ, repeated, 65+ times)
   P1  WSARecvFrom / WSARecv / recv calls on 40447:   ZERO
   ```

   The host's `40447` socket has data queued and is signalled, and the lobby never drains it. The
   client retries until it shows *"Cannot join game due to local or remote wall restrictions."*

   The `40445` socket **is** drained continuously (`recvfrom 127.0.0.2:40445`). Sending the connect
   frames to `40445` as well did not get them logged as received, so more socket plumbing is not the
   answer - the join handler has to be found.

### Next step
Locate the lobby join handler in the GameSpy/GT2 layer (0x70xxxx) and determine which socket/port it
expects a join request on. `Net_HandleQueryPacket` (0x70F130) and `SB_Think` (0x7102B0) are already
mapped. The question: does the host process joins from the QR2/query socket (40445) or from the RUDP
socket (40447), and what message does it require?

### Instrumentation in `RK_DeterminismMod` (debug only)
`bind` (with result), `sendto`, `recvfrom`, `WSASendTo`, `WSARecvFrom`, `recv`, `WSARecv`,
`WSAEventSelect`, `WSAEnumNetworkEvents`, `gethostbyname`. Very chatty during a connect attempt -
diagnostic scaffolding, not for shipping.

---

## Third pass - UI is driven by handler calls now (2026-11-02)

Menu automation no longer uses synthetic input for navigation. A private window message
(`WM_APP+100`, wParam = control id) makes the mod call the screen's own `OnEvent`, on the game's
thread. Full detail and the verified recipe: [`ui-direct-invoke.md`](ui-direct-invoke.md).

* A full run from cold start to a hosted lobby takes **~5 s**: start, wait 1 s, raise the window,
  ESC to skip the intro, then `0x1002` -> `0x100F` -> Enter -> `0x1003`, 200 ms apart.
* Driver: `Tools/NetDebug/rk_ui.ps1` (`-Id`, `-Click`, `-Key`, `-Dump`). It **verifies the window is
  actually in front** before clicking - `SetForegroundWindow` fails silently otherwise and clicks land
  on the wrong window.
* Two copies do reach the same lobby (host list showing both players), but the client then **hangs**
  (`Responding = False`) and the session dies. See `ui-direct-invoke.md` §"Where it still breaks".
* Replies now rewrite **address and port**. `sub_6CBB70` memcmps the whole sockaddr, so a reply on
  40445 when the client targeted 40447 was rejected; that fix removed most of the GameSpy error storm.
