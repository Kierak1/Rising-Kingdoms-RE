# docs/game_initialization.md — Game Initialization Sequence

## Overview
The entry point (`start` at `0x76EF5E`) runs basic CRT initialization, determines the OS version via `GetVersionExA`, parses the command line, and then transitions into `WinMain` (`0x6CB7A0`). `WinMain` immediately jumps into the core engine bootstrap function (`0x729990`).

## Engine Bootstrap (`0x729990`)
The main bootstrap sequence proceeds as follows:

1. **Instance Checking**: Uses `CreateMutexA` with the name `"Rising Kingdoms"`. If `GetLastError() == ERROR_ALREADY_EXISTS (183)`, it searches for the existing window (class `"TermClass"`), focuses it, and terminates the new instance.
2. **Core Engine Init (`Engine_Init` - `0x7245B0`)**:
   - Calls `VFS_Init()` to set up the virtual file system.
   - Patches the global VFS open file pointer (`off_80D7A0`).
   - Allocates the main Memory Pools and global application containers (`dword_913E28`).
3. **Command Line Parsing**: Uses `sub_723D20` to parse `lpCmdLine`. Validates specific flags like `-memorymap` and `-miniart` which trigger specialized execution branches.
4. **Configuration**: Calls `Engine_LoadProfileConfig("Config.ini")` (`0x725C50`) to load video, audio, and gameplay preferences.
5. **Main Game Loops**:
   Depending on the command line parse result (`*v2`), it enters one of the main blocking execution loops:
   - `sub_727B60`: Multiplayer / Demo Loop (`*v2 == 2`)
   - `sub_727EB0`: Standard Singleplayer / UI Loop (`*v2 == 0`)
   - `sub_7280A0`: Editor Loop (`*v2 == 1`)

## Main Engine Loop
Inside the specific game loops (like `0x727B60`), the engine runs a `while(byte_9141BD == 0)` loop:
- It calls `Update()` / `Tick()` virtual functions on global subsystems (e.g., `dword_913C04`).
- Processes window messages and input.
- Ticks the rendering engine and networking queues.
