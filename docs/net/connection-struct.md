# Connection object layout and state machine — NET-09

**Subject:** the object passed as `a1` to `Net_AdvanceSimulationTick` (`sub_407500`), i.e. the lockstep
connection/session object held in the global `dword_8F35CC`.
**Binary:** `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe`, image base `0x400000`.
**Method:** IDA 9.4 headless, Hex-Rays + disassembly. Read-only; nothing renamed, nothing patched,
database not saved.

---

## 0. TL;DR

| question | answer |
|---|---|
| allocation | `operator new(0x3F4)` at `0x5393E7`, ctor `sub_406230` (`0x406230`) at `0x53941B` |
| **true size** | **`0x3F4` = 1012 bytes** (last field is a byte at `+0x3F2`; `+0x3F3` is padding) |
| **vtable** | **none.** Non-polymorphic: the ctor zeroes `+0…+0x1F` (`0x40625D`–`0x406272`) and nothing ever stores a vtable at `+0`. The only vtable words belong to the embedded stream/string sub-object at `+0x2C`/`+0x30`. |
| creator | `CVXGameMultiplayer::StartGame` `sub_539380`, after `sub_50CD70` (`CVXGameScreen_StartMatch`) |
| destroyer | `sub_406BA0` called from `sub_539D20` at `0x539680`, then `free()` and `dword_8F35CC = 0` |
| state field | `+32` (`tickBarrierArmed`, 0/1), `+996` (`dead`, **always 0**), `+1008`/`+1009` (pause request latch) |
| callback machinery | `+36` = pointer to the **application-global message queue** `dword_9141C0`; the connection posts exactly one record `{u16 type=2; void (*fn)(rec)}` with `fn = sub_4081D0` |
| ring | 24 slots × 32 bytes at `+0x9C`: 8 peer indices × 3 generations (`tick % 3`) |
| bitmask | `+264` of the peer table is the **remote-peer** mask (local player's bit is never set) |

**Corrections to the task brief.** `+32` is not the callback list and `+36` is not a plain container — it is
the reverse: `+32` is a 0/1 flag and `+36` is the queue object. `slot+24` is not a "delivered" flag but the
peer's pause-toggle byte. `+140/+141` are the *previous* values copied **from** `+104/+105`, not into them.
`+1080` is not part of this object (it is `CVXGame+1080`, the simulation's `gamespeed`, allocated elsewhere);
this object ends at `0x3F4`.

---

## 1. Allocation, size, vtable

### 1.1 The only allocation site

```
005393E2  push 3F4h                     ; size
005393E7  call ??2@YAPAXI@Z             ; operator new(0x3F4)
005393F3  cmp  eax, ebx
005393FE  mov  ecx, dword_9141C0        ; arg4 = global message queue
00539407  push ecx
0053940B  lea  edx, [ecx+esi+22Ch]      ; arg3 = CVXGameScreen + 0x22C  (command sink)
00539412  push edx
00539413  add  ebp, 0D2Ch               ; arg2 = TVXGameMultiSettings + 0xD2C (8 x IPv4)
00539419  push ebp
0053941A  push eax                      ; arg1 = this
0053941B  call sub_406230
00539433  mov  dword_8F35CC, edi
```

* `sub_406230` is `__stdcall` with four arguments (`retn 10h` at `0x406B98`).
* `sub_539380` is reached only from `TVXGameMultiSettings` (`sub_726F20` `0x726FE6`), i.e. a multiplayer match.
* StartGame overwrites `dword_8F35CC` at `0x539433` **without freeing a previous instance**; the only
  previous-instance free is `sub_539D20` (`0x539670`–`0x53968E`).

### 1.2 Size proof

* `operator new(0x3F4)` (`0x5393E2`).
* The constructor's highest field is `*(BYTE*)(a1 + 1010) = mask` at `0x406952`; `1010 = 0x3F2`.
* The `eh vector destructor iterator` at `0x406BA0` covers `+0x9C … +0x39B` (24 × 0x20), which ends exactly at
  the `nackRound` dword `+0x39C`.
* Everything from `+0x39C` to `+0x3F2` is accounted for (see the field table); nothing reads above `0x3F2`.

### 1.3 No vtable

* `0x40625D` … `0x406272`: `[ebp+0]=[ebp+4]=[ebp+8]=[ebp+0xC]=[ebp+0x10]=[ebp+0x14]=[ebp+0x18]=[ebp+0x1C]=0`.
* No store of a `vftable` address into `+0` anywhere (ctor, destructor, StartGame, or any user).
* No indirect call through `*(this)` on this object: every user (`sub_407500`, `sub_407D70`, `sub_406D60`,
  `sub_4084C0`, `sub_408650`, `sub_406F90`, `sub_406BA0`, `sub_4BEBE0`, `sub_4D7460`) calls directly or reads fields.
* The vtable-looking words at `+0x2C` and `+0x30` belong to the embedded sub-object (§2.1), not to the
  connection class.

---

## 2. Complete field map, `0x000 … 0x3F3`

"Src" column: **R** = at least one read, **W** = at least one write, addresses are the first/clearest instance.
All addresses are file/VA in `RK.exe`.

| offset | size | type | meaning | R | W |
|---|---|---|---|---|---|
| `+0x000` | 4 | dword | **unknown / reserved** — zeroed by ctor, no reader or writer found | — | `0x40625D` |
| `+0x004` | 4 | dword | unknown / reserved | — | `0x406260` |
| `+0x008` | 4 | dword | unknown / reserved | — | `0x406263` |
| `+0x00C` | 4 | dword | unknown / reserved | — | `0x406266` |
| `+0x010` | 4 | dword | unknown / reserved | — | `0x406269` |
| `+0x014` | 4 | dword | unknown / reserved | — | `0x40626C` |
| `+0x018` | 4 | dword | unknown / reserved | — | `0x40626F` |
| `+0x01C` | 4 | dword | unknown / reserved | — | `0x406272` |
| `+0x020` | 4 | int | **`tickBarrierArmed`** — 0 = advance immediately on DATA; 1 = "tick-start request broadcast, waiting for every remote peer's data before advancing" | `0x407E05`, `0x407FD3` | `0x406564`, `0x407D33` (clear), `0x408090` (set) |
| `+0x024` | 4 | ptr | **`messageQueue`** — the global app message queue `dword_9141C0`; `+4` record-pointer array, `+8` capacity, `+12` count (see §5) | `0x407CF6`, `0x407D10`, `0x407D28`, `0x406D24` | `0x40654B` |
| `+0x028` | 4 | ptr | **`commandSink`** — `CVXGameScreen + 0x22C`; handle for `sub_4E9610` (apply) / `sub_4E9000` (flush) | `0x407B5A`, `0x407B65` | `0x406555` |
| `+0x02C` | 8 | obj | **embedded string/stream sub-object header** (`vftable off_7B7D08`, `vbtable &unk_7B8928`); ctor `sub_6BEEA0`; vtable restored in the dtor | — | `0x406275`, `0x406CAB`, `0x406CCD` |
| `+0x034` | 16 | `sockaddr_in` | **local address** of this peer (`WSAAddressToStringA` at `0x406966` is given `(LPSOCKADDR)(a1+0x34)`) | `0x40695A` | `0x4068DE`–`0x4068F6` |
| `+0x044` | 8 | — | tail of the sub-object started at `+0x2C` (`+0x48` = secondary vftable `off_7B7CD4`); **this storage is reused by the `sockaddr_in` above** — overlapping lifetime, purpose **unknown** | — | `0x406275`, `0x406CCD` |
| `+0x04C` | 4 | int | **`localPlayerIndex`** 0…7, `-1` until a local address is matched | `0x407B0E`, `0x407E43` | `0x406610` (`-1`), `0x4067E2` |
| `+0x050` | 4 | ptr | **`peerTable`** — 0x160-byte peer/transport table (see §2.2) | `0x407D9C`, `0x407FFA` | `0x406938` |
| `+0x054` | 4 | int | **`tick`** — the tick about to be simulated; `0` only right after construction | `0x407531`, `0x407A30` | `0x406281`, `0x407A59` (`tick = old+1`) |
| `+0x058` | 4 | u32 | **`localHash`** — XOR of `dword_A6F1C8…dword_A6F1E8` (9 dwords) computed at the start of the advance; transmitted in this tick's record | `0x406DBB` (`sub_406D60`) | `0x406284`, `0x407A50` |
| `+0x05C` | 4 | int | **`pts`** — per-tick latency/lead figure for the duration/delay estimator; sent as a **u16** | `0x406DB7`, `0x4078D0` | `0x4062A1` (`1000`), `0x407A5F` |
| `+0x060` | 4 | u32 | **`tickStartTime`** — `GetTickCount()` sampled at the start of the advance | `0x4075A3` | `0x40629B`, `0x407A7E` |
| `+0x064` | 4 | u32 | **`tickStartRequestTime`** — wall clock of the kind-4 "start tick" request; no direct reader (it is read back through the prev copy `+0x88`) | — (`+0x88` read at `0x406DDA`) | `0x40629E`, `0x407A81`, `0x407FF7` |
| `+0x068` | 1 | bool | **`pauseToggleRequest`** — "this player requested a pause toggle on this tick"; **transmitted as byte 7 of the 7-byte peer record** | `0x406DB4` | `0x406287`, `0x407A84` |
| `+0x069` | 1 | bool | **`pauseRequestValue`** — requested pause direction latched with the request; local only, never transmitted, and **never used to pick the new state** (the replay path toggles); it only gates the "paused/unpaused" print at `0x407BA1` | `0x407A1F`, `0x407BA1` | `0x40628A`, `0x407A87` |
| `+0x06A` | 2 | pad | alignment | — | — |
| `+0x06C` | 4 | int | **`duration`** — tick length chosen last time (IIR state), clamped to `[minTickSize, maxTickSize]` | `0x40793E`, `0x406DC8` (via prev) | `0x40628D`, `0x407A6F` |
| `+0x070` | 4 | int | **`delay`** — extra delay chosen last time (IIR state), capped at `duration/2` | `0x4079A2` | `0x406290`, `0x407A8D` |
| `+0x074` | 4 | u32 | **`advanceTime`** — wall-clock stamp written twice per advance (`0x407857`, `0x407A8A`); **no reader found** | — | `0x406293`, `0x407857`, `0x407A8A` |
| `+0x078` | 36 | record | **`prev`** — previous tick record, `memcpy` of `+0x54` for 36 bytes (`rep movsd ecx=9`) | `0x407A19`, `0x407A1F`, `0x407C8B` | `0x407A35` |
| `+0x078` | 4 | int | `prev.tick` | `0x4075A0`, `0x4079F3` | `0x407A35` |
| `+0x07C` | 4 | u32 | `prev.localHash` — the hash compared against the peers' hashes | `0x407C8B`, `0x407D5A` | `0x407A35` |
| `+0x080` | 4 | int | `prev.pts` | — | `0x407A35` |
| `+0x084` | 4 | u32 | `prev.tickStartTime` | — | `0x407A35` |
| `+0x088` | 4 | u32 | `prev.tickStartRequestTime` — used to measure how late the previous tick's start request was | `0x406DDA` | `0x407A35` |
| `+0x08C` | 1 | bool | `prev.pauseToggleRequest` | `0x407B6E` (`var_AD`) | `0x407A35` |
| `+0x08D` | 1 | bool | `prev.pauseRequestValue` | `0x407BA1` (`var_AE`) | `0x407A35` |
| `+0x08E` | 2 | pad | | — | — |
| `+0x090` | 4 | int | `prev.duration` | `0x406DC8` | `0x407A35` |
| `+0x094` | 4 | int | `prev.delay` | `0x406DD2` | `0x407A35` |
| `+0x098` | 4 | u32 | `prev.advanceTime` | — | `0x407A35` |
| `+0x09C` | 768 | 24 × 32 | **peer × generation slot ring** — `slot(i,t) = +0x9C + 32*(i + 8*(t % 3))`, `i` = peer index, `t` = tick (see §4) | — | — |
| `+0x39C` | 4 | int | **`nackRound`** — retry counter of the current tick-start/NACK escalation; also indexes the backoff table `dword_809168[]` | `0x40702D`, `0x4080DE` | `0x406558`, `0x408065`, `0x407CA8`, `0x40813F` |
| `+0x3A0` | 4 | u32 | **`lastProgressTime`** — wall clock when the barrier was armed; the kind-5 timeout compares `now - this` | `0x4080CE` | `0x40655E`, `0x40805F` |
| `+0x3A4` | 32 | 8 × u32 | **`waitingLogBucket[i]`** — last "Waiting for player" bucket printed for peer `i` (throttle) | `0x4070C5` | `0x406567` loop, `0x4070D2` |
| `+0x3C4` | 32 | 8 × u32 | **`lastNackTick[i]`** — last tick for which peer `i` was NACKed, initialised to `-1` | `0x406FA4` | `0x406567` loop (`-1`), `0x406FA4` |
| `+0x3E4` | 1 | bool | **`dead`** — early-out for the dispatcher (`0x407D76`). **Never set to 1 anywhere** (only `0x406B0F` writes 0), so the state is unreachable in this build | `0x407D76` | `0x406B0F` |
| `+0x3E8` | 4 | int | **`minTickSize`** (ms), default 100, `Config.ini [NetWork] MinTickSize` | `0x40794B`, `0x40795C` | `0x406315` |
| `+0x3EC` | 4 | int | **`maxTickSize`** (ms), default 2000, `Config.ini [NetWork] MaxTickSize` | `0x407953`, `0x407968` | `0x40631B` |
| `+0x3F0` | 1 | bool | **`pauseRequestPending`** — set by the screen's pause slots, consumed and cleared in the advance | `0x407A53` | `0x539A12`, `0x539A52`, `0x539A94`, `0x407ABE` (clear) |
| `+0x3F1` | 1 | u8 | **`pauseRequestValue`** — requested pause state latched with the pending request; **never cleared** (persists) | `0x407A62` | `0x539A19`, `0x539A59`, `0x539A9B` |
| `+0x3F2` | 1 | u8 | **`initialRemoteMask`** — snapshot of the remote-peer mask at construction; never updated | `0x4086B7` | `0x406952` |
| `+0x3F3` | 1 | pad | | — | — |

### 2.1 The embedded sub-object at `+0x2C`

`sub_6BEEA0(a1+0x2C, 1)` at `0x406275` initialises a **32-byte MSVC iostream/string style object**
(vftable `off_7B7D08`, vbtable `&unk_7B8928`, secondary vftable `off_7B7CD4` at `+0x48`) — the same
constructor is used by `sub_404150` to build the eight 32-byte peer address strings and by `sub_403B70` for
`std::strstream` temporaries. The destructor restores the two vtable words at `0x406CAB`/`0x406CCD`.

**UNVERIFIED:** the object's *use*. Nothing between construction and destruction reads it. Worse, the
constructor zeroes `+0x34…+0x43`, and those same bytes are then overwritten with the local `sockaddr_in`
(`0x4068DE`), so the two objects deliberately alias. Treat `+0x2C…+0x4B` as opaque construction scratch.

### 2.2 The peer table at `+0x50`

`operator new(0x160)` at `0x4068F1`, built by `sub_404150` (`0x406919`) and finalised by `sub_404AF0`
(`0x40693B`):

| offset in table | contents | evidence |
|---|---|---|
| `+32*i + 0x14` | peer `i` IPv4 address, **network byte order** (always read through `ntohl`) | `0x407DA2`, `0x408055`, `0x406FA9` |
| `+32*i + 0x12` | peer `i` UDP port | `0x404BDC` (`sub_404B90`) |
| `+0x108` (264) | **live remote-peer bitmask**, one bit per player index 0…7 | see §7 |
| size | `0x160` (352) | `0x4068F1` |

`+264` is filled at construction with the mask of the eight configured addresses that **failed** the
"is this one of my local interfaces?" test `sub_405730` (`0x405730` compares the address against
`dword_913C04+292`/`+296`). The local player's bit is therefore **never set**; `+0x4C` holds its index.
This matters: every `+264` loop iterates *remote* peers only.

---

## 3. State machine

### 3.1 State variables

| field | values | role |
|---|---|---|
| `+32` `tickBarrierArmed` | `0`, `1` | the only real connection state |
| `+996` `dead` | always `0` | unreachable state; the flag is never raised |
| `+0x3F0` `pauseRequestPending` | `0`, `1` | per-tick request latch (not a connection state) |
| `+0x3F1` `pauseRequestValue` | byte | payload of the request latch |
| `nackRound +0x39C` | 0…n | escalation counter inside the waiting state |
| `byte_8F35C9` (global) | 0/1 | **outside** this object: the "abort the whole match" flag |

### 3.2 Events

`sub_407D70` is the single dispatcher (`0x407D70`). Its `a3` argument is the event kind. **Only three kinds
come from the wire**; kinds 4 and 5 are local pseudo-events:

| kind | origin | address |
|---|---|---|
| 0 DATA | received record with no NACK/leave field (`sub_407370` `0x4074EE`) | wire |
| 2 NACK | received record carrying a resend request (`0x4074A4`) | wire |
| 3 LEAVE | received record with `*(packet+0x1C0) != 0` (`0x4073FB`) | wire |
| 4 START-TICK | injected by `CVXGameMultiplayer_Update` (`0x53997B`) | local |
| 5 SPLIT/TIMEOUT | injected by the message-queue callback `sub_4081D0` (`0x4081F7`) | local |

### 3.3 Transitions

| # | from | event / condition | action | to | addresses |
|---|---|---|---|---|---|
| T0 | — | `operator new` + ctor | tick=0, prev=0, `+32`=0, ring zeroed, defaults loaded | **RUN/tick 0** | `0x5393E7`, `0x406230` |
| T1 | RUN/tick 0 | kind 4, `tick == 0` | immediately `sub_407500` | RUN/tick 1 | `0x407FDE`–`0x407E10` |
| T2 | RUN | kind 4, `+32 == 0`, every remote peer's `slot+0x14 != 0` | `sub_407500` (advance) | RUN | `0x407FD3`, `0x40803D` |
| T3 | RUN | kind 4, `+32 == 0`, some remote peer missing data | `sub_407130(0)` NACK round; `+0x3A0 = now`; `+0x39C = 0`; post the timeout message (no cancel); `+32 = 1` | **WAIT** | `0x40804D`–`0x408090` |
| T4 | WAIT | kind 0, `sub_405A90()!=0` (all present) and `+32 == 1` | `sub_407500` | RUN | `0x407DF6`–`0x407E10` |
| T5 | any | `sub_407500` completes | `+32 = 0`; `+0x39C = 0`; free the oldest ring row; cancel the timeout message; send local record | **RUN**, tick+1 | `0x407A59`, `0x407CA8`, `0x407CF6`, `0x407D33` |
| T6 | WAIT | kind 5 fires (timeout message came due), `now - +0x3A0 < timeout` (`dword_8091C8` 90 000 ms while `tick <= 5`, else `dword_8091CC` 30 000) | NACK round (single peer until `+0x39C >= 3`, then broadcast); cancel + re-post the timeout with a longer backoff; `+++0x39C` | WAIT | `0x4080CE`–`0x40813F` |
| T7 | WAIT | kind 5, timeout expired | print "Attempt to split the network"; `sub_4084C0`: evict every remote peer whose slot for this tick is empty (clear bit, free slot); `byte_8F35C8 = 1`; re-enter kind 0 | RUN (reduced) | `0x408150`, `0x408189`, `0x40857A`, `0x40862E` |
| T8 | any | kind 3 (peer left) | `sub_406F30` relays the quit to the mask; `byte_8F35C9 = 1` | **abort** (screen teardown) | `0x40819F`–`0x4081AF` |
| T9 | any | hash mismatch in `sub_407500` | `sub_408270(tick, +0x7C, peerHash)`; raises `byte_8F35C9` | **abort** | `0x407D53`–`0x407D60`, `0x40846C` |
| T10 | any | `+996 != 0` | dispatcher returns 0 immediately | DEAD | `0x407D76` (never reached) |

### 3.4 Commentary

* The connection itself has **no explicit state field beyond `+32`**. Every "state" that matters to the
  player (desync, peer-left) is held in the global `byte_8F35C9` and executed by the screen loop, not here.
  See `desync-teardown.md`.
* Kind 4 is the *local* heartbeat: the multiplayer screen calls `sub_407D70(conn, 4, -1, -1, -1)` once per
  frame while the sim is in the right phase (`0x53996D`), and the handler decides whether the next tick can
  start. It is the "ACK" of the older architecture note but it never crosses the wire.
* Kind 5 is likewise local: the only producer is the message-queue callback `sub_4081D0` (`0x4081F7`). The
  "split network" decision is a **local timeout**, not a packet.
* `+0x3F0`/`+0x3F1` are a per-tick latch, not a state. The three screen vtable slots at
  `off_7C8428 + 0x48/0x4C/0x50` are pause / unpause / conditionally-paused request wrappers
  (`sub_539CA0`→`0x5399F0` proceeds only if `IsPaused()==0` at `0x539A03`; `sub_539CB0`→`0x539A30`
  proceeds only if `IsPaused()!=0` at `0x539A41`; `sub_539CC0`→`0x539A70` checks the screen byte at
  `+0x1D5`). All three do `conn[+0x3F0] = 1; conn[+0x3F1] = arg` (`0x539A12`/`0x539A19` etc.). The advance
  converts them into `+104`/`+105` and clears only `+0x3F0` (`0x407A53`, `0x407A84`, `0x407A87`, `0x407ABE`).
* Pause is **a toggle, not a state**: `0x407B86` calls `Sim_IsPaused()` (`vtable+0x54` = `sub_5088D0`),
  inverts it (`neg al / sbb al,al / inc al` at `0x407B8F`) and calls `Sim_SetPaused` (`vtable+0x3C` =
  `sub_508870`) whenever the previous tick carried a pause request *or* any peer's request bit is set.
  The latched direction (`+0x3F1` → `+0x69` → `+0x8D`) is **never used to choose the new state**; it only
  gates whether `sub_405BA0` (`0x405BA0`) prints "`%s1 paused/unpaused the game`" — and even that text is
  chosen from the *post-toggle* `IsPaused()`.

---

## 4. The per-peer 32-byte slot and the 3-generation ring

### 4.1 Slot layout

Base `+0x9C`, 24 slots of `0x20` bytes, index `i + 8*(t % 3)` (`i` = peer 0…7, `t` = tick).
Constructor `sub_405A30` (`0x405A30`), destructor `sub_40A900` (`0x40A900`), both installed via
`` `eh vector constructor/destructor iterator' `` at `0x4062EF` / `0x406B2E` with `(base=+0x9C, 0x20, 24)`.

| slot off | abs off | size | meaning | R | W |
|---|---|---|---|---|---|
| `+0x00` | `+0x9C` | 4 | **unknown** — not touched by the slot ctor or dtor; no reader found | — | — |
| `+0x04` | `+0xA0` | 4 | **fragment vector begin** — array of 0x1A8-byte records `{u8 payload[0x1A4]; u32 len}` | `0x405EF0` (`0x405F7D`) | `0x405EF0` (`0x405F8E` memcpy), freed `0x407CC7` |
| `+0x08` | `+0xA4` | 4 | fragment vector end | `0x405FE0` | `sub_4088C0` (from `0x405F4D`/`0x405F68`) |
| `+0x0C` | `+0xA8` | 4 | fragment vector capacity end | `0x405FDD` (end−begin) | `0x4060CA`, `0x4060F9` (clear), `sub_4088C0` |
| `+0x10` | `+0xAC` | 4 | **payload size** — total reassembled length; must be `>= 7` to parse | `0x406023`, `0x407B1E`, `0x407650`, `0x4085A1` | `0x405FD4` (`=0`), `0x406020` (sum), `0x406EF7` (send), `0x4060DA` (clear) |
| `+0x14` | `+0xB0` | 4 | **payload pointer** — assembled contiguous record; non-NULL = "we hold this peer's packet for this tick" | `0x405FC0`, `0x407B24`, `0x407652`, `0x40802C` | `0x406031` (alloc), `0x406EF4` (send), `0x4060D7` (clear) |
| `+0x18` | `+0xB4` | 1 | **pause-toggle byte** of that peer for that tick (bit 0 read as "requested") — **not** a delivered flag | `0x407C6A` | `0x4076F0` (parsed from the wire record), `0x4060E0` (clear) |
| `+0x1C` | `+0xB8` | 4 | **arrival timestamp** `GetTickCount()`, or the estimated arrival for a NACK-only record | `0x407468`, `0x40746F` | `0x407437`, `0x40748A`, `0x4060DD` (clear) |

Ring total = `0x9C + 24*0x20 = 0x39C`, exactly where `nackRound` begins. This tiling is the strongest proof of
the 24-slot count.

**Only 8 fields and 32 bytes** — there is no hidden ninth field; `+0x00` is simply never used.

### 4.2 Ring discipline

* **3 generations, 8 peers.** `slot(i,t)` is chosen solely by `t % 3`; `t` and `t+3` share a row.
* **Fill.** A received packet for tick `t` is appended fragment-by-fragment into `slot(i,t)` by
  `sub_405EF0` (`0x405EF0`, call from `0x4074D7` with `eax = slot`), then assembled and CRC-checked by
  `sub_405FC0` (`0x405FC0`: length sum, `operator new`, `memcpy`, CRC16 with table `dword_820CD0`).
  Our own record for `tick+1` is written by `sub_406D60` (`0x406D60`, from `0x407AD4`) only when
  `slot+0x14 == 0`.
* **Free.** At the **end** of every advance, the row of `v67 =` the value of `+0x78` read before the copy —
  i.e. `tick-1` at entry to the advance, `tick-2` by the time of the free, because `+0x54` is already
  incremented — is freed wholesale: both heap blocks per slot, all fields zeroed
  (`0x407CA8`–`0x407CF4`, 8 iterations of `0x20`). `+0x39C` is reset in the same block (`0x407CA8`).
* **History retained.** At any instant the three rows hold: the tick being collected (`tick`), the tick just
  simulated (`tick-1`) and early packets for `tick+1`. A row therefore lives from the first packet of its tick
  until the end of the *next* advance — roughly two tick periods, three generations.

### 4.3 Can a late packet land in a newer tick's slot?

**No.** `sub_407370` gates every received record on

```
0x4073CB  mov  eax,[edi+2]        ; record tick
0x4073CE  cmp  eax,[esi+78h]     ; == prev (+0x78)
0x4073DA  cmp  eax,[esi+54h]     ; == tick (+0x54)
0x4073DE  inc  ecx
0x4073DF  cmp  eax,ecx           ; == tick+1
0x4073E1  jnz  reject
```

so the accepted set is `{prev, tick, tick+1}` — three consecutive tick numbers. Modulo 3 these are exactly
three distinct residue classes, and the ring has exactly three rows. Consequently a packet for tick `t` can
only address the row for `t % 3`, and the only other tick that ever maps there is `t±3`, which is outside the
acceptance window.

Two residual behaviours worth knowing:

* After an advance (`prev = t`, `tick = t+1`) the window becomes `{t, t+1, t+2}`, so a **duplicate of the tick
  that was just simulated** is still accepted. It is written into row `t % 3`, which still holds `t`'s
  fragments; `sub_405EF0` overwrites fragment `k` in place. Harmless: `t`'s hash was already consumed, and
  the row is freed at the end of the next advance, long before `t+3` reuses it.
* A late packet for `t-1` arriving **before** the advance of `t` is accepted (the window still includes
  `prev = t-1`) and written into row `(t-1)%3`; that row is freed at the end of the very same advance, so the
  data is never parsed. The window moves to `{t, t+1, t+2}` as soon as the advance completes.

---

## 5. The message-queue pointer at `+36`

`+36` is **not** a connection-local callback list. It is the application-global queue object `dword_9141C0`
(passed as the fourth ctor argument at `0x5393FE`).

### 5.1 The queue object

* 0x28 bytes, created in `sub_7295C0` by `operator new(0x28)` (`0x729607`, `0x7297C0`),
  vtable `off_7DCD58` (`0x7DCD58`).
* It is a **deadline-ordered priority queue** (binary min-heap) of 0x28-byte messages:
  `+4` heap array of record pointers, `+8` capacity, `+12` live count, `+0x10` comparator
  (`sub_6B8E20`, stored by the ctor at `0x6B8E78`), `+0x1C` record free-list,
  `+0x20` a second sorted array of `{u32 due; void* rec}` (insert `sub_6B9120`, not used by the network).
* **Record** = 0x28 bytes, copied verbatim by `sub_6B9210` (`0x6B9210`, vtable slot +0x20), which then
  heap-inserts it with `sub_6CE390`:
  `+0 u16 type` (`2` = call a function pointer, `3` = call an object's virtual, `16` = window message),
  `+4 void (*fn)(record)`, `+0x20 u32 due`, `+0x24 u32 id`.
* **Ordering is by `+0x20` then `+0x24`** — comparator `sub_6B8E20` (`0x6B8E20`) compares
  `*(u32*)(a+0x20)` and then `*(u32*)(a+0x24)`.
* **Pump** `sub_6B8FD0` (`0x6B8FD0`, vtable slot +8): while the heap is non-empty and the top record is due
  (`rec[+0x20] <= now`) it pops it, calls vtable+0x24 (`sub_6B9310`) to dispatch it, then vtable+0x2C
  (`sub_6B9380`) to recycle it. `sub_6B9310` ignores `type == 0` (cancelled) and otherwise calls vtable+4 =
  `sub_6A1490`, which for type 2 executes `record->fn(record)`.

### 5.2 What the connection registers

`sub_406D00` (`0x406D00`) loads the constants and tail-calls `sub_408200` (`0x408200`), which posts the record
through `(*(*(conn+0x24) + 0x20))(queue, &rec)`:

| rec off | value |
|---|---|
| `+0` | `2` (`0x408222`) |
| `+4` | `sub_4081D0` (`0x408233`) |
| `+8` | `0` (`0x408228`) |
| `+0x10` | `0x1922ADD6` (`0x406D09`) |
| `+0x14` | `2` (`0x406D04`) |
| `+0x18` | `0` (`0x406D02`) |
| `+0x1C` | `GetTickCount()` (`0x40823B`) — post time |
| `+0x20` | `GetTickCount() + delay` (`0x40824A`) — **due time; the pump honours it** |
| `+0x24` | monotonically increasing id `dword_A6FE90` (`0x408207`/`0x408210`) |

`sub_4081D0` (`0x4081D0`):

```c
if (rec[+0x10] == 0x1922ADD6 && rec[+0x14] == 2 && dword_8F35CC != NULL)
    sub_407D70(dword_8F35CC, ..., 5, -1, -1, -1);   // synthetic SPLIT/TIMEOUT
return 0;                                           // record is a bit pattern, not an object
```

Both guards match the posted record, so the callback is live: `delay` milliseconds after the post it injects a
kind-5 event. `delay` is computed by the caller from the NACK backoff table — in the kind-5 branch
`((duration + delay) * dword_809168[nackRound]) / 100` floored at `dword_8091D0` (`MinNackTime`, 100 ms)
(`0x4080D8`–`0x408125`).

### 5.3 Callers and cancellation

| operation | function | address |
|---|---|---|
| post | `sub_406D00` → `sub_408200`; called from kind-4 (`0x408086`) and kind-5 (`0x408132`) | `0x406D00`, `0x408200` |
| cancel by scan | `sub_406D20` (walks `queue+4`, `count=queue+12`, zeroes `type` when `type==2 && fn==sub_4081D0`) | `0x406D20`, `0x406D24` |
| cancel by scan | tick tail, same predicate (runs on **every** completed advance) | `0x407CF6`–`0x407D31` |
| queue-side removal | `sub_6B9060` (by index, also zeroes `fn`) / `sub_6B9080` (by object) | `0x6B9060`, `0x6B9080` |

Note the asymmetry: the kind-5 branch cancels before re-arming (`0x408129` → `0x408132`), but the kind-4 branch at
`0x408086` arms **without** cancelling. In practice the tick tail clears the old one and `+32 == 0` means no wait is
pending, so a duplicate is only possible if kind 4 is re-entered while an unexpired message is still queued.

Cancellation only writes `type = 0`; the record stays in the heap until its due time, is then popped by
`sub_6B9310`, sees `type == 0` and is discarded without calling `fn`. No callback fires on desync or abort:
`sub_408270` and `sub_539D20` never touch `+36` or the queue, so a message posted by a destroyed connection
still fires later — it is neutralised only by the `dword_8F35CC != NULL` test at `0x4081E5`, which makes it a
no-op until the *next* match creates a new connection. A timeout inherited from a previous match would then
inject a kind-5 event into the new match; the new session's `+0x3A0` is 0, so the elapsed test at `0x4080CE`
would immediately look expired. This is a real (if narrow) cross-match hazard.

---

## 6. Resetting the connection for a new match

There is **no in-place reset**. `tick` returns to 0 only because a brand-new object is constructed:

1. `CVXGameMultiplayer::StartGame` `sub_539380` calls `sub_50CD70` (map/player setup) at `0x5393D5`.
2. If that succeeds it allocates `0x3F4` (`0x5393E2`) and calls `sub_406230` (`0x53941B`), which zeroes
   `tick`, `prev.tick`, the ring, both NACK arrays and the flags (§2), and loads `minTickSize`/`maxTickSize`.
3. The result replaces `dword_8F35CC` (`0x539433`). There is no `free` at this site, so a second StartGame
   without an intervening Shutdown would leak the previous object; the normal free is
   `CVXGameMultiplayer::Shutdown` `sub_539D20` → `sub_406BA0` + `free` + `dword_8F35CC = 0`
   (`0x53967E`–`0x53968E`).

No other code writes `+0x54` except the increment in `sub_407500` (`0x407A59`); no other code writes
`+0x58`/`+0x7C` except the advance. Hashing state and peer table therefore start clean per match, and every
teardown path (desync, peer-left, quit to menu) goes through the same object destruction.

---

## 7. Is the `+264` present-mask stale or inconsistent?

**What it is:** the bitmask at `peerTable+0x108` is the **live remote-peer mask** (never contains the local
player; see §2.2). It is read by every peer loop: `sub_407500` (`0x4079D1`, `0x407AC5`, `0x407ADC`, `0x407C6A`),
`sub_407D70` (`0x407FFD`, `0x4081A2`), `sub_407130` (`0x407139`), `sub_405A90` (`0x405A9A`), `sub_4084C0`
(`0x4084D5`, `0x408570`), `sub_408650` (`0x408669`), `sub_4BEBE0` (`0x4BEBF0`), `sub_4D7460` (`0x4D7554`).

**Who clears bits**

| path | clears `+264`? | address |
|---|---|---|
| split-network eviction (`sub_4084C0`), per silent peer | **yes**, after freeing that peer's slot | `0x40857A` (`&~bit`) |
| explicit player leave (`sub_4D7460`), when not local, not single-player, no GameSpy restart | **yes** | `0x4D755E` |
| wire LEAVE (kind 3) | **no** — it raises `byte_8F35C9` and the whole session is destroyed | `0x40819F`–`0x4081AF` |
| "Player %s1 dropped" (`sub_408650`) | **no** — it only removes the *simulation* player (`sim->vtable+0x44(index,1)`; the tail of the drop path, `0x4086C9`–`0x4086EF` builds the message) | `0x408650`, `0x4086B7` |
| desync (`sub_408270`) | **no** | `0x408270` |

**Verdict.**

1. **The desync loop does not iterate players that cannot supply a hash.** The loop
   (`0x407C80`–`0x407D60`) walks only set bits of `+264`; eviction clears the bit *and* frees the slot in the
   same critical section (`0x4084C0`), and a tick can only advance when every set bit has a non-NULL
   `slot+0x14` (`sub_405A90` gate at `0x407DF6` / `0x407E10` / `0x40803D`). A player removed from the mask
   is therefore never compared.
2. **But the mask can be stale relative to the simulation.** `sub_408650` reports a dropped player and
   removes them from the sim without touching `+264`, so the network keeps demanding that player's data.
   The match then stalls until the split timer fires (90 000 ms while `tick <= 5`, else 30 000 ms — `0x4080C0`),
   at which point `sub_4084C0` finally clears the bit. During that window the desync loop is not reached at all
   (the tick cannot advance).
3. **`+0x3F2` is stale by design.** It is a snapshot of the remote mask taken at construction (`0x406952`) and
   never updated; `sub_408650` uses it to tell "this index was a peer at match start" from "this index was
   always empty" (`test [ebp+3F2h], bl` at `0x4086B7`). Any peer that joined later would not be in it.
4. **One way to get a bogus peer hash: a short record.** The advance gate `sub_405A90` only checks that
   `slot+0x14 != 0`; the parser requires `slot+0x10 >= 7` (`0x40761E`) and otherwise calls `sub_405A50` to
   reset the slot. Such a peer's 7-byte hash entry is left at 0 (the array is zeroed at `0x407590`), so the
   desync compare at `0x407D53` can report a mismatch against hash `0`. Low probability (the RUDP layer should
   not deliver a <7-byte payload), but it is a real path. **UNVERIFIED** whether the RUDP layer can produce it.

---

## 8. Unverified / open

* **`+0x00…+0x1F`** — 8 dwords zeroed by the ctor with no reader anywhere in the binary's network users. Either
  reserved for an older design or an inlined container that was optimised away. Marked *unknown*, not guessed.
* **`+0x2C…+0x4B`** — the embedded stream/string object is never used after construction, and its storage
  aliases the local `sockaddr_in`. Purpose unknown.
* **`+0x74` `advanceTime`** — written at `0x407857` and `0x407A8A`, never read in the network module.
* **`+0x69` `pauseRequestValue`** — the latched direction never drives the state change; the replay path always
  toggles (§3.4) and only uses the byte to decide whether to print. Whether the original design intended a
  directed set-pause is unknown.
* **`sub_4081D0` guard constants** — the posted record carries `+0x10 = 0x1922ADD6` and `+0x14 = 2`, so the
  guard matches and the callback is live (verified: the constant is loaded at `0x406D09`, compared at
  `0x4081D7`). What still is not verified is **who pumps the queue**: `sub_6B8FD0` is referenced only from
  vtable slot +8 of `off_7DCD58`; the virtual caller lives outside the network module and was not traced.
  If the pump is never called while a match is running, the kind-5 escalation never happens and a silent peer
  stalls the match forever instead of being evicted after 90 s/30 s.
* **`+0x3F2` vs. late joiners** — no code path was found that rebuilds the peer table or the mask after
  construction, so a late-joining player is not representable in this connection object at all.
* **Threading** — `sub_407370` is reached only from `sub_407240` (`0x407240`) which is called from the screen's
  per-frame `Update` (`0x53972A`); the connection's ring is therefore mutated only on the main thread. The
  receive thread (`Net_RecvLoop`) only fills the RUDP queues, so the ring needs no lock. This is an inference
  from the call graph, not from a runtime observation.

---

## 9. Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x406230` | `NetConnection_ctor` | Sole caller is `sub_539380` immediately after `operator new(0x3F4)` (`0x5393E7`→`0x53941B`) | Initialises every field the network module reads: tick `+0x54`, ring `+0x9C`, peer table `+0x50`, min/max tick size | high |
| `0x406BA0` | `NetConnection_destructor` | Called from the allocation-failure path (`0x53943C`) and from `CVXGameMultiplayer_Shutdown` (`0x539680`) before `free()` | Runs `` `eh vector destructor iterator'(+0x9C, 0x20, 24, sub_40A900) ``, frees the transport and peer table | high |
| `0x406D60` | `NetConn_SendLocalTickRecord` | Writes the local player's slot `+0x10/+0x14` for `tick+1` (`0x406EF4`/`0x406EF7`) using `+0x58/+0x5C/+0x68` | Sole caller `0x407AD4`, immediately after the advance increments `+0x54` | high |
| `0x408200` | `NetQueue_PostTimedMessage` | Fills a 0x28-byte queue record `{type=2, fn=sub_4081D0, guard 0x1922ADD6, due=now+delay, id}` (`0x408200`–`0x408256`) | Posts through `(*(*(conn+0x24)+0x20))(queue,&rec)`, the global message queue's slot +0x20 | high |
| `0x406D20` | `NetConn_CancelSplitTimer` | Walks `*(conn+0x24)+4` up to `+12` and zeroes records with `type==2 && fn==sub_4081D0` (`0x406D24`–`0x406D50`) | Sole call site `0x408129`, immediately before `sub_406D00` re-arms the timer in the kind-5 branch | high |
| `0x406D00` | `NetConn_ArmSplitTimer` | Loads the record guard constants `0x1922ADD6`/`2`/`0` into `eax`/`ecx`/`edx` (`0x406D02`–`0x406D0E`) | Pushes `(conn, delay)` and tail-calls `sub_408200`; both callers are the NACK-escalation sites (`0x408086`, `0x408132`) with a backoff delay computed just above | high |
| `0x4081D0` | `Net_TimerCallback_SplitNetwork` | Posts a synthetic kind-5 event to `sub_407D70` (`0x4081F7`) | Registered as the only `type==2` callback the connection owns (`0x408233`) | high |
| `0x407130` | `Net_SendNackRound` | Iterates `+264` and calls `sub_406F90`/`sub_404CA0` for every present peer whose slot for the current tick is empty (`0x4071A5`–`0x407226`) | Its stack argument switches single-peer vs whole-mask NACKing; the kind-5 handler passes `(nackRound >= 3)` (`0x408108`–`0x408115`) | high |
| `0x405A90` | `Net_AllRemoteDataPresent` | Returns 0 when a set bit in `+264` has `slot+0x14 == 0` (`0x405A90`–`0x405ADE`) | Its result gates the tick advance at `0x407DF6` and `0x407E10` | high |
| `0x405EF0` | `NetPeerSlot_AppendFragment` | Copies a ≤0x1A4-byte fragment into the 0x1A8-byte record array at `slot+4`, storing the length at `+0x1A4` (`0x405F7D`–`0x405F9B`) | Called with `eax = &slot(i, tick%3)` from `0x4074D7` for every received record | high |
| `0x405FC0` | `NetPeerSlot_AssemblePayload` | Sums fragment lengths into `slot+0x10`, allocates `slot+0x14`, concatenates, verifies CRC16 | On CRC failure it frees the fragments and clears `+0x10/+0x14/+0x18/+0x1C` (`0x405FC0`–`0x4060FE`) | high |
| `0x405A30` | `NetPeerSlot_ctor` | Installed as the ctor of the 24-element, 0x20-byte vector at `+0x9C` (`0x4062EF`) | Zeroes exactly the slot fields (`+4…+0x1C`) and nothing else | medium |
| `0x40A900` | `NetPeerSlot_dtor` | Installed as the dtor of the 24-element, 0x20-byte vector at `+0x9C` (`0x406B2E`) | Frees only `slot+4` and nulls `+4/+8/+0xC`; the per-row free in `sub_407500` (`0x407CC0`) is inlined, not this routine | medium |
| `0x405A50` | `NetPeerSlot_Reset` | Frees `slot+4` and `slot+0x14`, zeroes the rest of the slot | Called from `sub_407500` at `0x407624` when a slot's payload is shorter than the 7-byte record | medium |
| `0x4084C0` | `Net_EvictSilentPeers` | Frees each silent peer's slot and clears its bit in `+264` (`0x408520`–`0x40857A`) | Called only from the kind-5 timeout branch (`0x408189`) and sets `byte_8F35C8` | high |
| `0x408650` | `Net_ReportDroppedPlayers` | Prints `"[[28787116]]Player %s1 dropped"` for indices in `+0x3F2` but not in `+264` (`0x4086B7`) | Then calls `sim->vtable+0x44(index, 1)` to remove the simulation player | medium |
