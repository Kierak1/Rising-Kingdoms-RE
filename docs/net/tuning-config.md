# NET-07 — The `[NetWork]` tuning keys: storage, defaults and path to the tick clock

Scope: `RK.exe` (4 351 928 bytes, image base `0x400000`). Read-only analysis; no renames were
applied and no database was saved. Companion documents: `docs/net/tick-clock.md` (the scheduler
itself), `docs/network_architecture.md` (layer names), `docs/net/sync-hash.md` (`+3360/+3364`).

**Verdict in one paragraph.** `sub_406230` (`0x406230`) is **not** a parameter-registration
routine. It is the constructor of the network transport object. It opens `Config.ini` through the
engine VFS, makes fourteen independent `section/key → integer` reads, and stores each result
either into a global dword or into a field of the object it is constructing. There is no name
table, no type tag, no clamp, no callback and no persistent config object — the INI tree is built
at `0x4062xx` and destroyed at `0x406B8x` inside the same constructor. Every value is therefore
read **once per match, from the local machine's file**, and never re-read or exchanged.

---

## 1. What `0x406230` actually is

| fact | evidence |
|---|---|
| Called immediately after `operator new(0x3F4)` and stored into `dword_8F35CC` | `0x5393xx` `operator new(0x3F4)`, `0x53941B` `call sub_406230`, `0x539433` `dword_8F35CC = v8` |
| Constructor shape: SEH frame, `mov ebp,[esp+arg_0]`, zero-init of `+0..+0x100`, vtable installs, unwind to `0x406B6D`/`0x406B9B` | prologue `0x406230-0x4062A0` |
| Owns the UDP peer table: 8 slots of 32 bytes at `+156`, peer IPv4 at `+20+32*i`, local slot at `+76` | `0x4062xx` vector-ctor loop, `0x40658x-0x4066xx` address loop |
| Prints its own identity | `0x4063B7` `"Network transport can not read Configuration settings"` (string `0x7B8414`) |
| First argument of `Network_ProcessPacket` (`0x407D70`) and `Net_AdvanceSimulationTick` (`0x407500`) | `0x4081E5`, `0x407E10`, `0x40803E` |
| Object size 0x3F4 = 1012 bytes, so `+1000`/`+1004` sit just before the tail bytes `+1008/+1009/+1010` | `operator new(0x3F4)`; ctor writes `+1000/+1004` and `+1010` (`0x406315`, `0x40631B`, `0x406Axx`), `0x407500` uses `+1008/+1009` |

The transport is created by the session-start path: `0x539D10` (virtual thunk) → `0x539380`
(`CVXGameMultiplayer_StartGame` per `desync-teardown.md`) → `sub_406230(this, desc+3372, …)`,
i.e. the only thing taken from the match description for the transport is the **peer address
array at `desc+3372`** (`0x53941B` passes `v5 + 3372`).

---

## 2. The structure of a "registration block"

All fourteen reads are the same five-instruction idiom; the section/key pair is loaded into
`eax`/`edx`, the INI object is in `ecx`, and the destination is in `esi`. `sub_6ADFE0` is
`ConfigIni_GetInt(section, key, &out)`.

```
406309  lea   esi, [ebp+3E8h]          ; destination = this+1000  (set once, reused)
4063d0  lea   ecx, [esp+220h+var_1B4]  ; INI object (40 bytes, on the stack)
4063d5  mov   eax, offset aNetwork     ; section  "NetWork"
4063da  mov   edx, offset aMinticksize ; key      "MinTickSize"
4063de  call  sub_6ADFE0               ; GetInt -> *(esi)
```

Variants that matter:

* **Keys 1–2 write into the object under construction** (`[ebp+3E8h]` = `this+1000`,
  `[ebp+3ECh]` = `this+1004`), not into globals.
* **Keys 13–14 write into stack temporaries** (`[esp+…+var_204]`, `[esp+…+var_208]`) that are
  consumed a few hundred instructions later and never stored anywhere.
* **Keys 1–2 have their defaults written *before* the read**, at `0x406315`
  (`mov dword ptr [esi],64h` with `esi = ebp+3E8h`) and `0x40631B`
  (`mov dword ptr [ebp+3ECh],7D0h`). All other destinations keep their `.data` initialiser.
