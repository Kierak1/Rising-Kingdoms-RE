# Determinism Audit — Random Number Generators and Floating Point

**Target:** `RK.exe` (4351928 bytes, image base `0x400000`, MSVC ~2003 / 13.10 static CRT, x86).
**Scope:** every source of nondeterminism reachable from the lockstep simulation: PRNGs, seeding, draw sites, FPU control state, uninitialised memory, container ordering, worker threads.
**Method:** static only (Hex-Rays + instruction decode). No execution, no renames, no patches.
**Companions:** `sync-hash.md` (hash fields), `tick-clock.md` (tick loop), `desync-teardown.md` (log handling), `network_architecture.md` (naming style).

Conventions: `world` = `dword_8F3730`, the `CVXGame` object. It is heap-allocated with `operator new(0x650C)` in `sub_726F20` (`0x726F20`) and constructed by `sub_50DBB0` → `sub_5082B0` (`0x5082B0`). All `+NNN` offsets below are byte offsets from `world`.

---

## 0. Executive summary

1. There are **three** independently-stated random sources: two `CRandom` objects inside `world` (`+1172`, `+1192`) and the **process-global CRT `rand()`**. They are unrelated — different algorithms, different state, different seeding.
2. The claim "31-bit Lehmer LCG at `world+1172`" is **partly wrong**. It is a **32-bit LCG with multiplier 16807, increment `0x7FFFFFFF`, modulus `1043618065`** whose state is reduced modulo a *30-bit* modulus. It is not multiplicative (increment ≠ 0), and the output extraction uses the **unreduced 32-bit product**, not the state.
3. The seeds **are** placed in the game-description record and **are** re-applied from it at match start on both host and client. The dangerous part is not the seed exchange — it is that **`world+1176` (the RNG-1 state) is never initialised by the constructor**, and that a **second, unsynchronised RNG (`rand()`) is consumed by simulation code**.
4. Floating point is **not** the primary suspect: the game never calls `_controlfp`/`_control87`/`_fpreset` itself, and the CRT startup pins the x87 to 53-bit precision once. The exposure is real but narrow (`sub_5AB2E0` feeds the `extra` hash with truncated `cos`/`sin`), and is only exploitable if a third-party component (DirectSound COM, D3DX8) perturbs the control word.
5. No simulation work runs on a worker thread. The three `CreateThread` sites are the log/file worker, the DirectSound pump and the Winsock receive loop; none touches simulation state.

---

## 1. PRNG inventory

### 1.1 Class layout

| item | address | notes |
|---|---|---|
| abstract base vtable | `0x7B7DD0` | `[0]=0x403F30`, `[1]=0x403F20` (deleting dtor), `[2]=__purecall`, `[3]=__purecall`, `[4]=GetSeed`, `[5]=__purecall`, `[6]=__purecall` |
| LCG implementation vtable | `0x7DDD74` | `SetSeed(int*)=0x6AE5E0`, `SetSeed(int)=0x6AE5D0`, `GetSeed=0x601960`, `Rand=0x6AE5F0`, `Randomize=0x6AE5B0` |
| `rand()`-backed implementation vtable | `0x7DDD90` | `SetSeed(int*)=0x6AE5E0`, `SetSeed(int)=0x6AE540` (`srand`), `GetSeed=0x601960`, `Rand=0x6AE560` (`rand`), `Randomize=0x6AE5B0` |
| object size | 20 bytes | vtable + 4 dwords |

Vtable indices (byte offset / 4): `+0` dtor, `+4` deleting dtor, `+8` `SetSeed(ptr)`, `+12` `SetSeed(int)`, `+16` `GetSeed`, `+20` **`Rand(min,max)`**, `+24` `Randomize()`, `+28` terminator.

`GetSeed` is `sub_601960`: `return *(this+1);` — i.e. the raw state word.
`SetSeed(int)` is `sub_6AE5D0`: `*(this+1) = a2;` — raw store, no scrambling.
`Randomize()` is `sub_6AE5B0`:

```
v3 = time(nullptr);                      // 0x6AE5C0 call _time (0x76DA98)
return (*(this->vtbl + 12))(this, v3 & 0xFFF);   // SetSeed(time() & 0xFFF)
```

### 1.2 RNG-A — "LCG" (CRandomLCG), instance at `world+1172`

| property | value | evidence |
|---|---|---|
| vtable | `0x7DDD74` | `0x50841D` `mov [a1+1172], offset off_7DDD74` |
| state word | `dword` at `world+1176` | `sub_6AE5F0` reads `*(this+1)`; `sub_601960` returns it |
| `this[2]` (range modulus) | `0x7FFFFFFF` | `0x508440` `mov [a1+1180], 7FFFFFFFh` |
| `this[3]` multiplier | `16807` (`0x41A7`) | `0x508446` `mov [a1+1184], 41A7h` |
| `this[4]` increment | `0x7FFFFFFF` (`2147483647`) | `0x50843C` `mov [a1+1188], 7FFFFFFFh` |
| modulus | `dword_80D870` = `0x3E345911` = `1043618065` (read-only; no writer) | `0x6AE629` `div dword_80D870` |
| advance | `sub_6AE5F0` (`0x6AE5F0`) | see below |
| output | `w % (max-min+1) + min`, where `w` is the **unreduced** product | `sub_6AE5F0` |

```
Rand(min,max):                      // sub_6AE5F0
  lo = min(min,max); hi = max(min,max); span = hi - lo;
  w        = state * 16807 + 0x7FFFFFFF;        // 32-bit wraparound
  state    = w % 1043618065;                    // reduced, 30-bit range
  return     w % (span + 1) + lo;               // NOT the reduced state
```

**Correction to the prior finding.** This is not a Lehmer (multiplicative) generator: the increment is non-zero. Since `state < 1043618065 < 2^30`, the state is a **30-bit** quantity, not 31-bit. The constant `0x7FFFFFFF` looks like a Park–Miller modulus left in as an additive term; arithmetically it is equivalent to an increment of `2147483647 mod 1043618065 = 1103865582`. It is fully deterministic integer arithmetic — no FP, no division by a variable that could differ.

