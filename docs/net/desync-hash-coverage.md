# NET — GameHashes coverage and checksum timing

Binary `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe` (base `0x400000`), DB `D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64`.
IDA 9.4 MCP `execute_python`, read-only: per-dword `XrefsTo` sweep (type 2 = write,
type 3 = read) plus disassembly of `Net_AdvanceSimulationTick`. No renames, no patches.

## 1. The nine slots — what is actually written

`GameHashes` is the BSS singleton at `0xA6F1C0`; the nine dwords are `+8..+0x28`
(`sync-hash.md` §0). Writers, verified by xref:

| addr | field | status | writer(s) | input |
|---|---|---|---|---|
| `A6F1C8` | `slots` | **live** | `CVXSlot_UpdatePositionHashed` `0x520375/84/9C`; `CVXSlot_FinalisePositionHashed` `0x52044D/60/79` | grid x, grid y, u16 slot id; gated per class by byte `+0x632` (`0x520355`, `0x52042F`) |
| `A6F1CC` | `threads` | **dead** | none — zeroed only at `0x50A165` | intended thread/coroutine stats; pointer registered at recorder`+0x2C` (`0x5085D3`, `0x50A1A1`), never dereferenced for writing |
| `A6F1D0` | `pathfinder` | **live** | `CPathFinder_QueryHashed` `0x4111C8..0x411200` | every returned node `(x<<16)^y`, whole list, in order |
| `A6F1D4` | `exploration` | **dead** | none — zeroed only at `0x50A171` | intended fog/explored mask |
| `A6F1D8` | `scriptstate` | **dead** | none — zeroed only at `0x50A177` | intended script-VM state |
| `A6F1DC` | `netcmds` | **live** | `CVXCmdPump_ExecuteTick` `0x4E91DB`; `CVXCmdPump_ReplayRecordedTick` `0x4E8F9D` | `cmd_word ^ (slot<<8) ^ rol1(h)`, cumulative, only for `isValidCommand` |
| `A6F1E0` | `extra` | **live** | `sub_5AB2E0` `0x5AB3AB` | truncated x87 `sin/cos` scatter + two RNG draws |
| `A6F1E4` | `ai` | **dead** | none — zeroed only at `0x50A189` | intended AI state |
| `A6F1E8` | `debug` | **dead** | none — zeroed only at `0x50A18F` | not printed; enters only the aggregate (see §4) |

Only four of nine slots ever move. `threads`, `exploration`, `scriptstate`, `ai`, `debug`
are zero for the whole of a fresh match, so they contribute a constant to the XOR and the
desync check cannot see fog, script VM, AI, coroutine order, or debug state at all.
`CVXGame_SerializeState` persists the whole singleton under `"hashes"` (`0x50A7E9`) and
`sub_50D880` reads it back after a `"VXGAME"` magic check; `CVXGame_LoadMapAndResetMatch`
re-zeroes all nine on the start-match path (`0x50A15F..0x50A18F`, called at `0x50CE47`),
so stale values survive only a load that bypasses that path.

## 2. What is actually compared

`0x40785A..0x4078A7` XORs the nine dwords into `%ebx`. `0x407A50` stores it at
`session+0x58`; `0x407A59` writes `fromTick+1` to `session+0x54`. The **wire payload carries
only this one dword** — `Net_BuildTickPayload` copies `[esi+58h]` at `0x406DDB` into the
payload (`0x406DE0`), and `Net_BuildFrame` labels it `fromTick+1` (`0x407AE2`, `0x407B3B`,
`0x407B3E`). The nine individual fields never leave the machine. They are copied into the
0xFC-byte replay record inside `CVXCmdPump_ExecuteTick` (`0x4E923D..0x4E92B2`), i.e. **after**
that tick executed, and appear on the wire only in `desync.txt`.

The aggregate is recomputed for display at `0x51198D..0x5119A7` (`GameHashes_DumpToStream`).
The ninth printed field `hashofthehashes` is that recomputation, **not** `A6F1E8`.

## 3. Exact timing (one advance, `Net_AdvanceSimulationTick`)