* **Order is fixed and one-shot**: DebugDumpTick, Delay, Lambda, LambdaDelay, Bound, PrintNacks,
  Tick, mSeconds×2, MinNackTime, FWDebugEnable, Log. No key depends on another.

`ConfigIni_GetInt` (`0x6ADFE0`) behaviour, from its disassembly:

| property | evidence |
|---|---|
| Absent key ⇒ **destination untouched** (this is how the defaults survive) | `0x6ADFE6 call sub_6ADF80` / `0x6ADFEB test eax,eax` / `0x6ADFF1 jnz` / `0x6ADFF3 mov eax,off_80A87C ("NOTFOUND")` / `retn` |
| Present ⇒ destination zeroed first, then parsed | `0x6AE028 mov [esi],eax` (eax=0) before the digit loop |
| Leading/trailing space and tab trimmed | `0x6AE01D call sub_6AD5D0` |
| `+`/`-` sign accepted | `0x6AE02C..0x6AE040` |
| `0x` prefix ⇒ hexadecimal | `0x6AE043` `cmp cl,30h` / `0x6AE046` `cmp [edi+1],78h` |
| First non-digit terminates the number and returns an error string; **no range check anywhere** | `0x6AE0BE..0x6AE1xx` |
| Empty value ⇒ `0` | zeroed destination, empty digit loop |

So a typo is not rejected: `MinTickSize=abc` yields 0, and the caller never notices.

---

## 3. Complete key table

### 3.1 Keys read by the transport constructor (`0x406230`)

| # | section string | key string (address) | store site | destination | static default | consumer |
|---|---|---|---|---|---|---|
| 1 | `"NetWork"` `0x7B7EA4` | `"MinTickSize"` `0x7B8408` | `0x4063DE` | `this+1000` (0x3E8), pre-set at `0x406315` | **100 ms** | clamp floor, `0x40795C` |
| 2 | `"NetWork"` `0x7B7EA4` | `"MaxTickSize"` `0x7B83FC` | `0x4063F7` | `this+1004` (0x3EC), pre-set at `0x40631B` | **2000 ms** | clamp ceiling, `0x407968` |
| 3 | `"Network"` `0x7B83E4` | `"DebugDumpTick"` `0x7B83EC` | `0x406417` | `dword_8F35B8` | **-1** (`0xFFFFFFFF`) | datagram hexdump gate, `0x4073B4` |
| 4 | `"Network"` | `"DelayPercent"` `0x7B83D4` | `0x406439` | `dword_8091B4` | **20** | delay gain, `0x407982` |
| 5 | `"Network"` | `"LambdaPercent"` `0x7B83C4` | `0x406451` | `dword_8091B8` | **50** | duration IIR weight, `0x40791E` |
| 6 | `"Network"` | `"LambdaDelayPercent"` `0x7B83B0` | `0x406469` | `dword_8091BC` | **20** | delay IIR weight, `0x407990` |
| 7 | `"Network"` | `"BoundPercent"` `0x7B83A0` | `0x406481` | `unk_8091C0` | **80** | **dead** — one xref only (the store) |
| 8 | `"Network"` | `"PrintNacks"` `0x7B8394` | `0x406499` | `dword_8F35BC` | **-1** | NACK counter print, `0x407151` |
| 9 | `"Network"` | `"TickPercent"` `0x7B8388` | `0x4064B1` | `dword_8091C4` | **100** | pts→ms scale, `0x407916` |
| 10 | `"Network"` | `"mSecondsBeforeQuitInitial"` `0x7B836C` | `0x4064C9` | `dword_8091C8` | **90000** | split timeout while tick ≤ 5, `0x4080C8` |
| 11 | `"Network"` | `"mSecondsBeforeQuitSubsequent"` `0x7B834C` | `0x4064E1` | `dword_8091CC` | **30000** | split timeout later, `0x4080C0` |
| 12 | `"Network"` | `"MinNackTime"` `0x7B8340` | `0x4064F9` | `dword_8091D0` | **100** ms | NACK backoff floor, `0x407071`, `0x40811C` |
| 13 | `"Network"` | `"FWDebugEnable"` `0x7B8330` | `0x406514` | stack temp (`var_204`), zeroed `0x406510` | **0** | nonzero ⇒ builds a firewall object, calls `(vtbl+48)(sub_4061B0, dword_8091D4)` and registers the 4-byte value `0x69687668` on each peer address (`0x4069CE-0x406A69`, `sub_4061D0`) |
| 14 | `"Network"` | `"Log"` `0x7B832C` | `0x40652F` | stack temp (`var_208`), zeroed `0x40652B` | **0** | nonzero ⇒ `VFS_OpenFile("logs/transport.log" 0x7B8530, 14, 0)` into `dword_8F35AC` (`0x406A6E-0x406A74`) |

