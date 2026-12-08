# Stock Patterns and Examples

Annotated extracts from the shipped `DATA\AI\*.VS`. Line numbers are from the
files in `TestGame`. Each pattern says what to copy and what to change.

## 1. `opening_script.vs` — the AI entry point

Runs once per AI player (see `03_ai_api_and_constants.md` §1), loops every base
and starts the three long-lived base scripts:

```vs
for (i=0; i < GetGaikaCount(GaikaTypeBase, nPlayer); i+=1) {
	gaika = GetGaika(GaikaTypeBase, nPlayer, i);
	oBase = gaika.GetCentralObj();

	AIRunScript("base.resources.vs", oBase);
	AIRunScript("base.glory.vs", oBase);
	AIRunScript("base.guard.vs", oBase);

	Sleep(AIGetConst(nPlayer, "OpenScriptDelay"));
```
`OPENING_SCRIPT.VS:20-28`

- `OpenScriptDelay` (10 ms General, 180 s Easy) is slept **after** starting the
  base scripts and **before** the colony search, so on Easy the opening push
  happens minutes later.
- The colony search is per race: Human 31-75, Darkling 76-128, Forester
  129-182. Each branch picks a buildlist from the *target colony's* class,
  starts it with `AIPriorityBlockingArmy` and waits (`:72-74`).
- Human re-reads `oColony` per try and rejects Dragons/Shades; the others
  `break` on the first valid gaika and rely on the later `oColony.IsValid` test
  (`:47`, `:88`, `:142`).
- Last line per base: `AIRunScript("base.develop.vs", oBase);` (`:183`) — the
  developer script owns the townhall queue from then on.

Copy when you need a one-shot per-base bootstrap. Do not put a permanent loop
here.

## 2. `base.resources.vs` — economy loop

One script per base, one iteration every 3.4 s:

```vs
while (oBase.IsAlive()) {
	Sleep(3400);
	if(base_gaika.GetNearEnemiesCount(nPlayer, 1, 50) == 0)
	{
		if(nGoldDepositsCount > 0) 
		{
			if(GetTime() - script_start_time <  second_gold_mine_time)
				AIStartBuildlist(aGoldMineBuildLists[0], oBase, AIPriorityGold);
			else
				if(nGoldDepositsCount > 1)
					AIStartBuildlist(aGoldMineBuildLists[nGoldDepositsCount-1], oBase, AIPrioritySecondResources);
```
`BASE.RESOURCES.VS:261-274`

- The whole economy block sits behind **no enemies within 50 of the base**
  (`:264`); the `else` at `:512` only logs. Decide which side of that gate new
  work belongs on.
- Consts that cannot change are read once before the loop (`:42`, `:260`);
  values a difficulty switch can alter are re-read inside (`:290`, `:293`).
- `StrArray` tables at `:36-146` map race+base class to `.bl` names (never
  paths) — the idiomatic lookup.
- Deposit filtering (`:172-255`) is the "is it reachable" pattern: `GetPathLen`
  −1 and `> 800`/`> 1200` rejects, gaika ownership at `:194`.
- Worker management (`:299-359`) computes `nMustHave` from building counts ×
  `GetConst`, caps at 15, starts the matching `nworkers.bl`, then re-tasks idle
  workers with `ExecCmd("gather_gold"|"gather_gems", obj, true)`.
- Long-lived spawns are idempotent through an object flag:
  `if (o.ai_guard_is_running == 0) { AIRunScript("base.guard.vs", o); ... }`
  (`:368-370`); the guard sets it to 1 on entry and 0 on exit
  (`BASE.GUARD.VS:63,214`).
- Race skill scripts are started by name concatenation
  `AIRunScript(strIndepRaces[r] + ".skills.vs", o);` (`:373-376`), gated by
  `GetDifficulty > 0` (`:371`) — i.e. not on Easy.
- Expansion (`:383-510`) is a state machine: pick gaika → move a worker → wait
  for the tradepost → start `base.resources.vs` + `base.guard.vs` on it, and
  re-checks `oWorkerSendToExpand.IsAlive` after every sleep.

## 3. `base.develop.vs` — production and build order

- `StrArray build_lists` entries carry `level:` and `priority:` metadata
  (`:38-160`); `ChooseBuildlist(nPlayer, build_lists, base_level, suggest)`
  (`:347`) picks one. `history[]` keeps the last `MaxHistorySize` choices
  (`:335-367`).
- Upgrade is support-driven:
  `if(GetResLimit(nPlayer, ResSupport) - GetRes(nPlayer, ResSupport) > support_limit || GetRes(nPlayer, ResSupport) < 3)`
  (`:319-333`), with `support_limit = AIGetConst(nPlayer, "Level"+(base_level+1)+"Support")`
  (`:163`, `:326`). A missing key silently becomes 0.
- Requests from the army take precedence and are cleared on consumption
  (`:185-266`).
