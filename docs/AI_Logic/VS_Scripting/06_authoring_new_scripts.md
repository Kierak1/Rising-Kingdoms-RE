# Authoring a New AI Script

Step-by-step for adding or replacing an AI `.vs`. Read
`03_ai_api_and_constants.md` for the API and `05_patterns_and_examples.md` for
the stock shapes; this file is the procedure.

## 1. Choose the role and the file path

| Role | File name | Started by | `This` |
|---|---|---|---|
| Per-player bootstrap | `opening_script.vs` | engine, once per AI (`0x426D20`→`0x425820`) | AI dummy object |
| Per-base economy | `base.resources.vs` | `opening_script.vs`, then on each tradepost | base building |
| Per-base production | `base.develop.vs` | `opening_script.vs` | townhall |
| Per-base defence | `base.guard.vs` | `opening_script.vs`, `base.resources.vs` | base/colony |
| Per-base glory/heroes | `base.glory.vs` | `opening_script.vs` | townhall |
| Per-army state machine | `army.strategy.vs` | engine, one per army | Army |
| Per-army helper | `aih_<verb>.vs` | `Army::CallAIHelper` | Army |
| Per-hero | `hero.<class>.vs` | hero/glory code | the hero object |
| Colony race skills | `<race>.skills.vs` | `base.resources.vs:373-377` | colony building |

- Do **not** rename `opening_script.vs`, `army.strategy.vs` or the `base.*`
  names: the engine/other scripts call them by literal name.
- A brand-new file name is fine for helpers and for anything you start
  yourself, but it only runs once something calls it (step 5).
