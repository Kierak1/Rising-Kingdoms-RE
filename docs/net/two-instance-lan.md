# INST-03 - Two game instances on one PC, LAN discovery

Binary `RK.exe` 4,351,928 bytes, image base `0x400000`, IDA database
`D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe.i64`. Read-only analysis; the Steam install was not modified.

Evidence conventions: **VERIFIED** = read from the disassembly at the cited address or observed at
runtime; **UNVERIFIED** = inferred, not traced to the end.

Companion reports: [`two-instance-sockets.md`](two-instance-sockets.md) (INST-02, socket/port layer)
and [`format_gamespy.md`](../format_gamespy.md) (GameSpy protocol).

> **Historical (2026-12-08):** the loopback/winmm implementation described here
> was removed from `RK_DeterminismMod`, which is now desync-only. There is no
> `build\winmm.dll`; two-instance LAN needs a separate loopback tool.

Implementation (retired): `Tools/RK_DeterminismMod/` -> `build\winmm.dll`.

---

## 1. Confirmed failure mode

The blocker is **address binding plus the missing loopback delivery of the LAN broadcast**. The old
"the game filters packets from its own IP" theory is refuted. Four separate facts, in order of
importance:

### 1.1 Both copies want the same three ports on `0.0.0.0`

`Net_StartupPortCheck` (0x4057E0) creates the two real gameplay sockets and binds them once, for the
lifetime of the process (`VERIFIED`, INST-02 sections 1-3):

| object | bind | port | retry |
|---|---|---|---|
| `dword_81ECC8` - GT2 game/RUDP transport | `0.0.0.0` | **40445** (`hostshort` 0x80D9D4) | none |
| `dword_81ECCC` - GT2 master/lobby channel | `0.0.0.0` | **40447** (`dword_80D9D8`) | none |
| QR2 / GT2 lobby socket (`sub_70E370`) | `0.0.0.0` | **40446** (+0...+99) | 100 attempts |

The first copy holds 40445 and 40447. The second copy's binds fail, `Net_InitSubsystems` clears
`byte_80E5E6` at **0x72467B**, and `UI_HandleLANMenu` (0x6631A0) shows
*"Couldn't open port 40445 or 40447"*. Even with the modal bypassed the second copy has **no game
socket at all**: the failure path destroys both objects.

**Port shifting is not a fix.** `hostshort` is both the local bind port and the port stamped on every
peer address when a session is built (`NetSession_Construct`, **0x406632**). Instance 2 on 40545 would
dial the host at `host:40545`. `VERIFIED`.

### 1.2 A limited broadcast does not reach another socket on the same PC

Measured with `tests/bcast_probe.c` on this machine (`VERIFIED`):

```
broadcast 255.255.255.255    NOT received (err 10060 / WSAETIMEDOUT)
unicast 127.0.0.1            received 4 bytes, rxport=40446
broadcast -> port+100        NOT received (err 10060)
```

The probe binds a receiving socket to `0.0.0.0:40446`, sends from a second `0.0.0.0` socket to
`255.255.255.255:40446`, and times out. The game's LAN query therefore leaves the machine and never
arrives at the other instance. This is blocker **(a)**.

The QR2 status formatter (`Net_FormatServerStatus`, 0x70F560) also does not help: the host's UDP
status heartbeat is sent to its configured master address, not broadcast to the LAN.

### 1.3 There is no own-IP filter - blocker (b) does not exist

`dword_8F0EA0` / `dword_913F78` have five references in the image:

| address | function | role |
|---|---|---|
| 0x70E220 | `SB_ServerBrowserNew` (0x70E090) | reset count |
| 0x70E263 | 0x70E090 | fill from `gethostbyname` |
| 0x70E289 | 0x70E090 | store count |
| 0x70F573 | `Net_FormatServerStatus` (0x70F560) | read to emit `localip0..N` |
| 0x70F676 | 0x70F560 | loop bound |

No receive path reads the array. `Net_PacketHandler` (0x70F290), `Net_RecvLoop` (0x70E550) and
`Net_ResolvePeerByAddress` (0x404B90) never compare a source address with it. The "Local IP Caching"
paragraph in `format_gamespy.md` is **wrong**.

### 1.4 The server browser requires the reply's source to match the query exactly

This is the trap the previous `LanFixMod` fell into. `SB_Think` (0x70D370 -> `sub_7102B0`) walks the
server list and accepts a datagram only when

```
entry->ip == from.sin_addr && entry->port == from.sin_port
```

at **0x7102F3-0x710344** (`VERIFIED`). A LAN query carries the entry `255.255.255.255:40446`, so:

* a reply that arrives from `127.0.0.1` / `127.0.0.2` is **dropped**;
* a reply that arrives from `192.168.x.y` is **dropped**;
* only a reply whose reported source is `255.255.255.255:40446` is accepted.