Two of the static defaults are sentinels that behave as "on" under the tests the consumers use,
even though they look like "off": `DebugDumpTick = 0xFFFFFFFF` fails the unsigned `tick < value`
test only past tick 4 294 967 295 (`0x4073B4` `cmp`/`jnb`), and `PrintNacks = 0xFFFFFFFF` passes
`if (dword_8F35BC != 0)` (`0x407151`). The shipped `config.ini` must therefore set both explicitly
(value UNVERIFIED, file is compressed).

All defaults except rows 1–2 are plain `.data` initialisers (no code writes them before the read):
`0x8F35B8 = 0xFFFFFFFF`, `0x8F35BC = 0xFFFFFFFF`, `0x8091B4 = 20`, `0x8091B8 = 50`,
`0x8091BC = 20`, `0x8091C0 = 80`, `0x8091C4 = 100`, `0x8091C8 = 90000`, `0x8091CC = 30000`,
`0x8091D0 = 100`. Rows 1–2 are pre-set by code at `0x406315` / `0x40631B` because they belong to
the object, not to `.data`.

### 3.2 Keys read by the per-socket packet logger (`0x404600`)

`0x404600` is the constructor of the 352-byte socket object created at `0x406919`
(`sub_404150`), and it opens `Config.ini` a **second** time:

| section | key | effect | evidence |
|---|---|---|---|
| `"NetWork"` | `"LogPackets"` (int) | nonzero ⇒ read the file name below and open it | `0x4046F4`, `0x404702` |
| `"NetWork"` | `"LogPacketsFile"` (string) | log file base name; `"<that> - %u.%u.%u.%u -.log"` is opened with mode 14 | `0x404713`, `0x404721`, `0x40472E-0x404744` |

If either key is missing the logger stays off: both tests jump straight to the epilogue
(`0x40470D` for `LogPackets`, `0x404728` for `LogPacketsFile`).

### 3.3 Clamping

The reader imposes **no clamp at all** (`GetInt` has none, and no caller checks the result).
All range enforcement happens later, at the point of use:

| value | enforcement | address |
|---|---|---|
| `MinTickSize` / `MaxTickSize` | `dur = CLAMP(dur, min, max)`, applied **only for tick ≥ 10** | `0x40795C-0x40796E` |
| `LambdaPercent` etc. | none; used as a raw weight in `w*A + (100-w)*B` | `0x40791E-0x407953` |
| delay | `0 ≤ delay ≤ dur/2` | `0x4079B4-0x4079CA` |
| `MinNackTime` | floor on the computed retry interval (ms) | `0x407071-0x407078` |

Note the clamp is asymmetric: if `MinTickSize > MaxTickSize`, the `>= min` test fails first and
the result is forced to `min`, so the floor wins (`0x40795C` + `0x407964`).

---

## 4. File and section

| item | value | address |
|---|---|---|
| file name | `"Config.ini"` (case-insensitive on Windows) | `0x7B7EE0` |
| open call | `off_80D7A0("Config.ini", 193, &len)` → `VFS_OpenFile` (`0x6A7500`) with mode `0xC1` | `0x406334` |
| section, keys 1–2 | `"NetWork"` | `0x7B7EA4` |
| section, keys 3–14 | `"Network"` | `0x7B83E4` |
| section comparison | case-insensitive: map comparators call `_stricmp` | `0x6AD2D0` (key map), `0x6AD2F0` (section map) |

The two spellings are **not** a bug that disables half the keys: both maps are built with
`_stricmp` comparators (`0x6AD3C0` installs `sub_6AD2D0`/`sub_6AD2F0` as the equality
predicates), so `[NetWork]` and `[Network]` resolve to the same node. A modded file may use
either; use one consistently.

