# AI API, Constants and Buildlists

The AI-specific scripting surface: how AI scripts start, the `AI*` functions,
`AIPriority*` buildlist priorities, `AIBASE.INI`, and the env vars the stock
scripts use.

Citations are `RK.exe` VAs (IDA database `ReverseEngineering\ida\recover\RK.exe.i64`,
decompiled copies in `Decompilation\work\decomp\functions.sqlite`) and
`TestGame\DATA\...` line numbers. `VERIFIED` = read from registration/handler
code or used exactly like that in a stock script; `INFERRED` = naming/pattern
matching.

## 1. How AI scripts start

| Mechanism | Caller | Receives |
|---|---|---|
| Engine spawn, once per AI player | `sub_426D20` → `sub_425820` | `nPlayer` + `oDummy`; runs `opening_script.vs` |
| `AIRunScript(str, obj)` | another script | `This = obj`; `nPlayer` derived from `obj.player` (INFERRED from entry comments) |
| `Army::CallAIHelper(str, …)` | `army.strategy.vs` | `This = the Army`, extra args |
| Profile override | `sub_4259A0` resolver: `data/ai/profiles/<profile>/<name>` first, then `data/ai/<name>` | same file name wins |

- `sub_426D20` allocates the AI object (`0x1F8` bytes via `sub_424160`), stores
  it at `player_block+1216+172`, and its last call is `sub_425820`, which calls
  `sub_425D10(0, 0, this, "opening_script.vs")` and then iterates objects
  (`sub_4255D0`). So `opening_script.vs` is **per AI player**, and its own loop
  covers every base. VERIFIED (`0x426D20`, `0x425820`).
- `AIRunScript` (`0x427A10`) resolves `obj->player` → that player's AI →
  `sub_4259A0` → queue with a 400 ms delay (`sub_620190(..., 400, ...)`;
  `../../game-notes.md:19`). The AI need not be running yet, but the player
  always comes from the object. `sub_4259A0` tries
  `"data/ai/profiles/" + AI->profile(+0x158) + "/" + name` (upper-cased, VFS
  test) and falls back to `"data/ai/" + name`, so a profile copy of **any** AI
  script shadows the global one for that AI only, and path case is irrelevant.
  VERIFIED.
- `opening_script.vs` is spawned at 400 ms; `OpenScriptDelay` is slept
  *inside* the script before the first colony look (OPENING_SCRIPT.VS:28).

## 2. Difficulty / profile plumbing

```
AIGetConst(nPlayer, key)            handler 0x4276B0
  player 1..16  ->  player_block+1216+172  = CVXPlayerAI*
  CVXPlayerAI*  ->  sub_424810(key, AI*)
                      AI+0x174 = difficulty 0|1|2   (names Easy|Normal|Hard)
                      AI+0x150 = profile config     (data/ai/profiles/<name>/AiBase.ini)
                      dword_8F35E4 = global AIBASE  (data/ai/AIBASE.ini)
```

- `AIGetConst` returns `0` for an out-of-range player or a null AI pointer.
  VERIFIED (`0x4276B0`).
- Lookup cascade, first hit wins: profile `[Easy|Normal|Hard]` → profile
  `[General]` → global `[Easy|Normal|Hard]` → global `[General]`. VERIFIED
  (`../../ai-difficulty.md:85-104`).
- Adding a 4th difficulty is an engine patch; the VM itself has no
  difficulty-3 name. `Tools\RK_VeryHardAI` detours `sub_424810`, returns its
  built-in Very Hard table, and reads stock Hard/General values from the
  shipped AIBASE file for other keys. See `../../ai-difficulty.md:128-171`
  and the mod report.
- `AI+0x174` is **per AI player**; use `AIGetConst(nPlayer, …)` rather than
  reading difficulty from a script. There is no script getter for it.
- `GetDifficulty()` (`0x4BEE20`, 0 args) is a different value: it returns
  `world+0x208` and is set by the script function `SetDifficulty`
  (`0x4BEDF0`, clamped to 2 in stock, patched to 3 by RK_VeryHardAI). Stock AI
  uses it only as `GetDifficulty > 0` to switch on race skill scripts
  (BASE.RESOURCES.VS:371). Do not confuse the two. INFERRED mapping,
  VERIFIED address/behaviour.
- Profile directory name is the AI player name (`GENERAL`), not the localized
  `Default` label (`../../ai-difficulty.md:79-81`).

## 3. Global AI functions (registration-verified)

