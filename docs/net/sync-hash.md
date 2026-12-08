# NET-04 — The sync hash: structure, writers, seeding, determinism audit

Binary: `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe` (image base `0x400000`). All addresses are VA.
Read-only analysis; no database changes were made.

---

## 0. Correction of the working hypothesis

The nine dwords are **not** a PRNG state vector and they are **not** members of a class
instance. They are the nine fields of a single zero-initialised BSS singleton named
**`GameHashes`**, base `0xA6F1C0`:

```
0xA6F1C0  +0x00  dword  (never accessed anywhere)
0xA6F1C4  +0x04  dword  (never accessed anywhere)
0xA6F1C8  +0x08  slots
0xA6F1CC  +0x0C  threads
0xA6F1D0  +0x10  pathfinder
0xA6F1D4  +0x14  exploration
0xA6F1D8  +0x18  scriptstate
0xA6F1DC  +0x1C  netcmds
0xA6F1E0  +0x20  extra
0xA6F1E4  +0x24  ai
0xA6F1E8  +0x28  debug            ("hashofthehashes" in the dump)
```

Three independent confirmations of the name/offset mapping:

1. `sub_511870` (0x511870) serialises the object at `this` with
   `"slots"` = `this+8`, `"threads"` = `this+12`, `"pathfinder"` = `this+16`,
   `"exploration"` = `this+20`, `"scriptstate"` = `this+24`, `"netcmds"` = `this+28`,
   `"extra"` = `this+32`, `"ai"` = `this+36`, `"debug"` = `this+40`
   (0x511896 pushes the class name `"GameHashes"`).
2. `sub_511960` (0x511960) prints exactly nine values from `a1[2]`..`a1[10]` with the
   format string at `0x7C6CF0`: `slots, threads, pathfinder, exploration, scriptstate,
   netcmds, extrahash, aihash, hashofthehashes`. It is called with `&unk_A6F1C0` in
   EAX (`0x50A6BE`), so `a1[2]` == `0xA6F1C8`.
3. `sub_50A6F0` (the game-state persistence method) serialises the whole block as one
   named sub-object: `(*(a6+88))(a6, &unk_A6F1C0, "hashes")` at `0x50A7E9`.

Because `0xA6F1C8 - 8 == 0xA6F1C0`, the fields are at +8…+0x28 of a struct whose first
two dwords are never referenced. The struct has **no vtable** (BSS is 0xFF-filled in the
file and nothing ever writes a vtable pointer there), so it is a POD singleton, not a
class instance.

### What the `[obj+0x2C]` alias really is

`sub_5082B0` at `0x5085D3` and `sub_50A000` at `0x50A1A1` both execute
`*(DWORD*)(obj + 0x2C) = &dword_A6F1CC`, where `obj = *(game + 1160)`.
`obj` is an object of a completely different class (vtable `off_7D27F4`, see §6.4); the
pointer stored at its +0x2C simply **points at the `threads` slot**. It is a registered
sink, not an embedded member. No code in this build ever dereferences that pointer, so
the `threads` slot is never written (see §5).

---

## 1. The hash recurrence

All live writers use the same one-word mixing step:

```
h = value ^ ((h << 1) | (h >> 31))        // value XOR rol(h,1)
```

* `sub_407500` `0x40785A`–`0x4078A7`: the tick hash is the plain XOR of all nine
  (`mov edx, dword_A6F1E4` … `xor ebx, esi`), stored at `netobj+88` by
  `mov [ebp+58h], ebx` at `0x407A50` (`a1 = ebp`).
* `sub_511960` recomputes the same XOR on the fly for the `hashofthehashes` line, so the
  debug dump and the wire value agree by construction.
* The nine values are also copied verbatim into the outgoing record built in
  `sub_4E9000` at `0x4E923D`–`0x4E92B2` (nine `mov`/`mov [esp+…]` pairs, plus
  `v17[12] = *(game+1100)` = gametime and `v17[13] = 0x4D6F7264`, a constant record
  marker of unknown meaning) and queued through `sub_563440` into a ring of 0xFC-byte
  records.

