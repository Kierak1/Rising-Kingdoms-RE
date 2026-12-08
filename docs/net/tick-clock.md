# NET-03 — The Lockstep Tick Clock and its Scheduling

Binary: `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe`, image base `0x400000`, MSVC ~2003, native x86.
All addresses are virtual addresses (VA) at the default image base. Read-only analysis; no
names, patches or bytes in the IDB were changed.

Companion document: `D:\Dev\RK\ReverseEngineering\SDK\docs\network_architecture.md`.

---

## 0. TL;DR

* There is **no timer-driven tick**. The lockstep tick is advanced from inside the UDP packet
  dispatcher `sub_407D70` (`Network_ProcessPacket`), and only there. Two call sites, both
  guarded by "do we now have everybody's data for this tick".
* The tick length is chosen **per tick** from a priority table for the first 10 ticks, then from
  an IIR filter over the *slowest peer's* self-reported tick figure, clamped to
  `[MinTickSize, MaxTickSize]` from `Config.ini → [NetWork]`.
* The clock lives in the **simulation object** `dword_8F3730` (a 25 868-byte object), in a block
  of ~52 bytes starting at `+1076`. The network code double-buffers a 36-byte "last tick record"
  in its own connection object at `+84` / `+120`.
* The `[TICKCHANGE]` line is emitted *after* the tick number has already been incremented, so its
  second number is the tick **about to be simulated**, and `Time=` is the simulation clock, not
  wall-clock.
* Wall clock = `GetTickCount()` (vtable slot `+92` of `dword_9141C4` is literally a thunk to
  `__imp_GetTickCount`).

---

## 1. Who owns the clock: `dword_8F3730` is the simulation object

`dword_8F3730` is `0xFFFFFFFF` in the file image and is written only at these sites
(`idautils.XrefsTo` on `0x8F3730`, write xrefs):

| site | function | what is stored |
|---|---|---|
| `0x566480` | `sub_5662B0` | `dword_8F3730 = v12 + *(DWORD*)(v12+4)` — a **sub-object** of a `0x650C`-byte allocation |
| `0x566D04`, `0x566D57` | `sub_566970` | same, restore-from-save path (`0x650C` or `0x653C` allocation) |
| `0x726F03` | `sub_726EC0` | re-point during module init |
| `0x726F6C…0x7270D9` | `sub_726F20` | re-point (5 stores) |
| `0x729029` | `sub_7281C0` | re-point |
| `0x729C2B` | `sub_729990` | re-point |

Evidence for the size:

* `sub_5662B0`: `v11 = operator new(0x650Cu)` → `v12 = sub_50DBB0(v11, 1)` →
  `dword_8F3730 = v12 + *(_DWORD *)(v12 + 4)`. The `+ *(...+4)` is the MSVC multiple-inheritance
  vtable displacement, so `dword_8F3730` is **not** the allocation base.
* `sub_50DBB0`'s constructor chain (`sub_5082B0`) lays out 16 player records of `0x5FC` (1532)
  bytes at `+1216`: `+1216 + 16*1532 = +25728`, and the tail cluster at `+25728…+25784` is still
  inside `0x650C` (25 868). Therefore the object is a **world/simulation object of 25 868 bytes**,
  and the tick clock is only a small embedded part of it.

`sub_50A610` prints the fields with their engine-side names, which is the single best piece of
evidence for the clock block:

```
[GAMETIME]
gamespeed           = *(DWORD*)(this + 1080)
gametime            = *(DWORD*)(this + 1100)
gametimetickstart   = *(DWORD*)(this + 1104)
gametimetickend     = *(DWORD*)(this + 1108)
paused              = *(BYTE *) (this + 1076)
```

### 1.1 Field table — clock block

| offset | size | name | meaning | evidence |
|---|---|---|---|---|
| `+0` | 4 | `vftable` | sim object vtable | `sub_407500 0x407B51` `mov edx,[ecx]` / `call [edx+54h]`; `sub_5662B0` |
| `+80` | 1 | `bNoNetwork` *(unverified name)* | non-networked / standalone mode; suppresses player-elimination services | `0x4E9000` `if (*(BYTE*)(dword_8F3730+80) != 0 …)`; `sub_50B810 0x50BB3x` `if (*(BYTE*)(this+80)==0) { sub_508940(0); sub_501D20(); }` |
| `+488`,`+489` | 1+1 | flags | set to 1 by `sub_5082B0`; cleared/set by `sub_50B810` and `sub_5096D0` | `sub_5082B0` (`*(a1+488)=1; *(a1+489)=1`) |
| `+512` | 4 | `cmdidseed` | command-id seed, dumped as `[SEEDS] cmdidseed` | `sub_50A610` sprintf |
| `+576` | — | sub-object | `sub_4E8C10(this+576)`, dumped with `sub_4E9800(this+576)` | `sub_5082B0`, `sub_50A610` |
| `+1068` | 4 | clock sub-object vftable | virtual clock accessor table (`(*(vtbl+4))(a1+1068, stream, mode)` serialises it) | `sub_50AE70 0x50AEA1/0x50AEB3`; `sub_508870 0x5088A7` `sub_515DD0(this+1068)` |
| `+1072` | 4 | vbtable adjustor of that sub-object | MSVC MI bookkeeping | `sub_50E160` (`this+1072`) |
| `+1076` | 1 | **`paused`** | pause flag; also gates the tick-deadline update | `sub_50A610` (`paused = %d`); `sub_5088D0` returns it; `sub_508870` writes it; `sub_407500 0x407559/0x407BFD` |
| `+1080` | 4 | **`gamespeed`** (‰) | speed multiplier; `duration*gamespeed/1000`, so 1000 = 1× | `sub_50A610` (`gamespeed = %d`); `sub_407500 0x407C0F/0x407C23` (÷1000 by magic `10624DD3>>6`); setter `sub_4C4530` clamps to `[1, 100000]` and is called from `sub_5096D0 0x509CFD/0x509D43` with the `GamePlay/Speed3` config value |
| `+1084` | 4 | `curBudget` (accumulator read) | start of the per-tick budget chain; only written through the +1088 resync store | `sub_407500 0x407BB8` read, `0x407BDD` resync write |
| `+1088` | 4 | `budgetResyncMark` | baseline of the 2000 ms resync window | `sub_407500 0x407BC4/0x407BDD`; `sub_515DD0` (`+20`) |
| `+1092` | 4 | `prevBudget` | previous accumulator (per-tick delta source) | `sub_407500 0x407BF7`; `sub_515DD0` (`+24`) |
| `+1096` | 4 | `nextBudget` | `acc + duration + delay` — the whole wall-clock budget of the tick that just began | `sub_407500 0x407BE5/0x407C07`; `sub_515DD0` (`+28`) |
| `+1100` | 4 | **`gametime`** (ms) | simulation clock; printed by `[TICKCHANGE] Time=` and by `[GAMETIME]`; the guard compares it to `+1108 - 1` | `sub_50A610`; `sub_407500 0x40754E`, `0x407C3D`; `sub_50B3C0 0x50B487` (`> 0xBB8` = 3 s) |
| `+1104` | 4 | **`gametimetickstart`** | start of the deadline being simulated | `sub_50A610`; `sub_407500 0x407C2A` |
| `+1108` | 4 | **`gametimetickend`** | end of that deadline; advanced by `duration*gamespeed/1000` | `sub_50A610`; `sub_407500 0x407C30`; `sub_508720` prints `Tick: %d` = `[277]-[276]` = `+1108-+1104` |
| `+1112` | 4 | **`tickCounter`** | incremented once per `sub_407500`; compared against `dword_8F3754` in the guard; snapshotted as "game ended at tick N" | `sub_407500 0x407BCC/0x407BD5`; `sub_50B810 0x50BB1B` |
| `+1124` | 1 | `mapLoaded` flag | set to 1 at the end of map setup | `sub_5096D0` (`*((_BYTE*)this+1124)=1`) |
| `+1136`,`+1140`,`+1144` | 4 | counters | zeroed in the ctor | `sub_5082B0` |
| `+1152` | 4 | id from `sub_517FD0()` | zeroed/allocated in the ctor | `sub_5082B0` |
| `+1160`,`+1164`,`+1168` | 4 | ring objects (`sub_60A940(1000,32)`) | command/hash sinks; `+1160` is handed to the AI helper | `sub_5082B0`; `sub_50AE70`; `sub_5096D0` (`dword_8F36E8 = sub_4C7F90(..., *(dword_8F3730+1160), …)`) |
| `+1172` | — | RNG object (`&off_7DDD74`, seed 16807) | `[SEEDS] syncseed` | `sub_5082B0`, `sub_50A610` |
| `+1212` | 4 | pointer to "local player" record | `*(int*)(this+1212)`, `this+1212` used as the local slot | `sub_50B810` (`v6 = (int*)(this+1212)`) |
| `+1216` | 16 × 1532 | player records | loop `for (i=0;i<12256;i+=1532)`, `sub_50B3C0`; network uses the first 8 | `sub_5082B0` (`'eh vector vbase ctor' (a1+1216, 0x5FC, 16, …)`), `sub_405BA0` |
| `+15152` | 4 | copied from the local player record | `*(dword_8F3730+15152) = *(...+148)` at map start | `sub_5662B0` |
| `+25728` | — | tail cluster (event/timer list root) | `+25728..+25788` initialised in ctor, destructed in `sub_50E160` | `sub_5082B0`, `sub_50E160` |