The file lives in the install root: `…\Rising Kingdoms\config.ini`, 890 bytes, and its first
four bytes are `4C 5A 49 53` (`"LZIS"`). That is why it does not read as text. The VFS handles
it transparently: `VFS_OpenFile` (`0x6A7500`) → low-level open (`0x6B2C50`), which peeks the
first dword when the handle is opened for reading and wraps the stream in the `LZSS`/`LZIS`
decompressor, **otherwise seeks back to offset 0 and returns the raw stream** (`0x6B2C2x-0x6B2C4x`).
Consequence: a **plaintext `config.ini` in the same location is read normally** — no compression
or checksum is required. `Config.ini` is requested at startup before the `.pak` files
(`docs/archive/re_findings_vfs.md` §2, hook log on `0x6B2C50`).

The INI object itself is the transient 40-byte (`0x28`) stack structure built by `0x6AD3C0`
(two case-insensitive maps at `+0`/`+4`, allocator at `+16`, file handle at `+24`) and destroyed
by `0x6AD4A0` at the end of the constructor (`0x406B8x`). Each map object is `0x30` bytes, which
is what `0x6AD3C0` allocates twice. **No config object survives the constructor**, so there is no runtime accessor to
patch and no live object to edit: the values live only in the destinations listed in §3.1.

---

## 5. Path from "key read" to `Net_AdvanceSimulationTick`

```
Config.ini
  └─ VFS_OpenFile            0x406334 → 0x6A7500 → 0x6B2C50 (LZIS/plaintext)
  └─ ConfigIni_Load          0x406357 → 0x6AD8A0   (builds section/key tree)
  └─ ConfigIni_GetInt × 14   0x4063DE … 0x40652F → 0x6ADFE0
        ├─ this+1000 MinTickSize, this+1004 MaxTickSize
        └─ dword_8091B4/B8/BC/C0/C4, dword_8F35B8/BC, dword_8091C8/CC/D0, dword_8F35AC/8F35C0
  └─ ConfigIni destructor    0x406B8x → 0x6AD4A0  (tree freed; only the copies remain)

session update (virtual)  0x5396B0
  └─ Network_ProcessPacket 0x407D70 (this = dword_8F35CC), type 4 = start/advance tick
        └─ Net_AdvanceSimulationTick 0x407500
```

Tuning-relevant layout of the transport (`a1` in `0x407500`; full table in `tick-clock.md` §2):

| offset | size | field | written by | read by |
|---|---|---|---|---|
| `+76` | 4 | local player slot | `0x4068xx` | `0x407500` |
| `+80` | 4 | socket object (active bitmask at `+264`) | `0x406919` | `0x407500` |
| `+84` | 4 | current tick | `0x407500` | everywhere |
| `+92` | 4 | previous tick duration (pts) | `0x407500` | `0x407982` |
| `+96` / `+100` | 4 / 4 | tick start / request time (init 1000) | `0x407500`, `0x407D70` | `0x407500` |
| `+108` | 4 | `lastDuration` (IIR state, init 0) | `0x407500` | `0x40793E` |
| `+112` | 4 | `lastDelay` (IIR state, init 0) | `0x407500` | `0x4079A2` |
| `+996` | 1 | dead | — | `0x407D70` |
| **`+1000`** | 4 | **`MinTickSize`** | `0x406315` (100), `0x4063DE` | `0x40794B` |
| **`+1004`** | 4 | **`MaxTickSize`** | `0x40631B` (2000), `0x4063F7` | `0x407953` |

The exact arithmetic (addresses are the real instruction sites):

```
0x407916  eax = TickPercent * maxPts            ; dword_8091C4
0x40792D  eax = eax / 100
0x407934  edx = eax * LambdaPercent             ; dword_8091B8
0x40793C  edi = (100 - LambdaPercent) * lastDuration (+108)
0x407942  dur = (edx + edi) / 100
0x40795C  if (dur < MinTickSize[+1000]) dur = MinTickSize
0x407968  else if (dur > MaxTickSize[+1004]) dur = MaxTickSize
0x407972  eax = prevDur[+92] / 5
0x407982  ecx = (prevDur[+92] - prevDur[+92]/5 - minPts) * DelayPercent
0x407990  delay = (ecx/100 * LambdaDelayPercent + lastDelay[+112]*(100-LambdaDelayPercent)) / 100
0x4079B4  if (delay < 0) delay = 0
0x4079C6  if (delay > dur/2) delay = dur/2
```