### When the hash is sampled (important)

`sub_407500` computes the XOR at `0x40785A` and stores it at `0x407A50`, both **before**
it executes the tick's commands (`sub_4E9000` / `sub_4E9610` at `0x407B5E`), while
the record built inside `sub_4E9000` is built **after** the command loop. So:

* `netobj+88` (printed as `[TICKCHANGE] … hash=0x%x`) = state *entering* tick N.
* the transmitted `GameHashes` record = state *after* tick N's execution.

Both are self-consistent as long as peers sample the same way; it does mean the logged
tick number and the transmitted record are one execution apart. Anything that compares
the two sources directly must account for that.

---

## 2. Per-dword map

| addr | field | meaning (evidence) | readers | writers |
|---|---|---|---|---|
| `0xA6F1C8` | `slots` | rolling hash of **unit slot position changes**. `sub_5201D0` mixes new grid x, new grid y and a u16 id/slot field per position change; `sub_520400` mixes the final x, y and the same u16 on slot teardown. | `0x407892`, `0x4E9248` | `0x50A15F` (zero), `0x520375`, `0x520384`, `0x52039C`, `0x52044D`, `0x520460`, `0x520479` |
| `0xA6F1CC` | `threads` | intended thread/execution-statistics hash. Pointer registered into the recorder object at +0x2C. **Never written in this build.** | `0x40788A`, `0x4E9243` | `0x50A165` (zero) only. Address taken at `0x50A1A1`, `0x5085D3` |
| `0xA6F1D0` | `pathfinder` | rolling hash of the **grid points returned by a path query**. Each node is `(x<<16) ^ y`; chained over the whole point list. | `0x407882`, `0x4111C8` (loop), `0x4E9255` | `0x411200`, `0x50A16B` |
| `0xA6F1D4` | `exploration` | intended fog/exploration hash. **Never written in this build.** | `0x40787A`, `0x4E9287` | `0x50A171` (zero) |
| `0xA6F1D8` | `scriptstate` | intended script-VM state hash. **Never written in this build.** | `0x407872`, `0x4E9262` | `0x50A177` (zero) |
| `0xA6F1DC` | `netcmds` | rolling hash of **executed network commands**: `cmd_word ^ (slot<<8) ^ rol(h,1)` per command, in execution order. | `0x40786C`, `0x4E91CA`, `0x4E926E` | `0x4E8F9D`, `0x4E91DB`, `0x50A17D` (zero) |
| `0xA6F1E0` | `extra` | rolling hash of **RNG-derived unit placement**: `(int)(sin(θ)·r) ^ ((int)(cos(θ)·r) << 16)`, θ and r drawn from the sync RNG, plus two extra RNG draws for the final jittered tile. | `0x407866`, `0x4E92AC`, `0x5AB38F` | `0x5AB3AB`, `0x50A183` (zero) |
| `0xA6F1E4` | `ai` | intended AI hash. **Never written in this build.** | `0x40785A`, `0x4E927B` | `0x50A189` (zero) |
| `0xA6F1E8` | `debug` | scratch slot, printed as `hashofthehashes`. **Never written in this build.** | `0x407860`, `0x4E9294` | `0x50A18F` (zero) |

The xref sweep is exhaustive: for `0xA6F1D4`, `0xA6F1D8`, `0xA6F1E4` and `0xA6F1E8`
the *only* writer in the whole image is the zeroing in `sub_50A000`. The only other
possible path into them is save-game deserialisation through `sub_50A6F0`'s
`"hashes"` sub-object (§6.3). Consequently **five of the nine slots contribute nothing
to the desync check during live play**.

---

## 3. Key writers (pseudocode + what the operation is)

### 3.1 `sub_50A000` — match start / hash reset (0x50A000)