| order | addr | step |
|---|---|---|
| 1 | `0x4075EE` | project peer records from ring row `session+0x54` (`fromTick`) |
| 2 | `0x40785A..A7` | sample: XOR the nine live dwords |
| 3 | `0x407A45` | `rep movsd` 9 dwords `+0x54 → +0x78` (old sample → `+0x7C`) |
| 4 | `0x407A50` | `session+0x58 = new sample` |
| 5 | `0x407A59` | `session+0x54 = fromTick+1` |
| 6 | `0x406DDB/DE0` | payload copies `session+0x58` (pre-tick value) |
| 7 | `0x407B3E` | frame built, tick label `fromTick+1` |
| 8 | `0x407B5E` | `CVXCmdPump_ExecuteTick` executes the tick (paused: `0x407B69` dispatch only) |
| 9 | `0x407C50` | `[TICKCHANGE] Time=…(fromTick+1…) hash=<new sample>` |
| 10 | `0x407C8B..90` | compare `session+0x7C` (the **previous** advance's sample) vs peer row `fromTick` |
| 11 | `0x407D5F/60` | report `(tick = old session+0x78 = fromTick-1, local, peer)` |

Consequences, all structural:

* The hash published for label N is sampled **before** that advance's `ExecuteTick`, so it
  describes the state *entering* the tick. A divergence introduced by the tick that just ran
  is not in the value compared at step 10; it appears in the next advance's sample and is
  compared one advance later. The last tick of a match is never compared.
* The report's `Tick` is `fromTick-1` while `Hash` is the sample for `fromTick`
  (`tick-clock.md` §4.6). The matching `[TICKCHANGE]`/`[HASHHISTORY]` line is the one
  labelled **Tick+1**; match by `hash=` value, not by tick number.
* `[HASHES]` is dumped at step 11, **after** step 8, so it is two executed ticks newer than
  the header `Hash`. `hashofthehashes` in the dump is the sample that will be compared two
  advances later. Header `Hash` and dump `hashofthehashes` therefore *never* agree in the
  normal case — this resolves the "UNVERIFIED" in `desync-logs.md` §3.5.

## 4. `desync.txt` and cross-peer comparison

`LogDesync_WriteNetworkDesync` writes the header at `0x408331..0x408366`, then calls
`(screen->vtable+0x90)` at `0x408376` = `CVXGame_WriteStateDump` (`0x50A610`), then closes
(`0x408386`). That dump emits:

* `[SEEDS]` at `0x50A699`: `cmdidseed` = `sim+0x200`, `syncseed` via `[sim+0x494]+0x10`;
* `[HASHES]` + `[HASHHISTORY]` header at `0x50A6C3 → 0x511960`, fmt `0x7C6CF0`
  (`slots, threads, pathfinder, exploration, scriptstate, netcmds, extrahash, aihash,
  hashofthehashes`);
* the 20 000-slot debug ring (`DebugLog_RingDump` `0x6017F0`), then per-object dumps.

Yes, two peers' reports can localise a subsystem — with one rule: compare `[HASHES]`
dump-to-dump, not dump-to-header. Both peers dump at the same point in the same advance
(lockstep, symmetric compare), so the five visible fields are directly diffable; the first
field that differs names the subsystem. But the dump describes the state *after* two further
executed ticks, so it can show downstream damage as well as cause. Cross-check order:
`[SEEDS] syncseed` → `[HASHES]` diff → `[CMDPUMP]` → the `[HASHHISTORY]` line labelled
`Tick+1`.

Useful invariant: XOR the eight printed fields. If the result ≠ `hashofthehashes`, the hidden
ninth field `A6F1E8` is non-zero — the quickest way to spot a stale/loaded `debug` value.

## 5. Recommendations, smallest first

1. **Per-tick mod log (no protocol change).** Hook the sample at `0x407A50` and append
   `tick, aggregate, slots..debug` to a file or shared memory. This proves the five dead
   fields are constant, gives per-tick timelines for the four live ones, and lets you align
   `Tick`, `Hash` and `[HASHHISTORY]` offline. Costs no wire change, cannot itself desync.
2. **Make `debug` a per-tick command digest (2 instructions).** In
   `CVXCmdPump_ExecuteTick`, accumulate a tick-local `cmd_word ^ (slot<<8)` and store it to
   `A6F1E8` at the end. `netcmds` is cumulative, so today a lost/extra command is visible
   only as a permanent offset; a per-tick value pinpoints the exact tick. `debug` is already
   in the XOR and in the dump's aggregate, so no format change.
3. **Cover the five with one writer.** Because the aggregate is a plain XOR, any deterministic
   digest written into a dead slot at `0x40785A` enters the comparison with zero format
   change: `exploration` = fog/explored bitmap CRC, `scriptstate` = script-VM PC/stack
   digest, `ai` = AI order-state digest, `threads` = coroutine scheduler digest, `debug` =
   the per-tick command digest from (2). One writer per field keeps per-subsystem attribution
   in `[HASHES]`; packing all five into `debug` is the single-dword version, attributed only
   by elimination. Every peer must run the same build — a modded/vanilla mix will desync on
   tick 0 and look exactly like the bug you are hunting.
4. **Move the sample after `ExecuteTick` only if you move the payload too.** Moving the XOR
   past `0x407B5E` also requires moving `Net_BuildTickPayload` (`0x407AD4`) and
   `Net_BuildFrame` (`0x407B3E`), otherwise the payload still carries the pre-tick value.
   This removes the one-tick lag and the dump/header mismatch, but adds no coverage; do it
   together with (3), since both are protocol-breaking anyway.
5. **Do not** treat `desync.txt`'s `Tick`/`Hash` as a matched pair when diffing peers: use
   `ComparedTo` against the other side's `[HASHHISTORY]`, and always check
   `<install>\logs\` exists (`desync-logs.md` §1.1).

## 6. Open

* Semantics of the `slots` class gate: `sub_56D3F0` sets `classdef+0x632` from *presence* of
  the `desync_hash` XML attribute (`0x56E36B setnz`), not its value; whether `desync_hash="0"`
  excludes a class is still unverified (`desync-logs.md` §6).
* Whether a mid-match `sub_50D880` load bypasses `CVXGame_LoadMapAndResetMatch` and leaves
  the five dead slots non-zero.
* Exact location of the fog/script/AI state to digest for (3) — insertion point is known,
  digest source is not.