Inline expansions of the same recurrence (compiler-inlined, outside the vtable) exist and must be kept in sync:
* `sub_6586E0` at `0x6588D5`: `v15 = (16807*seed + 0x7FFFFFFF) % (n+1) + 0; v104 = (16807*seed + 0x7FFFFFFF) % dword_80D870;`
* `sub_6586E0` at `0x658E44`: same two lines used to shuffle the player colour table.

### 1.3 RNG-B — same class, instance at `world+1192`

| property | value | evidence |
|---|---|---|
| vtable | `0x7DDD74` | `0x508455` `mov [a1+1192], offset off_7DDD74` |
| state | `world+1196` | `world+1200`=mod, `world+1204`=16807, `world+1208`=`0x7FFFFFFF` |
| seeded at construction | **yes** — `Randomize()` = `time() & 0xFFF` | `0x5085A0`-area: `(*(vtbl+24))(a1+1192)` right after `sub_4C35D0`; `0x508443` `lea ebp,[edi+4A8h]` |

### 1.4 RNG-C — `rand()`-backed class, vtable `0x7DDD90`

`SetSeed` = `sub_6AE540`: `this[1] = Seed; srand(Seed);`
`Rand` = `sub_6AE560`: `w = span * rand(); return lo + w / this[2] + ((w % this[2]) > (this[2]>>1));`
Only one object ever uses this vtable — `0x403F50` (a general-purpose `new`-wrapper used by the log manager and others; `0x403F50` is the only xref to `0x7DDD90`). Its `SetSeed` therefore reaches `srand()`, which mutates the **CRT** stream, not an isolated one. Treat this class as a second window onto RNG-C below.

### 1.5 RNG-D — the CRT `rand()` stream

| property | value | evidence |
|---|---|---|
| `rand` | `_rand` `0x76C1BD` | statically linked CRT |
| `srand` | `_srand` `0x76C1B0` | statically linked CRT |
| algorithm | MSVC LCG `state = 214013*state + 2531011`; returns `HIWORD(state) & 0x7FFF` (15 bits) | `0x76C1C7`/`0x76C1CD` |
| state storage | **per-thread** CRT data: `*(_getptd() + 20)` | `_srand`/`_rand` bodies |
| default seed | 1 (CRT init) | `_getptd` block is zero-filled |
| modulus | 2^32 (implicit) | — |
| seeding | `srand(GetTickCount())` at `0x70E0C3`, `srand(12345)` at `0x40C630`, `srand(x)` at `0x639ADD`, `srand(seed)` at `0x40C7CA`, `0x639ADD`, `0x6AE548`, `0x70A78F`, `0x7110AA`, `0x71339C` | see §3.4 |

### 1.6 PRNG inventory table

| # | object / state | type | mult | incr | modulus | state width | output | advance fn | in `GameHashes`? |
|---|---|---|---|---|---|---|---|---|---|
| A | `world+1172` / `+1176` | LCG | `16807` | `0x7FFFFFFF` | `1043618065` | 32-bit word, 30-bit range | `w % span` (unreduced `w`) | `sub_6AE5F0` `0x6AE5F0` | yes — drives `extra`, `slots`, `pathfinder` indirectly |
| B | `world+1192` / `+1196` | LCG (same class) | `16807` | `0x7FFFFFFF` | `1043618065` | 32-bit word, 30-bit range | as A | `sub_6AE5F0` | indirectly |
| C | `vtable 0x7DDD90` object at `0x403F50` | CRT wrapper | — | — | — | — | delegates | `sub_6AE560` | no direct |
| D | `_getptd()+20` (per thread) | MSVC LCG | `214013` | `2531011` | 2^32 | 32-bit | `(w>>16)&0x7FFF` | `_rand` `0x76C1BD` | **no — but simulation code draws from it** |
| E | `sub_6586E0` stack object `v103` | LCG (inlined A) | `16807` | `0x7FFFFFFF` | `1043618065` | 32-bit | `%` | inline at `0x6588D5`, `0x658E44` | no — lobby setup only |
| F | `sub_665850` object (`0x665850`) | LCG (inlined A) | `16807` | `0x7FFFFFFF` | `1043618065` | 32-bit | `%` | `sub_6AE5F0` via vtable | no — lobby setup only (stores `CurrentTime`) |

No Mersenne Twister, no `rand_s`, no `QueryPerformanceCounter`-derived draws, no `RtlGenRandom`/`CryptGenRandom` import.

---

## 2. Draw-site classification

Method: scan `.text` for `mov ecx, dword_8F3730` … `mov edx,[ecx+494h]` / `lea|add ecx,494h` … `push max; push min; call dword ptr [edx+14h]`. This identifies every vtable-`Rand` invocation on the two world RNG objects, including inlined address arithmetic. `0x494` = 1172, `0x4A8` = 1192.

**Totals: 93 call sites in 60 functions. 76 sites / 46 functions on RNG-A; 17 sites / 14 functions on RNG-B.**

### 2.1 RNG-A (`world+1172`) — 46 functions, 76 sites

| function | sites | area / inferred role |
|---|---|---|
| `sub_432320` | 5 | unit/upgrade logic (`0x432xxx`) |
| `sub_4335F0` | 8 | unit/upgrade logic |
| `sub_5066A0` | 4 | game core |
| `sub_51D990` | 4 | player/AI |
| `sub_5AB2E0` | 3 | **map scatter placement** (`extra` hash) |
| `sub_435290` | 3 | unit logic |
| `sub_52E190` | 3 | build/placement |
| `sub_4344F0`, `sub_4C6020`, `sub_4CD830`, `sub_51D6C0`, `sub_52CFB0`, `sub_535CB0`, `sub_59F820` | 2 each | combat stats; map transition ("Entering new map..."); unit store; AI; build distance; AI hero naming ("`%sName%03d`", "AI") |
| `sub_416B10`, `sub_418160`, `sub_41C0B0`, `sub_4277E0`, `sub_431090`, `sub_4357F0`, `sub_43EFE0`, `sub_43F070`, `sub_4434A0`, `sub_4438D0`, `sub_4C17D0`, `sub_4CD290`, `sub_5060C0`, `sub_52C760`, `sub_52CB40`, `sub_550D20`, `sub_559860`, `sub_562770`, `sub_57B8E0`, `sub_5883D0`, `sub_58CAC0`, `sub_5A3A00`, `sub_5A6060`, `sub_5A65D0`, `sub_5A8AA0`, `sub_5BF5C0`, `sub_63BD60`, `sub_63BDD0`, `sub_63C5A0`, `sub_63CE40`, `sub_643AB0`, `sub_646740` | 1 each | unit stats (`level%d_skill%d`, `energy_restoration_divider`, `stun_time`, `maxhealth`, `initial_armor`, `initial_damage`), trade/forester buildings, healing (`Heal_Sound_`), building placement, unclassified gameplay code |