```c
dword_A6F1C8 = 0; dword_A6F1CC = 0; dword_A6F1D0 = 0;
dword_A6F1D4 = 0; dword_A6F1D8 = 0; dword_A6F1DC = 0;
dword_A6F1E0 = 0; dword_A6F1E4 = 0; dword_A6F1E8 = 0;   // 0x50A15F..0x50A18F
v7 = *((DWORD*)this + 290);                              // = *(game+1160)
*(DWORD*)(v7 + 44) = &dword_A6F1CC;                      // 0x50A1A1
```
Also resets the command/event lists, `byte_9141D5 = 0`, `word_815228 = -1`, clears the
player slot table and finally calls the virtual `CGame::Start/main loop` (`vtbl+28`,
then `vtbl+8`, `vtbl+20`). This is the "new match" initialiser, not a reseed: it does not
touch either RNG.

### 3.2 `sub_5201D0` — slot movement (0x5201D0) and `sub_520400` — slot removal (0x520400)

```c
// 0x5201D0, executed only when the slot's position actually changed
if ( *(BYTE*)(*(DWORD*)(this+0x3C) + 0x632) == 1 ) {      // 0x520355
    h = rol1(h) ^ newX;                                    // 0x520375
    h = rol1(h) ^ newY;                                    // 0x520384
    h = rol1(h) ^ *(WORD*)(this+8);                        // 0x52039C
}
```
`sub_520400` performs the identical three-step chain (0x52044D/0x520460/0x520479) using
`*(this+36)`, `*(this+40)` and `*(WORD*)(this+8)` — the final position at teardown.
The gate is a byte flag `== 1` on the object reached through `this+0x3C`; `sub_567150`
uses the same `+0x632 == 1` test before allocating a command id, so it is a
"simulation is live / record it" switch (identity of the owner object UNVERIFIED).

### 3.3 `sub_410630` — pathfinder result (0x410630)

```c
v64 = dword_A6F1D0;                                   // 0x4111C8
for ( j = 0; ; ++j ) {
    if ( !v53[9] || j >= (v53[10] - v53[9]) >> 3 ) break;
    v64 = (*(DWORD*)(v53[9] + 8*j) << 16)
        ^ *(DWORD*)(v53[9] + 8*j + 4)
        ^ ((2*v64) | (v64 >> 31));
    dword_A6F1D0 = v64;                               // 0x411200
}
```
Runs at the end of the A*/flow-field query (`dword_8F3768` grid, passability bitmask at
`*(grid+68)`, `sub_4105A0` expansion). The hash covers the whole returned point list in
list order — i.e. it is a pathfinder **output** digest, not an input digest.

### 3.4 `sub_5AB2E0` — RNG scatter/placement (0x5AB2E0)

```c
r     = rng->Range(20, 100);                    // game+1172, vtable+20
theta = rng->Range(0, 628318) * 0.00001;        // 0..2π, 1e-5 resolution
dx    = (unsigned __int64)(cos(theta) * r);
dy    = (unsigned __int64)(sin(theta) * r);
dword_A6F1E0 = (dy + ((DWORD)dx << 16)) ^ rol1(dword_A6F1E0);   // 0x5AB3AB
```
It then walks a spiral of candidate tiles (masking visited tiles with 0x80), chooses the
first matching terrain, and draws two more `Range(0,15)` values from the same RNG for the
final sub-tile offset. Everything the RNG produced that affects the resulting position is
folded into `extra`.

### 3.5 `sub_4E8E90` and `sub_4E9000` — network commands (see §4)

---

## 4. The consumer, and the CVXCmdPump

`sub_4E9480` logs `"CVXCmdPump::Tick() --- Cmd: %s, player: %d\n"` (call sites 0x4E91EE,
0x4E950F, 0x4E957F, 0x4E9688), which names the class that owns the pump object
at `game+576` (constructor `sub_4E8C10`, called from the game constructor at `0x5083E3`):
**`CVXCmdPump`**. It holds 16 per-player command lists (`0x0C`-byte list headers) plus a
16-entry staging area at `a1+252`.