From the AI namespace registrar `sub_428510` (`0x428510`), combat/hero
registrar `sub_4223A0`, and army registrar `sub_42E4A0`. Return ids are the
VM type ids passed to `RegisterScriptFunction`: `0` void, `1` int, `6` point,
`7` bool, `11` string, `20` object handle, `23` ObjList, `48` Army, `49` Gaika.

| Function | Ret | Args | Notes |
|---|---|---|---|
| `AIStart` | void | 3 | `(player, profile, difficulty)`; creates an AI at runtime (no stock caller) |
| `AIStop` | void | 1 | `(player)`; tears the AI down (no stock caller) |
| `AIStarted` | bool | 1 | `(player)`; used in AIDEBUG_BEHAVIOUR.VS:32 |
| `AIGetConst` | int | 2 | `(player, key)`; see §2 |
| `AIGetRand` | int | 3 | `(player, keyA, keyB)` → lookup both consts, return the larger if `A>=B`, else one random int between them. VERIFIED `0x4277E0`; no stock caller |
| `WaitForResources` | bool | 5 | `(player, priority, gold, gems, timeout_ms)`; poll with `while(!WaitForResources(...))` |
| `AIIsBuildlistRunning` | bool | 2 | `(buildlist, base)` |
| `AIStartBuildlist` | bool | 3 / 4 | `(buildlist, base, priority[, builder])` |
| `AIRunScript` | void | 2 | `(script, obj)`; see §1 |
| `AIStopScript` | void | 2 | `(script, obj)`; no stock caller |
| `ailog` | void | 2 | `(msg, player)`; markup tags allowed |
| `GetAILog` | string | 2 | `(filter, player)`; stock call uses `""` (AIDEBUG_BEHAVIOUR.VS:61) |
| `aipoint` | void | 2 | `(colour, point)`; debug marker |
| `ChooseBuildlist` | string | 4 | `(player, StrArray, base_level, suggest)`; see §5 |
| `PrintBuildlists` | string | 1 | `(obj)` debug dump |
| `HeroesDevelopment` | string | 4 | `("", player, hero, level)`; picks the next hero skill |
| `AIHeroes` | ObjList | 2 | `(player, bool)`; roster |
| `AIHeroesSkillsCost` | int | 2 | `(player, bool)`; glory value of hero skills |
| `AIIsEndangered` | bool | 2 / 3 | `(unit, coef)` or `(unit, point, coef)` |
| `AIGetRetreatPoint` | point | 3 | `(unit, ObjList, fallback_point)` |
| `AIGetPlayerUnitCount` | int | 2 | `(ObjList, value_threshold)` |
| `AIObjListAttack` | void | 2 | `(units, enemies)` |
| `AIObjListAttackEx` | obj | 2 | `(units, enemies)` → concentrate target |
| `AIGetFrontPoints` | ObjList | 1 | `(player)` |
| `AIGetBestSplashTarget` | obj | 2 | `(unit, radius)` |
| `AIGetBestSplashTargetFriend` | obj | 4 | `(unit, friendly_list, enemies, radius)` |
| `AIGetBestSplashTargetRR` | obj | 3 | `(enemies, radius)` |
| `AISoulBurnTarget` | obj | 4 | `(units, …)` |
| `AIGetMassHealTarget` | obj | 3 | `(ObjList, sight, health_threshold)` |
| `AIGetHealTarget` | obj | 2 | `(unit, ObjList)` |
| `AISetMode` | void | 2 | `(unit, unit.mb_*)` — switches the unit's modal button |
| `Army::AIValue` / `ObjList::AIValue` | int | 1 | army strength |
| `Obj::ai_value` | int | 1 | per-unit strength |
| `Hero::AIManageItems` | void | 1 | `(hero)` |
| `Unit::AIBestTarget` | obj | 5 | `(classes, classes2, classes3, flags)` + `this` |
| `Unit::AISetNoAIFlag` | void | 1 | detach a unit from AI control before re-tasking it |

Object-method form (same handlers, `this` implied): `Army::Diff(gaika, bool)` /
`Diff(bool)` → int, `HealthPerc` → int, `GetUnits` / `GetEnemyUnits` /
`GetEnemies` / `GetBestHero` → list/hero, `IsEmpty` / `IsValid` / `IsClosed` →
bool, `current_action` / `next_action` → int, `SetCurrentAction` /
`SetNextAction` / `MoveTo` / `StartMicromanager` / `StopMicromanager` /
`EnableHeroSpecials(bool)` → void, `CallAIHelper` → bool, `log` / `logu` /
`GetLog`.