- The wait loop is the canonical "buildlist running" pattern:
  ```vs
  AIStartBuildlist(build_list, oBase, priority);
  while(AIIsBuildlistRunning(build_list, oBase))
  {
  	Sleep(5000);
  	...
  	if(EnvReadInt(nPlayer, "StrategyRequestRangers") > 0)
  		break;
  ```
  `BASE.DEVELOP.VS:368-397`. The breaks let a high-priority request interrupt a
  long list; without them the AI blocks for minutes.
- `Sleep(AIGetConst(nPlayer, "DevelopDelay"))` at the loop head (`:167`) is the
  main difficulty knob: 10 ms General/Hard, 240 s Easy.

## 4. `army.strategy.vs` — army state machine

Entry is `//void, Army this` (`:1`): the engine starts it for an army
(`../../script_tree_map.md:12`), with the army as `This`, not `AIRunScript`.

- Reads all constants before the loop (`:29-35`) and seeds a slow-drifting
  random bias (`:39-40`, refreshed every 10 s at `:113-116`).
- Retreat thresholds are scaled per health band:
  `retreat_diff_vs_player = ai_value * AIGetConst(.player, "RetreatDiffvsPlayer") * diff_factor_perc / 100;`
  (`:85-87`, bands `:63-83`). This is how difficulty changes aggression — tune
  the constants, not the script.
- Two-phase loop: a *rotator* (`:581-606`) moves `next_action` →
  `current_action`, stops the micromanager, resets per-unit micro state and
  calls `aih_prep_move.vs`; the *executor* (`:610-696`) dispatches one helper
  per action and marks `AIActionJustFinished` when it returns true:
  ```vs
  if(.current_action == AIActionFight)
  {
  	if(.CallAIHelper("aih_fight.vs", sleep_time))
  		.SetCurrentAction(AIActionJustFinished);
  } else
  ```
  `:610-613`. The trailing `sleep_time` is `StrategyResponseTime`.
- A helper that must stay interruptible checks `next_action`
  (`aih_attack_all.vs:34`); one that must finish does not (`aih_fight.vs:15-19`).

## 5. `army.micromanager.vs` — per-unit control

- Started/stopped by helpers, not the strategy script (`AIH_FIGHT.VS:8,62`);
  exits on `!.IsEmpty` (`:89`) or an empty army (`:94-98`).
- One-time modal setup at `:43-85` (`AISetMode(u, u.mb_*)`), then a fixed
  cadence `Sleep(sleep_time)` at the end of every pass (`:487`).
- Danger accounting per enemy: `u.ai_danger += enemy.ai_value`,
  `u.reserved_int4 += enemy_value` (`:114-129`), reset every pass (`:477-479`).
- Draw-back uses the health trend, not absolute health:
  `health_diff = (u.ai_last_tick_health-u.health)*1000/old_unit_hp_reset_period;`
  (`:166`) versus `u.health/u.ai_melee_escape_time` (`:180`).
- Class behaviour is keyed on engine ints, not strings: `u.ai_monk`,
  `u.ai_shaman`, `u.ai_splash_attack`, `u.ai_soul_collector`,
  `u.ai_spirit_healer` (`:336,364,379,423,433`).
- Mass commands go through the engine at the end:
  `concentrate_target = AIObjListAttackEx(units_to_command, enemies);` (`:482`).

## 6. `aih_*.vs` — helper contract

A helper is a normal script started by `Army::CallAIHelper(<file>, …)`; `This`
is the army and `nPlayer` comes from it. Smallest complete example,
`AIH_MICRO.VS:1-12`:

```vs
// void, Army this, str target_area

.log("<Helper>helper started");
.StartMicromanager;
.EnableHeroSpecials(true);
while (!.IsEmpty && .next_action == AIActionNone) {

	Sleep(1000);
}
.EnableHeroSpecials(false);
.StopMicromanager;
.log("<Helper><red>helper off");
```

| Rule | Example |
|---|---|
| Entry comment is the contract: `//void, Army this, Gaika gaika` | AIH_ATTACK_ALL.VS:1, AIH_RETREAT.VS:1 |
| Return early when the strategy changes its mind | AIH_ATTACK_ALL.VS:34-37, AIH_HEAL.VS:43-44, AIH_JOIN.VS:13-16 |
| `return;` ends the script from anywhere | AIH_RETREAT.VS:21 |
| Micromanager on at start, off before every exit | AIH_FIGHT.VS:8,62; AIH_DEFEND.VS:30,86 |
| Tag logs `<Helper>`/`<Micro>` for `GetAILog` | AIH_ATTACK_ALL.VS:40, AIDEBUG_BEHAVIOUR.VS:44 |
| Evacuate dying units into a *new* army | AIH_FIGHT.VS:33-49 |
| Never loop without `Sleep` | every helper |

Helpers that take a gaika validate it (`AIH_RETREAT.VS:7-13`); helpers with a
mutable target re-read it every iteration (`AIH_ATTACK_ALL.VS:19-38`).

## 7. Hero and race-skill scripts

`hero.<class>.vs` is a forever loop driven by `HeroResponseTime`:

```vs
Sleep(AIGetConst(nPlayer, "HeroResponseTime"));
if(!.IsValid)
	return;
if(.IsGhost)
{
	if(.ressurection_began == -1)
	{
		Sleep(3000);
		while(!WaitForResources(nPlayer, AIPriorityHeal, 300, 0, 5000));
		.ExecCmd("Ressurect_Hero", true);
```
`HERO.WQUEEN.VS:18-27`

- Guard clauses first: invalid hero, ghost, `ai_specials_enabled`, command
  state, `ai_micro_action <= 0` (`:10-34`) — the hero only acts when the
  micromanager is not driving it.
- Ability use is `IsSkillReady(<name>)` plus a class/health filter on the enemy
  list (`:48-119`); each cast is followed by
  `Sleep(AIGetConst(nPlayer, "HeroSleepAftetSkillUse"))`.
- `Unit::AIBestTarget` takes three class strings and OR-ed
  `AIBestTargetPrefer*` flags (`:85-88`).
- Item pickup is engine-side; the army gives the hero 6 s after combat
  (`AIH_FIGHT.VS:54-58`).

Race/colony skills (`dragons|elves|shades|nomads|trolls.skills.vs`) start from
`BASE.RESOURCES.VS:373-377` on non-Easy. They pick the first developed skill,
execute by index, and fall back to developing one:

```vs
for ( i = 0; i < 3; i += 1 ) {
	if ( .IsSkillDeveloped(strSkills[i]) ) {
		strDev = strSkills[i];
		break;
	}
}
...
} else if ( !bChosen ) {	// no skill developed, develop one now
	j = rand(2);
	for ( i = 0; i < 3; i += 1 ) {
		strDev = "Develop_" + strSkills[(i + j) % 3];
		if ( .GetCmdEnable(strDev) ) {
```
`DRAGONS.SKILLS.VS:23-28`, `:67-73`

Targeted skills read env coordinates written by the army side (`:34-36`,
`:54-55`) and write `-1` back after use (`:59-60`).

## 8. How difficulty constants alter these patterns

| Constant | Where it bites | Effect |
|---|---|---|
| `OpenScriptDelay` | OPENING_SCRIPT.VS:28 | 180 s Easy vs 10 ms Hard before colony search |
| `DevelopDelay` | BASE.DEVELOP.VS:167 | Easy re-evaluates production every 4 min |
| `MicroResponseTime` | ARMY.MICROMANAGER.VS:35,487 | Easy micro reacts every 10 s |
| `StrategyResponseTime` | ARMY.STRATEGY.VS:29 + helper poll | Easy still re-evaluates strategy every 1 s |
| `HeroSleepAftetSkillUse` | HERO.*.VS | Easy hero casts at most every 10 s |
| `SecondGoldMineTime` | BASE.RESOURCES.VS:42 | Easy waits 1000 s for the 2nd mine |
| `ExpandFirstTime` | BASE.RESOURCES.VS:260 | Easy expands at 1500 s |
| `LevelNSupport` | BASE.DEVELOP.VS:163,321 | Easy upgrades on 30/40/50/60/70 support surplus |
| `RedZoneHealth` | AIH_DEFEND.VS:51 | Easy 20 hp → almost nothing is evacuated |
| `RetreatFactorOn*` + `RetreatDiff*` | ARMY.STRATEGY.VS:63-87 | Easy is far more conservative |

The pattern is consistent: read a const, sleep or threshold on it. A new
difficulty is a new `AiBase.ini` section (see `../../ai-difficulty.md`), not a
new `.vs`.

## 9. Anti-patterns

| Anti-pattern | Why it hurts | Fix |
|---|---|---|
| `Sleep(0)` / no sleep in a loop | never yields; stock min is 50 ms | ARMY.MICROMANAGER.VS:88; use ≥500 ms for AI cadence |
| Using an object after `Sleep` without re-checking | units die, buildings are captured | `if(!oWorkerSendToExpand.IsAlive)`, BASE.RESOURCES.VS:437 |
| Long-lived script with no guard | `AIRunScript` has no "already running" test; every call adds a thread | `ai_guard_is_running`, BASE.RESOURCES.VS:368 |
| Hard-coded costs in `WaitForResources` | a cost change silently breaks the wait | AIH_FORESTER_CAST_ALLSEEINGEYE.VS:84 reserves 100 gold |
| Time-seeded or extra `rand()` draws | AI runs in the lockstep sim; different draw counts diverge the match | `../../net/determinism.md:125-132`; AI state is not hashed, so divergence is silent (`../../net/desync-hash-coverage.md:21-26`) |
| Client-local input in AI decisions | absent on other peers → desync | no stock AI script reads selection/camera |
| Reusing race numbering across files | `base.resources.vs` is darkling=0/human=1/forester=2 (`:30-32`), `base.develop.vs` is forester=0/human=1/darkling=2 (`:15-17`) | declare per file |
| Treating `GetDifficulty` as the AI slot difficulty | it is `world+0x208`, global | use `AIGetConst(nPlayer, key)` |