| function | role | evidence |
|---|---|---|
| `sub_4E9000` | **`CVXCmdPump::ExecuteTick`** — synchronise the staging area with the 16 per-player lists (`sub_4E9360`), then execute every queued command and hash it | called from the tick at `0x407B5E`; `sub_4E9480` per-command logging; hashes into `netcmds` at `0x4E91DB` |
| `sub_4E8E90` | **replay one recorded tick**: consumes the 0xFC-byte tick record whose `+244` equals `*(game+1100)`, executes its commands and hashes them; logs `"Skipped command %s\n"` | only caller `sub_515BE0` (0x515CFE); record stride 252 and `++v3[3]` |
| `sub_4E9610` | **dispatch only** (no execution): rebuilds the 16 queues from the staging area | called immediately after `sub_4E9000` at `0x407B69` and at the tail of `sub_4E9000` |
| `sub_4E9560` | **enqueue one command** received from the network into the per-player list | called from `0x4077CF` (peer-delay stream reader) and `sub_515BE0`'s siblings |
| `sub_515BE0` | **catch-up loop**: advances a tick counter to a target tick, replaying each stored record via `sub_4E8E90` | `while (*(a1+32) < a2) { … sub_4E8E90(...) }` |

Command hash (identical in both execution paths):

```c
if ( isValidCommand(cmd) )                    // *(dword_8F3704 + 56)
    dword_A6F1DC = *(_DWORD*)(cmd[1] + 8)     // command word / argument
                 ^ (cmd[2] << 8)              // slot/player field
                 ^ rol1(dword_A6F1DC);
```

Note the early branch at the top of `sub_4E9000` (0x4E9000 `if (…*(v2+3368)…)`): when
that session flag is set, all 16 queues are **executed but not hashed** and the function
returns through `sub_4E9610`. So the `netcmds` digest only covers commands that took the
normal path.

The receive side compares a peer hash against the local one and calls
`sub_408270` → `"Desync detected."` + `logs/desync.txt`
(`[DESYNC] Tick=… Hash=… ComparedTo=…`), and shows "The game instances have become
inconsistent." (0x408270, string 0x7B7FBC).

---

## 5. What is *not* covered

`threads`, `exploration`, `scriptstate`, `ai` and `debug` are dead in this build. They
are advertised in the debug dump and in the persisted schema, but nothing updates them,
so they are constant 0 and contribute a constant to the XOR. The desync check therefore
does **not** cover fog/exploration, the script VM, AI decisions, thread timing, or any
"extra" state beyond the RNG placement in `extra`. This is a false-negative hole in the
determinism check, and it is the single most important structural fact about the hash.

The `threads` sink registration is still a latent hazard: the pointer is wired into the
thread-stats recorder, so a future/alternate path that writes through `+0x2C` from a
worker thread would inject non-deterministic values straight into the XOR.

---

## 6. Seeding policy

### 6.1 `cmdidseed` (`game+512`)

* Allocated/incremented in `sub_567150` (0x567150): if the `+0x632 == 1` flag is set,
  `id = *(game+512); *(game+512) = id + 1; cmd->+16 = id`. It is a **command-id
  allocator**, not an RNG seed.
* Printed as `cmdidseed` by `sub_50A610` (`0x50A681` loads `[esi+200h]` = game+512, string
  `0x7C6864`).
* Persisted by `sub_50A6F0` as an int field `"seed"` whose target is `[ebp+200h]`
  = game+512 (`0x50ABBC`–`0x50ABD2`, write-int via vtable+44). The pooled literal
  `"CmdIdSeed"` is referenced three instructions earlier at `0x50ABAB` in the same
  routine, consistent with a scope/group name for that field.

### 6.2 `syncseed` (`game+1172`) — the simulation RNG

Class: vtable `off_7DDD74`, a 31-bit Lehmer LCG (`x = (x*16807 + 0x7FFFFFFF) % 0x7FFFFFFF`).