`CallAIHelper(name, …)` runs `name` with the army as `This`; it returns `true`
when that helper script has ended, which is how `army.strategy.vs` advances its
state (`ARMY.STRATEGY.VS:610-696`). The last integer argument matches
`sleep_time` in every stock call — treat it as the polling interval.
INFERRED (arg meaning); registration is 3/4 args, bool return (`0x42E4A0`).

## 4. `AIPriority*` constants

Buildlist priorities are VM constants registered with the AI module
(`sub_428510`, `0x4286B9-0x4287CC`). Numeric values are recovered in
`07_data_formats.md` §3.3 (`AIPriorityHeroDevelop=200`, `Heal=190`,
`BlockingArmy=170`, `Gold=160`, `Army/Defence=110`, `Upgrade=90`, etc.); use
the symbolic names in scripts. "Higher wins" is inferred, not measured.

| Constant | Seen in |
|---|---|
| `AIPriorityGold` | BASE.RESOURCES.VS:271 |
| `AIPriorityGems` | BASE.RESOURCES.VS:292 |
| `AIPriorityWorker` | BASE.RESOURCES.VS:319 |
| `AIPrioritySecondResources` | BASE.RESOURCES.VS:274,283,294,460 |
| `AIPriorityBlockingArmy` | OPENING_SCRIPT.VS:72,116,170; AIH_FORESTER_CAST_ALLSEEINGEYE.VS:84 |
| `AIPriorityDefence` | BASE.GUARD.VS:108-196 |
| `AIPriorityArmy` | BASE.DEVELOP.VS:177,181,184 |
| `AIPriorityArmyForced` | BASE.DEVELOP.VS:189,252,266,287,304,316,331 |
| `AIPriorityArmyReinforcement` | BASE.DEVELOP.VS:243 |
| `AIPriorityArmyHumanHeal` | BASE.DEVELOP.VS:259 |
| `AIPriorityHouseBuild` | BASE.DEVELOP.VS:376; BASE.GLORY.VS:172,205,227,239 |
| `AIPriorityHeroDevelop` | BASE.GLORY.VS:178,210 |
| `AIPriorityColonySpecial` | TROLLS.SKILLS.VS:34, SHADES.SKILLS.VS:31, ELVES.SKILLS.VS:29 |
| `AIPriorityHeal` | AIH_HEAL.VS:243; `WaitForResources` in hero scripts |

`priority` decides who gets gold when several buildlists wait; it is passed to
`AIStartBuildlist` and `WaitForResources`. VERIFIED that both consume it;
relative ordering is not documented in the binary and must be measured.

## 5. Buildlists

- File location: `DATA\AI\BUILD LISTS\<race>.<purpose>.BL`
  (shipped folder spells them upper case; scripts spell them lower case, e.g.
  `"human.train.open.bl"` at OPENING_SCRIPT.VS:50). A loose-file override
  should keep the exact spelling of the stock file you replace; case handling
  by the pack/VFS was not measured.
- Format: one command id per line, executed in order:
  `HUMAN.START.1GOLD_MINE.BL` is the single line `construct_human_gold_mine`;
  `HUMAN.TRAIN.LEV.1.PIKEMAN.BL` is `construct_human_barracks` + 4×
  `train_Pikeman`.
- Selection in `base.develop.vs`: the script builds a `StrArray` where each
  entry is `"<buildlist>, level:N, priority:M"` (BASE.DEVELOP.VS:38-160) and
  calls `ChooseBuildlist(nPlayer, build_lists, base_level, suggest)`
  (BASE.DEVELOP.VS:347). The engine parser splits the name at the first comma,
  then reads `level:` and `priority:` (`sub_421770`, `0x421770`). VERIFIED.
- `AIIsBuildlistRunning(name, base)` is the completion gate; stock loops
  `Sleep(3000..5000)` while it is true (OPENING_SCRIPT.VS:73, BASE.DEVELOP.VS:370).
- `AIStartBuildlist(name, base, priority[, builder])` binds an optional builder
  unit (used for towers, BASE.GUARD.VS:187-196).

## 6. `AIBASE.INI`

`DATA\AI\AIBASE.INI`, CRLF, read at match start by `sub_426680`. Keys are
looked up through `AIGetConst`; values are milliseconds unless noted. `—` means
the section has no key, so the cascade falls through (`0` if nothing has it).

### 6.1 Timing / cadence