`maxPts` / `minPts` are the max/min of the eight 16-bit per-peer `pts` values in the tick record
(the same figure `Net_AdvanceSimulationTick` broadcasts through `0x406D60`). Ticks `0..9` bypass
all of this: `if (tick < dword_8091AC) dur = dword_809184[tick]` (compare at `0x40789A`, indexed
load at `0x4078B9`; table `0x809184 = {50,100,200,400,400,400,400,400,400,400}`, length
`0x8091AC = 10`), and the delay is left at 0 (`jmp` to `LABEL_47` at `0x407Axx`). **Neither `0x8091AC` nor the table is
reachable from `Config.ini`** — no key writes them.

The wall-clock deadline is derived from `dur` and the world object:
`world+1108 = world+1104 + dur * world+1080 / 1000` (gamespeed, ‰), `world+1096 = prev + dur + delay`.

---

## 6. Per-client or synchronised? — **per client**

Every reference to every storage location in §3.1 was enumerated with `XrefsTo`:

| storage | all references |
|---|---|
| `0x8091B4` | `0x406439` (ctor store), `0x407982` (scheduler read) |
| `0x8091B8` | `0x406451`, `0x40791E` |
| `0x8091BC` | `0x406469`, `0x407990` |
| `0x8091C0` | `0x406481` only (dead) |
| `0x8091C4` | `0x4064B1`, `0x407916` |
| `0x8F35B8` | `0x4063FC`, `0x406420`, `0x4073B4` |
| `0x8F35BC` | `0x406499`, `0x407151` |
| `0x8091C8` / `0x8091CC` | `0x4064C9` / `0x4064E1`, `0x4080C8` / `0x4080C0` |
| `0x8091D0` | `0x4064F9`, `0x407071`, `0x40811C` |
| `this+1000` / `this+1004` | `0x406315`/`0x4063DE` and `0x40631B`/`0x4063F7`; read only at `0x40794B`/`0x407953` |

There is **no writer other than the constructor**, no serialiser, no packet field, and no
accessor that could carry these values between machines. Supporting evidence:

1. The only thing the match description hands to the transport is the peer address array at
   `desc+3372` (`0x53941B`). The two dwords the description *does* carry — `+3360`/`+3364` —
   are the two RNG seeds, applied by `0x50CD70` to `game+1172` / `game+1192`
   (`SetSeed` calls at `0x50CDF3` / `0x50CE25`, see `sync-hash.md` §"Engine seeds"). Neither is
   a tick parameter, and both are applied before the transport is built.
2. The constructor writes its own defaults (`100`/`2000`) and then overwrites them from the local
   file; the file read happens *after* the description has been parsed, so even a hypothetical
   description field would lose.
3. The chosen duration is only ever stored into `a1+108`, `a1+92` and the world deadline
   (`world+1096`); the `[TICKCHANGE]` record (`0x7B8100`) is a local log line.

**What actually crosses the wire** is the tick number, the per-peer `pts`, the pause flags and
the command blob. Each peer therefore runs its own clock at its own period, and the protocol only
tolerates the mismatch through a 3-deep ring (`slot = a1+156 + 32*(peer + 8*(tick%3))` in
`sub_407500`) plus NACKs.

Consequence, stated conservatively: divergent `MinTickSize`/`MaxTickSize`/`Lambda*` cannot change
a *simulation* result on their own (commands are tick-stamped and applied by tick number), but
they do make the peers' wall-clock pacing diverge, which is exactly what the game's own guard
complains about at scheduler entry:

```
world+1100 != world+1108 - 1  &&  !paused  &&  dword_8F3754 >= world+1112
    → ">>>ADVANCE TICK CALLED IN WRONG TIME.\n The game *will* desinc.<<<\n"   (string 0x7B8228)
```

Test sequence: `0x407543` `mov eax,dword_8F3730`, `0x407548` `[eax+454h]`, `0x40754E` `[eax+44Ch]`,
`0x407554` `dec ecx` / `cmp` / `0x407559` pause byte / `0x40756D` `[eax+458h]`; the string is
pushed at `0x407575`.

