# Rising Kingdoms — Network Stack (authoritative)

Binary: `RK.exe` 4,351,928 bytes, image base `0x400000`, MSVC ~2003, x86.
IDA database: `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe.i64`. Function names below are the names in that database.

This document supersedes `network_architecture.md` (which contains several now-refuted claims; see
[§12](#12-corrections-to-earlier-notes)). Per-subsystem detail, pseudocode and evidence live in
`SDK/docs/net/*.md` — this file is the map.

Two things to know before reading:

* The game is **symmetric peer-to-peer deterministic lockstep**. There is no host and no server.
  Players exchange *commands*, never positions. A `DESYNC` means the state checksum diverged.
* The `DESYNC` the players see is a **modal MessageBox** followed by a screen teardown back to the
  multiplayer lobby. It is local-only: nothing is sent to the other peers.

---

## 1. Layer map

```
       game code (CVXGame / CVXCmdPump)
                 │ commands
                 ▼
  ┌───────────────────────────────┐
  │ Net_BuildTickPayload 0x406D60 │  per-tick record: hash, pts, flag, delay, cmds, crc16
  └───────────────┬───────────────┘
                  ▼
  ┌───────────────────────────────┐
  │ Net_BuildFrame       0x404CA0 │  RUDP frame: 0x53, flags, tick, fragments
  └───────────────┬───────────────┘
                  ▼
  ┌───────────────────────────────┐
  │ Net_SendFrame        0x404980 │  one UDP datagram per peer bit
  └───────────────┬───────────────┘
                  ▼            UDP :40445
  ┌───────────────────────────────┐
  │ Net_RecvDatagram     0x405260 │
  │ Net_ParseFrameHeader 0x404A40 │
  │ Net_HandleDatagram   0x407370 │  → Net_InsertFrameFragment / Net_AssembleFrame (+CRC)
  │ Net_DrainReceiveQueue0x407240 │  ← called from CVXGameMultiplayer_Update
  │ Net_ProcessEvent     0x407D70 │  event dispatcher (types 0/2/3/4/5)
  │ Net_AdvanceSimulationTick 0x407500
  └───────────────────────────────┘
```

The engine polls: `CVXGameMultiplayer_Update` (0x5396B0) drains the receive queue, then synthesises a
**local** type-4 event. The tick only advances from inside `Net_ProcessEvent`. There is no network
thread driving the simulation.

---

## 2. RUDP framing

Three UDP sockets, all bound to `0.0.0.0`, all created once in `Net_StartupPortCheck` (0x4057E0) and
never closed:

| object | role | port |
|---|---|---|
| `dword_81ECC8` | GT2 game / RUDP transport | 40445 (`hostshort`) |
| `dword_81ECCC` | GT2 master channel | 40447 |
| SB lobby (`sub_70E4C0`, `sub_709AB0`) | server browser | 40446, retrying `+0..+99` |

Only the 40446 socket has the `+100` retry (`Net_BindSocket`, 0x70E370). Ports 40445 and 40447 get a
single bind attempt. `hostshort` is also the port a client *dials* the peer on
(`NetSession_Construct`, 0x406632), so the game port cannot be shifted per instance — two instances on
one machine must differ by bind **address**, not port.

Frames are ≤420 bytes. Layout (`Net_BuildFrame`, 0x404CA0):

| off | size | field |
|---|---|---|
| 0 | 1 | magic `0x53` |
| 1 | 1 | flags (see below) |
| 2 | 4 | tick, little-endian u32 |
| 6 | … | optional sections, present per flag bit |
| … | … | payload (≤413 bytes in a single frame) |

Flag bits:

| bit | meaning |
|---|---|
| `0x01` | first fragment of a multi-frame payload |
| `0x02` | NACK — byte 6 becomes the missing player index |
| `0x04` | ANSWER — resend of an original frame, byte 6 = original author |
| `0x08` | continuation fragment, byte 6 = fragment index |
| `0x10` | control / handshake probe — **never actually transmitted**, see [§10](#10-known-defects) |

Because `0x10` can never reach the wire, a clean "peer left the match" signal does not exist in
practice: departures are only noticed by the 30 s / 90 s eviction timer.

There is **no sequence number, ack number or ack bitfield on the wire.** Reliability is rebuilt from
`(tick, player index)`:

* Each sender keeps a **3-generation ring** of per-peer slots at `session+0x9C`, 24 slots × 32 bytes,
  index `player + 8*(tick % 3)`.
* A received frame is accepted only if its tick is one of `{prev, tick, tick+1}` — exactly three
  distinct mod-3 classes, so a late packet can never land in a newer tick's row.
* Fragments go into a 424-byte-record vector (`420 payload + u32 length` at `+0x1A4`), then
  `Net_AssembleFrame` (0x405FC0) concatenates them and verifies a **CRC-16** over `len-2` against the
  trailing two bytes. A bad CRC discards the slot, which *blocks* the tick.
* Missing data is requested with a NACK (`Net_NackMissingPeers`, 0x407130) once
  `MinNackTime` (default 100 ms) has elapsed. Resends carry the **original** tick and are flagged
  `0x04` so the receiver files them under the author, not the relay.
* A peer that never delivers is evicted by `Net_EvictUnresponsivePeers` (0x4084C0) after
  `mSecondsBeforeQuitInitial` = 90 s (tick ≤ 5) or `mSecondsBeforeQuitSubsequent` = 30 s. Eviction
  clears its bit in the live mask and re-enters the dispatcher, so the match continues with the
  survivors. **Eviction is not desync** — the string `------ Attempt to split the network ------`
  belongs to this path.

---

## 3. Event types

`Net_ProcessEvent` (0x407D70) switches on an event type. **These are not wire fields** — the type is
synthesised by `Net_HandleDatagram` (0x407370) from the flag bits, or by local callers.

| type | name | origin |
|---|---|---|
| 0 | DATA | received frame carrying tick payload |
| 2 | NACK | received NACK |
| 3 | peer-left / terminate | received control frame — **unreachable in practice**, its sender flag is broken |
| 4 | local pump | `CVXGameMultiplayer_Update` at `0x53997B`, once per frame |
| 5 | split timeout | timer callback `Net_OnSplitTimeout` (0x4081D0) |

Type 4 never arrives from the network. Type 5 never arrives from the network.

### When the tick advances

Both calls into `Net_AdvanceSimulationTick` require **every active peer to hold complete, CRC-valid
data for the current tick** (`Net_IsTickDataComplete`, 0x405A90):

* `0x407E10` — type 0, when the arriving DATA frame completes the set (`session+0x20 == 1`).
* `0x40803E` — type 4, when the data was already complete (`session+0x20 == 0`), or unconditionally
  on **tick 0** (bootstrap).

If a slot is empty, the pump NACKs, arms the split timer and sets `session+0x20 = 1` instead.

**Consequence:** a stalled peer cannot be raced past. The match slows or splits; it does not desync
from latency alone.

---

## 4. Tick payload (the thing that carries the checksum)

Written by `Net_BuildTickPayload` (0x406D60), read by `Net_AdvanceSimulationTick` (0x407500).
Writer and reader agree byte for byte:

| off | size | field |
|---|---|---|
| 0 | 4 | `syncHash` — this peer's checksum for the tick |
| 4 | 2 | `pts` — sender's measured step time (feeds the adaptive timing, **not** a tick number) |
| 6 | 1 | flag byte |
| 7 | 2 | `delay` — adaptive delay, consumed immediately and never stored |
| 9 | … | serialised command records |
| end-2 | 2 | CRC-16 |

The receiver projects the first 7 bytes of each peer's packet into a stack array of 8 entries with
stride 7 (`{u32 hash; u16 pts; u8 flag}`); the 2 delay bytes are read and discarded.

**A peer always sends at least the 11-byte header** — a tick with no commands is a hash-only record,
never silence.

---

## 5. Sync hash

`GameHashes`, a BSS singleton at `0xA6F1C0`. Nine independent rolling checksums, each advanced with
`h = value ^ rol(h,1)`. The tick hash is the XOR of all nine, stored at `session+88`:

```c
hash = slots ^ threads ^ pathfinder ^ exploration ^ scriptstate
     ^ netcmds ^ extra ^ ai ^ debug;
```

| addr | field | fed by | status |
|---|---|---|---|
| `A6F1C8` | `slots` | unit slot positions (`CVXSlot_*PositionHashed`) | live |
| `A6F1CC` | `threads` | thread recorder object at `world+1160` | **dead** |
| `A6F1D0` | `pathfinder` | whole returned point list (`0x410630`) | live |
| `A6F1D4` | `exploration` | fog / exploration | **dead** |
| `A6F1D8` | `scriptstate` | script VM | **dead** |
| `A6F1DC` | `netcmds` | command stream (`CVXCmdPump_Tick`) | live |
| `A6F1E0` | `extra` | map scatter placement (`sub_5AB2E0`) | live |
| `A6F1E4` | `ai` | AI | **dead** |
| `A6F1E8` | `debug` | printed as `hashofthehashes` | **dead** |

Two consequences worth internalising:

1. **Only four subsystems are actually checked.** Fog, script state and AI can diverge silently;
   the game will never notice until the divergence reaches slots, pathfinding, commands or scatter.
2. **The hash is sampled *before* the tick executes.** `Net_AdvanceSimulationTick` computes the XOR,
   copies current→previous (`qmemcpy(session+120, session+84, 0x24)`), stores the hash, builds and
   sends the payload, and only then executes the tick. So the checksum published for tick *t*
   describes the state *entering* tick *t*.

---

## 6. Timing

Ticks 0–9 use a hardcoded ramp at `0x809184`: `50, 100, 200, 400, 400, 400, 400, 400, 400, 400` ms.
From tick 10 the duration is adaptive:

```
dur   = (LambdaPercent * maxPts + prevDur * (100 - LambdaPercent)) / 100
dur   = clamp(dur, MinTickSize, MaxTickSize)
delay = (prevDelay * (100 - LambdaDelayPercent)
         + LambdaDelayPercent * ((ownPts - ownPts/5 - minPts) * 20 / 100)) / 100
delay = clamp(delay, 0, dur/2)
```

`minPts`/`maxPts` are the min and max of the eight peers' `pts` fields. This is an IIR filter that
follows the **slowest** peer. The `0.8` (`ownPts/5`) and `/100` are hardcoded; `BoundPercent` exists
as a key but is dead.

Guard at the top of the function — this is the "you are about to break determinism" alarm:

```
>>>ADVANCE TICK CALLED IN WRONG TIME.
 The game *will* desinc.<<<
```

### Config keys

`Config.ini`, install root (LZIS-compressed; the VFS passes plain files through, so a plaintext
`config.ini` works). Read by `NetSession_Construct` (0x406230) via `ConfigIni_GetInt`.

| key | global | compiled default | **shipped value** |
|---|---|---|---|
| `MinTickSize` | `session+1000` | 100 | **200** |
| `MaxTickSize` | `session+1004` | 2000 | **700** |
| `DelayPercent` | `0x8091B4` | 20 | 20 |
| `LambdaPercent` | `0x8091B8` | 50 | 50 |
| `LambdaDelayPercent` | `0x8091BC` | 20 | **50** |
| `BoundPercent` | `0x8091C0` | 80 (dead) | 80 |
| `TickPercent` | `0x8091C4` | 100 | **130** |
| `MinNackTime` | `0x8091D0` | 100 | 100 |
| `mSecondsBeforeQuitInitial` | `0x8091C8` | 90000 | 90000 |
| `mSecondsBeforeQuitSubsequent` | `0x8091CC` | 30000 | 30000 |
| `DebugDumpTick` | `0x8F35B8` | -1 | **0** (dump off) |
| `PrintNacks` | `0x8F35BC` | -1 | **0** |
| `Log` | — | 0 | 0 (`transport.log` off) |
| `LogPacketsFile` | — | unset | **`\\gamedev\ss\logs\netlog`** |

The shipped file uses a single `[Network]` section for all of these, including the two `MinTickSize`
/ `MaxTickSize` keys that `NetSession_Construct` looks up under `"NetWork"`. Lookup is `_stricmp`, so
`[Network]` matches either spelling — there is no `[NetWork]` section in the real file.

Two remarks:

* `LogPacketsFile` still points at the developer's UNC share `\\gamedev\ss\logs\netlog`, which cannot
  exist on a player machine. Enabling packet logging silently fails unless this is changed.
* `DebugDumpTick = 0` disables the datagram tap that the compiled default (`-1`) leaves effectively
  on, so a stock install captures no packet payloads.

Decoded copy: `SDK/docs/net/config.ini.decoded.txt`. Decoder: `Tools/ConfigTool/lzis.py`.

**These are per-client and are never synchronised.** See defect 8.

---

## 7. Desync detection and teardown

Sole caller: `Net_AdvanceSimulationTick` at `0x407D60`, on a hash mismatch with any peer.

```
hash mismatch
   └─ LogDesync_WriteNetworkDesync (0x408270)   __stdcall (tick, localHash, peerHash)
        ├─ logs/<tag>/desync.txt                 "[DESYNC]\nTick=0x%08x\nHash=0x%08x\nComparedTo=0x%08x\n"
        ├─ "Desync detected."                    on-screen network console
        ├─ UI_MessageBox  (0x6CB650)             title "DESYNC", text "The game instances have become inconsistent."
        └─ byte_8F35C9 = 1                        abort flag
             └─ App_RunCurrentScreen (0x7281C0)  at 0x728E6B: clear flag, fall to 0x72916A
                  └─ App_CloseCurrentScreen (0x726EC0)
                       ├─ CVXGameMultiplayer_Shutdown (0x539D20)  frees NetSession (dword_8F35CC)
                       ├─ dword_8F3730 = 0
                       └─ App_Run returns to the front end
                            └─ CVXUIMultiplayerLobby  ← "back to the lobby"
```

`<tag>` is `<boot time HH-MM-SS>-<local IP>`, built at `0x729E70`.

**The desync is not broadcast.** Each peer detects independently; `LogDesync_WriteNetworkDesync`
sends nothing. If only one client's hash diverges against a third peer it will still take the whole
session down locally, and the others will follow when their own comparison fails.

---

## 8. Determinism risks, ranked

Detail and addresses in `net/determinism.md`.

1. **Simulation draws from the process-global CRT `rand()`.** Confirmed draws inside the simulation:
   `sub_62D990` (script VM random coordinates, 4 draws, reachable from the script builtins around
   `RandomPathCast`), `sub_5A2FE0` (attack sound gate). The stream is re-seeded from wall-clock time
   by GameSpy constructors: `srand(GetTickCount())` at `0x70E0C3`, `0x70A78F`, `0x7110AA`, `0x71339C`.
   Terrain generation (`0x639ADD`) also calls `srand` with a *deterministic* map-derived value, which
   happens to re-align the stream at map load — but every draw after that is shared with UI, effects,
   lobby and GameSpy code. The shipped config sets `GameSpyInGame = 1`, so the GameSpy stack — and its
   `srand` calls — stay live during the match rather than being torn down at start.
2. **One UI screen draws from the simulation RNG.** `sub_674E00` (PictureScreen / "Map Objectives")
   calls `Rand(0, n-1)` on `world+0x4A8` at `0x6758EE` to pick a random UI entry. RNG-B
   (`world+1192`) is also drawn by player command validation (`0x4DC610`) and unit sounds
   (`0x520D80`). A UI panel therefore perturbs a stream that gameplay consumes.
3. **Seeds arrive via the game-description record, not a handshake packet.** Host derives
   `desc+3360` from a hash of the lobby player list at `0x658A5F`; the joiner copies it from the
   advertised game record (`info+32`) at `0x66A940`. Both apply it in
   `CVXGameScreen_StartMatch` (0x50CD70) before map load. If the advertised record is stale, the
   two clients start from different RNG-A states. `desc+3364` is hardcoded 0 on both sides, so RNG-B
   always starts from state 0 — deterministic but degenerate.
4. **Per-client pacing configuration** (defect 8).
5. **Malformed command record → cascading misparse.** `CCmdRegistry::SerializeCommand` returns an
   error on an unknown command id; `0x40779D` logs `BAD COMMAND READ FROM STREAM` and continues with
   the cursor 2 bytes into the record, so every later record in that packet misparses. Truncation
   throws a `CVXPersistException` with no catch block.
6. **Floating point.** The game never calls `_controlfp` directly; `__fpmath` sets PC=53 bits at
   startup. `sub_5AB2E0` truncates `cos`/`sin` into the `extra` hash, so a perturbed control word
   (D3DX8/DirectSound save-restore) would desync `extra`. Weak candidate.
7. **Dead hash fields** — five of nine subsystems are unchecked, so divergence is only detected once
   it reaches a live one. This affects *diagnosis*, not causation.

---

## 9. Fix plan

Ordered by cost. **Do A before building anything** — it decides which fix matters.

### A. Capture a real desync (no code)

1. Ensure `<install>\logs\` exists (the teardown writes `logs/<tag>/desync.txt`; the directory is
   created one level deep only, so a missing `logs\` silently loses the report).
2. Set `[Network] Log=1` in `Config.ini` to enable `logs/transport.log`.
3. Have **both** players run the same build and config, play until the desync, then compare
   `Logs\<tag>\desync.txt` and `Logs\transport.log` from both machines.

Read the result:

| `ComparedTo` | meaning |
|---|---|
| a plausible non-zero hash | genuine simulation divergence — continue to D |
| `0x00000000` | the peer's record was never parsed — defect 2, a false desync |

`Tick=0x…` gives the exact tick. `transport.log` gives the NACK/DATA history leading to it.

### B. Harmonise configuration (no code)

All players must ship an identical `Config.ini`. The shipped window is 200–700 ms; to remove adaptive
pacing entirely, pin it:

```ini
[Network]
MinTickSize=400
MaxTickSize=400
LambdaPercent=0
LambdaDelayPercent=0
```

400 is the only value that also matches the hardcoded ramp for ticks 0–9. This eliminates defect 8 and
makes latency jitter harmless, but it does **not** fix a hash divergence.

The file is LZIS-packaged. The engine reads a plaintext `config.ini` directly (the VFS passes
non-LZIS files through raw), so edit the decoded text, keep the original as a backup, and let the game
read the plain version. `Tools/ConfigTool/lzis.py` decodes it if you ever need the packaged form back.

### C. Suppress the teardown (mod, ~20 lines)

Detour `LogDesync_WriteNetworkDesync` (0x408270), `__stdcall`, args `(tick, localHash, peerHash)`,
`retn 0Ch`, single caller. Returning immediately removes the MessageBox, the log file and the
`byte_8F35C9` abort, so the match continues.

This is a **workaround, not a fix**: if the simulation really diverged the clients now play different
games. Useful as a stopgap and as an experiment (does the match stay stable afterwards, or does
everything visibly fall apart?).

### D. Find the diverging subsystem (mod, highest value)

The binary already contains the tool: `CVXGame_WriteStateDump` (0x50A610) serialises
`[GAMETIME]`, `[CMDPUMP]`, `[SEEDS]`, `[HASHES]` (all nine checksums), the debug ring and every game
object, into a stream. It is a virtual method on `CVXGame`.

Hook the hash comparison in `Net_AdvanceSimulationTick` (around `0x407D60`), and on mismatch call
`CVXGame_WriteStateDump(world, archive)` on both peers, writing to a file. Diff the two dumps:

* `[HASHES]` differing on exactly one field names the subsystem immediately.
* `[SEEDS]` `syncseed` differing means cause 3.
* `[GAMETIME]` differing means a pacing problem, not a state problem.
* The object dump names the individual entity that differs.

This is the change that turns `DESYNC` from a mystery into a bug report.

### E. Fix the cause

Depending on D:

| finding | fix |
|---|---|
| `extra` diverges, no RNG seed difference | hook `_srand` (`0x76C1B0`) to ignore re-seeds while a match is active, so the CRT stream stays aligned |
| `netcmds` diverges | check for command-id / content mismatch between players (different `.pak` mods) |
| `slots` diverges after a UI panel | stop `sub_674E00` from drawing on `world+0x4A8` |
| `pathfinder` diverges | investigate tie-breaking in `0x410630` |
| `syncseed` differs | the game-description seed path is broken; force `desc+3360` from a value the host broadcasts |

---

## 10. Known defects

1. **The `0x10` handshake flag is never transmitted.** `Net_BuildFrame` ORs the flag into a stack
   template *after* the header memcpy (`0x404DB4` vs `0x404D8C`), while the receiver still accepts
   it. The type-3 control probe (`Net_SendControlBroadcast`, 0x406F30) is dead code.
2. **False desync on a short payload.** If a peer's assembled payload is shorter than 7 bytes,
   `Net_DiscardSlot` (0x405A50) frees it and the projection entry stays zero — but the desync loop
   walks the *present* mask, not the *delivered* mask, so the local hash is compared against `0`.
   Signature: `ComparedTo=0x00000000`.
3. **Control-byte counter is never incremented** (only referenced at `0x404EF8` / `0x4050B2`), so it
   is always `00`.
4. **`session+996` ("dead") is never set to 1** — an unreachable state.
5. **Five of nine hash fields are dead** (§5).
6. **A malformed command record is only logged** and leaves the cursor mid-record (§8.5).
7. **Seeds travel in the game-description record**, not in a handshake, and the host-side writer of
   the advertised record (`+0x20`) has not been located — `UNVERIFIED`.
8. **Tick tuning is per-client `Config.ini` with no negotiation.**

---

## 11. Diagnostics cheat-sheet

| artefact | path | gate |
|---|---|---|
| `desync.txt` | `logs/<HH-MM-SS>-<localIP>/desync.txt` | always (needs `logs\` to exist) |
| `transport.log` | `logs/transport.log` | `[Network] Log=1` |
| packet dump | `<LogPacketsFile>- <ip> -.log` | `[Network] LogPacketsFile=` — shipped value is a dead UNC share, and the tap is gated by `DebugDumpTick=0` |
| crash report | `logs/<name>.log` + `.dmp` | unhandled exception |
| `desync_test.txt` | install root | script `Desync()` — not reachable in retail |

Log line decoder:

```
[TICKCHANGE] Time=%d(%d + 0), Duration=%d, hash=0x%x
             │        │             │        └─ the XOR checksum stored for the tick
             │        │             └────────── chosen tick duration (ms)
             │        └──────────────────────── tick number
             └───────────────────────────────── world gametime at the advance
```

```
%10d - DATA RECVD. - tick %d - %d.%d.%d.%d        elapsed ms, tick, peer IP
%10d - NACK RECVD. - tick %d - FROM ip (n) - REGARDING - ip (n)
%10d - NACK SEND   - tick %d - ...
%10d - PEER DELAY  - tick %d - ip - realtime delay %u
%10d - AdvanceTick - tick %d - pts. %d - sug. %d - del. %d
>>>ADVANCE TICK CALLED IN WRONG TIME.   ← determinism alarm
------ Attempt to split the network ------   ← peer eviction, not desync
```

---

## 12. Corrections to earlier notes

`network_architecture.md` said the following, now refuted:

| claim | reality |
|---|---|
| Packet types 0/2/3/4/5 are on the wire | they are synthesised locally; the wire has a `0x53` magic and a flag byte |
| Type 4 = ACK, type 3 = handshake | type 4 is a local per-frame pump; type 3 is peer-left/terminate; **no ACK packets exist** |
| Type 5 = desync packet | type 5 is a local split-timeout event |
| `Network_ProcessPacket` calls the desync logger | it does not; only `Net_AdvanceSimulationTick` does, on hash mismatch |
| Hash = XOR of four random seeds | it is the XOR of nine `GameHashes` subsystem checksums |
| `data/commands` is a network command stream | it is the **XML directory** the `CCmdRegistry` loads command classes from |
| `Net_QueuePacket` (0x404CA0) queues to a peer | it only *builds* a frame; `Net_SendFrame` (0x404980) transmits |
| Max receive buffer 255 bytes | RUDP frames are ≤420 bytes |

---

## 13. Open questions

* Host-side writer of the advertised game record's seed field (`+0x20`) — `UNVERIFIED`.
* Whether `sub_5AB2E0` (the `extra` scatter hash) belongs to a unit or the map — two reports disagree
  on its owner class, so it is deliberately left unnamed in the IDB.
* Whether `Config.ini` in the retail install actually carries any `[Network]` values, given it is
  LZIS-compressed.
* Whether the script VM's `rand()` path is exercised by the stock campaign/skirmish maps. A live
  desync whose `[HASHES]` dump blames `extra` or `slots` after a script event would confirm it.