| Key | General | Easy | Normal | Hard |
|---|---|---|---|---|
| `StrategyResponseTime` | 1000 | — | — | — |
| `MicroResponseTime` | 450 | 10000 | 2000 | 450 |
| `GloryResponseTime` | 10025 | — | — | — |
| `HeroResponseTime` | 1000 | — | — | — |
| `HeroSleepAftetSkillUse` | 2000 | 10000 | 6000 | 2000 |
| `DevelopDelay` | 10 | 240000 | — | — |
| `OpenScriptDelay` | 10 | 180000 | 20000 | — |
| `AgressiveActionDelay` | 0 | 90000 | 30000 | — |
| `TimeoutModeAdjust` | 5000 | — | — | — |
| `ModesUpdatePeriodFixed` / `Random` | 7000 / 7000 | — | — | — |
| `OldUnitHPResetPeriod` | — | 10000 | 2000 | 1350 |

`HeroSleepAftetSkillUse` is spelled with the typo in the shipped file; copy it
exactly. `HeroResponseTime` appears twice in `[General]` (lines 7 and 33) with
the same value.

### 6.2 Economy / expansion

| Key | General | Easy | Normal | Hard |
|---|---|---|---|---|
| `SecondGoldMineTime` | 240000 | 1000000 | 240000 | 180000 |
| `SecondMagicWellTime` | 700000 | 1000000 | 700000 | 600000 |
| `ExpandFirstTime` | 1000000 | 1500000 | 1000000 | 900000 |
| `ExpandSendNextWorkerAfter` | 420000 | — | — | — |
| `DontRebuildWellAfterSoMuchGems` | 30 (gems) | — | — | — |
| `MaxWorkerBuildTime` | 17000 | — | — | — |
| `RevealerTime` | 270000 | 270000 | 270000 | 270000 |
| `ExpandMaxDist` / `MaxNumberMines` | 6 / 4 | — | — | — |

### 6.3 Combat / retreat

| Key | General | Easy | Normal | Hard |
|---|---|---|---|---|
| `RetreatFactorOn65PercHealth` | 150 | — | — | — |
| `RetreatFactorOn45PercHealth` | 100 | — | — | — |
| `RetreatFactorOn30PercHealth` | 70 | — | — | — |
| `RetreatDiffvsPlayer` | -80 | -100 | — | — |
| `RetreatDiffvsColony` | -50 | — | — | — |
| `RetreatDiffonDefend` | -95 | -120 | — | — |
| `AttackTargetMinDiff` | -55 | -100 | — | — |
| `AttackTargetPlayerMinDiff` | 0 | — | — | — |
| `ForceDefendDiff` | 20 | — | — | — |
| `MinBattleDuration` | 25000 | — | — | — |
| `StopRetreatAfterTime` | 10000 | — | — | — |
| `RetreatDistToBase` | 300 | — | — | — |
| `SafeHealth` / `EndangeredHealth` / `RedZoneHealth` | 200 / 140 / 100 | — / — / 20 | — | — |
| `AISmallArmyAppraoch` | 1100 | — | — | — |
| `AISmallArmyRetreatPoint` | 1900 | — | — | — |
| `AwayFromCentralObjDist` | 400 | — | — | — |

The Easy `RedZoneHealth = 20` is commented "screw up the retreating of units"
in the file — it is a deliberate handicap.

### 6.4 Support / buildings / heroes

| Key | General | Easy | Normal | Hard |
|---|---|---|---|---|
| `Level1Support` … `Level5Support` | 20,20,30,30,30 | 30,40,50,60,70 | 20,20,30,30,30 | 20,20,30,30,30 |
| `MaxHistorySize` | 5 | — | — | — |
| `OneTowerTime`…`FiveTowersTime` | 300k…1500k | — | — | — |
| `OneIndTowerTime`…`FourIndTowersTime` | 500k…1800k | — | — | — |
| `BuilderSendInterval` | 240000 | — | — | — |
| `StrategyRequestsRepostTime` | 90000 | — | — | — |
| `HeroesAndSkillGlorySpendPerc` | 65 | — | — | — |
| `HeroesGlorySpendOnOpen` | 3 | — | — | — |
| `NewHeroesGlorySpentPerc` | 20 | — | — | — |

Keys present in `[General]` but with **no `.vs` reader** (engine-side or dead;
grep over `DATA\AI` + `DATA\SUBAI` finds only AIBASE.INI): `TowersBuildTime`,
`HeroDamagePerTick`, `AIArmyAppraoch`, `AttackTargetMinDiff`, `SafeHealth`,
`EndangeredHealth`, `ExpandMaxDist`, `MaxNumberMines`, `QueenBlindPerc`.
Don't tune them expecting a script-visible effect without testing.