| slot | function | role |
|---|---|---|
| +0 | vtable | |
| +4 | state | seed |
| +12 | 16807 | multiplier |
| +16 | 0x7FFFFFFF | modulus |
| vtbl+12 | `sub_6AE5D0` | `SetSeed(v)` |
| vtbl+16 | `sub_601960` | `GetSeed()` |
| vtbl+20 | `sub_6AE5F0` | `Range(lo,hi)` |
| vtbl+24 | `sub_6AE5B0` | `SeedFromTime()` → `SetSeed(time(NULL) & 0xFFF)` |

Two instances exist: `game+1172` (**syncseed**, used by gameplay and by `sub_5AB2E0`)
and `game+1192` (second RNG, **clock-seeded in the constructor** via
`(*(*(a1+1192)+24))(a1+1192)` at 0x508443 → `sub_6AE5B0` → `time()&0xFFF`).

**Policy, verified:**

1. `sub_5082B0` (game ctor) sets the LCG constants and `game+512 = 0`, but never writes
   the RNG state word; the syncseed object starts at state 0.
2. `sub_50CD70` (state load) applies the seeds *before* `sub_50A000`:
   `SetSeed(game+1172, state->+3360); SetSeed(game+1192, state->+3364);`
   (0x50CDF3 / 0x50CE25 reads; virtual calls through vtable+12).
3. `sub_50A6F0` (persistence, both directions) stores both RNG states as `"seed"`
   (`a1[293]` = `game+1172`, `a1[298]` = `game+1192`); on load it calls `SetSeed` with
   the stored values (0x50AC8D…0x50ACF1).
4. `sub_50A610` writes a human-readable `[SEEDS] cmdidseed / syncseed` block into the same
   state stream that carries `[GAMETIME]` and `[HASHES]` (string 0x7C6864, call 0x50A699),
   immediately followed by the `GameHashes` dump (`sub_511960`).

**Conclusion:** the seed that matters for the simulation is a **serialised field of the
match/game description** (`+3360`/`+3364`) that is applied by the load path and also
emitted into the state stream. It is **not** derived from the wall clock, except for the
*second* RNG, which is clock-seeded at construction and re-seeded from the description on
load. A brand-new match that never loads a description runs the sync RNG at state 0,
which is deterministic but degenerate (the first `Range` draw is a fixed constant).
Whether a multiplayer host fills `+3360/+3364` from the lobby description or a fresh
match leaves them at 0 is **UNVERIFIED** — `sub_484C10` (new game from map) never calls
`SetSeed`, while `sub_50CD70` (load) always does.

### 6.3 Persistence of the hashes themselves

`sub_50A6F0` stores the whole `GameHashes` singleton as the `"hashes"` sub-object
(0x50A7E9). On load this restores all nine — including the five that are otherwise never
written. Loading a save therefore injects **stale** hash values into a live match. This
is harmless in single player and a guaranteed immediate desync if a multiplayer session
is resumed from a save.

### 6.4 The `threads` recorder object

`*(game+1160)`, `*(game+1164)`, `*(game+1168)` are three instances of a small class
constructed by `sub_60A940(1000, 32)` (vtable `off_7D27F4`; the data following the vtable
is the ASCII block `ThreadParams`, `Time`, `Thread`). Its methods serialise per-channel
records of `{"Time", "id"}` (`sub_60B0A0`) and dump `handle=%d` (`sub_606EF0`), and it is
passed as an argument to the AI helper constructor `sub_4C7F90` at 0x509DB1
(`dword_8F36E8`). Its `+0x2C` pointer is pointed at the `threads` hash slot by the
constructor and by `sub_50A000`, but no method ever stores through it in this build.
Exact class identity: **UNVERIFIED** (thread/execution statistics recorder is the most
consistent reading of the strings and the three channels).

---

## 7. Determinism audit (ranked desync candidates)