Fields above `+1120` and below `+1076` are outside this task; `UNVERIFIED` entries are marked in
the *name* column only, never in the arithmetic that follows.

### 1.2 What the clock block actually is

`sub_515DD0(this+1068)` is called from `sub_508870` on **unpause**. It reads/writes
`+20,+24,+28,+32,+36,+40` relative to `+1068`, i.e. `+1088,+1092,+1096,+1100,+1104,+1108`, and
re-derives the fractional part:

```c
v1 = p[+20]; v2 = p[+28];              // 1088, 1096
p[+8] = 0;                             // 1076 = paused = 0
if (v1 < v2) {
    v4 = p[+32]; v5 = p[+36];          // 1100 gametime, 1104 tickstart
    v6 = p[+16];                       // 1084
    p[+20] = v6;                       // 1088 = 1084
    frac = (v4 - v5) / (p[+40] - v5);  // where we are inside the current deadline
    p[+24] = ...; p[+28] = ...;        // re-anchor 1092/1096 by the missing fraction
}
```

So `+1084…+1108` form one **budget chain** in milliseconds: a target accumulator, a resync mark,
the previous accumulator, the next accumulator, the sim time, and the deadline the sim is allowed
to run up to. `+1076` is the pause gate for that chain.

---

## 2. The connection object `a1` (needed to read the scheduling code)

`sub_407500(a1)` operates on the *network connection* object, built by `sub_406230`
(`0x406230`, ctor, 1 011+ bytes). Both objects are separate: the connection holds the tick clock
*state machine*, `dword_8F3730` holds the *simulation* clock.