Verdict: RNG-A is the **primary simulation RNG**. Every draw is inside gameplay/AI/map code; none is reachable from a menu.

### 2.2 RNG-B (`world+1192`) — 14 functions, 17 sites

| function | sites | area / role |
|---|---|---|
| `sub_47E940` | 3 | map/terrain code |
| `sub_5B5400` | 2 | scenery |
| `sub_47E3D0` | 1 | map/terrain |
| `sub_4DC610` | 1 | **player command validation** ("This command is not available") |
| `sub_4FAED0` | 1 | unknown (no strings) |
| `sub_520D80` | 1 | unit sound percentage (`unit_specific_snd_percent`) |
| `sub_527680` | 1 | unknown |
| `sub_53A650` | 1 | unknown |
| `sub_5CBB80` | 1 | unknown |
| `sub_5F0ED0` | 1 | effect/animation cluster (UNVERIFIED identity) |
| `sub_5FC670`, `sub_5FC6E0`, `sub_5FC910` | 1 each | radius/area effect (string `radius`) |
| **`sub_674E00`** | 1 | **UI** — loads `data/interface/common/PictureScreen.ini`, renders "Map Objectives" |

Verdict: RNG-B is a **mixed-use** RNG. It is drawn from by simulation code *and* by at least one UI path (`sub_674E00`). That mixing alone is a desync mechanism (§5, cause 4).

### 2.3 CRT `rand()` — 20 sites in 17 functions

| function | sites | classification | evidence |
|---|---|---|---|
| `sub_5A2FE0` | 1 @ `0x5A31EC` | **simulation** (attack resolution) | strings `doattack`, `"Class '%s' tries to attack, but has neither a 'doattack'..."`; draw gates a sound: `if (unit->soundPct > rand()%100 && unit->lastSoundFrame != gFrame) play` |
| `sub_62D990` | 4 @ `0x62D9BE/C9/DA/E5` | **simulation** (script VM) | caller `sub_62DBC0` references script builtins `EndGame`, `RandomPathCast`, `DiplAreAllied`, `GetPathLen`, `invalid_obj`; picks 4 random coordinates in `[obj+0xF0 .. obj+0xF8]` |
| `sub_639780` | 3 @ `0x639AFD`, `0x639B35` | **map/simulation** (terrain generation) | strings `assets/terrain/race terrains/terrain.`, `MuttableSettlementTerrain/Maps/1/terrain.8bit.terr`; `srand((p[0]+p[4])*(size+1))` at `0x639ADD` |
| `sub_5F2660`, `sub_5F28C0` | 3 + 10 | presentation/effects (callers all inside `sub_5F0ED0`) | no strings; `sub_5F1CE0`, `sub_5F11F0`, `sub_5F1400`, `sub_5F1550` are only referenced from vtables at `0x7D12xx` |
| `sub_5F11F0`, `sub_5F1400`, `sub_5F1550`, `sub_5F1CE0` | 1–2 each | presentation/effects | vtable-only callers |
| `sub_62EFB0`, `sub_62F670` | 2 + 3 | presentation (UNVERIFIED) | — |
| `sub_40C620` | 8 | **debug benchmark only** | `srand(0x3039)` then `*** Short (<500) path stats ***`, `Deviation (avg/max): %d/%d` |
| `sub_6EB3B0`, `sub_70E090`, `sub_7112D0`, `sub_715520`, `sub_71C870` | 1–2 each | **GameSpy / lobby / login / file transfer** | `"%r\nGameSpy Error: %s"`, `"%s.master.gamespy.com"`, `"\\login\\"`, `"\\file\\"`, `"%sgpt_%d_%d_%d.gpt"` |

**The critical overlap:** the same CRT stream is consumed by simulation (`sub_62D990`, `sub_5A2FE0`, terrain generation) *and* by lobby/UI code that re-seeds it from wall-clock time (`sub_70E090`). There is no isolation and no synchronisation of that state.

### 2.4 Confirmed non-seeds

* `world+512` (`cmdidseed`) is the command-ID counter, confirmed at `sub_567150` and printed as `cmdidseed` in the `[SEEDS]` save block at `0x50A699`.
* `dword_86C768` (`0x86C768`) is a constant `0xFFFFFFFF`; `sub_50CD70` expands it to the 24-bit literal `0xFFFFFF` and stores it at `world+25712` / `world+24180`. It is a colour default, not a seed. Only one code xref exists (`0x50CE67`), so it is never randomised.
* `sub_5D5C20`, called twice from `sub_50CD70` with `(world+23668, world+23924)` and `(world+25200, world+25456)`, is a colour/team setter (its other callers are UI colour code), not a seed copier.

---

## 3. Seeding

### 3.1 Where the seeds live

The game description object carries two 32-bit seed fields:

| field | offset | written by | read by |
|---|---|---|---|
| seed 1 | `desc+3360` (`0xD20`) | `0x658A5F` (`sub_6586E0`, host), `0x66A943` (`sub_66A870`, client), `0x72740B` (`sub_727160`, editor test) | `0x50CDF3` (`sub_50CD70`) |
| seed 2 | `desc+3364` (`0xD24`) | `0x658A59` (host, **= 0**), `0x66A93A` (client, **= 0**) | `0x50CE25` (`sub_50CD70`) |

The two writers are mutually exclusive roles:

* `sub_6586E0` — host builds the description from the lobby player list. `0x658A50`: `desc[3364] = 0; desc[3360] = v28;` where `v28` is the accumulator `v4` computed at `0x6588xx`: start `0xD8D8D8DC`, then `seed ^= ip ^ ((playerId ^ (playerColour << 10)) << 7)` per player, and further advanced through the LCG. So **host seed 1 is derived from the host's view of the player list (IDs, colours, IPs)**.
* `sub_66A870` — client builds the description from an in-process game-info record: `desc[3364] = 0; desc[3360] = *(info + 32);` (`0x66A940`). The same record supplies the game name (`info+68`, stored at `desc+8`, `0x66A94D`) and two 32-bit IDs (`info+60`, `info+64` → `desc+3332/3336`). A record whose name field is the host's game name is the lobby game-info record, i.e. **seed 1 arrives with the game description**.

### 3.2 Where the seeds are applied

`sub_50CD70` is the single "apply description / start match" function:

```
desc = interface_cast(a2)                                  // 0x50CDA0
world->rng1.SetSeed(*(desc+3360))                          // 0x50CE0E: (*(vtbl+12))(world+1172, seed1)
world->rng2.SetSeed(*(desc+3364))                          // 0x50CE2C: (*(vtbl+12))(world+1192, seed2)
world[468] = 0                                             // 0x50CE3A
sub_50A000(this-44, a2)                                    // 0x50CE45  -> resets A6F1D0 at 0x50A16B, loads map
```

Order is: **seed, then map load**. Callers of `sub_50CD70`: `0x4C5390`, `0x50FC80` (`sub_50FC80` = thin vbase thunk), `0x50DD00`, `0x539380` (`0x539380` = multiplayer "start game": applies seed, then spawns `BaseTownhall` for each player). Because seeding precedes the map load, the map-scatter draws in `sub_5AB2E0` are correctly seeded on both peers *when this path is taken*.

### 3.3 Seed persistence and the `[SEEDS]` diagnostic

`sub_50A6F0` (`0x50A6F0`) is the save/load serializer. It stores the **live RNG state**, not the seed:

```
v38 = GetSeed(world+1172); write "seed"      // 0x50AD0x, vtable slot +16 = sub_601960
v37 = GetSeed(world+1192); write "seed"      // same block
```

and on the load direction calls `SetSeed` on both. `sub_50A610` (`0x50A610`) writes the human-readable block used by `pfsave`:

```
"\n[SEEDS]\ncmdidseed = %08x\nsyncseed = %08x\n"   // 0x7C6864
cmdidseed = world[512]                              // 0x50A67B
syncseed  = GetSeed(world+1172)                     // 0x50A681 -> 0x50A699
```

**`syncseed` in a save file is the state of RNG-A.** That is the cheapest cross-peer diagnostic available without a code change: dump both peers' `pfsave` and compare `syncseed` and `cmdidseed`.

### 3.4 Verdict on seed exchange

| question | verdict | confidence |
|---|---|---|
| Are seeds transmitted between peers? | **Yes, in the game-description record.** Host writes `desc+3360` from its player-list hash; client writes `desc+3360` from the received game-info record (`info+32`, alongside the game name). Both call `SetSeed` from the same field. | High for the client path (`0x66A940`). The host→wire serializer itself was **not located** — no function was found writing `+0x20` of that record for sending. Marked **UNVERIFIED** at the wire level. |
| Is there a path where each client seeds independently? | **Yes — RNG-B.** `world+1192` is seeded from `time() & 0xFFF` in the constructor and only overwritten by `sub_50CD70`. Any world that reaches a draw on RNG-B without passing through `sub_50CD70` uses a wall-clock seed. | High (`0x6AE5B0`, `0x5085A0`-area `(*(vtbl+24))(world+1192)`) |
| Is the RNG-A state initialised? | **No.** The constructor writes `+1180`, `+1184`, `+1188` but never `+1176`. The object is `operator new`'d heap memory. | High (`0x50841D`–`0x508455`; no store to 1176 anywhere in the ctor) |
| Is `desc+3364` meaningful? | **No.** Both producers hardcode `0`, so RNG-B always starts from state 0 in a normal match — deterministic, but degenerate (first output is always `0x7FFFFFFF % span`). | High (`0x658A59`, `0x66A93A`) |

---

## 4. Floating point audit

### 4.1 Control-word manipulation

| symbol | address | callers | verdict |
|---|---|---|---|
| `__control87` | `0x77BEE0` | only `__controlfp` (`0x77BF20`) | CRT-internal |
| `__controlfp` | `0x77BF12` | **only `__setdefaultprecision` (`0x77764D`)** | never called by game code |
| `__setdefaultprecision` | `0x777643` | only `__fpmath` (`0x76F181`) | startup |
| `__fpmath` | `0x76F16B` | `_cinit` | startup, once |
| `_controlfp_s` | — | absent from the binary | — |
| `_fpreset` / `fninit` | — | **absent** (no real `DB E3` instruction anywhere) | — |

`__setdefaultprecision` disassembles to `return _controlfp(0x10000u, 0x30000u);` — i.e. **`_PC_53` with mask `_MCW_PC`**, changing precision only and preserving rounding mode and exception masks. `__controlfp` masks off `0x00080000` (the "abstract" bit) before delegating.

Consequences:

* Every client starts with x87 control word `0x027F` (round-to-nearest, 53-bit precision, exceptions masked) regardless of the Windows default `0x037F`. The 64-bit→53-bit precision difference is therefore eliminated *if nothing else touches the word*.
* The game itself never changes precision or rounding afterwards. There is **no game-side `_controlfp`/`_control87`/`_fpreset` call**.
* `__ftol` (`0x76FB48`) saves the word, sets truncation and restores (`fldcw [ebp+var_4]` / `fldcw [ebp+var_2]`), and `__ftol2` (`0x76FEDC`) uses the SSE2 path; both are rounding-mode independent. Double→int conversions cannot be perturbed by a rounding-mode change.
* The only other `fldcw` sites in the image are 60 sites inside statically-linked **D3DX8** (`0x733000`–`0x741000`; the region contains `DXT1`…`DXT5`, `YUY2`, `UYVY` strings) and the CRT's own `__ctrlfp`/`__control87`/`__load_CW`. All D3DX sites are the standard "save word / widen to 64-bit / restore" idiom around texture-compression and vector math; they restore the incoming value.

