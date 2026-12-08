# NET-10 — On-Disk Desync and Network Diagnostic Artefacts

Rising Kingdoms (2004), `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe`, image base `0x400000`, native x86 MSVC ~2003.
IDA 9.4 headless, **read-only** — no renames, no patches, no database save.
Game install examined read-only: `C:\Program Files (x86)\Steam\steamapps\common\Rising Kingdoms`.

Companion documents (read together with this one):

* `docs/network_architecture.md` — socket layer, RUDP, lockstep overview.
* `docs/net/tick-clock.md` — tick scheduler, `[TICKCHANGE]` field semantics.
* `docs/net/sync-hash.md` — hash construction, `[HASHES]` sub-hashes, `[SEEDS]`.
* `docs/net/command-stream.md` — command pump, `cmdidseed`, parse failures.
* `docs/net/desync-teardown.md` — what the client does *after* a desync (modal box, flag, teardown).

> Correction to earlier notes: `sub_405B10` **is not** the file writer itself. It is a `printf`-style
> front end to a *stream object* (`dword_8F35AC`) which is only created when `Config.ini` says so.
> The `%10d - …` network lines therefore do **not** appear on disk by default.

---

## 0. TL;DR — the complete artefact inventory

| # | Artefact | Path (relative to install dir) | Written by | Gate | File mode |
|---|---|---|---|---|---|
| 1 | Transport event log | `logs/transport.log` | `sub_405B10` via `dword_8F35AC` | `Config.ini → [Network] Log != 0` — **off by default** | `0x0E` |
| 2 | Desync report + full state dump | `logs/<HH-MM-SS>-<localIP>/desync.txt` | `sub_408270` (`LogDesync_WriteNetworkDesync`) | **none — always on** (needs `logs\` to exist, §1.1) | `0x1E` |
| 3 | Raw packet dump | `<LogPacketsFile value>- <localIP> -.log` | `sub_404600` → stream at `conn+0x154`, written from `sub_404CA0` | `Config.ini → [NetWork] LogPacketsFile` — **off by default** | `0x0E` |
| 4 | Script-triggered state dump | `desync_test.txt` (game root) | `sub_626590` (script native `Desync()`) | script VM only — **never in retail play** | `0x0E` |
| 5 | Crash report + minidump | `logs/<name>.log` + `logs/<name>.dmp` | `sub_726400` (SEH handler) | only on an unhandled exception | `CreateFileA(CREATE_ALWAYS)` |
| 6 | On-screen network console | (RAM, `dword_903B90`) | `sub_404060` / `sub_404090` | always created; echo flag hard-coded `1` | — |
| 7 | Tick history ring | (RAM, `unk_A6F1A4`) | `sub_6017D0` | always on, 20 000 slots | — |

Not produced by `RK.exe` (see §7): `Logs\vxlog.log`, `Logs\comp_out.txt`, `Logs\vxprofile.xml`.

---

## 1. Where files are written

### 1.1 Path root

All relative paths in the game are resolved by the **VXFile** layer (`0x6A5xxx`–`0x6B8xxx`), against the
**installation directory**, not the process CWD. Evidence:

* `sub_408270 0x4082A8` calls `off_80D7B8("logs/", <tag>)` and the desync file appears under the install.
* The same helper is used as `off_80D7B8("profiles", <name>)` at `0x5514CD` / `0x5515DE`, and the
  install already contains `profiles\noname\player.ini` — a directory the game itself created.

Two VXFile entry points matter:

| Symbol | Address | Signature | Meaning |
|---|---|---|---|
| `off_80D7A0` | ptr `0x80D7A0` → `sub_6A7500` | `(const char *path, int mode, void **err)` | **open a stream**; returns a C++ object whose `vtable+0x14` = `Write(buf,len,0)`, `vtable+0x08` = `Close(1)` |
| `off_80D7B8` | ptr `0x80D7B8` → `sub_6A7920` | `(const char *dir, const char *sub)` | **create directory** `dir/sub` |

`off_80D7B8` is called from 38 sites in the binary and every one passes a directory-shaped pair
(`"assets/entities","buildings"`, `"profiles",name`, `".","data"`, `"CurrentGame/","Conversations"`, …).
`sub_408270` passes `("logs/", <tag>)`, i.e. **it asks for `logs/<tag>/`**.

The dispatch was traced end-to-end: `off_80D7B8` → `sub_6A7920` → `(*(vtbl+0x1C))(obj, dir, sub)` →
`sub_6E40F0(dir, sub)`, which rejects a `sub` containing `\` or `:` (`0x6E41xx`), concatenates
`dir + "\" + sub` and calls **`CreateDirectoryA(path, NULL)`** at `0x6E4235` — the only
`CreateDirectoryA` call site in the binary. That is **one level per call**, no recursion: the parent
must already exist.

> **The install has no `logs\` directory and nothing in `RK.exe` creates it.** `sub_726400` only asks
> for `logs/<tag>` at boot (`0x726468`), which fails when `logs` is absent. Consequence: on a stock
> install the desync open at `0x408322` returns `NULL`, and because the whole body of `sub_408270` is
> inside `if (stream != 0)` (`0x40832D jz 0x40839E`), **the report is silently skipped** — you still get
> the modal box and `byte_8F35C9`, but no `desync.txt` at all.
>
> **Create `<install>\logs\` by hand before a diagnostic session.** `transport.log` and the packet log
> stay in the install root / their configured prefix and do not need it.


### 1.2 `logs/transport.log` — the network event log

Construction, `sub_406230` (transport constructor):

```c
// 0x406519..0x40652F  — read Config.ini [Network] Log
v = 0;                                     // default: logging OFF  (0x40652B mov [var_208], ebx)
sub_6ADFE0(config, "Network", "Log", &v);  // section / key / out  (0x406522 / 0x40651D)
...
// 0x406A6E..0x406A86
if (v != 0)
    dword_8F35AC = off_80D7A0("logs/transport.log", 0x0E, 0);   // 0x406A74/0x406A7A/0x406A7D
```

* Key string `"Log"` at `0x7B832C` (pointer `off_7B832C` → text `0x676F4C`), section `"Network"` pushed at `0x406522`.
* Path string `"logs/transport.log"` at `0x7B8530`, pointer `off_8091B0`.
* The value is parsed as a decimal/`0x` integer by `sub_6ADFE0`; any non-zero value enables.
* Handle is a **global**, `dword_8F35AC` (`0x8F35AC`), zero-initialised → logging is off unless configured.

Lifetime:

| Event | Code | Effect |
|---|---|---|
| open | `0x406A7D` | file created/opened, mode `0x0E` |
| first bytes | `0x406AA0..0x406B08` | loop over the 8 bind addresses: `sub_405B10(" ")` + `sub_405B50(addr)` → a single line of local IPs |
| write | `sub_405B10 0x405B10` | `vsprintf(byte_81ECD0, fmt, va)` → `(*(vtbl+0x14))(dword_8F35AC, buf, len, 0)` |
| close | `0x406C69..0x406C7A` in `sub_406BA0` | `(*(vtbl+0x08))(dword_8F35AC, 1)`, then `dword_8F35AC = 0` |

Because the transport object is constructed once per match (`sub_539380 0x53941B`), `transport.log` is
a **per-match** file, re-created on each match start.

### 1.3 `logs/<tag>/desync.txt` — the desync report

`sub_408270` (`LogDesync_WriteNetworkDesync`) builds the path in three steps (raw disassembly, so the
argument shuffling is unambiguous):

```asm
004082A7  push  eax                      ; tag  (std::string data of unk_81D6CC)
004082A8  push  offset aLogs             ; "logs/"                          (0x7B8010)
004082AD  call  off_80D7B8               ; VXFile_MakeDir("logs/", tag)

004082B3  push  offset unk_81D6CC        ; &tag
004082B8  mov   ecx, offset aLogs        ; "logs/"
004082C1  call  sub_409020               ; -> std::string = "logs/" + tag
004082C9  mov   edi, offset aDesyncTxt   ; "/desync.txt"                    (0x7B8005)
004082D9  call  sub_4090C0               ; -> std::string = previous + "/desync.txt"
0040831F  push  1Eh                      ; mode = 0x1E
00408322  call  off_80D7A0               ; open
```

`sub_409020` and `sub_4090C0` are `std::string` append helpers: `sub_409020` copies `"logs/"` into a
temporary and calls `sub_405620` (append whole string) with `&unk_81D6CC` as the source; `sub_4090C0`
calls `sub_405520` (append `n` bytes) to attach `"/desync.txt"`. Net result:

```
logs/  +  <tag>  +  /desync.txt
```

**The dynamic middle component is `<tag>`, the global log tag `unk_81D6CC` (a `std::string` whose
control block lives at `0x81D6CC`: buffer at `+0x04`, size at `+0x14` (`0x81D6E0`), capacity at
`+0x18` (`0x81D6E4`)).** It is *not* a player name, a slot, or a map name. It is built by
`sub_729E70` (`LogTag_Append`) out of two calls:

| When | Caller | Value appended |
|---|---|---|
| process boot (`_WinMain` → `sub_729990` → `sub_7248C0 0x729A13`) | `0x7248C0` | `_strtime()` → `"HH:MM:SS"` with every `':'` replaced by `'-'` (`0x7248C0..0x7248E8`) |
| match start (transport ctor `sub_406230`) | `0x4069C9` | the transport's **local bound IP**, from `WSAAddressToStringA` with the `":port"` cut at `':'` (`0x406966..0x40698D`) |

`sub_729E70` (0x729E70) is:

```c
if (!g_logTag.empty())                       // 0x729E8E: size != 0
    append(g_logTag, "-", 1);                // 0x729EA1 sub_405520(1, &g_logTag, "-")
append(g_logTag, value);                     // 0x729EB9 sub_405620(&g_logTag, &value)
```

so the two values are joined with `-`. Result for a normal networked session:

```
logs/21-04-49-192.168.1.5/desync.txt
   ^boot time ^local IP
```

Caveats:

* A second match in the same process appends another `-<ip>` (the tag only grows).
* A single-player / never-networked process keeps only the boot time.
* The boot-time part is the **process start** time, not the match start time.

`desync.txt` is opened **unconditionally** — there is no config key, there is no `#ifdef` and there is no
`byte_8F35C9` guard in front of it. If a hash mismatch is reported, an attempt is made to create the
file. The only condition is the open succeeding, which needs `logs\` to exist (§1.1) — otherwise the
entire report is dropped without a word.

Rest of `sub_408270`, in order:

| Address | Action |
|---|---|
| `0x408331` | `sprintf(Buffer, "[DESYNC]\nTick=0x%08x\nHash=0x%08x\nComparedTo=0x%08x\n", tick, localHash, peerHash)` (fmt at `0x7B7FD0`) |
| `0x408366` | `Write(Buffer)` |
| `0x408376` | `(*(dword_8F3730->vtable + 0x90))(dword_8F3730, stream)` — the full state dump (§3) |
| `0x408386` | `Close(1)` |
| `0x408399` | `sub_729EF0(0, path)` — **file-copy** helper: builds a destination name containing `"DEBUG"` + `".txt"` and streams the file through `sub_6AA420`/`sub_6AA4E0`/`sub_6AA5A0`. Destination details **UNVERIFIED**. |
| `0x40840B` | console: `"\r\n "` + `"Desync detected."` (fmt `0x7B7FBC`) |
| `0x40843x` | `sub_60C2C0(*(dword_8E2934), "The game instances have become inconsistent.")` (call at `0x408445`) |
| `0x408459` | `sub_6CB650(0)` → `MessageBoxA(NULL, text, "DESYNC", MB_OK|MB_TOPMOST)` |
| `0x40846C` | `byte_8F35C9 = 1` (see `desync-teardown.md`) |

### 1.4 `<prefix>- <ip> -.log` — the raw packet dump

A **second, independent** logging facility lives on the per-connection object, not on the transport
global. `sub_404600` is called from exactly one place — `0x404279` inside `sub_404150`, the 352-byte
connection constructor that `sub_406230` allocates for the local endpoint:

```c
sub_6AD3C0(parser, 32, 128, ...);                       // fresh Config.ini parser
if (off_80D7A0("Config.ini", 0xC1, &err))               // 0x404651
    err = sub_6AD8A0(stream, &parser);
...
v = sub_6ADF80("NetWork", parser, "LogPacketsFile");    // 0x4046xx, string at 0x7B7E94
if (v) {
    str = std::string(v);
    sprintf(Buffer, "- %u.%u.%u.%u -.log",                // fmt 0x7B7E80
            HIBYTE(ip), BYTE2(ip), BYTE1(ip), ip);        // ip = ntohl(*(DWORD*)(conn+280))
    append(str, Buffer);
    *(DWORD*)(conn + 0x154) = off_80D7A0(str, 0x0E, &err);   // 0x40470x
}
```

* Section literal `"NetWork"` at `0x7B7EA4`, key `"LogPacketsFile"` at `0x7B7E94`.
* The name is the config value used **verbatim as a prefix**, then `- a.b.c.d -.log`.
  With `LogPacketsFile=logs/packets` you get `logs/packets- 192.168.1.5 -.log`.
* `conn+0x154` (`a1+340`) is the stream used all over `sub_404CA0` (`Net_QueuePacket`) and
  `sub_406100` (datagram dumper). Contents are listed in §4.

### 1.5 `desync_test.txt`

See §5.

### 1.6 `logs/<name>.log` + `logs/<name>.dmp` — crash report

`sub_726400` is reached from an SEH handler inside the main module (`sub_729990 0x729D45`, with
`[ebp+ms_exc.exc_ptr]` as the first argument) and never returns normally — it ends in `_exit`
(`0x726B25`). It is the **unhandled-exception / shutdown report writer**:

| Address | Action |
|---|---|
| `0x726463` | `off_80D7B8("logs/", <tag>)` — attempts to create the log directory (one level; fails when `logs` is absent) |
| `0x726624` | `sub_6B8630(exceptionRecord, <name>)` → `MiniDumpWriteDump` (DbgHelp) → `logs/<name>.dmp` |
| `0x726671`..`0x7267B6` | builds the text report through `sub_6A5940` into the global buffer `off_80A8B0` |
| `0x7268FB` | `sub_6A65D0(<name>)` → writes the accumulated buffer to `logs/<name>.log` |
| `0x726A9C`..`0x726AEE` | `sub_6C70F0` + `strchr('/')` + `sub_729EF0` — copies the report to a second (map-derived) name |

Report lines (format strings at the addresses in brackets):

```
Build number %d.%02d.%02d           (dword_80E5E0 packed version)
Game time: %d                       (sim+1100 = gametime, ms)
Number of human players: %d
Sync handles %d, async handles %d
Editor
Adventure/scenario: %s
Current map: %s
Last savegame loaded: %s
Last savegame loaded version: %d
Savegame version of this build: %d
Last map loaded: %s
```

`.log` and `.dmp` suffixes are the constants at `0x7E3BB8` and `0x7E3BB0`; the base name is derived at
runtime from the current game/map context — exact form **UNVERIFIED**.

Relevance: the desync path (`byte_8F35C9 = 1`) leads to a teardown that can crash. If the client dies
after the desync box, `logs/<name>.log` + `.dmp` are written **next to** the `desync.txt` directory and
carry the exact game time and player count at the moment of death.

---

## 2. `transport.log` — line catalogue and decoder

Every line is written by `sub_405B10(fmt, …)` unless noted. `%10d` is **always**
`GetTickCount() - dword_8F35B0`, where `dword_8F35B0` (`0x8F35B0`) is the `GetTickCount()` captured the
first time the tick machine runs (`sub_407500 0x40753E`, guarded by `a1+84 == 0`). It is therefore
"milliseconds since the first tick of this match", not wall-clock.

| # | Line (format string @ address) | Site | Field meaning |
|---|---|---|---|
| 1 | `" "` then `sub_405B50` `"%d.%d.%d.%d"` | `0x406AA0..0x406B08` | one blank-separated list of the 8 configured local bind addresses; written once at open |
| 2 | `"**********************************\n"` | `0x406C10`, `0x406C33` | separator around the NACK summary in the destructor |
| 3 | `"nacks: %u,  (per second: %f)\n"` | `0x406C29` | total NACKs sent, and NACKs/ms×1000 over the session |
| 4 | `" >>>ADVANCE TICK CALLED IN WRONG TIME.\n The game *will* desinc.<<<"` | `0x40757A` | `sub_407500` entered before the previous tick finished — **a guaranteed divergence**; treat as a smoking gun |
| 5 | `"%10d - PEER DELAY - tick %d - %d.%d.%d.%d - realtime delay %u \n"` | `0x407758` | `ts, tick, peer IP, (tickStart − (arrival − pts))` — how late the peer's data arrived, ms |
| 6 | `"%10d - BAD COMMAND READ FROM STREAM - tick %d - %d.%d.%d.%d\n"` | `0x4077BD` | the command stream contained a record that failed to parse; `tick`, peer IP |
| 7 | `"===========================================\n"` | `0x407A90` | separator emitted on the exception/abort path of `sub_407500` |
| 8 | `"%10d - AdvanceTick - tick %d - pts. %d - sug. %d - del. %d \n"` | `0x407AB6` | `ts, tick, own tick figure, suggested (slowest peer), delay` — the scheduler decision for this tick |
| 9 | `"%10d - DATA RECVD. - tick %d - %d.%d.%d.%d \n"` | `0x407DEB` | a reliable DATA frame arrived; `tick` = the frame's tick, then sender IP |
| 10 | `"%10d - NACK RECVD. - tick %d - FROM %d.%d.%d.%d (%d) - REGARDING - %d.%d.%d.%d (%d)\n"` | `0x407EFB` | NACK received; `tick`, sender IP + slot, the IP/slot it refers to |
| 11 | `"%10d - DATA SENDRP - tick %d - "` + IP + `" - REGARDING - "` + IP + `"\n"` | `0x407F46`, `0x407F56`, `0x407F6A` | a stored frame was **re**-sent in answer to a NACK, with both endpoints |
| 12 | `"%10d - NACK SEND   - tick %d - "` + IP + `"\n"` | `0x406FFE`, `0x407028` | we asked a peer for `tick` again |

Reading rules:

* Lines 9–12 are the *only* record of the RUDP conversation. A desync with no `DATA RECVD.`/`NACK`
  traffic in the 5 s before it is a **local** divergence (not a lost packet).
* Line 4 (wrong-time advance) is fatal and precedes most "real" desyncs by a tick or two.
* Line 6 marks a corrupt command record — see `command-stream.md` §6: the desync detector only sees the
  consequence, one or more ticks later.
* The file does **not** contain `[TICKCHANGE]`; that goes to the in-memory ring (§3.6).

Other sinks to the *same* conio-style API:

| Symbol | Address | Behaviour |
|---|---|---|
| `sub_4040C0` | `0x4040C0` | lazily allocates the 0x40A8-byte console object into `dword_903B90`, returns it |
| `sub_404060` | `0x404060` | `vsprintf(console+8, fmt, …)` + `sub_69E6B0` (no repaint) |
| `sub_404090` | `0x404090` | `vsprintf(console+8, fmt, …)` + `sub_403FC0` (repaint) |
| echo gate | `console+0x40A3` = `0x907C33` | set to **1 unconditionally** in the constructor `0x403FAA`; never written again |

So the on-screen network console needs no switch; only its visibility (a UI/window concern) does.

---

## 3. `desync.txt` — full document structure

`sub_408270` writes the header itself and then calls `(*(dword_8F3730->vtable + 0x90))(sim, stream)`.
`dword_8F3730` is the active simulation object; its primary vtable is `off_7C6278`, installed by
`sub_50DBB0 0x50DC48`, and `0x7C6278 + 0x90 = 0x7C6308` contains **`sub_50A610`**. That same slot is
used by `sub_626590` (§5), so both files get the same dump.

`sub_50A610` emits, in this order:

| Block | Format string | Address | Called function |
|---|---|---|---|
| `[GAMETIME]` | `"\n[GAMETIME]\ngamespeed = %d\ngametime = %08x\ngametimetickstart = %08x\ngametimetickend = %08x\npaused = %d\n"` | `0x7C70F8` | inline |
| `[CMDPUMP]` + command lists | `"\n[CMDPUMP]\ncmdsprocessed = %08x\n"` / `"\nLocal Commands\n"` / `"\nNet Commands\n"` / `"cmd%d = id(%d),player(%d)\n"` | `0x7C4DBC` / `0x7C4DA8` / `0x7C4D98` / `0x7C4E7C` | `sub_4E9800`, `sub_4E8B70` |
| `[SEEDS]` | `"\n[SEEDS]\ncmdidseed = %08x\nsyncseed = %08x\n"` | `0x7C6864` | inline |
| `[HASHES]` + `[HASHHISTORY]` header | see §3.4 (`0x7C6CF0`) | `0x7C6CF0` | `sub_511960` |
| tick-history ring | raw ring slots | — | `sub_6017F0` |
| per-object dumps | `"\n[%s]\n"` | `0x7C6890` | `sub_50F0F0` |

### 3.1 Header

```
[DESYNC]
Tick=0x........
Hash=0x........
ComparedTo=0x........
```

| Field | Source | Meaning |
|---|---|---|
| `Tick` | 1st arg of `sub_408270` from `0x407D60` | the tick that just **completed minus one** — `doneTick` is `*(a1+120)` read *before* the record for `fromTick` is copied in (see `tick-clock.md` §4). The hash actually compared is `H(fromTick)`. |
| `Hash` | `*(a1+124)` = `H(fromTick)` | **our** state hash for that tick: XOR of `dword_A6F1C8..dword_A6F1E8` (9 dwords) |
| `ComparedTo` | `peerHash[slot]` from the 3-deep ring | the peer's hash for the same tick |

The comparison itself, `0x407C73..0x407C90`, is:

```c
for (slot = 0; slot < 8; slot++) {
    if (!(activeMask & (1 << slot))) continue;
    if (localHash != peerHash[slot])
        sub_408270(tick, localHash, peerHash[slot]);     // 0x407D60 — the only caller
}
```

Both sides of a mismatch normally detect it independently (each compares the other's value), so
**collect `desync.txt` from every peer and diff the blocks below**.

### 3.2 `[GAMETIME]`

| Field | Offset in sim object | Meaning |
|---|---|---|
| `gamespeed` | `+1080` (`0x438`) | speed multiplier; `duration * gamespeed / 1000` (1000 = 1×) |
| `gametime` | `+1100` (`0x44C`) | simulation clock, milliseconds since match start (game time, not wall clock) |
| `gametimetickstart` | `+1104` (`0x450`) | value of `gametime` at the start of the current tick deadline |
| `gametimetickend` | `+1108` (`0x454`) | value the sim is allowed to run up to for this tick |
| `paused` | `+1076` (`0x434`) | pause flag (byte) |

A `paused=1` desync report is a desync that fired while the sim was frozen — usually the residue of a
desync detected just before the pause.

### 3.3 `[CMDPUMP]` — which commands each side executed

```
[CMDPUMP]
cmdsprocessed = %08x          <- *(cmdPump+0)
Local Commands
cmd0 = id(%d),player(%d)      <- local command queue, 16 player buckets
...
Net Commands
cmd0 = id(%d),player(%d)      <- network-received command queue
...
```

* `id` = command-type id (`command-stream.md` §3) — a mismatch of ids at index *n* localises the
  divergence to a single command record.
* `player` = the owning player slot.
* `cmdsprocessed` = the pump's counter (`*(this+0)`, i.e. `CVXGame+0x240`).

Diagnostic use: if `Local Commands` differ between two machines while `Net Commands` agree, the input
was accepted locally but diverged afterwards. If `Net Commands` differ, the command never arrived or
was dropped by the NACK path — look at `transport.log` lines 9–12 for that tick.

### 3.4 `[SEEDS]`

| Field | Source | Meaning |
|---|---|---|
| `cmdidseed` | `*(sim+512)` (`0x200`) | monotonic command-**id** ordinal counter — not an RNG state despite the name |
| `syncseed` | `(*(sim+0x494)->vtable[4])(sim+0x494)` | Park–Miller RNG state (multiplier 16807) used by the simulation |

`syncseed` must match on every peer at the same tick. A mismatch here means the divergence started at
match setup (`command-stream.md` §8, `sync-hash.md` §6.2) — checking `[SEEDS]` first saves you from
reading 20 000 tick lines.

### 3.5 `[HASHES]` — the sub-hash breakdown

```
[HASHES]
slots = %08x
threads = %08x
pathfinder = %08x
exploration = %08x
scriptstate = %08x
netcmds = %08x
extrahash = %08x
aihash = %08x
hashofthehashes = %08x
```

Source (`sub_511960`, args `a1[2..10]`, fmt `0x7C6CF0`):

| Field | Per-subsystem hash |
|---|---|
| `slots` | per-player slot data |
| `threads` | script coroutine/thread table |
| `pathfinder` | pathfinder cache |
| `exploration` | fog-of-war / explored mask |
| `scriptstate` | scenario script VM state |
| `netcmds` | the network command queue |
| `extrahash` | auxiliary hash |
| `aihash` | AI state |
| `hashofthehashes` | `a1[9]^a1[8]^a1[7]^a1[6]^a1[5]^a1[4]^a1[3]^a1[2]^a1[10]` — the aggregate of everything above |

`hashofthehashes` is the single number to compare first: equal on both machines → the divergence is in a
subsystem **not** covered here (look at the object dumps of §3.7); different → walk the sub-fields top to
bottom. Whether it is numerically equal to the `Hash=` of the `[DESYNC]` header is **UNVERIFIED** — the
header is `conn+124` (XOR of `dword_A6F1C8..dword_A6F1E8`, `0x4078A7`) while this block is computed by
`sub_511960` over a different object, so treat them as two independent aggregates.

**This is the most useful block in the file.** Diffing it between two peers tells you *which
subsystem* diverged:

| Divergent field | Where to look |
|---|---|
| `slots` | unit/building state — damage, HP, orders; cross-check `[CMDPUMP]` |
| `pathfinder` | movement/pathing nondeterminism, blocked-cell differences |
| `exploration` | fog-of-war reveals (vision radius differs → a unit position differed earlier) |
| `scriptstate` | scenario script RNG / AI script branch |
| `netcmds` | the command queue itself — a lost/duplicated record |
| `aihash` | AI decisions; usually a *consequence* of a `pathfinder`/`slots` divergence |
| `threads` | script coroutine ordering |
| `hashofthehashes` | the aggregate — compare it first; see the note above |

### 3.6 `[HASHHISTORY]` — the last 20 000 diagnostic lines

`[HASHHISTORY]` is only a header. Immediately after it, `sub_6017F0(stream, &unk_A6F1A4)` dumps the
in-memory ring buffer, oldest → newest.

* Ring object: `unk_A6F1A4`, constructed by `sub_601710(&unk_A6F1A4, 0x4E20)` from the CRT static
  initialiser at `0x7A8751` → **capacity 20 000 entries**, 28 bytes each.
* Producer: `sub_6017D0` (`0x6017D0`) formats into `byte_8D5130` (`sub_6A6770` = vsprintf) and copies
  into slot `(a1[5] + i) % a1[4]`.
* The same ring receives `[TICKCHANGE]` lines (`sub_407500 0x407C50`) and `CVXCmdPump::Tick()` lines
  (`sub_4E9480 0x4E94D8`).

`[TICKCHANGE]` format (`0x7B8100`), arguments from the pushes at `0x407C3C..0x407C45`:

```
[TICKCHANGE] Time=%d(%d + 0), Duration=%d, hash=0x%x
```

| Field | Source | Meaning |
|---|---|---|
| `Time=` | `sim+1100` (`gametime`) | simulation clock at the tick change, ms |
| `(%d + 0)` | `conn+84` after the increment | the tick number **about to be simulated** (the `+ 0` is a literal in the format) |
| `Duration=` | local `v64` | tick length chosen for that tick, ms (ramp table for tick < 10, then clamped IIR) |
| `hash=` | `conn+88` | local hash of the new tick — the same value that later becomes `Hash`/`ComparedTo` |

How to read it on a failing match:

1. Find the last `[TICKCHANGE]` line. Its `hash` must equal the `ComparedTo` reported by the **other**
   machine at the same tick number.
2. Walk backwards: the first tick N where the two history lists disagree is the tick where state
   diverged (the `[DESYNC]` header only names the tick where it was *detected*).
3. `Duration` pinned at `MinTickSize`/`MaxTickSize` (default 100/2000) around tick N means the link
   stalled there — correlate with `transport.log` lines 5/9/10/11.
4. A `Time` that stops advancing means `paused=1`.

### 3.7 Per-object dump

`sub_50F0F0` walks the global object registry `dword_895128` (stride 4, bound `0x30D40`) and for each
live object writes `"\n[%s]\n"` (class name from its vtable) followed by `(*(obj->vtable[2]))(obj, stream)`.
This is the "everything else" tail: world, players, AI, particles. It is where you look when `[HASHES]`
points at a subsystem the named blocks do not cover.

---

## 4. The raw packet log (`<prefix>- <ip> -.log`)

Written from `sub_404CA0` (`Net_QueuePacket`) into the stream at `conn+0x154`, only if
`[NetWork] LogPacketsFile` was set. All writes go through `vtable+0x14` (Write).

| Line | Address | Field meaning |
|---|---|---|
| `"\nData tagged %u masked: %02x\n"` | `0x404D34` | `%u` = the packet's tag/tick, `%02x` = `*(BYTE*)(conn+264) & mask` — the per-slot control mask for this packet |
| `"CONTROL HEADER\n"` | `0x404E20` | the control byte was set (acked/flag bit 1) |
| `"NACK HEADER\n"` | `0x404E6D` | a NACK range byte is present in the packet |
| `"ANSWER HEADER\n"` | `0x404EBA` | an ACK/answer byte is present |
| `"DATA PACKET %u\n"` | `0x404F16` | a command payload of `%u` bytes is appended |

There is **no hex dump of the payload** in this file — only the headers and payload lengths. To see
payload bytes you need the on-screen console datagram dumper (`sub_406100`, enabled by
`[Network] DebugDumpTick`, §8).

---

## 5. `desync_test.txt`

`sub_626590` in full:

```c
int sub_626590()                       // 0x626590
{
  v0 = off_80D7A0("desync_test.txt", 0x0E, 0);       // 0x626595, literal at 0x7D48A8
  (*(dword_8F3730->vtable + 0x90))(dword_8F3730, v0); // same sub_50A610 dump as desync.txt
  if (v0) (*(v0->vtable + 8))(v0, 1);
  return 0;
}
```

* File: `desync_test.txt` in the **install root** (no `logs/`, no tag subdirectory), mode `0x0E`.
* Contents: exactly the state dump of §3.1–§3.7 **minus the `[DESYNC]` header** — it starts at
  `[GAMETIME]`. Useful to snapshot a healthy match for comparison.
* Reachability: registered as a **native script function**:

```asm
0062A105  push offset aVoid            ; "void"       <- return type
0062A10A  push offset aDesync_0        ; "Desync"     <- script name
0062A10F  push offset sub_626590       ; callback
0062A114  call sub_61BCF0              ; ScriptVM_RegisterNative
```

`sub_61BCF0` is the script-VM native registrar (197 call sites, alongside `selu`, `selb`, `selsq`,
`PFPersist`, …). So the file is produced only when a **scenario script calls `Desync()`**.

* Retail reachability: a full-text scan of the install (all files < 200 MB, including `Packs/*.pak`,
  `Scenarios/`, `adventures/`) finds **zero** occurrences of `Desync(`. Nothing in the shipped content
  calls it. It is a developer/test hook.
* A debug console path is **UNVERIFIED** — no console command table entry for it was found; the only
  registration is the script-native one.

Practical consequence: `desync_test.txt` is a *manual* diagnostic. A mod can call it from a hotkey, but
it will never appear spontaneously.

---

## 6. `desync_hash` — a unit/class definition attribute, not a config key

`xrefs to 0x7CAD3C ("desync_hash")` → exactly one site: **`0x56E357` in `sub_56D3F0`**.

`sub_56D3F0` is the **class/unit-type definition parser** (`this` is a class descriptor; it dereferences
`*(this+432)`, walks the attribute list, and reads 40+ different keys through `sub_56D270(name)`:
`maxhealth`, `max_energy`, `speed`, `sight`, `range`, `min_range`, `air_range_add`, `radius`,
`attack_duration`, `formation_priority`, `rotation_time`, `target_factor`, `fly_range`, `flying`,
`max_army`, `can_be_selected`, `invisible_under_fog`, `summoned_unit`, `legendary`, `ai_ignore`,
`slot%d_active`, …).

The `desync_hash` read:

```asm
0056E357  push offset aDesyncHash      ; "desync_hash"
0056E35C  mov  [ecx+4], bl
0056E35F  call sub_401B20              ; std::string("desync_hash")
0056E364  call sub_56D270              ; lookup in the current definition
0056E369  cmp  eax, ebx                ; found?
0056E36B  setnz dl
0056E377  mov  [ebp+632h], dl          ; ebp == this  (0x56D40D: mov ebp, ecx)
```

so the value is stored as a **byte at `classdef+0x632`** (1586).

Consumers of that byte:

| Site | Code |
|---|---|
| `0x40AE8E` (`sub_40AE50`, unit-instance ctor) | `al = *(type+1586); if (al == 1) …` then `sub_620090(sound, …, bool, bool)` — both booleans are `setz` of the same compare (`0x40AEA0/0x40AEA5`) |
| `0x51FE2B`, `0x51FE4A` (`sub_51FE10`) | `cmp byte ptr [type+1586], 1` before calling `sub_620090` |
| `0x520355`, `0x52042F` | `cmp byte ptr [ecx+632h], 1` |
| `0x57A335` | `cmp byte ptr [eax+632h], 1` |
| `0x40AE50`, `0x4FE72A`, `0x52C916`, `0x547898`, `0x567277`, `0x57850A`, `0x5CBA15`, `0x6355E8` | `mov al, [reg+632h]` — same accessor pattern on other class hierarchies |

**Answer to the question: it is an XML attribute**, not a save-game field, not a replay field and not a
config setting. On-disk proof (§7):

```xml
<class id="Feedback" cpp_class="CVXScriptObj" parent="Object"
       entity="assets/entities/visuals/Feedback/Feedback.ent.xml">
  <static_int desync_hash="0"/>
</class>
```

`Packs/data.pak`, line 10 752. It sits on the **`Feedback` base class** — the visual effect /
particle feedback objects — and is inherited by every subclass. Read as intended, `desync_hash="0"`
tells the engine that objects of this class **do not contribute to the desync hash** (they are
cosmetic and legitimately nondeterministic); any other value includes them. That reading is
**INFERRED** from the placement on the `Feedback` class together with the `== 1` test at every
consumer — the exact hash-side test is not among the code traced.

* Owner: the class-descriptor object parsed by `sub_56D3F0`, consumed at instance construction
  (`sub_40AE50` / `sub_51FE10`).
* Exact hash-side consumption (i.e. where `+0x632` suppresses object serialisation into the hash) is
  **UNVERIFIED** — the reported hash at `0x4078A7` is a plain XOR of nine seed dwords
  (`dword_A6F1C8..dword_A6F1E8`), so the flag almost certainly masks *which objects contribute* to
  those state dwords, one level below the code I traced.

Practical use: if you are diffing a desync and a cosmetic particle entity is the only difference, check
whether its class has `desync_hash="0"` — those are *supposed* to be ignored.

---

## 7. On-disk evidence

Full recursive scan of the install (all files, all subdirectories):

```
C:\Program Files (x86)\Steam\steamapps\common\Rising Kingdoms\
    Logs\comp_out.txt      110 005 bytes   2026-11-01 21:04:05
    Logs\vxlog.log             130 bytes   2026-11-01 21:04:05
    Logs\vxprofile.xml         155 bytes   2026-11-01 21:04:50
```

* **No `logs\` directory exists** (lower-case, the one `RK.exe` writes).
* **No `desync.txt`, no `desync_test.txt`, no `transport.log`, no `*.log` packet dumps, no `*.dmp`.**
* Zero pre-existing desync artefacts. Nothing to salvage from this install — the user must reproduce the
  failure with logging enabled (§8).

### 7.1 `Logs\vxlog.log` — verbatim

130 bytes, no trailing newline, CRLF line endings:

```
0D 0A 20 45 6D 70 74 79 20 6F 72 20 69 6E 76 61 6C 69 64 20 64 69 72 65 63 74 6F 72 79 20
73 70 65 63 69 66 69 65 64 20 66 6F 72 20 43 56 58 43 6F 6E 76 52 65 67 69 73 74 72 79 3A
3A 4C 6F 61 64 0D 0A 20 45 6D 70 74 79 20 6F 72 20 69 6E 76 61 6C 69 64 20 64 69 72 65 63
74 6F 72 79 20 73 70 65 63 69 66 69 65 64 20 66 6F 72 20 43 56 58 43 6F 6E 76 52 65 67 69
73 74 72 79 3A 3A 4C 6F 61 64
```

As text:

```

 Empty or invalid directory specified for CVXConvRegistry::Load
 Empty or invalid directory specified for CVXConvRegistry::Load
```

Both lines are the same message. The literal lives in `RK.exe` at `0x7C56DC`
(`"Empty or invalid directory specified for CVXConvRegistry::Load"`), referenced from
`sub_4F88C0 0x4F89A4`. It reports that a **conversation/asset registry** directory was empty — a benign
asset-lookup warning, produced twice (two registry objects). It is unrelated to networking.

### 7.2 `Logs\comp_out.txt`

110 KB of script-compiler output: one line per warning/error, e.g.

```
GetClassInt('Darkling_GoldSpirit','gold_returned')

GetClassInt('Forester_Mage_Tower','support_points')

data/subai/object_idle.vs

data/GameScripts/default_win.vs
```

This is the **`.vs` script compile log** (missing class constants and the file being compiled). Not a
network artefact, but it is the only large log the game leaves behind, and it confirms that scenario
scripts are compiled from `data/GameScripts/*.vs` — the same VM that exposes the `Desync()` native.

### 7.3 `Logs\vxprofile.xml`

```xml
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="profile.xsl"?>
<profile>
<global>
<total>         0</total>
<mhz>1</mhz>
</global>
</profile>
```

A profiler sample dump (zero samples collected). Not network related.

### 7.4 Note on `config.ini`

The shipped `Config.ini` in this install is **LZIS-compressed** (magic `4C 5A 49 53` = `"LZIS"`), not
plain INI text. The VXFile open chain (`sub_6B8890`: try the `"Pack"` handler with mode `0x41`, check
magic, fall through to the physical handler) auto-detects containers, so a plain-text replacement is
normally still read — **UNVERIFIED**, and back the file up before trying.

---

## 8. Minimum switch set to capture a full desync trace

### 8.1 What you get for free (no configuration at all)

* `logs/<HH-MM-SS>-<ip>/desync.txt` is written on a desync with no configuration at all, including
  `[GAMETIME]`, `[CMDPUMP]` (both command queues), `[SEEDS]`, `[HASHES]` (all sub-hashes) and up to
  20 000 lines of `[TICKCHANGE]` history. **This alone solves most desync investigations** — provided
  `<install>\logs\` exists (§1.1).
* The on-screen network console (`dword_903B90`) always echoes — no flag.

### 8.2 To also get the transport event log

Add to `Config.ini` in the install directory:

```ini
[Network]
Log=1
```

| Item | Evidence |
|---|---|
| file | `logs/transport.log` (`0x7B8530`, `off_8091B0`) |
| section | `"Network"` pushed at `0x406522` |
| key | `"Log"` at `0x7B832C` → `0x676F4C` |
| parse | `sub_6ADFE0(config, "Network", "Log", &v)`, default `0` at `0x40652B` |
| effect | `0x406A72..0x406A86`: `if (v) dword_8F35AC = open(...)` |

### 8.3 To also get a raw packet log

```ini
[NetWork]
LogPacketsFile=logs/packets
```

> The two keys live under **different spellings** in the binary: `"Network"` for `Log` (`0x406522`)
> and `"NetWork"` for `LogPacketsFile` (`0x7B7EA4`). The INI reader contains no case-folding in
> `sub_6AD8A0`/`sub_6ADFE0`, so use each spelling verbatim rather than assuming they are equivalent.

Produces `logs/packets- <localIP> -.log`. Evidence: `0x7B7EA4` (`"NetWork"`), `0x7B7E94`
(`"LogPacketsFile"`), fmt `0x7B7E80` (`"- %u.%u.%u.%u -.log"`), open at `0x4047xx`, mode `0x0E`.

### 8.4 Optional verbose keys (same `[Network]` section, read by `sub_406230`)

| Key | Global | Effect | Evidence |
|---|---|---|---|
| `MinTickSize` | `conn+0x3E8` | lower tick clamp ms (default 100) | `0x4063E6` |
| `MaxTickSize` | `conn+0x3EC` | upper tick clamp ms (default 2000) | `0x4063F1` |
| `DebugDumpTick` | `dword_8F35B8` (`0x8F35B8`) | while local tick < N, dump each datagram's header/ASCII to the **on-screen console** | `0x4073B4` → `sub_406100` |
| `PrintNacks` | `dword_8F35BC` (`0x8F35BC`) | non-zero → `sub_5DDA00("%u", packetCounter)` (developer stat readout) | `0x407151` |
| `DelayPercent`, `LambdaPercent`, `LambdaDelayPercent`, `BoundPercent`, `TickPercent` | `dword_8091B4..C4` | tick-scheduler weights | `0x406426..0x4064B1` |
| `mSecondsBeforeQuitInitial` | `dword_8091C8` | peer-eviction timeout, first offence | `0x4064C9` |
| `mSecondsBeforeQuitSubsequent` | `dword_8091CC` | peer-eviction timeout, later offences | `0x4064E1` |
| `MinNackTime` | `dword_8091D0` | minimum NACK retry spacing | `0x4064F9` |
| `FWDebugEnable` | stack flag | allocates the debug/firewall object `dword_8F35C0` | `0x4064FE` |

`DebugDumpTick` is the only switch that shows **payload bytes** — `transport.log` and the packet log
only record headers and lengths.

### 8.5 If `Config.ini` cannot be edited

Raising `Log` is a *read of one integer into a local, then one `if`*. Three mod-level options, cheapest
first:

1. **Patch the gate** — the two bytes of `0x406A72` (`jz short loc_406A8B`) → `90 90`. The log then
   always opens. (Not applied here — this analysis is read-only.)
2. **Set the global after construction** — once `dword_8F35CC` (the transport, written at `0x53941B`)
   is non-null, call the VXFile open yourself and store into `dword_8F35AC` (`0x8F35AC`):
   ```c
   typedef int (__cdecl *OpenFn)(const char*, int, void**);        // 0x6A7500
   int stream = ((OpenFn)0x006A7500)("logs/transport.log", 0x0E, 0);
   *(int*)0x008F35AC = stream;
   ```
   You lose only the boot-time address list.
3. **Hook `sub_405B10`** (`0x405B10`) and tee `vsprintf`'d lines to your own file. This also captures
   everything even if the game's own stream was never opened, and needs no writable `Config.ini`.

For the **tick history** there is no switch at all — it always lives in `unk_A6F1A4`. A mod that wants it
outside a desync can call `sub_6017F0(stream, &unk_A6F1A4)` on demand (signature: stream in `edi`,
ring in `esi`).

### 8.6 Checklist for one failing match

0. **Create `<install>\logs\`** (the game does not create it; without it the desync report is silently
   discarded — see §1.1).
1. Back up `Config.ini`; add `[Network] Log=1` (and optionally `[NetWork] LogPacketsFile=logs/packets`).
2. Launch the game **once per machine** so each gets its own `logs/<time>-<ip>/` directory.
3. Note each machine's `logs/<time>-<ip>/` folder name — this is how you map a `desync.txt` to a machine.
4. Play until the desync box appears; dismiss it and let the game return to the menu (the file is
   already flushed and closed before the box at `0x408386`).
5. Collect from **every** machine: `logs/<dir>/desync.txt` and `logs/transport.log`.
6. Diff `[SEEDS]` → `[HASHES]` → `[CMDPUMP]` → `[HASHHISTORY]` in that order (§9).

---

## 9. Working a real desync

| # | Observation | Conclusion |
|---|---|---|
| 1 | `[SEEDS] syncseed` differs between peers | divergence began at match initialisation (RNG seeding), not during play — see `sync-hash.md` §6.2 |
| 2 | `[SEEDS]` equal, one `[HASHES]` field differs | that subsystem diverged; use §3.5's table |
| 3 | `[CMDPUMP] Net Commands` differ at index *n* | a command record was lost/duplicated — check `transport.log` lines 9–12 for that tick |
| 4 | `Local` and `Net` agree but `[HASHES] slots` differ | the simulation processed identical input differently (pathing/AI/float determinism), not a network fault |
| 5 | `[TICKCHANGE]` `Duration` pinned at `MinTickSize`/`MaxTickSize` near the divergence tick | the link stalled; the tick was stretched and a late command executed out of order |
| 6 | `transport.log` contains `>>>ADVANCE TICK CALLED IN WRONG TIME.` | `sub_407500` re-entered; the engine itself declares the match lost — do not look for a subtler cause |
| 7 | `transport.log` contains `BAD COMMAND READ FROM STREAM` | a corrupt command record; `command-stream.md` §6 explains why `desync.txt` cannot name the bad record |
| 8 | No `data`/`nack` lines at all before the desync | both peers were already diverged at start — go back to step 1 |
| 9 | `[HASHHISTORY]` is empty | the ring was never initialised (`unk_A6F1A4` ctor at `0x7A8751` did not run) or the desync fired before the first tick |

`Tick=` in the header is **one less** than the tick whose hash was compared (`tick-clock.md` §4); use the
`[HASHHISTORY]` list, not the header, to find the exact divergence tick.

---

## Function rename proposals

Existing established names are kept (`LogDesync_WriteNetworkDesync`, `Net_QueuePacket`,
`Network_ProcessPacket`, `NetConsole_Printf`, …). Each proposal below has at least two independent
evidence lines and matches the `Prefix_VerbNoun` style of `network_architecture.md`.

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x405B10` | `NetLog_Printf` | `vsprintf(byte_81ECD0, fmt, va)` then `(*(vtbl+0x14))(dword_8F35AC, buf, len, 0)` — standard stream write (0x405B23–0x405B4C) | Only ever called while `dword_8F35AC` is the stream opened from `"logs/transport.log"` (0x406A7D); 16 call sites, all inside the transport object | high |
| `0x405B50` | `NetLog_PrintIP` | `sprintf("%d.%d.%d.%d", HIBYTE(a1), BYTE2, BYTE1, a1)` (0x405B6x) — network byte order → dotted quad | Called immediately after `NetLog_Printf` at 0x40701E, 0x407F4B, 0x407F60 to append a peer IP to a line | high |
| `0x406230` | `NetTransport_Construct` | Allocates/initialises the 0x3F4-byte transport: 8 × 32-byte `WSAPROTOCOL_INFOA`/address slots, 24 × 32-byte peer records, tick parameters, `dword_8F35CC` (0x53941B) | Reads `Config.ini [Network]` (14 keys incl. `Log`) and opens `logs/transport.log`; destroyed by `sub_406BA0` which closes that stream | high |
| `0x406BA0` | `NetTransport_Destruct` | Releases `dword_8F35C0`, `a1[20]`, `dword_8F35AC` (transport.log) then `'eh vector destructor iterator'` over the 24 peer records | Inverse of `sub_406230`; called at 0x5394xx on ctor failure and from the teardown path | high |
| `0x404600` | `NetConn_OpenPacketLog` | Reads `Config.ini [NetWork] LogPacketsFile` (0x7B7E94) and formats `"- %u.%u.%u.%u -.log"` (0x7B7E80) | Stores the opened stream at `conn+0x154` (`a1+340`), which is exactly the stream every write in `sub_404CA0` targets | high |
| `0x4040C0` | `NetConsole_Get` | Lazily allocates the 0x40A8-byte object into `dword_903B90` via `sub_403F50` and returns it | 566 call sites — always immediately before a `sub_404060` (253 sites) or `sub_404090` (230 sites) print | high |
| `0x626590` | `Script_Desync` | Registered as native `"Desync"`, signature `"void"`, at 0x62A10F via `sub_61BCF0` | Body opens `"desync_test.txt"` (0x7D48A8) and dumps the simulation state through the sim vtable `+0x90` | high |
| `0x50A610` | `Game_WriteStateDump` | Sits at `off_7C6278 + 0x90` (0x7C6308) — the vtable slot the desync reporter calls at 0x408376 | Emits `[GAMETIME]`, `[CMDPUMP]`, `[SEEDS]`, `[HASHES]` and then the tick ring and all object dumps | high |
| `0x511960` | `Game_WriteHashBlock` | Emits the `[HASHES]` block (fmt 0x7C6CF0) from `a1[2..10]` and appends the `[HASHHISTORY]` header | Only caller is `Game_WriteStateDump` (0x50A6C3) | high |
| `0x4E9800` | `CmdPump_WriteState` | Emits `[CMDPUMP] cmdsprocessed` then `Local Commands` / `Net Commands` with `cmd%d = id,player` (0x7C4DBC/0x7C4DA8/0x7C4D98) | Receives `sim+576` (the command-pump sub-object) from `Game_WriteStateDump` | high |
| `0x50F0F0` | `Game_DumpAllObjects` | Walks the registry at `dword_895128` (`0x30D40` bytes) and writes `"\n[%s]\n"` + `obj->vtable[2](obj, stream)` per live object | Only caller is `Game_WriteStateDump`, immediately after the tick ring dump | high |
| `0x6017D0` | `DebugLog_RingAppend` | `vsprintf` into `byte_8D5130`, then copies the string into a 28-byte slot at `a1[1] + 28*((a1[5]+n) % a1[4])` | Two callers, both diagnostic: `[TICKCHANGE]` (0x407C50) and `CVXCmdPump::Tick()` (0x4E94D8), both into `unk_A6F1A4` | high |
| `0x601710` | `DebugLog_RingInit` | `a2[4] = a1` (capacity) and zeroes head/count; called with `0x4E20` (20 000) from the static initialiser at 0x7A8751 | Paired with the atexit destructor at 0x7A95F0 and used by both append/dump | high |
| `0x6017F0` | `DebugLog_RingDump` | Walks `a2[5] … a2[5]+a2[6]` slots oldest→newest and `Write`s each into the stream passed in `edi` | Only caller is `Game_WriteStateDump`, right after the `[HASHHISTORY]` header | high |
| `0x729E70` | `LogTag_Append` | Appends `"-"` when the global tag is non-empty (`0x729E8E` size test) then appends the argument via `sub_405620` — a join operation, not an assignment | Two callers pass exactly the values that end up in the log folder name: `_strtime()` (0x729A13) and the transport's local IP (0x4069C9) | high |
| `0x6A7920` | `VXFile_MakeDirectory` | 38 call sites, all with `(dir, subdir)` shaped pairs (`"profiles",<name>`, `"assets/entities","buildings"`, `"CurrentGame/","Conversations"`) | `profiles/noname/` exists on disk in the install — the directory this call creates from `"profiles", "noname"` | medium |
| `0x404150` | `NetConn_Construct` | Allocates/initialises the 352-byte connection object: vtable `off_7B7DFC`, 8 × 32-byte command slots, tick record at `+84`/`+120`, packet-log stream slot `+0x154` | Called from exactly one site, `0x406919` in `sub_406230` (after `operator new(0x160)`), which stores it at `transport+0x50`; `sub_404600` runs at its tail | high |