So a `sendto`-only mirror (the fix proposed in `format_gamespy.md` and shipped in `LanFixMod`) can
never work: it delivers the query, but the answer is discarded before the list is updated. A
`recvfrom` rewrite is **required**. This is blocker **(c)**.

Net effect: **both (a) and (c)**, plus the (d) port bind. Failure mode (b) is not present.

---

## 2. Design: differ by address, not by port

Windows keeps an independent port space per loopback address in `127.0.0.0/8`. Both copies keep the
game's fixed ports; each binds a different address:

| instance | bind alias | what it owns |
|---|---|---|
| 1 | `127.0.0.1` | 40445, 40446, 40447 (all on 127.0.0.1) |
| 2 | `127.0.0.2` | 40445, 40446, 40447 (all on 127.0.0.2) |

No game address is patched. Ports and `hostshort` stay untouched, so the session still dials its peers
on 40445 and both copies can run the real startup port check.

### 2.1 Hook set

All targets are Win32 API functions resolved from `ws2_32.dll` / `kernel32.dll` / `user32.dll`; nothing
here depends on an `RK.exe` address, so it survives a different build.

| # | target | convention | what it does | why it is necessary |
|---|---|---|---|---|
| 1 | `ws2_32!bind` | `WSAAPI` (`__stdcall`) | If `AF_INET`, address `INADDR_ANY`, port in {40445,40446,40447}, replace the address with this instance's alias before calling the original. | Both copies bind the same three ports. Without the alias the second copy has no sockets and no LAN menu (1.1). |
| 2 | `ws2_32!sendto` | `WSAAPI` | If the destination is `255.255.255.255` and the port is in {40445..40447}: bind the socket to the alias if it is still unbound, send the original (best effort), then send the same buffer to the **other** alias at the same port. Return the mirror's result when it succeeded. | The only way the LAN query reaches the other instance (1.2). Mirrored for 40445/40447 too, so gameplay traffic addressed to the broadcast also crosses. |
| 3 | `ws2_32!recvfrom` | `WSAAPI` | After a successful receive, if the source address is the **peer** alias and the source port is in {40445..40447}, rewrite the reported source to `255.255.255.255`. A datagram from our *own* alias is left untouched. | `SB_Think` requires the exact source (1.4). Without the rewrite the list never updates. The self-echo exception stops the browser from treating its own broadcast as a server reply. |
| 4 | `ws2_32!gethostbyname` | `WSAAPI` | For the local hostname only, return a static `hostent` whose address is this instance's alias; every other name goes to the original. `RK_ADVERTISE_ALIAS=0` disables it. | The QR2 status advertises the cached host IP, not the bound alias (section 3). This keeps the advertised address equal to the address the socket is actually bound to. |
| 5 | `kernel32!CreateMutexA` | `WINAPI` (`__stdcall`) | `"Rising Kingdoms"` -> `"Rising Kingdoms_<pid>"`. | The single-instance gate (0x7299C9); required for the second copy to start. Same hook as `MultiInstanceMod`. |
| 6 | `user32!FindWindowA` | `WINAPI` | Class `"TermClass"` -> `NULL`. | Belt-and-braces for the already-running branch (0x7299E7). Unreachable once the mutex is unique; kept so this DLL subsumes `MultiInstanceMod`. |

No `gethostname` hook. The old proposal used it to defeat an own-IP filter; that filter does not exist
(1.3), and changing the machine name would affect unrelated code.

### 2.2 What the reply looks like

```
instance 2 browser                   instance 1 QR2 server
  sendto 255.255.255.255:40446
    +- hook mirrors to 127.0.0.1:40446 -->  recvfrom, source 127.0.0.2:ephemeral
                                             reply sendto -> 127.0.0.2:ephemeral
  recvfrom <-------------------------------- source 127.0.0.1:40446
    +- hook rewrites source to 255.255.255.255:40446
       -> SB_Think matches the 255.255.255.255 entry and updates the list
```

`tests/hook_test.cpp` exercises exactly this with two processes; see 6.1.

---

## 3. What the QR2 status reply advertises (asked by INST-02)

**It advertises the cached host address from `gethostbyname`, not the bound address.**

* `SB_ServerBrowserNew` / QR2 init 0x70E090 calls `gethostname` at **0x70E24C** and `gethostbyname`
  at **0x70E257**, then copies the returned addresses into `dword_8F0EA0` at **0x70E263**.
* `Net_FormatServerStatus` 0x70F560 reads that array at **0x70F573/0x70F676** and emits
  `localip0`, `localip1`, ... as dotted strings (`"localip%d"`, 0x70F5A5).
* Nothing in that path consults `getsockname` or the bound socket address.

