# Multi-instance manager (two RK windows in one app)

Status: **windowed mode verified** (2026-11-02). Two 1024x768 `RK.exe` windows sit
side by side inside one borderless manager window; the real desktop stays at its
native 2560x1440. The manager mirrors both windows with `PrintWindow`, covers them,
and routes mouse/keyboard to the pane under the cursor. Menu navigation can use the
game's own control functions (`WM_APP+100`) instead of coordinate clicks.

## Why windowed + a logical 1024 screen

The game's UI is a 1024x768 4:3 design. Fullscreen makes it switch the display mode,
and a 2560x1440 windowed window lays the UI out at 2560, which breaks the menus. The
shim therefore reports a **logical 1024x768 screen** to the game (`GetSystemMetrics`
hook) while suppressing `ChangeDisplaySettingsA`, so:

* the game creates a native 1024x768 4:3 window with a working UI/menu;
* the desktop resolution stays 2560x1440 (nothing is forced);
* the manager can capture 1024x768 reliably with `PrintWindow`.

The same hooks also make `Fullscreen=1` safe if desired: the game still sees 1024x768
and cannot change the real display mode. Windowed (`Fullscreen=0`) is the tested mode.

## Layout

```
desktop 2560x1440
+-------------------------------+-------------------------------+
| RK.exe P1  1024x768 at 0,0    | RK.exe P2  1024x768 at 1024,0 |
+-------------------------------+-------------------------------+
|            RK MULTI INSTANCE MANAGER (2048x768 client, topmost)|
```

The manager watches `game_hwnd` in each input mapping. When both handles are live it
moves P1 to `(0,0)` and P2 to `(1024,0)` (same 1024x768 size) and sizes itself to a
2048x768 client at `(-7,-7)`, topmost, so it covers both game windows. It re-applies
when a game recreates its window.

## Components

| path | what |
|---|---|
| `Tools/RK_ViewerShim/` | 32-bit DLL: input hooks, `game_hwnd` publishing, logical-resolution + display-mode hooks, optional test capture |
| `Tools/RK_MultiInstanceManager/` | 64-bit Rust GUI: PrintWindow panes, auto side-by-side layout, input capture |
| `Tools/RK_InstanceLoader/` | loads `Mod` and `Mod2` before game startup |
| `instances/P1|P2/config.ini` | `Fullscreen=0`, `WindowX/Y=1024/768` |

## Run

```powershell
# once: build the loader + shim and install both into P1/P2
Tools\RK_ViewerShim\deploy.ps1

instances\launch_both.ps1
Tools\RK_MultiInstanceManager\build\rk_manager.exe
```

`instances\run_match.ps1` provides the verified menu controls. The menu functions can
also be called directly, without clicking coordinates:

```powershell
Tools\NetDebug\rk_ui.ps1 -TargetPid <pid> -Id 0x1002   # Multiplayer
Tools\NetDebug\rk_ui.ps1 -TargetPid <pid> -Id 0x100F   # Custom Game
Tools\NetDebug\rk_ui.ps1 -TargetPid <pid> -Id 0x1003   # HostLAN (MP lobby context)
Tools\NetDebug\rk_ui.ps1 -TargetPid <pid> -Key 0x0D    # Enter / profile
```

Control IDs are reused across screens; the function must be invoked on the screen
that owns it. The mod's tree walk prefers the non-main-menu dialog, but calling an ID
absent from the current screen can hit the main-menu control with the same number
(0x1003 is Editor on the main menu and HostLAN in the MP lobby).

## Verified evidence

* Game windows: P1 `(0,0) 1024x768`, P2 `(1024,0) 1024x768`.
* Desktop: 2560x1440 before and after launch (no forced mode).
* Manager: 2048x768 client, window `(-7,-7) 2062x782`, topmost, both panes live.
* Menu function: `invoke 0x1002: dispatched` (P1 Custom Game) and
  `invoke 0x1003: dispatched`; manager input also opened P2's Editor.
* Screenshots: `screenshot_auto_layout.png` (manager app, both games),
  `game_P1.png` / `game_P2.png` (individual game windows), and
  `screenshot_side_by_side_control.png` (P1 Custom Game, P2 main menu).

## Launcher and mods

The manager's **LAUNCH** button opens `RK LAUNCHER`: P1/P2 multi-select mod lists,
Start both / Stop / Status, Dump UI, Read logs, and Invoke menu controls. The viewer
shim is added automatically; selected DLLs are written as absolute paths to
`rk_instance.ini`:

```ini
[loader]
Tag=P1
Mod=<viewer shim>
Mod2=<first selected>
Mods=<viewer shim>;<selected...>
```

`RK_InstanceLoader` loads the `Mods=` list in order (falling back to `Mod`/`Mod2`).
The launcher applies the single-instance patch at file offset `0x3299DF`, sets
`Fullscreen=0 WindowX/Y=1024/768`, starts `RK.exe` with `RK_INSTANCE=1|2`, and
places P1/P2 at `(0,0)`/`(1024,0)`.

The same operations are headless via `rk_manager_cli.exe` (`list-mods`, `start`,
`status`, `invoke`, `dump`, `log`, `capture`) and via the MCP server.

## MCP server (optional)

`rk_manager_mcp.exe` is a local stdio MCP server with eleven tools:
`rk_list_mods`, `rk_start_instances`, `rk_run_match`, `rk_stop_instances`,
`rk_status`, `rk_list_loaded_mods`, `rk_read_log`, `rk_invoke_control`,
`rk_dump_ui`, `rk_capture`, `rk_send_input`. It is headless.

It is **not** registered in the project `D:\Dev\RK\opencode.json` (the
`rk-manager2` entry was removed). Use the CLI above, or install the wrapper with
`Tools/RK_MultiInstanceManager/install_mcp.ps1` and register it yourself if you
want the MCP tools in a session.

The MCP path was verified before the project entry was removed:

- `rk_stop_instances` stopped P1/P2.
- `rk_start_instances` with the selected **RK_DeterminismMod** (`winmm.dll`) started
  P1/P2, windows `(0,0)`/`(1024,0)` 1024x768; loader log loaded
  `rk_viewer.dll` then `winmm.dll`.
- `rk_status`/`rk_list_loaded_mods` returned the live PIDs and both mods.
- `rk_invoke_control` (`0x1002`) returned ok; `rk_dump_ui` returned the
  RK_DeterminismMod log tail; `rk_capture` wrote a 1024x768 BMP.
- `rk_run_match` drove P1 host + P2 join: host broadcasts=11, armed=1, client
  connects=22, both running; the GUI's **Host & Join** button runs the same core.

## Limits / risks

- The logical resolution is fixed at 1024x768 (4:3) in `resolution_hooks.cpp`; the
  manager layout uses `1024x768` per game. A different 4:3 size requires changing
  both and the manager client width.
- `PrintWindow` is synchronous; a hung game window can stall that pane.
- The menu control IDs are screen-context sensitive; use the function on the owning
  screen.
- Diagnostic tool: single machine, loopback aliases only, no anti-cheat.