**Residual risk (real but secondary):** the process also creates COM objects for DirectSound (`CoCreateInstance` at `0x6A41A0`, CLSIDs `0x7DD788`/`0x7DD7A8`) and uses `d3d8.dll`. Legacy DirectSound and some audio drivers rewrite the x87 control word to single precision on some code paths and do not always restore it. Nothing in `RK.exe` prevents that, and nothing re-asserts `PC_53`. If it happens on one client only, every subsequent `double` evaluation differs in the last bits. **UNVERIFIED** (would need a runtime check of the CW before/after the audio init).

### 4.2 Functions in the simulation path that use `float`/`double` and truncate or compare

| function | address | FP usage | effect on hash |
|---|---|---|---|
| `sub_5AB2E0` | `0x5AB2E0` | `v9 = (double)Rand(0,628318) * 0.00001` (`fild`, `fmul ds:dbl_7E43E8`); `cos(v9)*v10` and `sin(v9)*v10` truncated to `unsigned __int64` at `0x5AB35C`-`0x5AB367` | **direct**: `dword_A6F1E0 ^= (sinPart + (cosPart<<16))` at `0x5AB370`. This is the `extra` field. |
| `sub_410630` | `0x410630` | **none found** — the pathfinder is pure integer (`sar`, `imul`, `shr`); the hash at `0x4111C8`–`0x411200` is `h = rol(h,1) ^ (x<<16) ^ y` | `pathfinder` (`A6F1D0`) |
| `sub_5201D0`, `sub_520400` | `0x5201D0`, `0x520400` | none | `slots` (`A6F1C8`) |
| `sub_4E9000`, `sub_4E8E90` | `0x4E9000`, `0x4E8E90` | none | `netcmds` (`A6F1DC`) |

`sub_5AB2E0` is the only function I could verify that mixes FP into a hashed value. Its arithmetic is: integer random angle → `fild` → `fmul` by the double constant `0.00001` → CRT `cos`/`sin` → `fmul` by an integer cast to double → `__ftol2` (truncate). All CRT transcendentals are statically linked (`_cos`/`_sin` are internal, not imported), so **the same binary produces the same bits on any x86 CPU** — no vendor-specific transcendental differences. The only divergence vector is the x87 control word (§4.1).

Note the scale is `0.00001`, not `1e-5`-scaled degrees: `Rand(0,628318)` is a full turn in 1e-5 radian units, so `v9 ∈ [0, 6.28318)` radians as intended.

### 4.3 FP verdict

FP is **not** a plausible cause of "90 % of matches desync". Under the shipped code path the control word is set once to `PC_53|RC_NEAR` and never touched; all transcendentals are static CRT; all hash inputs are integer. Keep it on the list only as a "third-party component perturbs the CW" hypothesis, testable by dumping the CW at tick boundaries on both peers.

---

## 5. Uninitialised memory, container ordering, sorting

### 5.1 Uninitialised simulation state

| item | address | finding |
|---|---|---|
| RNG-A state | `world+1176` | **never written by the constructor.** `sub_5082B0` writes `+1180`, `+1184`, `+1188` only. The world is `operator new(0x650C)`'d in `sub_726F20` (`0x726F2E`). Any `Rand()` on RNG-A before the first `SetSeed` returns values derived from recycled heap contents. |
| RNG-B state | `world+1196` | initialised only *indirectly*, via `Randomize()` = `time()&0xFFF`. Nondeterministic by construction. |
| `world+25728`, `+25732`, `+25736`, `+25740`, `+1212`, `+1124`, `+490` | ctor tail | explicitly zeroed, fine. |
| `ThreadParams` objects | `world+1160/1164/1168` | `sub_60A940` zeroes `+4/+16/+20/+24/+32/+36`; `+28 = a2` (1000), `+40 = a2`. Nothing reads them before write in the paths found. |

### 5.2 Prior finding correction — `sub_444C10`

`sub_444C10` is **not a sort and not an unstable comparison**. It is a 12-byte node allocator:

```
_DWORD *sub_444C10(int a1, int a2, _DWORD *a3) {
  r = operator new(0xC);
  *r = a1; r[1] = a2; r[2] = *a3;
  return r;
}
```

The "unstable sort" concern at that address is **refuted**. No comparator is involved.

### 5.3 Container ordering

* The pathfinder's hash input is the returned point vector, iterated by index (`[ebx+24h]` array, count at `[ebx+2Ch]`), so it is order-stable as long as insertion order is stable. The flood-fill that builds it (`sub_448610` push, `sub_5AFA40` reset) uses a ring/queue with index arithmetic only; no pointer ordering.
* No `std::set`/`std::map` keyed on pointers was found in the hashed paths. The only comparator symbol in the image is `CompareFunction` at `0x710BF0`, which lives in the GameSpy string-table code (`0x70xxxx`), not the simulation.
* `qsort` (`0x76CEB0`) has no call sites in the simulation range.

Marked **UNVERIFIED**: a full sweep for address-keyed hash containers was not performed; the negative result above covers the functions that feed `GameHashes` only.

### 5.4 Other hash-relevant state

`sub_50A000` (map load, called from `sub_50CD70` at `0x50CE45`) resets `dword_A6F1D0` at `0x50A16B`. `sub_520400` mixes three fields per unit into `dword_A6F1C8` and is gated by `*(*(this+60) + 1586) == 1` — i.e. only units flagged "alive on map" contribute. If that flag is set on one client and not the other (e.g. because a unit was culled), `slots` diverges with no RNG involvement at all.

---

## 6. Threading

| thread | created at | start routine | touches simulation state? |
|---|---|---|---|
| generic worker (critical-section protected) | `0x4099BB` in `sub_409980` | `StartAddress` (function pointer) | no — used for background file/log work |
| DirectSound pump | `0x6A4345` in `sub_6A41A0` | `sub_6A4620` → only `0x6A48B0` + `Sleep`/COM imports | no |
| Winsock receive loop | `0x6BD597` in `sub_6BD400` | `sub_6BDA60` → only `0x6B4E90` + `recvfrom`/`select` imports | no direct access; messages are queued |