- Keep new files in `DATA\AI\` (or `DATA\AI\PROFILES\<profile>\` for an
  override). `DATA\SUBAI\` is for unit/object scripts, not the AI director.

## 2. Copy the nearest stock script

| If you want… | Copy |
|---|---|
| economy/expansion behaviour | `BASE.RESOURCES.VS` |
| production/build order | `BASE.DEVELOP.VS` |
| towers/colony defence | `BASE.GUARD.VS` |
| hero hiring/glory | `BASE.GLORY.VS` |
| attack/retreat decisions | `ARMY.STRATEGY.VS` (+ one `aih_*.vs`) |
| per-unit fighting/micro | `ARMY.MICROMANAGER.VS` |
| a short interruptible helper | `AIH_MICRO.VS` (12 lines) or `AIH_RETREAT.VS` (31) |
| a hero ability loop | `HERO.WQUEEN.VS` |
| a colony skill loop | `DRAGONS.SKILLS.VS` |

Copy the whole file. The loops, guards and `Sleep` cadences are the value; a
"clean rewrite" usually loses them.

## 3. Fix the entry comment and arguments

The first line is the contract. It is parsed as a prototype (return type, then
comma-separated argument types): `sub_426680` feeds `"void, Army this"`,
`"void, Army this, Gaika gaika"` and `"void, Army this, str area"` to the
prototype parser `sub_611BF0`. VERIFIED that the strings are parsed, INFERRED
that the parser also keys the script table.

```vs
//void, int nPlayer, Obj oBase      base.* scripts
//void, Army this                    army.strategy.vs, aih_micro/join
//void, Army this, Gaika gaika       aih_attack_all/retreat/heal/defend
//void, int nPlayer, Obj This        hero.<class>.vs
```

- `AIRunScript(name, obj)` supplies `This = obj` and an `nPlayer` derived from
  `obj.player` (inferred from the entry comments; the handler does resolve
  `obj->player`, `0x427A10`). `CallAIHelper` supplies `This = army` and
  `nPlayer` from the army: that is why `aih_*` do not declare `nPlayer`.
- Do not invent extra arguments for `AIRunScript`; it has exactly two. Pass
  data through `EnvWrite*` or through the object.
- If you copy a script that declares locals at the top, keep them at the top —
  this VM is not a block-scoped JavaScript.

## 4. Use only registered functions

- Cross-check every call against `02_function_reference.md` and
  `../../vs_api_reference.md`. There is no dynamic lookup: an unknown name
  fails when the script is loaded.
- Engine constants (`AIPriority*`, `AIAction*`, `AIBestTargetPrefer*`,
  `const_micro_*`, `EntityPoint*`, `Res*`, `upgrade_*`, `mb_*`) are resolved by
  the VM; a typo is a runtime failure, not a compile error.
- Property vs method is tolerant in places (`gaika.GetCentralObj` and
  `gaika.GetCentralObj()` both appear in OPENING_SCRIPT.VS:38,22) but pick one
  spelling and keep it inside your file.

## 5. Register / call it

There is no manifest. A script runs only if:

1. it is a hardcoded engine name (`opening_script.vs`, `army.strategy.vs`), or
2. another script calls `AIRunScript("<name>.vs", obj)` / the profile variant,
   or
3. it is an `aih_*.vs` polled by `CallAIHelper` from `army.strategy.vs`
   (`ARMY.STRATEGY.VS:610-696`), or
4. it replaces an existing file at the same virtual path.

To hook a helper into the state machine you must add both the call and a state:
`SetNextAction(...)` / `SetCurrentAction(...)` in `army.strategy.vs`, the
`AIAction*` branch in the executor, and the helper file itself. `AIAction*`
values are engine constants; adding a new action id is an engine patch, not a
script change.

Long-lived scripts need an idempotence guard. The stock one is a bool on the
object (`ai_guard_is_running`, written at BASE.GUARD.VS:63/214, tested at
BASE.RESOURCES.VS:368).

## 6. Profile overrides

`sub_4259A0` resolves every AI script as:

```
data/ai/profiles/<AI profile name>/<name>   (upper-cased, tested first)
data/ai/<name>                              (fallback)
```

So `DATA\AI\PROFILES\GENERAL\base.resources.vs` replaces the global
`DATA\AI\BASE.RESOURCES.VS` for the `GENERAL` profile only. VERIFIED
(`0x4259A0`, used by both `AIRunScript` and `CallAIHelper`).

- Profile name is the directory name (`GENERAL`), not the localized label.
- The profile also supplies `AiBase.ini` for `AIGetConst`; a script override
  without an `AiBase.ini` still works but gets the global constants.
- Overriding `opening_script.vs` in a profile is the cleanest way to give one
  AI a different bootstrap, because the engine calls it by name per AI.

## 7. Test

| Tool | How |
|---|---|
| AI log | `ailog("<blue>text", nPlayer)`; read with `GetAILog("", player)` or the in-game debug panel |
| Army log | `.log("<Strat>…")`, `.logu(u, …)`; filtered by `army.GetLog("<Strat>")` |
| Debug panel | `AIDEBUG_BEHAVIOUR.VS`: enable `ShowDebugInfo` (env `/ShowDebugInfo` = `"on"`), select a unit; shows buildlists, strategy/micro/helper logs, `_helper` + line (`:38-56`) |
| Script errors | `TestGame\Logs\` (crash dumps) and the VFS log; a missing `.vs` silently leaves a thread absent, so check the log line your script prints on entry |
| Engine side | `Decompilation\tools\export\query.py read <ea>`; `0x427A10`/`0x4259A0` for resolution, `0x4276B0` for consts |

Minimum acceptance for any new AI script:

1. Entry log line appears exactly once per intended owner (not per tick).
2. The script exits/returns on `!.IsEmpty` / `!oBase.IsAlive()`.
3. It never sleeps less than 100 ms in a steady loop.
4. It leaves the object in a sane state on exit (flags cleared, micromanager
   stopped).
5. A full skirmish runs 10+ minutes without a crash-log entry and without the
   AI idling (check `PrintBuildlists` / buildlist running).

## 8. Multiplayer / desync caveats

- AI runs inside the lockstep simulation; every peer executes the same scripts.
  Any branch that depends on client-local state (selection `selu`/`selb`,
  camera, UI, file existence that differs per install) desyncs.
- Script `rand()` / `WRand()` draws must happen identically on every peer. Do
  not add a draw conditionally on a locally-diverging value; do not seed
  anything from `GetTime`-derived values or the system clock.
- AI draws come from the simulation RNG (`../../net/determinism.md:125-132`).
  The desync hash does **not** cover AI state
  (`../../net/desync-hash-coverage.md:21-26`), so an AI divergence is silent —
  it will not be reported, it will just drift.
- Data changes are a mod: every peer needs the same `.vs`/`.BL`/`AiBase.ini`,
  or the peers run different scripts.

## Very Hard (fourth difficulty): what actually works

Verified facts:

- The engine does **not** select a `.vs` by difficulty. The resolver has only
  `profiles/<name>/` and `data/ai/`; `opening_script.vs` and
  `army.strategy.vs` are hardcoded literals; no stock file name encodes a
  difficulty.
- Difficulty reaches scripts only as the values returned by `AIGetConst`
  (`AI+0x174` inside `sub_424810`) or through the global `GetDifficulty()`
  (`world+0x208`).
- `GetDifficulty()` is **global**, so it cannot distinguish two AI slots with
  different difficulties in the same match.

Therefore, in order of preference:

1. **Constants only** - make `AIGetConst` return a Very Hard value set for
   difficulty 3. `Tools\RK_VeryHardAI` does this with a `sub_424810` detour:
   it returns a built-in Very Hard table and reads stock Hard/General values
   from the shipped AIBASE file for other keys
   (`../../ai-difficulty.md:128-161`). `Tools\RK_AdaptiveAI` is the same
   approach with the timing values ramped by game time (`GetTime`,
   `dword_8F3730+1100`) instead of fixed.
2. **Profile script override** — put the changed `.vs` in
   `data/ai/profiles/<profile>/`. This is per-AI and needs no engine patch. The
   profile must be a real directory with an `AiBase.ini [General] DisplayName`
   so the setup screen lists it (`../../ai-difficulty.md:25-30`), and the AI
   constructor must be able to load that profile (`sub_424160`). For packed
   installs the VFS must see the loose file (a mod directory or a VFS
   override).
3. **A difficulty check inside the script** — only for single-player/global
   cases (`if (GetDifficulty() > 1)`), never to distinguish two AI slots.

Do not expect a `data/ai/hard/` or `.../veryhard/` directory to be read; it
is not part of the resolver.

## Checklist

- [ ] Role and path chosen; name matches an existing caller or a new caller was added.
- [ ] Copied the nearest stock file; loops, guards and sleeps preserved.
- [ ] Entry comment matches the arguments actually supplied.
- [ ] Every function/constant exists (`02_function_reference.md`).
- [ ] Long-lived script has an `ai_*_is_running`-style guard.
- [ ] All object handles re-validated after every `Sleep`.
- [ ] No `Sleep(0)`; steady-state cadence ≥ 500 ms unless there is a reason.
- [ ] `EnvWrite*` flags you set are also cleared by a consumer.
- [ ] Profile override placed under `PROFILES\<name>\` with the **same** file name.
- [ ] Debug panel shows the expected log lines; 10-minute match, no crash log.
- [ ] Every peer has the same data (MP).

## Common failure modes

| Symptom | Likely cause |
|---|---|
| Script never runs | no caller, or engine-hardcoded name changed, or file in the wrong directory |
| Runs twice | `AIRunScript` called every tick without an `ai_*_is_running` guard |
| AI freezes after a while | loop waits on `AIIsBuildlistRunning` for a buildlist that cannot finish (missing `.BL`, missing resources, builder dead) |
| AI ignores new difficulty numbers | key absent from the profile/global section, or typo in the key (`HeroSleepAftetSkillUse`); `AIGetConst` returns 0 |
| Script dies on first line | invalid entry comment/args, or an unregistered function name |
| Units stop fighting | micromanager left stopped on an early `return`; call `.StartMicromanager` / `.StopMicromanager` in pairs |
| Works in SP, desyncs in MP | client-local branch, extra/missing `rand()` draw, or only one peer has the file |