| offset | size | name | meaning | evidence |
|---|---|---|---|---|
| `+32` | 4 | `waiting` | `1` = we have seen "start tick" but are still missing peer data | `sub_407D70 0x4080xx` (`*(a1+32)=1`), `sub_407500 0x407C9F` (cleared) |
| `+36` | 4 | event list | scanned for `sub_4081D0` timer entries | `sub_407500` tail loop |
| `+40` | 4 | sim/command sink | `sub_4E9000` / `sub_4E9610` (apply / flush commands for a tick) | `sub_407500 0x407B5A-0x407B69` |
| `+76` | 4 | `localSlot` | this machine's player index 0..7 | `sub_406230` (`*(a1+76) = v18`), used as `(a1+76)` stride selector |
| `+80` | 4 | transport | object whose `+264` byte is the **active-player bitmask** and `+20+32*i` is peer `i`'s IPv4 | `sub_407500` (`v61 = *(BYTE*)(*(a1+80)+264)`), `sub_406230` |
| `+84` | 4 | `tick` | current (next-to-simulate) tick number | `sub_407500 0x407Axx`, guard `[ebp+54h]` |
| `+88` | 4 | `hash` | XOR of `dword_A6F1C8..dword_A6F1E8` (9 dwords) computed this advance | `sub_407500 0x4078A7` block, printed as `hash=0x%x` |
| `+92` | 4 | `pts` | per-tick figure broadcast to peers (see §4.3) | sent in `sub_406D60` as a 16-bit field |
| `+96` | 4 | `tickStart` | `GetTickCount()` when this tick's data collection began | `sub_407D70 0x4080xx` (`*(a1+100)=GetTickCount()`), `sub_407500` sets `+96`/`+100` |
| `+100` | 4 | `tickRequestTime` | wall clock of the "start tick" packet | same |
| `+104`,`+105` | 1+1 | flags | `paused` / `something` carried in the tick record and in the packet | `sub_407500` (`*(a1+104)=v32!=0`), `sub_406D60` (`v19 = *(BYTE*)(this+104)`) |
| `+108` | 4 | `lastDuration` | the `v64` chosen last time (IIR state) | `sub_407500` (`*(a1+108)=v64`, read as `*(a1+108)` in the blend) |
| `+112` | 4 | `lastDelay` | the extra delay `v33` chosen last time (IIR state) | `sub_407500` (`*(a1+112)=v33`, read as `[ebp+70h]`) |
| `+116` | 4 | `lastPts` | previous `pts` | `sub_407500` (`*(a1+116)=v72`) |
| `+120` | 36 | `prev tick record` | `memcpy(a1+120, a1+84, 0x24)` — {tick, hash, pts, tickStart, tickRequestTime, f104, f105, duration, delay, pts} | `sub_407500 0x407A33` `rep movsd` (9 dwords) |
| `+156` | 8 × 32 | peer/tick slots | slot base `a1+156 + 32*(peer + 8*(tick%3))`; 3-deep ring | `sub_407500`, `sub_406D60`, `sub_405A90` |
| slot `+0` | 4 | stream/buffer | used to wrap the received buffer | `sub_407500` |
| slot `+16` | 4 | `size` | must be `>= 7` to parse | `sub_407500` (`>= 7u`), `sub_406D60` (stores `v15`) |
| slot `+20` | 4 | `data` | non-NULL = "we have this peer's data" | `sub_405A90`, `sub_406D60`, `sub_407D70` |
| slot `+24` | 1 | `hasCommands` | bit 0 tested when building the NACK mask | `sub_407500 0x407A05` |
| slot `+28` | 4 | `arrival` | `GetTickCount()` when that peer's packet arrived (duplicates clamped) | `sub_407370 0x407437/0x407468` |
| `+924` | 4 | `nackRound` | NACK retry counter; drives `[[28795402]]Waiting for player` messages | `sub_406F90`, `sub_407D70` |
| `+928` | 4 | `lastProgressTime` | wall clock of the last tick progress; "split network" after 90 s / 30 s | `sub_407D70` type 5 |
| `+932` | 8 × 4 | `nackLogSlot` | throttle for the "waiting for player" text | `sub_406F90` |
| `+996` | 1 | `dead` | early-out for the dispatcher | `sub_407D70` (`if (*(BYTE*)(a1+996)) return 0`) |
| `+1000` | 4 | **`MinTickSize`** | clamp floor, default 100 ms, `Config.ini [NetWork] MinTickSize` | `sub_406230` (`*(a1+1000)=100`), `0x4063D0` key lookup, `sub_407500 0x40795C` |
| `+1004` | 4 | **`MaxTickSize`** | clamp ceiling, default 2000 ms | `sub_406230` (`*(a1+1004)=2000`), `0x4063E9` key lookup, `0x407968` |
| `+1008`,`+1009` | 1+1 | pending pause / pending byte | carried into `+104`/`+105` | `sub_407500 0x407A87/0x407A8D`, cleared `0x407ABE` |

`sub_406230` also reads, in this order, the `Config.ini` keys
`MinTickSize, MaxTickSize, DebugDumpTick, DelayPercent, LambdaPercent, LambdaDelayPercent,
BoundPercent, PrintNacks, TickPercent, mSecondsBeforeQuitInitial, mSecondsBeforeQuitSubsequent,
MinNackTime, FWDebugEnable`. The stores are visible at `0x406426..0x4064B5`:

| global | key | default | used for |
|---|---|---|---|
| `dword_8091B4` | `DelayPercent` | 20 | gain on the lag differential |
| `dword_8091B8` | `LambdaPercent` | 50 | IIR weight of the new duration |
| `dword_8091BC` | `LambdaDelayPercent` | 20 | IIR weight of the new delay |
| `unk_8091C0` | `BoundPercent` | 80 | **never read** (`XrefsTo` → only the config store) |
| `dword_8091C4` | `TickPercent` | 100 | scale on the duration estimate |
| `dword_8091C8` | `mSecondsBeforeQuitInitial` | 90000 | split-network timeout, tick ≤ 5 |
| `dword_8091CC` | `mSecondsBeforeQuitSubsequent` | 30000 | split-network timeout later |
| `dword_8091D0` | `MinNackTime` | 100 | NACK backoff floor |

`BoundPercent` (80) is the obvious origin of the hardcoded `/5` (= ×0.8) in the delay term, but
the code compares against the literal, not the global. This is a real (cosmetic) bug:
**changing `BoundPercent` in `Config.ini` has no effect.**

---

## 3. What triggers a tick — and why it is packet-driven

`idautils.XrefsTo(0x407500)` returns exactly two call sites, both inside `sub_407D70`:

```
0x407E10  sub_407D70  (packet type 0 = DATA)
0x40803E  sub_407D70  (packet type 4 = START TICK)
```

`sub_407D70` is the receive-side dispatcher (registered as the "gameplay" callback of the RUDP
layer). Its whole body is `switch (packetType)`, so **no code path reaches the tick advance
without a packet having been received and parsed**. There is no OS timer, no thread and no frame
counter anywhere in the chain. This is by design: in lockstep, *time* is defined as "the moment
when everybody's input for tick N is present", so the only event that can produce that moment is
the arrival of the last missing packet.

### 3.1 Packet types

| type | handler in `sub_407D70` | effect |
|---|---|---|
| `0` DATA | `0x407DD0` | logs `DATA RECVD`; `if (sub_405A90() && *(a1+32)==1) return sub_407500(a1);` |
| `2` NACK | `0x407E30` | re-sends our stored copy of the requested tick (`0x407D70` → `sub_404CA0`), if still in the 3-deep ring |
| `3` | `0x40808C` | partial-packet bookkeeping (`sub_406F30`), sets `byte_8F35C9` |
| `4` START TICK | `0x408000` | see below |
| `5` PEER TIMEOUT | `0x4080A0` | if `now - *(a1+928) >= 90000/30000` → `sub_4084C0` = "Attempt to split the network"; else `sub_407130` (NACK everybody) then `a1+924++` |

Type 4 is the interesting one. Pseudocode of `0x408000`:

```c
if (*(a1+32) != 0) return 0;              // already waiting -> ignore
if (*(a1+84) == 0) return sub_407500(a1); // first tick
*(a1+100) = GetTickCount();               // tick request timestamp
for (i = 0; i < 8; i++)                   // is any active peer's slot still empty?
    if (mask & (1<<i) && slot(i, tick%3)->data == NULL) {
        sub_407130(0);                    // NACK the missing peers
        *(a1+928) = *(a1+100);
        *(a1+924) = 0;
        *(a1+32)  = 1;                    // "waiting for data"
        return 0;
    }
return sub_407500(a1);                    // everybody already has data -> advance now
```

`sub_405A90` is the same predicate returned as a boolean:

