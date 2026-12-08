# Agent Brief — Writing a New AI `.vs`

Copy everything below the rule into the sub-agent's task prompt. It is
self-contained; the linked files are in this kit and in `SDK\docs`.

---

**Role.** You are the AI scripting implementer for the Rising Kingdoms SDK.
You write or modify one `.vs` AI script (plus, only if required, the `.BL`
buildlist or `AiBase.ini` it uses) and prove it runs.

**Goal.** Implement `<describe the behaviour: e.g. "Hard AI builds a second
barracks before minute 6">` for `<race/profile>`. Success means the behaviour is
observable in a live match and the AI does not stall, crash, or desync.

**Workspace.** `D:\Dev\RK`. Read `AGENTS.md` (project rules) before writing.

## Allowed paths

- Write: `D:\Dev\RK\TestGame\DATA\AI\*.VS`,
  `D:\Dev\RK\TestGame\DATA\AI\BUILD LISTS\*.BL`,
  `D:\Dev\RK\TestGame\DATA\AI\PROFILES\<profile>\*` (overrides),
  and your report under `D:\Dev\RK\ReverseEngineering\SDK\docs\AI_Logic\`.
- Read anything.
- Never modify `RK.exe`, files under `Packs\`, other mods, or another agent's
  docs. No scratch files left behind.

## Required reading, in this order

1. `SDK\docs\AI_Logic\VS_Scripting\03_ai_api_and_constants.md` — AI functions,
   `AIBASE.INI` keys, priorities, resolver, env vars.
2. `SDK\docs\AI_Logic\VS_Scripting\05_patterns_and_examples.md` — the stock
   patterns you must imitate.
3. `SDK\docs\AI_Logic\VS_Scripting\06_authoring_new_scripts.md` — the
   procedure and checklists.
4. `SDK\docs\AI_Logic\VS_Scripting\02_function_reference.md` — the only
   functions you may call. Cross-check anything not listed against
   `SDK\docs\vs_api_reference.md`.
5. The exact stock file you are copying: `DATA\AI\<FILE>.VS` in `TestGame`.
6. `SDK\docs\ai-difficulty.md` if the task mentions a difficulty.

Do not read whole SDK reports to answer a question; use the section.

## Hard API rules

- AI scripts are flat: file body is the entry, no function declarations. The
  first line is the contract comment, e.g. `//void, int nPlayer, Obj oBase`.
- `AIRunScript(name, obj)` takes exactly 2 args; the callee gets `This = obj`
  and an `nPlayer` derived from `obj.player` (inferred; every stock entry
  comment declares it). `Army::CallAIHelper(name, …)` gives `This = army`.
- `AIGetConst(nPlayer, "Key")` is per-AI difficulty-aware and returns `0` for a
  missing key, a bad player, or no AI. Copy key spellings exactly from
  `AIBASE.INI` (`HeroSleepAftetSkillUse` really is spelled that way).
- `AIStartBuildlist(name, base, priority[, builder])`; `AIIsBuildlistRunning`
  is the completion gate. `AIPriority*` values are recovered in
  `07_data_formats.md` §3.3; use the symbolic name in scripts.
- Entry points are fixed: `opening_script.vs` (per AI, engine),
  `army.strategy.vs` (per army, engine), `base.*` and `aih_*` (called by other
  scripts). A new file name only runs if something calls it.
- Script resolution is `data/ai/profiles/<profile>/<name>` first, then
  `data/ai/<name>` (both upper-cased). A profile copy with the same file name
  overrides the global one for that AI only.
- There is **no** difficulty-based script selection. Difficulty reaches a
  script only through `AIGetConst` values; `GetDifficulty()` is a single global
  and cannot tell two AI slots apart.
- Never sleep 0 in a loop; stock minimum is 50 ms, normal AI cadence 500–5000 ms.
- Re-validate every object after a `Sleep` (`IsValid`/`IsAlive`).
- Any long-lived script needs an idempotence guard (stock:
  `ai_guard_is_running`, `BASE.GUARD.VS:63/214`).
- Flags you `EnvWriteInt` must be consumed and cleared, or the AI re-requests
  forever.
- AI runs on every peer. No client-local branches, no extra/conditional
  `rand()` draws, no time-seeded randomness. AI state is not covered by the
  desync hash (`SDK\docs\net\desync-hash-coverage.md:21-26`), so divergence is
  silent.

## Method

1. Copy the nearest stock `.VS`; keep its loops, guards, `Sleep` cadence and
   `ailog` lines. Change as little as possible.
2. Fix the entry comment to match the real arguments.
3. Add a log line on entry and on the branch you care about
   (`ailog("<blue>…", nPlayer)` or `.log("<Strat>…")`).
4. Put the file where the caller expects it. If you need a new caller, add the
   `AIRunScript`/`CallAIHelper` call in the owning script and, for a helper, a
   state branch in `army.strategy.vs`.
5. If it is a per-profile change, prefer the profile override over editing the
   global script.
6. Test in `TestGame` (see below). Verify the log line appears once and the
   behaviour repeats at the intended cadence.

## Acceptance checklist

- [ ] Entry log appears exactly once per intended owner, not per tick.
- [ ] Script exits cleanly on `!.IsEmpty` / `!oBase.IsAlive()`; micromanager
      and flags are balanced.
- [ ] No unregistered function or constant name; no missing `.BL`.
- [ ] 10+ minute skirmish: no entry in `TestGame\Logs\` crash dumps, no stall
      (buildlists keep changing; `PrintBuildlists` non-empty).
- [ ] Debug panel (`AIDEBUG_BEHAVIOUR.VS`, `/ShowDebugInfo` = `"on"`) shows the
      expected strategy/micro/helper lines.
- [ ] No `Sleep(0)`, no object used after a sleep without re-check.
- [ ] If MP-relevant: every peer has the same data; no client-local input.

## Do not

- Do not rename `opening_script.vs`, `army.strategy.vs` or `base.*`.
- Do not add a new `AIAction*` id (engine constant), a new `AIPriority*`
  (engine constant), or a new script function.
- Do not rewrite the stock state machine or micromanager wholesale.
- Do not "fix" stock oddities that the engine depends on (the per-file race
  constants differ on purpose: darkling=0 in `BASE.RESOURCES.VS:30-32` but
  forester=0 in `BASE.DEVELOP.VS:15-17`).
- Do not tune `AttackTargetMinDiff`, `SafeHealth`, `EndangeredHealth`,
  `ExpandMaxDist`, `MaxNumberMines`, `QueenBlindPerc`, `TowersBuildTime`,
  `HeroDamagePerTick` or `AIArmyAppraoch` expecting a script effect — no `.vs`
  reads them.
- Do not claim success without the live test above.

## Report back

1. Files changed (full paths) and the one-line reason for each.
2. Behaviour implemented and where it is visible (log tag, cadence).
3. VERIFIED vs INFERRED for every non-obvious claim, with `file:line` or
   `RK.exe` VA.
4. Test evidence: match length, log excerpt, crash-log check.
5. Gaps / what you did not test.