Consequence: with the alias bind alone, a host bound to `127.0.0.1` still advertises
`localip0=192.168.x.y`. The **packet source** is the alias (which is what the server browser stores),
but if the join path ever prefers `localip0`, it would dial an address on which neither copy is
listening. The mod therefore substitutes the alias for the local hostname in `gethostbyname`, so the
advertised and the bound address agree. `RK_ADVERTISE_ALIAS=0` restores the stock advertisement for
comparison.

---

## 4. Implementation

`Tools/RK_DeterminismMod/`:

```
src/lanloopback.cpp   hooks, alias selection, logging, winmm proxy exports
winmm.def             5 exported names (timeGetTime, timeGetDevCaps, timeBeginPeriod,
                      timeEndPeriod, PlaySoundA)
build.bat             cl.exe, MinHook compiled from source, output build\winmm.dll
install.ps1           copies winmm.dll + winmm_original.dll into an instance folder
tests/                two-process socket test + the broadcast probe used in 1.2
```

### 4.1 Why a `winmm.dll` proxy

`RK.exe` statically imports exactly one function from WINMM - `timeGetTime` (verified with
`dumpbin /imports`; the import list names only `WINMM.dll` / `timeGetTime`). Placing `winmm.dll` next
to `RK.exe` therefore loads this DLL at process start, with no injector. The proxy loads a copy of the
real DLL named `winmm_original.dll` and forwards the five exports. `dsound.dll`, `dinput8.dll` and
`d3d8.dll` do not import WINMM, so the five names are sufficient (checked with `dumpbin /dependents`).

`ws2_32!bind` cannot itself be proxied as a DLL: it is a system DLL with hundreds of forwards. Hooking
it from the winmm proxy with MinHook is the correct level - version-independent and invisible to the
game.

### 4.2 Build

```
C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars32.bat
cl /nologo /LD /EHsc /O2 /W3 /Fo:build\ /I..\Hooks\libs\minhook\include /I..\Hooks\libs\minhook\src
   src\lanloopback.cpp buffer.c hook.c trampoline.c hde32.c
   /link /OUT:build\winmm.dll /IMPLIB:build\winmm.lib /DEF:winmm.def
   ws2_32.lib user32.lib kernel32.lib
```

MinHook is compiled from `Tools/Hooks/libs/minhook/src` into the DLL; the result depends only on
`WS2_32.dll` and `KERNEL32.dll` (`dumpbin /dependents`). Exports (`dumpbin /exports`):

```
5  PlaySoundA        3  timeBeginPeriod   4  timeEndPeriod
2  timeGetDevCaps    1  timeGetTime
```

`build.bat` also copies `%SystemRoot%\SysWOW64\winmm.dll` to `build\winmm_original.dll`.

---

## 5. Per-instance id

* **Set without recompiling:** `RK_INSTANCE=1` or `RK_INSTANCE=2` in the process environment.
* **Default (auto):** named mutexes `RK_DeterminismMod_Alias1` / `RK_DeterminismMod_Alias2`. The first
  process gets `127.0.0.1`, the second `127.0.0.2`; the mutex is held for the process lifetime, so a
  restarted copy reclaims a free alias.
* The id is written in every log line (`[i1]` / `[i2]`).
* The alias pair is the **only** per-instance difference; ports are identical.

