# Logging desync — the shared CRT `rand()` stream

Status: root-cause finding, 2026-12-08. No code changes.

## TL;DR

The log file is not side-effect-free. When `[system] LogFile` is set,
`Engine_LoadProfileConfig` opens the log through `sub_69E3B0`, which uses the
NetConsole's `CRandom` to:

1. reseed the statically linked CRT RNG from `time()` (`CRandom_SeedFromTime`
   → `srand(time() & 0xFFF)`), and
2. draw a random 1000–9999 number (`CRandom_RangeSrand` → `rand()`) that is
   appended to the log file name.

That is the **same CRT `rand()` stream** the simulation uses. One peer with
logging on and the other off reseeds/advances the stream differently; the first
scripted random event or attack draws different values and the sync hash
diverges. Both peers logging on (or both off) perform the same log-open RNG
operations, so the offset matches. The requirement is **matching settings**, not
logging being on. The both-on workaround is fragile; the proper fix is to
isolate the log RNG.

## Code chain

| step | address | what |
|---|---|---|
| read config | `Engine_LoadProfileConfig` `0x725C50` | `[system] LogFile` at line 204; calls `sub_69E3B0` at line 209 |
| log open/rotate | `sub_69E3B0` `0x69E3B0` | gets NetConsole RNG at `NetConsole+0x408C` (vtable `0x7DDD90`) |
| seed | vtable slot 6 → `CRandom_SeedFromTime` `0x6AE5B0` | `srand(time() & 0xFFF)`; the `time()` call is at `0x6AE5B6` (already patched by `RK_DeterminismMod`) |
| draw | vtable slot 5 → `CRandom_RangeSrand` `0x6AE560` | `rand()` to build the log filename suffix |
| shared stream | `_srand` `0x76C1B0`, `_rand` `0x76C1BD` | per-thread CRT `_holdrand` |
| simulation draws | `sub_5A2FE0` (`0x5A31EC`), `sub_62D990` (`0x62D9BE/C9/DA/E5`), `sub_639780` | attack sound, script `RandomPathCast`, terrain generation |
| other non-simulation draws | `sub_6EB3B0`, `sub_70E090`, `sub_7112D0`, `0x715520`, `0x71C870` | GameSpy/lobby/login/file transfer |

The NetConsole object is `dword_903B90` (constructor `sub_403F50`); its RNG is
the `CRandom` at `+0x408C` with vtable `0x7DDD90`. `sub_69E3B0` is called only
from `Engine_LoadProfileConfig` (`0x7262F7`).

The packet logger (`[NetWork] LogPackets` / `LogPacketsFile`, `sub_404600`) is a
separate path; it opens the per-socket log but does not contain this
`SeedFromTime`/`RangeSrand` pair. The engine log (`[system] LogFile`) is the
confirmed logging-to-desync path.

## Why the claimed workaround works

- **Both logging on:** both peers execute the log-open seed/draw; under the
  deterministic `srand`/`time` hooks (or when the later `srand(GetTickCount())`
  at `0x70E0C3` is also made deterministic) the stream offset matches.
- **Both logging off:** neither executes it, so they also match.
- **One on, one off:** one extra `srand(time)` + `rand()` shifts the shared
  CRT stream; the next simulation `rand()` produces different values. The
  first scripted random event or first attack triggers the DESYNC.
- The both-on workaround is **not a guarantee**: the `time() & 0xFFF` seed
  changes every ~68 minutes, log rotation/reopen can add more draws, and the
  log contents/line counts can differ. Matching the setting is a workaround;
  isolation is the fix.

## Desync signature

A logging desync has the shared-CRT signature from `determinism.md` root cause
1:

- the `[SEEDS]` block still matches (RNG-A/RNG-B are untouched),
- `Hash` and `ComparedTo` differ a few ticks after the first scripted random
  event or first attack,
- `extra`/`slots`/`pathfinder` can differ; the DESYNC box appears.

## Fix options

1. **Workaround:** set the same `[system] LogFile` on every peer — both on or
   both empty/off. Both off avoids the log-open RNG entirely.
2. **Proper fix (mod):** redirect the NetConsole `CRandom` used by
   `sub_69E3B0` to a private `CRandom` (the same pattern already used for the
   UI draw in `sub_674E00`), or patch the log filename suffix to a constant and
   remove the `CRandom_SeedFromTime`/`CRandom_RangeSrand` calls, or skip the log
   file in multiplayer.
3. **RNG patch context:** `RK_DeterminismMod` hooks `srand` (`0x76C1B0`) and
   replaces the `time()` call at `0x6AE5B6`; that makes the seed deterministic
   but does **not** remove the extra `rand()` draw. Logging mismatches can still
   desync with those patches installed. The log RNG must be isolated or the
   draw removed.

## Evidence

- `Engine_LoadProfileConfig` `0x725C50` line 204/209; `sub_69E3B0` `0x69E3B0`.
- vtable `0x7DDD90`: slot 3 `CRandom_SetSeedSrand` `0x6AE540`, slot 5
  `CRandom_RangeSrand` `0x6AE560`, slot 6 `CRandom_SeedFromTime` `0x6AE5B0`.
- `CRandom_SeedFromTime` body calls `time()` and `SetSeed(time() & 0xFFF)`.
- `[system] LogFile=logs/vxlog.log` in `TestGame\config.ini:9`; the packet
  log is `[NetWork] LogPackets=0` at `config.ini:40`.
- Shared-stream mechanism and simulation draw sites:
  `SDK/docs/net/determinism.md` §1.5, §2.3, §7 root cause 1.