| # | risk | site | why it can differ between clients |
|---|---|---|---|
| **1** | **x87 floating point inside a hashed value** | `sub_5AB2E0` `0x5AB348`–`0x5AB3AB` | `cos()`/`sin()` of a `long double`, multiplied by an integer radius and truncated to `unsigned __int64`, then folded into `extra`. Any difference in the FPU control word (precision 53 vs 64 bits — Direct3D and some drivers reprogram it), in the CRT build, or in the x87 stack state changes the truncated result by 1 LSB and permanently diverges `extra`. **Highest-probability genuine desync source in the whole file.** |
| **2** | **pathfinder output is hashed wholesale** | `sub_410630` `0x4111C8`–`0x411200` | Any tie-breaking or container-order difference in the open list changes the returned point list and therefore `pathfinder`, even if the unit ends up on the same tile. Also covers the point *order*, not just the endpoints. |
| **3** | **hash emission gated by a mutable runtime flag** | `0x520355` (`*(*(this+0x3C)+0x632) == 1`), `0x567277` in `sub_567150` (`AL = [ecx+632h]`) | If one client clears/sets the "simulation live" byte at a different tick (pause, load, replay/attract transition), one side stops hashing position changes and allocating command ids while the other keeps going. Silent, total divergence. |
| **4** | **commands executed without being hashed** | `sub_4E9000` head (`if (…*(v2+3368)…)`), returning via `sub_4E9610` | The drain path executes the queues but skips the `netcmds` update. Any asymmetry in the `+3368` session flag makes the command digest stop tracking executed commands. |
| **5** | **`slots` digest keys on a u16 id/slot field** | `0x52038A` (`movzx eax, word [esi+8]`) | Entity/slot id allocation order is part of the digest. Any difference in id reuse (e.g. object pools, save/load, late join) desyncs even if positions match. |
| **6** | **second RNG is clock-seeded** | `0x508443` → `sub_6AE5B0` (`time(NULL) & 0xFFF`), used e.g. at `0x47E3D0` | 12 bits of wall clock. If any consumer of `game+1192` influences gameplay (unit variant/anim/placement) rather than pure presentation, clients diverge. The load path re-seeds it from `+3364`, so this only bites on the "new match" path. |
| **7** | **five dead slots give false confidence** | §5 | `threads`, `exploration`, `scriptstate`, `ai`, `debug` are never updated: fog, script VM and AI can diverge freely and the check still passes. Not a desync source, but a **coverage hole**. |
| **8** | **hashes are persisted and restored** | `sub_50A6F0` `"hashes"` (0x50A7E9), applied via `sub_50A000`/load | Resuming a network game from a save injects stale digests → instant desync on the next comparison. |
| **9** | **wall-clock values persisted next to simulation state** | `sub_50A6F0` `"lastprinttime"` = `(*(dword_9141C4+92))()` | Not hashed, so it cannot desync by itself, but it confirms the save blob mixes real time with sim state; do not reuse that blob as a sync payload. |

Notes on things that are **safe**:

* All nine writers are pure integer operations on simulation data; none reads a clock.
* `sub_407500` refuses to advance when the tick is not due and prints
  `">>>ADVANCE TICK CALLED IN WRONG TIME. The game *will* desinc.<<<"` — the engine
  itself documents this as a hard failure mode (0x405B10).
* The command stream is per-player and applied in player-index order in both execution
  paths, so arrival order does not leak into `netcmds`.

---

## 8. UNVERIFIED / open

* Identity of the `+0x632` "simulation live" flag owner (assumed `CGame`; only write
  found is `sub_56D3F0` `0x56E377` on a config object that may be a different class).
* Whether a multiplayer start fills `GameDesc+3360/+3364` from the host (communicated) or
  leaves them 0 (deterministic-but-degenerate). `sub_50A610` proves the seed is *sent*;
  the receiver's apply path was not located beyond the generic `sub_50CD70` loader.
* Meaning of the record marker `0x4D6F7264` (`v17[13]`).
* Fields `GameHashes+0` and `+4` — referenced by nothing.
* Exact class name of the `off_7D27F4` recorder.

---

## Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x4E9000` | `CVXCmdPump_ExecuteTick` | Log string `"CVXCmdPump::Tick() --- Cmd: %s, player: %d"` emitted by its per-command callee `sub_4E9480` (0x4E91EE) | Called from `Net_AdvanceSimulationTick` at 0x407B5E, consumes the 16 per-player queues and updates `netcmds` | High |
| `0x4E8E90` | `CVXCmdPump_ReplayRecordedTick` | Only caller is the catch-up loop `sub_515BE0` (0x515CFE) | Walks 0xFC-byte records keyed by `*(game+1100)` and logs `"Skipped command %s"` | High |
| `0x4E9610` | `CVXCmdPump_DispatchQueues` | Called right after `ExecuteTick` at 0x407B69 | Same list-moving body as the tail of `sub_4E9000` (0x4E9331) | High |
| `0x4E9560` | `CVXCmdPump_EnqueueCommand` | Called from the peer-delay stream reader at 0x4077CF | Inserts into the per-player list using the command's slot field and `sub_444C10` | High |
| `0x50A000` | `CGame_ResetMatchState` | Zeroes all nine `GameHashes` fields at 0x50A15F–0x50A18F | Called from the new-game loader 0x484C43 and the state loader 0x50CE47 before match start | High |
| `0x511960` | `GameHashes_DumpToStream` | Format string 0x7C6CF0 lists the nine field names | Reads `a1[2..10]` from `&unk_A6F1C0` (0x50A6BE) and recomputes the XOR | High |
| `0x511870` | `GameHashes_Persist` | Pushes class name `"GameHashes"` (0x511896) | Serialises `this+8..+40` under the nine documented field names | High |
| `0x50A610` | `CGame_WriteStateHeader` | Emits `[GAMETIME]` (0x50A66x) and `[SEEDS] cmdidseed/syncseed` (0x50A699) | Continues into `sub_511960` (`[HASHES]`) at 0x50A6C3 | High |
| `0x6AE5B0` | `CRandom_SeedFromTime` | Calls `time(nullptr)`, masks with `0xFFF`, then `SetSeed` via vtable+12 | Sole user of `time()` adjacent to the LCG at `game+1192` (ctor call 0x508443) | High |
| `0x6AE5D0` | `CRandom_SetSeed` | Stores its argument at `this+4`, the LCG state word used by `Range` (`*(this+1)`) | Invoked through vtable slot 3 from `sub_50CD70` and `sub_50A6F0` | High |
| `0x6AE5F0` | `CRandom_Range` | `state*16807 + 0x7FFFFFFF`, `% 0x7FFFFFFF`, `% (hi-lo+1) + lo` | Called with `(0,628318)` / `(0,15)` / `(20,100)` for gameplay draws | High |
| `0x408270` | `LogDesync` | Writes `[DESYNC] Tick/Hash/ComparedTo` (0x7B7FD0) to `logs/desync.txt` | Shows "The game instances have become inconsistent." and sets `byte_8F35C9 = 1` | High |
| `0x5201D0` | `CVXSlot_UpdatePositionHashed` | Three-step `rol1` chain into `slots` gated on `+0x632 == 1` (0x520355) | Called whenever the slot's grid x/y pair changes (`this+36/+40`) | Medium |
| `0x520400` | `CVXSlot_FinalisePositionHashed` | Hashes `+36`, `+40`, `+8` into `slots` on teardown (0x52044D–0x520479) | Frees the slot's path/object at `+64` and clears `+48` before hashing | Medium |
| `0x5AB2E0` | `Unit_ScatterToRandomTile` | Draws radius 20–100 and angle 0–628318 from the sync RNG, clamps a spiral search | Folds the sin/cos offset into the `extra` hash at 0x5AB38F–0x5AB3AB | Medium |
| `0x410630` | `CPathFinder_QueryHashed` | Grid passability test via `*(dword_8F3768+68)` bitmask and `sub_410520` expansion | Hashes the returned point list into `pathfinder` at 0x4111C8–0x411200 | Medium |
| `0x50CD70` | `CGame_LoadState` | Applies `GameDesc+3360/+3364` to both RNGs via `SetSeed` (0x50CDF3/0x50CE25) | Then calls `sub_50A000`, i.e. rebuilds a match from a description | Medium |