Where keys are consumed — readers by group: timing `ARMY.STRATEGY.VS:29-35`,
`ARMY.MICROMANAGER.VS:33-38`, `AIH_HEAL.VS:18`; economy
`BASE.RESOURCES.VS:42,260,290-293,409,425`; retreat/attack
`ARMY.STRATEGY.VS:65-87,526,587`, `AIH_RETREAT.VS:9,17`; towers
`BASE.GUARD.VS:68-69,107-120,186-196`; support `BASE.DEVELOP.VS:163,326`;
heroes/glory `BASE.GLORY.VS:92-95`; opening `OPENING_SCRIPT.VS:28`; skill
pacing `HERO.*.VS` (e.g. HERO.WQUEEN.VS:18,59).

## 7. Environment variables used by AI scripts

`EnvWriteInt(ctx, key, value)`, `EnvReadInt(ctx, key)`, and the `Obj`/`String`
variants. `ctx` is a player index **or an object**; a one-argument read is a
global key prefixed `/` (`/ShowDebugInfo` AIDEBUG_BEHAVIOUR.VS:14,
`/_CollectedSouls_<id>` ARMY.MICROMANAGER.VS:388).

| Key | Writer → Reader | Purpose |
|---|---|---|
| `ColonySpecialX/Y`, `...CannonX/Y`, `...AttackX/Y`, `...TeleportX/Y` | OPENING_SCRIPT.VS:12-17 (init −1) → `*.skills.vs` | colony special target points |
| `colony` | OPENING_SCRIPT.VS:89,143 → colony logic | nearest independent colony |
| `endangered`, `endangeredtime`, `endangeredvalue` | BASE.GUARD.VS:84-89; BASE.RESOURCES.VS:468-470 → ARMY.STRATEGY/BASE.GUARD | who is under attack |
| `lastcaptured`, `lastcapturedtime` | BASE.GUARD.VS:65-66 → BASE.GUARD.VS:126-128 | defend the newest capture first |
| `StrategyRequestReveal`, `...LastTime` | ARMY.STRATEGY.VS:564-567 → BASE.DEVELOP.VS:289 | ask for a reveal unit/spell |
| `StrategyRequestReinforce` | army → BASE.DEVELOP.VS:192 | ask for reinforcements |
| `StrategyRequestRangers`, `...Monks`, `...GoldGhost`, `StrategyDarkMageRequest` | army/resources → BASE.DEVELOP.VS:247-266 | race-specific production requests |
| `enemiessightedtime/x/y` | ARMY.STRATEGY.VS:189-191 → `:187,284-286` | last enemy contact |
| `worker_sent` | WORKER.SEND_TO_COLONY.VS:22 (scope = colony object) | builder bookkeeping |
| `Max_Soulwatchers` | shade logic → BASE.GLORY.VS:114 | glory accounting |
| `training_heroes`, `last_glory_increase`, `Houses_Built`, `Nomads_Bazar`, `Dragons_Portal` | `DATA\CMDS\TRAIN_HERO_ADDREMOVE.VS`, `DATA\SUBAI\*INIT*.VS` | hero/house/race state written outside `DATA\AI` |

The first argument of `Env*` is a **context**, not always a player: `WORKER.SEND_TO_COLONY.VS:22`
passes an `Obj`, giving an object-scoped store. `EnvReadString("/ShowDebugInfo")`
takes one argument and reads a global (AIDEBUG_BEHAVIOUR.VS:14).

Request flags are one-shot: the writer sets `1`, the developer script consumes
it and writes `0` (e.g. BASE.DEVELOP.VS:190-195). Any new request flag must be
both produced and cleared, or the AI will re-request forever.

## 8. Type-id caveat

`../../script_vm.md:20-30` lists `20 = ObjList`, `21 = Unit`, `22 = Building`.
The actual AI registrations disagree for 20/23: `Unit::AIBestTarget`,
`AIGetHealTarget`, `AIGetBestSplashTarget` are registered with `20` and are
assigned to single objects in scripts (`ARMY.MICROMANAGER.VS:352,369`), while
`AIHeroes`/`Army::GetUnits` use `23` and are used as lists
(`BASE.GLORY.VS:107`, `ARMY.MICROMANAGER.VS:93`). Trust the callsite, not the
old id table; the table is accurate only for 0/1/6/7/11.