* No `_beginthread`/`_beginthreadex` import exists.
* The `ThreadParams` class (RTTI string at `0x7D2814`, vtable `0x7D27F4`) is **not a thread**. Its constructor `sub_60A940` allocates a queue (`sub_6C2A00`), stores a capacity and a "hash sink" pointer, and its save method (`sub_60AC70`) writes a `CurrentTime` field. Only the first of the three instances (`world+1160`) is wired to a hash field — `&dword_A6F1CC`, the `threads` hash, which is dead. So the `threads` hash is a *timing recorder*, not a thread-state hash.
* `sub_4E9000` (the `netcmds` hasher) is called from `0x407B5E`, `0x4C5493`, `0x50E071` — all main-thread game code, never from `sub_6BDA60`.

**Verdict: threading is not a desync cause in this build.**

---

## 7. Ranked root-cause candidates

### 1. Simulation code draws from the process-global CRT `rand()`, which the lobby re-seeds from `GetTickCount()` — **most likely**

* **Mechanism.** `sub_62D990` (script VM helper) makes **four** `rand()` calls to choose a random coordinate pair, and `sub_5A2FE0` makes one per attack; both run inside the lockstep simulation. Their stream is the CRT `_holdrand` at `_getptd()+20`, which is re-seeded by `srand(GetTickCount())` at `0x70E0C3` (`sub_70E090`, GameSpy master-server query), and consumed by terrain generation (`sub_639780`, which also calls `srand`), effects (`sub_5F2660`/`sub_5F28C0`) and lobby/login code (`0x6EB3B0`, `0x7112D0`, `0x715520`, `0x71C870`). Because the stream is shared and its position depends on how many non-simulation draws happened since the last `srand`, two clients reach any given gameplay draw with different states.
* **Evidence.** `_rand` `0x76C1BD`; `srand` at `0x70E0C3`; script draws `0x62D9BE`, `0x62D9C9`, `0x62D9DA`, `0x62D9E5`; attack draw `0x5A31EC`; terrain `0x639ADD`+`0x639AFD`; effect cluster `0x5F26CD`, `0x5F2763`, `0x5F28DC`…; script builtin names at `0x62DBC0`.
* **Log signature.** `[DESYNC]` fires a few ticks after the first scripted random event or after the first attack. `Hash` and `ComparedTo` differ; the `[SEEDS]` block (if saved) still matches, because RNG-A/RNG-B are untouched. Divergence is reproducible per-session but not across sessions.
* **Mod-fixable.** Yes, without touching simulation logic: patch `srand` at `0x70E0C3` to a constant, and/or divert the three simulation `rand()` consumers to the synchronised RNG. Redirecting `_rand` wholesale is unsafe (the UI would then perturb RNG-A).

### 1b. Log-file creation is a non-simulation consumer of the shared CRT stream — the "logging on/off desync"

* **Mechanism.** `[system] LogFile` is opened by `Engine_LoadProfileConfig`
  (`0x725C50`) through `sub_69E3B0` (`0x69E3B0`). That function uses the
  NetConsole's `CRandom` (object `dword_903B90`, RNG at `+0x408C`, vtable
  `0x7DDD90`): `CRandom_SeedFromTime` (`0x6AE5B0`, `srand(time() & 0xFFF)`)
  and `CRandom_RangeSrand` (`0x6AE560`, `rand()`) generate a random 1000–9999
  suffix for the log file name. This seeds/advances the **same CRT `rand()`
  stream** the simulation uses (`sub_5A2FE0` attack, `sub_62D990` script
  `RandomPathCast`, `sub_639780` terrain). One peer logging on and the other off
  shifts the stream; both on/off performs the same log-open RNG operations.
* **Evidence.** `Engine_LoadProfileConfig` reads `LogFile` at line 204 and calls
  `sub_69E3B0` at line 209; vtable `0x7DDD90` slot 6 / slot 5; shared CRT
  `_srand`/`_rand` `0x76C1B0`/`0x76C1BD`; simulation draw sites in §2.3.
* **Log signature.** Same as cause 1: `[SEEDS]` match, `Hash`/`ComparedTo`
  differ after the first scripted random event or first attack.
* **Workaround.** Match the logging setting on every peer (both on or both
  off). Both on is not required; it only makes the RNG side effect match. Both
  on is fragile because `time() & 0xFFF` changes and log rotation can add more
  draws.
* **Mod-fixable.** Yes — redirect the NetConsole `CRandom` used by
  `sub_69E3B0` to a private `CRandom` (the `sub_674E00` pattern), patch the log
  filename suffix to a constant and remove the seed/draw, or skip the log file
  in multiplayer. The `RK_DeterminismMod` `srand`/`time` hooks do not remove the
  extra `rand()` draw. Details: `SDK/docs/net/logging-desync.md`.

### 2. `world+1176` (RNG-A state) is never initialised — **second most likely, and the easiest to prove**

* **Mechanism.** The `CVXGame` constructor stores vtable/`+1180`/`+1184`/`+1188` but never the state word. The object comes from `operator new(0x650C)`, so `+1176` holds whatever the allocator returned — zero for a freshly committed page, and *recycled data* for a block reused from the small-block heap (the normal case after a game restart or a return to the menu). If any `Rand()` on RNG-A executes before the first `SetSeed` (map decoration during world construction, an AI update in a lobby-side "attract" world, or a start path that skips `sub_50CD70`), the sequence is seeded from heap garbage — different in every process.
* **Evidence.** `0x50841D`–`0x508455` (ctor stores; no `+1176`); allocation at `0x726F2E`; only writers of `+1176` are `SetSeed` (`0x6AE5D0`) and the save-load restore (`sub_50A6F0`).
* **Log signature.** Divergence at the very first compared tick after the map exists; `Hash` and `ComparedTo` differ in many bits immediately; the desync is 100 % reproducible per machine pair but varies with allocator history.
* **Mod-fixable.** Yes — a 1-line patch that writes a constant into `world+1176` in the ctor (or zeroing the allocation) removes the class of bug without touching the simulation.