Log: `<game folder>\RK_DeterminismMod.log` (next to `RK.exe`, deliberately not in `logs\`, which the game
manages). Hook failures are one line each and the game continues; a missing `winmm_original.dll`
degrades `timeGetTime` to `GetTickCount` and logs it.

---

## 6. Test

### 6.1 Socket-level (no game)

```
D:\Dev\RK\Tools\RK_DeterminismMod\tests\run_hook_test.bat
```

Expected:

```
receiver: socket is 127.0.0.1:40446
          recvfrom got 'PING' from 255.255.255.255:40446
          reply sendto -> 4
sender:   socket is 127.0.0.2:40446
          recv[0] got 'PING' from 127.0.0.2:40446   <- own echo, correctly not rewritten
          recv[1] got 'PONG' from 255.255.255.255:40446
```

If `bind` prints `127.0.0.1` for both processes, both picked instance 1 (stale mutexes from a running
game); set `RK_INSTANCE` explicitly.

### 6.2 Two game instances

1. Copy the mod into a **writable copy** of the game (never the Steam install):
   `powershell -ExecutionPolicy Bypass -File Tools\RK_DeterminismMod\install.ps1`
   (defaults to `instances\P1` and `instances\P2`).
2. Start P1, wait for the main menu, then start P2. Both must stay open.
3. Check each `RK_DeterminismMod.log`:
   * instance 1: `bind 0.0.0.0:40445 -> 127.0.0.1:40445`, `bind 0.0.0.0:40447 -> 127.0.0.1:40447`
   * instance 2: the same two lines with `127.0.0.2`
   * `instance id 1/2`, `ready: bind alias ...`
   * no `hook ... failed` lines.
4. **P1 clicks Host LAN**, sets up the match, and reaches the lobby.
5. **P2 clicks Join LAN** (Multiplayer -> Join, LAN tab). The list should show P1's game, with P1's
   player/host name. P1 is the recommended host because it owns the startup sockets; either copy can
   host in principle, but P1 is the tested order.
6. P2 selects it and joins; P1 starts the match.

What to look for in `RK_DeterminismMod.log` during discovery:

* on P2 (or whichever instance searches): `sendto bcast:40446 ... mirror=127.0.0.X:40446=4`
* on P1: `recvfrom 127.0.0.2:<port> -> 255.255.255.255:40446` (the query is rewritten the same way)
* on P1: `sendto bcast:40446 ... mirror=127.0.0.2:40446=4` (the status reply)
* on P2: `recvfrom 127.0.0.1:40446 -> 255.255.255.255:40446` (the reply that fills the list)

If the list stays empty:

| last log line | meaning |
|---|---|
| no `sendto bcast` at all | the browser never broadcast; check whether it queries `192.168.x.y:40446` instead - capture with `pktmon` and report the destination. |
| `sendto bcast` present, no `recvfrom` on the other instance | the mirror went to the wrong alias / both copies are instance 1. Check `instance id` lines. |
| query arrives on P1, reply mirrored, but P2 logs no `recvfrom` | the reply's destination is not the alias the browser is bound to; check for an unbound browser socket (the `EnsureBoundToAlias` line should appear). |
| `recvfrom ... -> 255.255.255.255` on P2 but the list is empty | the reply was accepted at socket level but the SB rejected it; check that the reply's port is 40446 (the rewrite covers the IP only). |
| the game shows the port modal | P2 did not get the alias bind; check for `bind` lines and `hook bind failed`. |

`logs\transport.log` will not help with discovery: it is the RUDP gameplay log (`[Network] Log=1`),
and the LAN browser exchange happens before any RUDP session exists. Use `RK_DeterminismMod.log`; for a
packet-level capture use `pktmon` filtered to UDP 40445-40447.

### 6.3 Join fails after the server is listed

The alias advertisement is on by default. If the build under test has it off, set
`RK_ADVERTISE_ALIAS=1`; this makes the QR2 status advertise the alias instead of the cached host IP
(section 3). The LAN list will then show `127.0.0.1` / `127.0.0.2` as the server address; that is
expected and connectable. Conversely, `RK_ADVERTISE_ALIAS=0` restores the stock advertisement.

---

## 7. Limits / unverified

* Only `255.255.255.255` is mirrored. A subnet-directed broadcast (`192.168.1.255`) is not. The game
  code sends the limited broadcast (`SB_SendQuery`, 0x70FED0; `\status\` string at 0x7e2344).
* The mod deliberately breaks real-LAN play while loaded: the game sockets only listen on loopback.
  Remove `winmm.dll` / `winmm_original.dll` to restore normal LAN play.
* Whether the join path uses the packet source or `localipN` is not proven end-to-end; section 3 and
  the `RK_ADVERTISE_ALIAS` switch cover both. The two-instance UI flow has not been clicked through by
  the agent - the socket-level round trip and the in-game bind/alias behaviour are verified.
* The game echoes its own broadcast back to the sending socket. The `recvfrom` hook deliberately does
  not rewrite that echo (source = own alias), so `SB_Think` ignores it. If a future build treats any
  reply as a server, this is the first thing to revisit.
* `timeGetTime` is the only WINMM import of `RK.exe`; the other four exports are insurance for
  third-party DLLs loaded into the process.

---

## 8. Address appendix

| address | meaning |
|---|---|
| 0x4057E0 | `Net_StartupPortCheck` - binds 40445/40447, owns the real sockets |
| 0x40589E / 0x4059A3 | the two bind calls |
| 0x72467B | clears `byte_80E5E6` on bind failure |
| 0x406632 | `NetSession_Construct` stamps `hostshort` (40445) on peer addresses |
| 0x70E370 | `Net_BindSocket` - 100-attempt +1 retry, `127.0.0.1 -> 0.0.0.0` |
| 0x70E090 | QR2 init - `gethostname` 0x70E24C, `gethostbyname` 0x70E257, fill 0x70E263 |
| 0x70F560 | `Net_FormatServerStatus` - `localipN` from `dword_8F0EA0` at 0x70F573 |
| 0x70FED0 | `SB_SendQuery` - builds `\status\` (string 0x7e2344) |
| 0x7102B0 | `SB_Think` receive loop - exact source match at 0x7102F3-0x710344 |
| 0x7299C9 | `CreateMutexA("Rising Kingdoms")` |
| 0x7299E7 | `FindWindowA("TermClass")` |