A peer whose tick rate is much lower will fall more than one tick behind and its packets land in
the wrong ring slot; that failure path is deterministic and ends in NACK storms and the type-5
"Attempt to split the network" path (`0x407D70` type 5 → `Net_BroadcastQueuePacket` `0x407130`
and `0x4084C0`). *(The last sentence is an
inference from the ring geometry and the NACK code — the specific aliasing failure was not
reproduced at runtime; marked UNVERIFIED.)*

Practical rule for a mod: **all players must ship identical values.** There is no mechanism to
enforce it, and no way to observe the peer's values from the protocol.

---

## 7. The `[GAMETIME]` dump

Format string `0x7C70F8`:

```
"\n[GAMETIME]\ngamespeed = %d\ngametime = %08x\ngametimetickstart = %08x\ngametimetickend = %08x\npaused = %d\n"
```

Emitted by `0x50A610` (a save/state-header writer, not a network sender — see
`command-stream.md` `0x50A610` and `sync-hash.md` `CGame_WriteStateHeader`). The argument pushes
confirm the field order (`0x50A619-0x50A642`):

| printed name | offset on `dword_8F3730` | source address in `0x50A610` | meaning (from `Net_AdvanceSimulationTick`) |
|---|---|---|---|
| `gamespeed` | `+1080` (0x438) | `0x50A635` | ‰ multiplier applied to the tick duration (`0x407xxx`: `dur * gamespeed / 1000`) |
| `gametime` | `+1100` (0x44C) | `0x50A62E` | current game time; the scheduler asserts it equals `tickend - 1` at entry (`0x40754E`) |
| `gametimetickstart` | `+1104` (0x450) | `0x50A626` | start of the tick window = previous `tickend` |
| `gametimetickend` | `+1108` (0x454) | `0x50A620` | `tickstart + dur*gamespeed/1000` |
| `paused` | `+1076` (0x434) | `0x50A619` | byte; when nonzero the deadline chain is frozen |

The neighbours that are **not** printed, but are visible in `0x407500`:

| offset | role | evidence |
|---|---|---|
| `+1084` (0x43C) | current free-running timer sample (`dword_9141C4` vtable slot 92) | read `0x407BB8`, stored to `+1092` at `0x407BE5`/`0x407BF7` |
| `+1088` (0x440) | previous timer sample (staleness check, `> 2000` ms ⇒ reset) | read `0x407BC4`, written `0x407BDD` |
| `+1092` (0x444) | timer sample recorded for this tick | written `0x407BF7` |
| `+1096` (0x448) | next tick deadline = `prev + dur + delay` | read `0x407BE5`, written `0x407C07` |
| `+1112` (0x458) | tick counter, incremented once per advance | `inc` of `0x407BC4` value at `0x407BD5` |

The `[SEEDS]` block that follows immediately is `0x7C6864` (`cmdidseed` = `world+512`,
`syncseed` = `world+1172`).

---

## 8. Recommended safe configuration for a mod

Goal: remove the adaptive feedback so every machine computes the *same* duration from the same
inputs, and remove the extra send delay.

```ini
[NetWork]
; --- deterministic tick clock ---
MinTickSize=400
MaxTickSize=400
LambdaPercent=0
LambdaDelayPercent=0
; --- inert once the two lambdas are 0, kept for clarity ---
TickPercent=100
DelayPercent=20
; --- silence the optional taps ---
DebugDumpTick=0
PrintNacks=0
Log=0
FWDebugEnable=0
```

Why each line:

| key | value | mechanism |
|---|---|---|
| `MinTickSize` = `MaxTickSize` = `400` | collapses the clamp to a point | `0x40795C`/`0x407968`: with `min == max` the result is forced to that value regardless of the formula |
| `LambdaPercent=0` | `dur = (0 * new + 100 * lastDuration)/100 = lastDuration` | `0x407934-0x407942`; `lastDuration` (`+108`) is then pinned by the clamp |
| `LambdaDelayPercent=0` | `delay = (lastDelay * 100)/100 = lastDelay`, and `lastDelay` is 0 from the constructor (`0x406290`) and never becomes nonzero | `0x407990-0x4079AF`; initialisation at `0x406290` |
| `DebugDumpTick=0` | gate `tick < 0` is false ⇒ no datagram hexdumps | `0x4073B4` (unsigned compare) |
| `PrintNacks=0` | disables the NACK counter print | `0x407151` |
| `Log=0` | `logs/transport.log` is not opened | `0x406A6E` |