### 3. RNG-B is time-seeded and therefore only deterministic if every client takes the same seed path

* **Mechanism.** `(*(vtbl+24))(world+1192)` in the constructor calls `Randomize()` → `SetSeed(time() & 0xFFF)`. Only `sub_50CD70` replaces it (with `desc+3364`, always `0`). Any path that reaches one of the 14 RNG-B draw sites without `sub_50CD70` — the editor/test world built by `sub_727160` (`0x7273EC`/`0x72740B`), or a start path where the description is rejected — runs on a clock seed.
* **Evidence.** `sub_6AE5B0` (`0x6AE5B0`); ctor call at `0x5085A0`-area; apply path `0x50CE2C`; `desc+3364 = 0` at `0x658A59` and `0x66A93A`.
* **Log signature.** Divergence at tick 0 (map load) because terrain/scenery draws (`sub_47E3D0`, `sub_47E940`, `sub_5B5400`) already consumed RNG-B; `extra` and `pathfinder` wrong from the first tick.
* **Mod-fixable.** Yes — force `SetSeed(0)` on both RNG objects in the constructor.

### 4. UI code draws from the simulation RNG-B

* **Mechanism.** `sub_674E00` (the "Map Objectives" / `PictureScreen.ini` screen) issues a `Rand` on `world+1192` at `0x6758EE`. RNG-B is also consumed by simulation code (`sub_4DC610` command validation, `sub_520D80`, `sub_53A650`, `sub_5B5400`). Opening the screen on one client and not the other shifts RNG-B by one draw — every later RNG-B consumer diverges.
* **Evidence.** `0x6758EE` (call site), `0x7D48xx`-adjacent string `data/interface/common/PictureScreen.ini`, `Map Objectives`; RNG-B consumer list in §2.2.
* **Log signature.** Divergence at the tick that follows a player opening a UI screen — the tick number correlates with human action, not with game events. This is the most recognisable signature in a desync log.
* **Mod-fixable.** Yes — skip the draw at `0x6758EE` (UI randomness is cosmetic) or move the UI onto a private RNG.

### 5. `desc+3360` seed is a hash of the host's player list, and the client takes it from a received record

* **Mechanism.** Host seed = `0xD8D8D8DC` folded with each player's ID, colour and **IP address** (`0x6588xx`), then run through the LCG. Client seed = `*(info+32)`. If the record's `+0x20` field is ever populated locally (e.g. a client that builds `info` from its own view), the two seeds differ and every RNG-A draw diverges from the first tick.
* **Evidence.** `0x658A5F` (host write), `0x66A940` (client write), `0x50CDF3`/`0x50CE25` (consumer).
* **Log signature.** `[DESYNC]` at the first tick whose hash includes `extra` (`sub_5AB2E0` draws 3 times during scatter), i.e. immediately after map load; `slots` also wrong because map placement differs.
* **Mod-fixable.** Partially — a mod can force `desc+3360` to a fixed constant on both sides (host and client) right before `sub_50CD70`, which is safe because the value is only a seed. The wire-level question is **UNVERIFIED**: I found the client-side reader but not the host-side serializer that puts `+0x20` on the wire.

### 6. Floating point control word perturbed by a third-party component

* **Mechanism.** `sub_5AB2E0` truncates `cos`/`sin` results into `extra` (`A6F1E0`). If the x87 CW is `PC_64` on one client and `PC_53` on the other, the truncated integers can differ by 1. Nothing in the game re-asserts the CW after startup; DirectSound COM objects are created at `0x6A41A0` and D3DX8 is statically linked (its `fldcw` sites restore).
* **Evidence.** `0x77BF12`/`0x777643`/`0x76F16B` (only `_controlfp` chain); no `fninit` instruction; `0x5AB35C`–`0x5AB370` (truncation + hash).
* **Log signature.** Only `extra` differs, and only by a few bits; `slots` and `pathfinder` stay in sync for a long time. A single-field desync with `Hash ^ ComparedTo` confined to the `extra` byte is diagnostic.
* **Mod-fixable.** Yes — re-assert `_controlfp(0x10000, 0x30000)` at the start of each tick (cheap, no simulation change).

### 7. Unstable/ordered-container iteration — **refuted as a cause**

`sub_444C10` is not a sort. No pointer-keyed comparator was found in any hashed path. Keep as a residual audit item only.

---

## 8. Evidence index

| address | what |
|---|---|
| `0x7DDD74` | LCG vtable |
| `0x7DDD90` | `rand()`-backed vtable |
| `0x7B7DD0` | abstract RNG base vtable |
| `0x6AE5F0` | `Rand(min,max)` — LCG advance |
| `0x6AE5B0` | `Randomize()` — `SetSeed(time()&0xFFF)` |
| `0x6AE5D0` | `SetSeed(int)` — raw state store |
| `0x6AE540` | `SetSeed(int)` — `srand` |
| `0x6AE560` | `Rand(min,max)` — `rand()` |
| `0x601960` | `GetSeed()` — `return this[1]` |
| `0x80D870` | LCG modulus `1043618065` (read-only) |
| `0x5082B0` | `CVXGame` ctor — RNG placement at `+1172`/`+1192` |
| `0x50841D`/`0x508455` | vtable stores for RNG-A / RNG-B |
| `0x508440`/`0x508446`/`0x50843C` | RNG-A `this[2]/[3]/[4]` = `0x7FFFFFFF`/`16807`/`0x7FFFFFFF` |
| `0x726F2E` | `operator new(0x650C)` for `world` |
| `0x50CD70` | apply-description / start match (SetSeed both RNGs, then map load) |
| `0x6586E0` | host builds game description; seed = player-list hash |
| `0x66A870` | client builds game description; seed = `*(info+32)` |
| `0x50A6F0` | save/load — persists both RNG states as `"seed"` |
| `0x50A610` | `[SEEDS]` diagnostic block (`cmdidseed`, `syncseed`) |
| `0x408270` | `[DESYNC]` writer |
| `0x5AB2E0` | scatter placement; `cos`/`sin` → `extra` hash |
| `0x410630` | pathfinder; `pathfinder` hash, integer only |
| `0x520400` | unit-slot hash into `slots` |
| `0x4E9000`/`0x4E8E90` | `netcmds` hash |
| `0x76C1BD`/`0x76C1B0` | CRT `rand`/`srand` |
| `0x70E0C3` | `srand(GetTickCount())` in GameSpy query code |
| `0x62D990` | script VM random placement (4 × `rand`) |
| `0x5A2FE0` | attack resolution — sound gate via `rand()` |
| `0x639780` | terrain generation — `srand`+`rand` |
| `0x674E00` | PictureScreen / Map Objectives UI — draws RNG-B |
| `0x777643` | `_setdefaultprecision` → `_controlfp(PC_53)` |
| `0x76F16B` | `__fpmath` — the only caller |
| `0x409980`, `0x6A41A0`, `0x6BD400` | the only three `CreateThread` sites |
| `0x60A940`, `0x7D27F4`, `0x60AC70` | `ThreadParams` class — timing recorder, not a thread |
| `0x444C10` | 12-byte node allocator (was mis-flagged as a sort) |