```c
char sub_405A90(unsigned tick, int a2) {
    if (*(a2+80) == 0) return 1;                 // no transport -> "complete"
    for (i = 0; i < 8; i++) {
        if (!(mask & (1<<i)))            continue;   // inactive peer: ignore
        if (slot(i, tick%3)->data != NULL) continue; // active peer, data present
        return 0;                                    // active peer, still missing
    }
    return 1;
}
```

So the sequence for one tick is:

1. Somebody (the host, or whoever holds the token) broadcasts **type 4** for tick N.
2. Receivers note the wall clock in `+100`, and either advance immediately (all data already in,
   the "early" case) or set `+32 = 1` and NACK whomever is missing.
3. Every peer sends its **type 0** DATA packet at the end of its own tick N (built by
   `sub_406D60`, see §6).
4. The last missing DATA packet arrives → `sub_405A90()` is now true and `+32 == 1` → `sub_407500`
   runs: tick N is consumed, tick N+1 is opened, a new DATA packet is built and sent.

That is the whole loop. **Consequence:** a machine that receives no packets never advances, and
a machine whose peer is slow *cannot* advance on its own timer — it can only stall, NACK, and
eventually split the network. All "tick rate" behaviour in this game is therefore a function of
packet latency and of the send rate, not of a clock.

---

## 4. `sub_407500` — the advance, step by step

Frame note: `a1` is `ebp` (`0x407525 mov ebp,[esp+0B8h+arg_0]`), which is why strings in the
disassembly read `[ebp+54h]` for `a1+84`.

### 4.1 Entry: timestamps and the "wrong time" guard

```c
v74 = GetTickCount();                       // 0x40752E  [eax+5Ch] on dword_9141C4
if (*(a1+84) == 0) dword_8F35B0 = v74;      // tick 0 -> log epoch
if (sim->gametime != sim->gametimetickend - 1
    && sim->paused == 0
    && (dword_8F3754 == 0 || dword_8F3754 >= sim->tickCounter))
        log(">>>ADVANCE TICK CALLED IN WRONG TIME.\n The game *will* desinc.<<<\n");
```

**Guard semantics.** `gametimetickend` is the deadline that the simulation loop is allowed to
consume, and the loop runs `while (gametime < tickend)`, so a *correctly drained* clock sits at
`tickend - 1` when the network wants to open the next tick. The guard therefore asserts:

> "the simulation has consumed exactly the budget that the previous tick was given, and has not
> yet started spending the next one."

It is a **phase check**, not a rate check. It fires in two distinct situations, which the message
lumps together:

* `gametime < tickend - 1` → we are opening tick N+1 while the sim has not finished tick N.
  Advancing now means tick N's state hash was computed on a partially-simulated world → a real
  desync.
* `gametime > tickend - 1` → the sim has already run past the budget (e.g. it was unfrozen and
  stepped, or the deadline advanced twice) → also out of phase.

The three suppression terms:

| term | why it suppresses |
|---|---|
| `sim->paused` | while paused the deadline is deliberately not advanced (`0x407C0D jnz`), so `gametime != tickend-1` is normal |
| `dword_8F3754 == 0` | normal play: warning enabled (see §7) |
| `dword_8F3754 >= sim->tickCounter` | after the game has ended, `dword_8F3754` holds the end tick and the counter has moved past it → phase no longer meaningful |

Note `dword_8F3754 == 0` makes the third clause **true**, so 0 means "guard active", not
"guard disabled".

### 4.2 Collect the peer records

```c
if (*(a1+120) != 0) {                          // previous tick record exists
  for (i = 0; i < 8; i++) {
    if (!(mask & (1<<i))) continue;
    slot = a1 + 156 + 32*(i + 8*((a1+84) % 3));
    if (slot->data == NULL) continue;
    if (slot->size < 7) { sub_405A50(); continue; }
    rec = &records[i];                          // 8 x 7-byte array, memset at entry
    rec->hash  = read_u32(slot->data);          // 0x4076xx  [vtbl+68]
    rec->pts   = read_u16(slot->data);          //           [vtbl+60]
    rec->flags = read_u8 (slot->data);          //           [vtbl+56]
    slot->hasCommands = rec->flags & 1;
    // realtime delay for the log:
    delayLog = *(a1+96) - (slot->arrival - rec->pts);
    v72 = MIN(v72, slot->arrival - rec->pts);   // 0x407715 (compiler's |x| form)
    log("%10d - PEER DELAY - tick %d - %d.%d.%d.%d - realtime delay %u\n", …);
    // feed the command stream
    while (stream->remaining() > slot->size - 2) { … sub_4E9560(cmd) … }
  }
}
```