Why 400 ms and not, say, 100 ms: the duration table is **hard-coded** and bypasses the clamp for
the first `dword_8091AC = 10` ticks (`0x809184 = 50,100,200,400,400,…`). Choosing 400 makes the
ramp invisible after tick 2; any other value introduces one step at tick 10. If a faster clock is
wanted, `MinTickSize=MaxTickSize=N` still yields a constant `N` from tick 10 on — the step at
tick 10 is harmless, but it is a step.

Caveats:

* Values are read **once per match**, at transport construction (`0x406357`). Editing
  `Config.ini` mid-match changes nothing; start a new match.
* Every participant must use the same file; nothing is negotiated (§6).
* The reader does not validate. `MinTickSize=abc` becomes `0`; `MinTickSize>MaxTickSize` is
  resolved in favour of `MinTickSize`.
* `400` is a *duration*, and the world applies `gamespeed/1000` on top (`world+1108`). Keep
  `gamespeed` identical too (it comes from the match settings / `player.ini`, not from
  `[NetWork]`).
* `BoundPercent` is dead (`0x8091C0` has exactly one xref, the store at `0x406481`); do not
  bother setting it.

---

## 9. Unverified / open

* `UNVERIFIED`: the exact values inside the shipped `config.ini` (file is LZIS-compressed). The
  table above uses the compiled-in defaults and the `.data` initialisers.
* `UNVERIFIED`: the runtime consequence of a tick-rate mismatch (ring-slot aliasing) was reasoned
  from `0x407500`'s ring indexing and the type-5 path, not reproduced.
* `UNVERIFIED`: `desc+3360`/`desc+3364` are called "RNG seeds" on the strength of `0x50CD70`
  (`SetSeed` at `+1172`/`+1192`) and `sync-hash.md`; they are definitely *not* tick parameters
  (different storage, different values, applied before the transport exists).
* `0x50A610` already carries two different names in sibling docs (`Sim_DumpGameTime`,
  `CGame_WriteStateHeader`); not renamed here, flagging the conflict.

---

## Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x406230` | `Network_TransportCtor` | Called at `0x53941B` right after `operator new(0x3F4)` in `0x539380`, with the peer address array `desc+3372` as argument; result stored in `dword_8F35CC` (`0x539433`) | Initialises 8 peer slots and the UDP address table at `+52`, and emits `"Network transport can not read Configuration settings"` (`0x4063B7`, string `0x7B8414`) | high |
| `0x6AD8A0` | `ConfigIni_Load` | Takes an open file handle and builds a two-level section/key list via the line reader `0x6AD610` | Called from 13 independent config readers (`0x404673`, `0x406357`, `0x409483`, `0x4F987C`, `0x6AD881`, …) | high |
| `0x6ADFE0` | `ConfigIni_GetInt` | Parses `+`/`-`, decimal and `0x` hex into the caller's dword (`0x6AE028-0x6AE1xx`) | Returns the literal `"NOTFOUND"` (`0x80A87C`) on a missing key, and is called with `(section, key, &dest)` for all 14 network keys (`0x4063DE`…`0x40652F`) | high |
| `0x6ADF80` | `ConfigIni_GetString` | Returns a raw value pointer that is used directly as a string (`"LogPacketsFile"` at `0x404721`) | Returns NULL when the section/key is missing, which `ConfigIni_GetInt` tests at `0x6ADFEB` | high |
| `0x6AD3C0` | `ConfigIni_Ctor` | Allocates the two 0x30-byte map objects and installs the `_stricmp` comparators `sub_6AD2D0` (keys) / `sub_6AD2F0` (sections) | Stores the allocator at `+16` (and in each map at `+44`), initialises `+8..+39`; paired with the destructor `0x6AD4A0` called at `0x406B8x` | medium |
| `0x404600` | `Network_PacketLogCtor` | Reads `[NetWork] LogPackets` + `LogPacketsFile` and opens `"<name> - %u.%u.%u.%u -.log"` with mode 14 (`0x4046F4-0x404744`) | Its only caller is `0x404150`, invoked from the transport constructor at `0x406919` for the 352-byte socket object | medium |