---

## Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x6AE5F0` | `Rand_RangeMinMax` | Called through vtable slot `+20` of the RNG class; body is the LCG advance plus `w % (span+1) + min` | `sub_5AB2E0` calls it with literal `(20,100)` and `(0,628318)` for a scale factor | high |
| `0x6AE5B0` | `Rand_RandomizeFromClock` | Body calls `_time` then the `SetSeed` virtual with `time() & 0xFFF` | Installed at vtable slot `+24`, invoked once per RNG object in `sub_5082B0` | high |
| `0x6AE5D0` | `Rand_SetSeedValue` | Stores its argument into `this[1]`, the word `GetSeed` returns | Installed at vtable slot `+12`, the slot both `sub_50CD70` and the save loader call | high |
| `0x601960` | `Rand_GetSeedValue` | Returns `*(this+1)` unmodified | Installed at vtable slot `+16`, called by `[SEEDS]` printer `0x50A681` and save writer `sub_50A6F0` | high |
| `0x6AE540` | `Rand_SetSeedSrand` | Stores seed then calls the CRT `srand` | Installed at `+12` of the `rand()`-backed vtable `0x7DDD90`, whose `+20` slot is `sub_6AE560` (`rand`) | high |
| `0x6AE560` | `Rand_RangeSrand` | Calls `_rand` and scales the result by `this[2]` with a rounding correction | Only member of vtable `0x7DDD90`'s `+20` slot; sibling `+12` is the `srand` variant | high |
| `0x5082B0` | `CVXGame_Construct` | Sets `CVXGame`'s own vtable (`off_7C63B8`), allocates the 16-element `0x5FC` player array, and is called from the world allocator path | Called from `sub_50DBB0` (the type's outer ctor) and three other game-class ctors that embed it | high |
| `0x50CD70` | `CVXGame_ApplyGameDescription` | Applies `desc+3360`/`+3364` to `world+1172`/`+1192` via `SetSeed`, then calls the map loader `sub_50A000` | Reached from `0x539380` (multiplayer start, immediately before spawning `BaseTownhall`) and from `0x50FC80` (vbase thunk) | high |
| `0x50A6F0` | `CVXGame_SaveLoadPersist` | Writes/reads `"seed"` twice through `GetSeed`/`SetSeed`, plus `"hashes"`, `"fogvisible"`, `"frame"`, `"party"` | Branches on `a6[4] == 1` to choose load vs save direction for every field | high |
| `0x50A610` | `CVXGame_SaveGameTimeAndSeeds` | Emits `[GAMETIME]` (`gamespeed`, `gametime`, `paused`) then `[SEEDS]` (`cmdidseed` = `world[512]`, `syncseed` = `GetSeed(world+1172)`) | Calls `sub_4E9800` (command-stream flush) and `sub_511960` between blocks, i.e. a save routine | high |
| `0x408270` | `LogDesync_WriteNetworkDesync` | Formats `"[DESYNC]\nTick=0x%08x\nHash=0x%08x\nComparedTo=0x%08x\n"` and writes it to `logs/desync.txt` | Also raises the user-visible "The game instances have become inconsistent." dialog and sets `byte_8F35C9` | high |
| `0x539380` | `CVXGameMP_StartMatch` | Calls `sub_50CD70` first, then creates the `BaseTownhall` starting structure and places each player | Reads the per-player start-position data and the 8-bit player mask immediately after the seed application | medium-high |
| `0x6586E0` | `Lobby_BuildGameDescriptionFromPlayers` | Derives the seed from the lobby player list (`id`, `colour`, `IP`) by XOR-folding, then writes `desc+3360` | Also fills `desc+8` (game name), `desc+3332/3336` (IDs) and the per-player IP array at `desc+3372` | high |
| `0x66A870` | `Lobby_BuildGameDescriptionFromInfo` | Reads the seed from `info+32` into `desc+3360`, name from `info+68` into `desc+8` | Same field layout as `sub_6586E0`; called only from `sub_66A2B0`, which validates a local `.bfhp` record | high |
| `0x5AB2E0` | `Map_PlaceScatteredObject` | Not a generic pathfinder: it picks a random angle+radius, then runs a breadth-first ring search over the tile occupancy bitmap and returns the nearest free cell of class `a4` | Folds the drawn `cos`/`sin` offsets into `dword_A6F1E0` (`extra` hash) before the search | high |
| `0x6AE520` | `CVXRandom_Destructor` | Vtable slot `+0` of both RNG classes (the slot holding the dtor in MSVC layout) | Thunk shape `push esi; mov esi,ecx; mov eax,esi; call …; retn` matching the deleting-dtor sibling at `+4` (`0x403F20`) | medium |
| `0x444C10` | `AllocCommandNode12` | Allocates 12 bytes and copies a 2-word key plus a third dword into it | Sole allocator at that address; `0x444C10` is not a comparator (prior flag refuted) | medium |

*End of report.*