`v72` starts as `*(a1+96)` (this tick's start wall clock) and is then minimised over peers with
`slot->arrival - rec->pts`. `*(a1+96)` is the tick's start, `slot->arrival` is when that peer's
packet actually landed (`GetTickCount`, written by `sub_407370`), and `rec->pts` is what that peer
reported as its own per-tick figure. Hence:

```
measured = min over peers (arrival_p - pts_p) - tickStart + 1     // 0x407Axx
```

`measured` is stored to `a1+92`, sent to every peer inside the next packet, and used as the IIR
input on the following tick. Because every peer does the same with everybody else's `pts`, the
term is cross-coupled: the number a peer subtracts from your arrival time is itself derived from
arrival times. `UNVERIFIED`: how large this feedback makes the value in practice; the arithmetic
allows both a "latency-like" (small) and a "tick-length-like" (hundreds of ms) result depending
on the peers' own reports.

### 4.3 Duration choice

```c
fromTick = *(a1+84);                           // tick being advanced FROM (pre-increment)
newHash  = dword_A6F1C8 ^ dword_A6F1CC ^ … ^ dword_A6F1E8;   // 9 dwords

if (fromTick < 10) {                           // 0x8091AC = 10
    v64 = DurationTable[fromTick];             // 0x809184 = 50,100,200,400,400,400,400,400,400,400
    delay = 0;                                 // pExceptionObject = 0
} else {
    // --- min/max over the 8 peers' 16-bit pts ---
    v21 = *(a1+92);                            // our own last "measured"
    v22 = v23 = v21;
    for (i = 0; i < 8; i++) {
        w = records[i].pts;                    // 0x4078F1 loop, stride 7
        if (w == 0) continue;
        if (w < v22) v22 = w;                  // min
        if (w > v23) v23 = w;                  // max
    }

    // --- duration: IIR toward the SLOWEST peer ---
    est = v23 * TickPercent / 100;             // TickPercent = 100
    v64 = (LambdaPercent * est
           + *(a1+108) * (100 - LambdaPercent)) / 100;      // 0x407916..0x40795C
    v64 = CLAMP(v64, *(a1+1000), *(a1+1004));  // MinTickSize .. MaxTickSize

    // --- extra delay: IIR toward the lag differential ---
    target = DelayPercent * (v21 - v21/5 - v22) / 100;      // 0x407972..0x407995
    delay  = (*(a1+112) * (100 - LambdaDelayPercent)
              + LambdaDelayPercent * target) / 100;         // 0x407998..0x4079AF
    if (delay < 0)          delay = 0;         // 0x4079B6  (lower clamp, missed by Hex-Rays)
    if (delay > v64 / 2)    delay = v64 / 2;   // 0x4079C8  (upper clamp)
}
```

With the shipped defaults (`LambdaPercent=50`, `TickPercent=100`, `DelayPercent=20`,
`LambdaDelayPercent=20`, `MinTickSize=100`, `MaxTickSize=2000`):

```
v64   = 0.5 * max_peer_pts + 0.5 * prev_duration          clamped to [100, 2000] ms
delay = 0.8 * prev_delay   + 0.2 * (0.2 * (0.8*own_pts - min_peer_pts))
      = 0.8 * prev_delay   + 0.2 * (0.16*own_pts - 0.2*min_peer_pts)   clamped to [0, v64/2]
```

So the blend `(A*X + B*Y)/100` is an **exponential moving average** (IIR low-pass filter):
`A = LambdaPercent` is the weight of the *new sample*, `B = 100 - LambdaPercent` the weight of the
*previous output*. `X` is the new sample, `Y` is the state variable. Two independent filters run
side by side:

* duration filter: `X = max_peer_pts * TickPercent/100`, `Y = a1+108`, α = 50 %
  → new tick length = half the slowest peer's figure, half the previous length.
* delay filter: `X = DelayPercent% of (0.8*own_pts - min_peer_pts)`, `Y = a1+112`, α = 20 %
  → a heavily damped excess-lag compensation, capped at half a tick.

**The clamps at `a1+1000` / `a1+1004`** are `MinTickSize` / `MaxTickSize`: the adaptive result
never leaves `[100, 2000]` ms by default. They are read from `Config.ini [NetWork]` in
`sub_406230` (stores at `0x4063D0`/`0x4063E9`, defaults at the ctor's `*(a1+1000)=100;
*(a1+1004)=2000`). They apply **only** to the adaptive branch; the hardcoded ramp for ticks
0..9 bypasses them entirely (50 ms is smaller than `MinTickSize`).

### 4.4 Commit

```c
doneTick = *(a1+120);                                 // record of the tick that just completed
memcpy(a1+120, a1+84, 36);                            // slide the record window: captures {fromTick, H(fromTick)}
*(a1+84) = fromTick + 1;
*(a1+88) = newHash;
*(a1+92) = measured;
*(a1+96) = *(a1+100) = v74;                           // this tick's start = now
*(a1+104) = pendingPaused;  *(a1+105) = pendingByte;
*(a1+108) = v64;  *(a1+112) = delay;  *(a1+116) = v74;
log("===========================================\n");
log("%10d - AdvanceTick - tick %d - pts. %d - sug. %d - del. %d\n",
    v74-dword_8F35B0, fromTick+1, v64, measured, delay);
```

### 4.5 Simulation step and the clock update

```c
if (mask != 0) sub_406D60(a1);                        // build our packet (see §6)
if (sub_404CA0(transport, mask, fromTick+1, &pkt) == 0) { // send it
    if (sim->isPaused())  sub_4E9610(a1+40);          // flush, no commands applied
    else                  sub_4E9000(a1+40);          // apply every queued command, update hash seeds

    /* clock budget */
    acc   = sim->curBudget;                           // +1084
    if (acc - sim->budgetResyncMark > 2000)           // 0x7D0
        sim->budgetResyncMark = acc;                  // hard resync after 2 s
    else
        acc = sim->nextBudget;                        // normal: continue the chain
    sim->tickCounter++;                               // +1112
    sim->prevBudget = acc;                            // +1092
    sim->nextBudget = acc + v64 + delay;              // +1096
    if (!sim->paused) {                               // +1076
        sim->gametimetickstart = sim->gametimetickend;              // +1104 = old +1108
        sim->gametimetickend  += v64 * sim->gamespeed / 1000;       // +1108
    }
    log("[TICKCHANGE] Time=%d(%d + 0), Duration=%d, hash=0x%x\n",
        sim->gametime, fromTick+1, v64, newHash);
}
```

The 2000 ms test is a **watchdog against unbounded accumulation**: if the budget chain has not been
re-anchored for more than 2 s of wall time, the chain restarts from the current accumulator
instead of continuing to add. In practice this triggers after a long stall (alt-tab, disk hitch,
a peer dropping).

### 4.6 Desync check and cleanup

```c
if (doneTick < 2) goto cleanup;                   // first two ticks are exempt
for (i = 0; i < 8; i++) {
    if (!(mask & (1<<i))) continue;
    if (*(a1+124) == records[i].hash) continue;   // a1+124 = H(fromTick), just memcpy'd in
    sub_408270(doneTick, *(a1+124), records[i].hash);  // [DESYNC] log + modal box
    return 0;
}
cleanup:
  *(a1+924) = 0;
  free() the whole stale ring band at a1+160 + 256*((doneTick) % 3), 8 slots;
  for (each entry in the event list at *(a1+36))
      if (entry->type == 2 && entry->callback == sub_4081D0) entry->type = 0;
  *(a1+32) = 0;                                   // clear "waiting"
```

Two things about that ring maintenance are worth knowing when reading logs:

* `doneTick` is `*(a1+120)` read **before** the memcpy, so it is `fromTick - 1`. The `[DESYNC]` line
  therefore prints `Tick=` one less than the tick whose hash it actually compared (which is
  `H(fromTick)`, `a1+124`).
* `doneTick % 3 == (fromTick + 2) % 3`, i.e. the band cleared here is the one that will be reused
  for tick `fromTick + 2`. The practical consequence is that **the stored copy of tick
  `fromTick - 1` and older is discarded as soon as tick `fromTick` completes**, so a NACK for a
  tick older than the current one goes unanswered (leading to the type-5 "split network" path,
  not to a desync).

`sub_408270` writes `logs/…/desync.txt`:

```
[DESYNC]
Tick=0x%08x
Hash=0x%08x
ComparedTo=0x%08x
```

and then calls `(*(sim->vtable+144))(sim, file)` to dump the world, shows the string
`"The game instances have become inconsistent."` and sets `byte_8F35C9`.

`sub_4081D0` (the callback compared in the cleanup loop) is a *timer/watchdog* callback:

```c
int sub_4081D0(char a1, int a2) {
    if (*(a2+16) == 0x19238D36 && *(a2+20) == 2 && dword_8F35CC != NULL)
        sub_407D70((int)dword_8F35CC, a1, 5, -1, -1, -1);   // synth. "peer timeout" packet
    return 0;
}
```

i.e. a periodic event that injects a synthetic **type 5** into the dispatcher. That is how the
"no packets at all" case is handled despite ticks being packet-driven: the watchdog manufactures
one. It is removed whenever a tick completes normally during the first two ticks
(`doneTick < 2` → cleanup).
`UNVERIFIED` whether it is re-armed elsewhere — no other store to that event entry was found.

---

## 5. Lead / lag computation

Restating the two inputs precisely:

```
own_pts  = a1+92   = min over peers (arrival_p - pts_p) - tickStart + 1      (previous tick)
peer_pts = the 16-bit field each peer sent in its DATA packet = that peer's own a1+92
min_pts  = min over active peers of peer_pts
max_pts  = max over active peers of peer_pts
```

* **Duration** tracks `max_pts`. That is "the slowest participant sets the pace" — the classic
  lockstep rule. It is a *fixed-relative* target: the tick length converges to half of whatever
  the slowest peer reports, i.e. it follows the slowest peer with a 50 % per-tick time constant.
* **Delay** tracks `0.8*own_pts - min_pts`, i.e. **how much worse our own figure is than the best
  peer's**, scaled by `DelayPercent` (20 %) and damped by `LambdaDelayPercent` (20 %), floored at
  0 and capped at half a tick.

What is being targeted, then:

* **Not a fixed lead.** Nothing compares against a constant.
* **Not a fixed buffer either.** There is no "hold N ticks" or "queue depth" constant anywhere.
* It is **relative follower-latency smoothing**: a proportional controller on the *difference*
  between our own measured tick figure and the best peer's, with a first-order lag
  (`LambdaDelayPercent`) and a saturation at `duration/2`. Its purpose is to slow the fast
  machines down by just enough that the slow one is not permanently NACKing, without ever
  exceeding half a tick of artificial delay.

The `/5` in `v21 - v21/5` is 0.8, which is exactly the default `BoundPercent = 80` — see §2, the
global is dead and the constant is baked in.

The delay is *not* added to the simulation deadline (`+1108` only advances by
`duration*gamespeed/1000`); it only inflates the accumulator chain (`+1096`) and the 16-bit field
sent to peers in `sub_406D60`. So it is a peer-visible scheduling hint, not a local time stretch.
`UNVERIFIED`: whether the engine ever reads `+1092/+1096` to sleep; no consumer other than
`sub_515DD0` was found.

---

## 6. `sub_406D60` — building the local tick packet

`0x406D60`, 451 bytes, `__thiscall`, called from exactly one place: `0x407AD4` inside
`sub_407500`, immediately before `sub_404CA0` queues the packet. Its job is to **serialise this
machine's contribution to the current tick** into the per-peer/per-tick ring slot.

```c
int sub_406D60(conn *this) {
    tick = this->tick;                                       // +84
    slot = this + 156 + 32*(this->localSlot + 8*(tick % 3)); // +76, ring of 3
    if (slot->data != NULL) return 0;                        // already built

    extra = 0;                                                // only for tick >= 10
    if (tick >= dword_8091AC /*10*/) {
        span = (this->f136 - this->f132);                     // +136,-+132
        base = (this->f144 + this->f148);                     // +144,+148
        if (span > base) extra = MIN(span - base, 0xFFFF);    // 16-bit saturating
    }

    stream << this->hash;            // +88  (u32)   0x406D60 [vtbl+68]
    stream << (u16)this->pts;        // +92  (u16, truncated)      [vtbl+60]
    stream << (this->f104 != 0);     // +104 (u8)                  [vtbl+56]
    write(stream, &extra);           // u32 via sub_605940
    sub_4E9790(this->sink /*+40*/);  // append the local command list for this tick
    len = stream.length();
    *(u16*)&buf[len] = sub_405EB0(); // CRC-16 of the command block, appended last
    len += 2;
    slot->data = malloc(len); memcpy(slot->data, buf, len);
    slot->size = len;
    return 0;
}
```

Points that matter for the tick pipeline:

1. **It is the payload, not the transport.** The packet the peer receives for tick N contains:
   `{hash32, pts16, paused8, extra32 (tick>=10 only), commands…, crc16}`. The `pts16` and the
   `paused` byte are exactly the two fields `sub_407500` later reads back from *other* peers.
2. **The `extra` field is a second, saturating delay channel** (`MIN(…, 0xFFFF)`), sourced from
   `+132/+136/+144/+148` — none of which are written by the tick code, so they are game-state
   counters (packet counts / byte counts). This is the only place a true 16-bit wire limit exists.
3. **The CRC-16 is computed over the command bytes only** (`sub_405EB0` is a CRC-16/CCITT table
   walk over `dword_820CD0`), and is appended after the commands. `sub_407500` skips it by
   stopping at `size - 2`.
4. **The build is idempotent**: if the slot already holds data it returns immediately, so a
   re-entered advance (or a NACK resend path in `sub_407D70` type 2) re-uses the stored bytes
   instead of re-hashing a possibly different world state.
5. Because the command stream is appended *after* the header, a slot smaller than 7 bytes is
   rejected by `sub_407500` — a truncated/empty packet can never be mistaken for valid data.

---

## 7. `dword_8F3754`

Two writers only:

| site | function | value written |
|---|---|---|
| `0x50A549` | `sub_50A000` (mode/teardown path) | `0` |
| `0x50BB1B` | `sub_50B810` | `*(DWORD*)(dword_8F3730 + 1112)` — the current tick counter |

`sub_50B810` is the **game-over check**: it walks the 8 player records
(`for (i = dword_8F3730+1216; …; i += 1532)`), and when none is still playing it frees the
remaining connections and then does

```c
dword_8F3754 = *(DWORD*)(dword_8F3730 + 1112);
if (byte_9141DC) byte_9141D7 = 1;
```

So `dword_8F3754` = **"the tick counter value at which the match ended"**, and `0` means "no match
has ended". The guard's third clause

```c
dword_8F3754 == 0 || (unsigned)dword_8F3754 >= sim->tickCounter
```

is therefore "the match is still running, or we have not yet passed the end tick". After the
final tick the counter keeps incrementing (`sub_407500` still runs for trailing packets) so
`dword_8F3754 < tickCounter` and the warning is muted — the simulation is no longer expected to
be in phase once the match is over. It is the **end-of-match mute for the phase check**, nothing
more.

---

## 8. Wall-clock source

`dword_9141C4` is written only in `sub_7244C0` and `sub_7295C0` (both at startup/splash).

* `sub_7295C0` (`0x7295C0`) creates it twice: `v3 = operator new(0x48); sub_6E4A90(); dword_9141C4 = v3;`
  and later `v16 = sub_5C8130(v15); dword_9141C4 = v16;`.
* `sub_6E4A90` initialises that object: `*(a2) = &off_7E05C0; … *(DWORD*)(a2+28) = GetTickCount();`
  and registers the window class `"OSWndClass"` (`RegisterClassExA`). It is the **OS/platform
  services object**, not a high-resolution timer.
* Its vtable is `0x7E05C0`. Slot `+92` (`0x5C`) points to `0x6E5120`, which IDA types as

  ```c
  // attributes: thunk
  DWORD __stdcall GetTickCount() { return __imp_GetTickCount(); }
  ```

  and every timestamp in this subsystem is taken as
  `(*(int (__thiscall **)(int))(*(_DWORD *)dword_9141C4 + 92))(dword_9141C4)`:
  `0x40751B` (advance entry), `0x406F90` (NACK send), `0x407D70` (all the `DATA RECVD`/`NACK RECVD`
  logs), `0x407370` (packet arrival).

**Unit and resolution:** milliseconds, `GetTickCount` semantics — 32-bit, monotonic, ~15.6 ms
timer granularity on the era's Windows unless `timeBeginPeriod` was called, wrapping every
49.7 days. All differences are computed with unsigned/wrapping arithmetic (`sub`, `cmp`), so the
wrap is safe for deltas but **not** for the guard's `dword_8F3754 >= tickCounter` compare.

`dword_8F35B0` = the `GetTickCount()` captured when `a1+84 == 0` (`0x40753E`), used purely to turn
absolute timestamps into `%10d` relative milliseconds in every log line.

---

## 9. The `[TICKCHANGE]` log decoder

Format string at `0x7B81xx`: `"\n\n[TICKCHANGE] Time=%d(%d + 0), Duration=%d, hash=0x%x\n"`,
emitted with `sub_6017D0` at `0x407C50`. Argument order (from the pushes at
`0x407C3C..0x407C45`):

```c
sub_6017D0(fmt,
           *(DWORD*)(dword_8F3730 + 1100),   // Time
           *(DWORD*)(a1 + 84),               // (%d + 0)
           v64,                              // Duration   (esi = [esp+var_AC] = 0x407BEF)
           *(DWORD*)(a1 + 88));              // hash
```

| field | source | meaning |
|---|---|---|
| `Time=%d` | `dword_8F3730+1100` = `gametime` | simulation clock in ms, **not** wall clock and **not** since match start |
| `(%d + 0)` | `a1+84` **after** the increment | the tick number that is *about to be simulated* (the tick record shown has already been slid to `a1+120`) |
| `Duration=%d` | `v64` | the chosen tick length for that tick, in ms: from the ramp table for tick < 10, otherwise the clamped IIR output |
| `hash=0x%x` | `a1+88` | XOR of `dword_A6F1C8..dword_A6F1E8` (9 dwords) — the hash of the new tick, i.e. of the state *after* the previous tick's commands were applied |

Practical reading of a real log:

* `Time` grows by `Duration * gamespeed/1000` per line when unpaused (default speed →
  `Time` delta == previous `Duration`). A `Time` that stops growing means `paused`.
* `Duration` is the previous line's `Duration` blended 50/50 with the slowest peer's figure. A
  `Duration` pinned at 100 or 2000 means the clamp is active, i.e. the raw estimate went below
  `MinTickSize` or above `MaxTickSize`.
* `Duration` == 50/100/200/400 with a low tick number is just the startup ramp, not adaptation.
* `hash` must be identical across machines for the same tick number; `[DESYNC]` compares exactly
  this value (`a1+124` is this hash one tick later).
* The `+ 0` is a literal in the format string, not a computed field — there is no third component.

Companion lines in the same log, for cross-reference:

```
%10d - AdvanceTick - tick %d - pts. %d - sug. %d - del. %d
   ts, fromTick+1, v64 (duration), measured (a1+92), delay (a1+112)
%10d - PEER DELAY - tick %d - %d.%d.%d.%d - realtime delay %u
   ts, tick, peer IPv4, (tickStart - (arrival - pts))
%10d - DATA RECVD. - tick %d - %d.%d.%d.%d
%10d - NACK SEND   - tick %d - <ip>
%10d - NACK RECVD. - tick %d - FROM … (n) - REGARDING …
%10d - DATA SENDRP - tick %d -
```

Note the `AdvanceTick` line prints the **package duration as `pts.`** and the **measured value as
`sug.`**, i.e. the labels are the opposite of what the names suggest; verified from the push
order at `0x407AA1..0x407AB1` (`eax = var_AC = v64`, `edx = var_98 = measured`).

---

## 10. Ranked causes of a *false* desync

Ranked by how strongly the code enables them.

**1. A tick is advanced while a peer's data for that tick is absent.**
`sub_407500` parses only the slots that already hold data and memsets the record array at entry
(`0x407582..0x40759D`). The desync loop (§4.6) then compares `a1+124` against **every active
peer's** `records[i].hash`, including a peer whose slot was empty — yielding `ComparedTo=0x0`.
The "all peers present" precondition is enforced only by the callers (`sub_405A90` for type 0,
the empty-slot scan for type 4), so any hole in that precondition becomes a desync report with a
zero hash. This is the single most plausible false positive, and the log signature is
`ComparedTo=0x00000000`.

**2. `doneTick` is read from the wrong window after a re-entrant/duplicate advance.**
`doneTick = *(a1+120)` is snapshotted *before* the `memcpy`, and the desync compare uses `a1+124`
*after* it — i.e. "the hash of the tick that just retired", `H(fromTick)`. If a duplicate
START-TICK or a late DATA packet causes an extra advance (the guard at entry does not block it, it
only logs), the compare shifts by one tick and every peer mismatches. The `[DESYNC] Tick=` field
would then be exactly two less than the tick printed by the `[TICKCHANGE]` line that follows, and
one less than the hash it actually compared — the log is off by one by construction.

**3. Clock-phase drift between the sim loop and the packet loop.**
The guard at `0x407543` fires when `gametime != tickend - 1`. A machine that was paused
(`+1076`), that hit the 2000 ms accumulator resync (`0x407BCF`), that had `gamespeed` changed, or
that simply had the sim thread not scheduled for a frame, will advance with a partially consumed
budget → the hash is computed on a different world state than the peers'. This is a *true* desync
in effect, but it is caused by the scheduler and not by nondeterministic game logic, so it is
commonly reported as a "false" one. Signature: the `ADVANCE TICK CALLED IN WRONG TIME` line
immediately preceding the `[DESYNC]`.

**4. The `pts` feedback loop collapses the tick length to a clamp.**
The value each peer subtracts (`rec->pts`) is the other peer's own `a1+92`, which was itself
derived from arrival times. On a lossy or asymmetrically-delayed link `min_pts`/`max_pts` can jump
by hundreds of ms between ticks; `Duration` then saturates at `MinTickSize` or `MaxTickSize`, and
the *rate at which ticks are produced* changes discontinuously. Peers that saturate at different
times run different numbers of ticks in the same wall-clock second, which shows up as a desync
even though every individual tick was correct. `UNVERIFIED`: magnitude in practice.

**5. `GetTickCount` wrap (49.7 days).**
All deltas are wrap-safe (`sub`), but the guard compares `dword_8F3754 >= sim->tickCounter`
unsigned: a match that ends near the wrap can flip that predicate and either mute or un-mute the
warning spuriously. It cannot by itself corrupt a hash, but it can hide cause #3.

**6. A player is eliminated / the match ends mid-tick.**
`sub_50B810` frees the remaining connections and snapshots the tick counter into `dword_8F3754`
while `sub_407500` may still be draining trailing packets (`sub_407D70` only bails on
`a1+996`). A late comparison against a freed/eliminated peer's stale record produces a hash
mismatch after the game is logically over. The `dword_8F3754` mute hides only the *phase* warning,
not `sub_408270`.

**7. Short/truncated or oversized peer record (`size < 7`).**
`sub_405A50` is called and the slot is skipped, but the peer is still in the active mask, so it
re-enters cause #1 with `ComparedTo = 0`.

**8. `NACK` resend of a tick that has already been overwritten.**
The ring is 3 deep (`tick % 3`). A peer that NACKs tick N−3 or older gets nothing
(`sub_407D70` type 2 checks `slot->data != NULL`), which turns into a permanent stall and then a
`type 5` split — not a desync, but it is logged in the same neighbourhood and is often mistaken
for one.

---

## 11. Outstanding unknowns

* `a1+132/+136/+144/+148` — the four counters feeding `extra` in `sub_406D60`. They are never
  written by the tick code; `UNVERIFIED` (likely packet/byte statistics per tick).
* Whether `dword_8F3754`-style end-of-match muting is also applied to `sub_408270`.
* Where the clock sub-object's `+32` (`gametime`) is stored from. No static store to
  `[reg+44Ch]` exists anywhere in the image (exhaustive scan of `mov/add/inc/lea` with
  displacement `0x44C`); it must be written through the sub-object at `+1068` with a different
  `this` bias, or through a pointer argument. `UNVERIFIED`.
* `BoundPercent` (`unk_8091C0`) is dead code; the 0.8 is inlined as `v21/5`.

---

## Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x407500` | `Net_AdvanceSimulationTick` | Only two xrefs, both inside the packet dispatcher `0x407D70` (`0x407E10`, `0x40803E`) | Performs the whole tick transition: parses peer records, picks duration, bumps `sim+1112`, sets `gametime` deadline, logs `AdvanceTick`/`TICKCHANGE` | high |
| `0x406D60` | `Net_BuildLocalTickPacket` | Called from exactly one site (`0x407AD4`), immediately before the outbound `sub_404CA0` | Serialises `{hash, pts, paused, extra, commands, crc16}` into the per-peer/per-tick slot `a1+156+32*idx` | high |
| `0x405A90` | `Net_IsTickDataComplete` | Returns 0 exactly when an active-mask peer's slot for `tick%3` has NULL data | Same predicate is inlined verbatim at `0x408000` in the dispatcher's type-4 branch | high |
| `0x407370` | `Net_OnPacketReceived` | Writes `GetTickCount()` into the arrival field `a1+184+32*idx` (`0x407437`) | Calls the dispatcher `sub_407D70` for types 3/2/0 after parsing the packet header | high |
| `0x405BA0` | `Net_BroadcastPauseToggle` | Iterates the active mask and emits `"%s1 paused the game"` / `"%s1 unpaused the game"` per player | Called from `sub_407500 0x407BAA` with the mask of players whose pause state just changed, and reads `sim->vtable+84` (IsPaused) to word each message | high |
| `0x406F90` | `Net_SendNackForPeer` | Logs `NACK SEND - tick %d` with the peer's IPv4 from the address table | Backoff from `dword_809168[]/dword_809180`, floored at `MinNackTime`, prints `Waiting for player %s1` at 3/6/11 s | high |
| `0x407130` | `Net_NackMissingPeers` | Loops the active mask and NACKs every peer whose slot for `*a2` is empty | Increments the `PrintNacks` counter (`ArgList`) per NACK | high |
| `0x4081D0` | `Net_OnPeerTimeoutTimer` | Matched against `event->type==2 && event->cb==sub_4081D0` in the tick cleanup loop | Injects a synthetic packet type 5 into `sub_407D70` when `event->+16 == 0x19238D36` | medium |
| `0x408270` | `LogDesync_WriteNetworkDesync` | Writes `"[DESYNC]\nTick=0x%08x\nHash=0x%08x\nComparedTo=0x%08x\n"` to `logs/` | Called only from the hash-mismatch loop at the end of `sub_407500`, then shows "The game instances have become inconsistent." | high |
| `0x50A610` | `Sim_DumpGameTime` | sprintf of `[GAMETIME] gamespeed/gametime/tickstart/tickend/paused` reading `+1080/+1100/+1104/+1108/+1076` | Followed by `[SEEDS] cmdidseed/syncseed` from `+512` and the RNG at `+1172` | high |
| `0x5088D0` | `Sim_IsPaused` | Returns `*(BYTE*)(this+1076)`, the byte the engine calls `paused` | It is the implementation of `sim->vtable+84`, which `sub_407500` uses to choose apply-vs-flush | high |
| `0x508870` | `Sim_SetPaused` | Writes `*(BYTE*)(this+1076)`, then calls `vtable+92` / `+96` / `+88` | On unpause calls `sub_515DD0(this+1068)`, the clock resync | high |
| `0x515DD0` | `SimClock_ResyncOnResume` | Reads/writes `+20/+24/+28/+32/+36/+40` of the clock sub-object `+1068` = `+1088..+1108` | Only caller is `sub_508870` on the unpause path (`0x5088A7`) | medium |
| `0x50B810` | `Sim_CheckMatchOver` | Walks the 8 player records at `+1216+1532*i` and frees the remaining connections when none is active | Snapshots `sim+1112` into `dword_8F3754`, the value the "wrong time" guard tests | medium |
