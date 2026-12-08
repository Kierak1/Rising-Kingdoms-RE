# VS Data Formats

The data files an AI script reads or is configured by: `AIBASE.INI`, the profile
`AiBase.ini`, `.BL` build lists, profile directories, map/player fields and the
`Env*` store. File citations are `TestGame\DATA\...`; engine citations are
`RK.exe` VAs (IDA `ReverseEngineering\ida\recover\RK.exe.i64`) or the existing
SDK notes named inline.

Tags: **[V]** verified from the file/engine code, **[I]** inferred from naming
or pattern. Values are milliseconds unless the key notes otherwise.

## 1. Where the data lives

| Path | Purpose | Loaded by |
|---|---|---|
| `DATA/AI/AIBASE.INI` | global AI constants, all difficulties | `sub_426680` at match start (`../../ai-difficulty.md:64-68`, `sub_426680` line 138) |
| `DATA/AI/PROFILES/<profile>/AiBase.ini` | per-profile constants and `[General] DisplayName` | `sub_424160` per AI (`../../ai-difficulty.md:69-77`) |
| `DATA/AI/PROFILES/<profile>/<script>.vs` | per-profile script override | `sub_4259A0` resolver (`0x4259A0`) |
| `DATA/AI/BUILD LISTS/*.BL` | command sequences for the build-list manager | `sub_426680` line 130; `.bl` filter `sub_43C0F0` (`0x43C0F0`, literal `.bl` at `0x7BA548`) |
| `DATA/COMMANDS/*.XML` | command ids used by `.BL` files and their script hooks | command system |
| `DATA/CLASSES/*.SC.XML` | object behaviours (`data/subai/...`) and `hero_ai_special_script` | class loader |
| `DATA/VXCONST.INI` | `[VictoryCondition]` names for `DATA/GAMESCRIPTS/*.vs` | game/map loader |

The engine also keeps a packed mirror of the `DATA/AI` tree in
`TestGame\Packs\data.pak`; this document describes the loose files.

## 2. `AIBASE.INI`

### 2.1 Format and lookup

- INI with `[General]`, `[Easy]`, `[Normal]`, `[Hard]` sections; `;` starts a
  comment; keys are `Name = integer`. **[V]** (`DATA/AI/AIBASE.INI:1-158`)
- The parser is CRLF-sensitive: the Very Hard mod note records that the profile
  config stays null for an LF-only file (`../../ai-difficulty.md:158-160`). **[V]**
- Values are read by `AIGetConst(nPlayer, "Key")` (`0x4276B0`). Percentages,
  distances, gold/gem counts and millisecond timers share the same integer
  namespace; the key name says which. **[V]**
- `AIGetConst` returns `0` for a missing key, an out-of-range player or a null
  AI pointer. A typo therefore reads as zero, not as an error
  (`03_ai_api_and_constants.md:51`, `../../ai-difficulty.md:85-109`). **[V]** for the
  lookup; the typo consequence is **[I]** but follows directly.
- `HeroResponseTime` appears twice in `[General]` (lines 7 and 33) with the same
  value. Keep the misspelled `HeroSleepAftetSkillUse` exactly. **[V]**

Cascade, first found wins (`../../ai-difficulty.md:99-104`; `sub_424810`,
`0x00424810`):

```text
profile [Easy|Normal|Hard]  ->  profile [General]
    -> global [Easy|Normal|Hard]  ->  global [General]  ->  0
```

`AI+0x174` holds the 0-based difficulty index (0 Easy, 1 Normal, 2 Hard); the
names array has exactly three entries, so index 3 reads past it and is the crash
behind the Very Hard patch (`../../ai-difficulty.md:85-118`). **[V]**

### 2.2 `[General]` keys

Timing / cadence:

| Key | Value | Meaning / reader |
|---|---:|---|
| `StrategyRequestsRepostTime` | 90000 | minimum interval before repeating an army SOS env request (`ARMY.STRATEGY.VS:33,153`; `AIH_HEAL.VS:128`) |
| `StopRetreatAfterTime` | 10000 | grace period after which `aih_retreat` stops retreating and returns (`AIH_RETREAT.VS:14-25`) |
| `BuilderSendInterval` | 240000 | minimum interval between builder dispatches to colonies (`BASE.GUARD.VS:69`) |
| `RetreatDistToBase` | 300 | distance under which the army counts as "close to base" (`ARMY.STRATEGY.VS:31,60`) and the retreat stop radius (`AIH_RETREAT.VS:9,13`) |
| `HeroResponseTime` | 1000 | hero AI loop sleep (`HERO.*.VS:18`; duplicated at lines 7/33) |
| `HeroSleepAftetSkillUse` | 2000 | sleep after a hero skill cast (hero scripts; typo in the key) |
| `StrategyResponseTime` | 1000 | army strategy tick (`ARMY.STRATEGY.VS:29`) |
| `TargetChooseRandomnessIncrease` | 250 | per-tick target-score randomisation (`ARMY.STRATEGY.VS:35`) |
| `MicroResponseTime` | 450 | micromanager tick (`ARMY.MICROMANAGER.VS:35`) |
| `GloryResponseTime` | 10025 | base.glory loop tick (`BASE.GLORY.VS:92`) |
| `HeroDamagePerTick` | 60 | hero damage cadence; engine-side, no `.vs` reader **[I]** |
| `TimeoutModeAdjust` | 5000 | micromanager mode timeout base (`ARMY.MICROMANAGER.VS:33`) |
| `ModesUpdatePeriodFixed` | 7000 | micromanager mode rotation, fixed part (`:36`) |
| `ModesUpdatePeriodRandom` | 7000 | micromanager mode rotation, random part (`:37`) |
| `DevelopDelay` | 10 | base.develop loop delay (`BASE.DEVELOP.VS:167`) |
| `OpenScriptDelay` | 10 | delay between bases in the opening (`OPENING_SCRIPT.VS:28`) |
| `AgressiveActionDelay` | 0 | cooldown before the next aggressive action (`ARMY.STRATEGY.VS:381,445`) |
| `MaxWorkerBuildTime` | 17000 | worker build timing; no `.vs` reader, engine-side **[I]** |
| `OldUnitHPResetPeriod` | — | only in the difficulty sections (Easy 10000, Normal 2000, Hard 1350); micromanager HP reset (`ARMY.MICROMANAGER.VS:38`) |

Economy / expansion:

| Key | Value | Meaning / reader |
|---|---:|---|
| `SecondGoldMineTime` | 240000 | delay before requesting a second gold mine (`BASE.RESOURCES.VS:42`) |
| `SecondMagicWellTime` | 700000 | delay before a second magic well (`BASE.RESOURCES.VS:293`) |
| `ExpandFirstTime` | 1000000 | earliest expansion time (`BASE.RESOURCES.VS:260`) |
| `ExpandSendNextWorkerAfter` | 420000 | delay before sending the next expansion worker (`:409,425`) |
| `DontRebuildWellAfterSoMuchGems` | 30 | skip gem-well rebuild when the gem stock is above this (`:289`) |
| `RevealerTime` | 270000 | earliest time to request/cast a revealer (`ARMY.STRATEGY.VS:560,648`; `BASE.DEVELOP.VS:289`) |
| `ExpandMaxDist` | 6 | max gaika distance for expansion; no `.vs` reader, engine-side **[I]** |
| `MaxNumberMines` | 4 | mine cap per base; no `.vs` reader, engine-side **[I]** |

Combat / retreat:

| Key | Value | Meaning / reader |
|---|---:|---|
| `AIArmyAppraoch` | 1000 | main-army approach distance; no `.vs` reader, engine-side **[I]** |
| `AISmallArmyAppraoch` | 1100 | small-army approach distance (`AIH_TAKE_COLONY_SMALL_ARMY.VS:25`; `AIH_ATTACK_ALL.VS:16`) |
| `AISmallArmyRetreatPoint` | 1900 | small-army retreat distance (`AIH_TAKE_COLONY_SMALL_ARMY.VS:37`; `AIH_ATTACK_ALL.VS:17`) |
| `AwayFromCentralObjDist` | 400 | stand-off from the central object (`AIH_TAKE_COLONY_SMALL_ARMY.VS:146`) |
| `RetreatFactorOn65PercHealth` | 150 | retreat-margin multiplier above 65% health (`ARMY.STRATEGY.VS:63-67`) |
| `RetreatFactorOn45PercHealth` | 100 | multiplier at 45-65% (`:69-72`) |
| `RetreatFactorOn30PercHealth` | 70 | multiplier at 30-45% (`:74-78`) |
| `RetreatDiffvsColony` | -50 | negative margin against colonies, multiplied by `ai_value` and the health factor (`:85-87`) |
| `RetreatDiffvsPlayer` | -80 | negative margin against players (`:85-87`) |
| `RetreatDiffonDefend` | -95 | negative margin when defending (`:85-87`) |
| `AttackTargetMinDiff` | -55 | minimum diff for a generic attack target; no `.vs` reader, engine-side **[I]** |
| `AttackTargetPlayerMinDiff` | 0 | minimum diff to choose a player target (`ARMY.STRATEGY.VS:526`) |
| `ForceDefendDiff` | 20 | diff that forces defend (`ARMY.STRATEGY.VS:34`) |
| `MinBattleDuration` | 25000 | minimum fight time before retreat is allowed (`ARMY.STRATEGY.VS:587`) |
| `SafeHealth` | 200 | safe army health; engine-side, no `.vs` reader **[I]** |
| `EndangeredHealth` | 140 | endangered army health; engine-side, no `.vs` reader **[I]** |
| `RedZoneHealth` | 100 | health under which units are pulled out (`AIH_DEFEND.VS:51`) |
| `QueenBlindPerc` | 20 | Queen of the Wolves retarget chance under Gaze of Fear; no `.vs` reader, engine-side **[I]** |

Base defence / buildings:

| Key | Value | Meaning / reader |
|---|---:|---|
| `OneTowerTime` | 300000 | after this time, start the 1-tower build list (`BASE.GUARD.VS:119-120`) |
| `TwoTowersTime` | 600000 | start the 2-tower list (`:116-117`) |
| `ThreeTowersTime` | 900000 | start the 3-tower list (`:113-114`) |
| `FourTowersTime` | 1200000 | start the 4-tower list (`:110-111`) |
| `FiveTowersTime` | 1500000 | start the 5-tower list (`:107-108`) |
| `OneIndTowerTime` | 500000 | start the 1-tower independent-colony list (`BASE.GUARD.VS:186-196`) |
| `TwoIndTowersTime` | 1000000 | 2-tower independent list |
| `ThreeIndTowersTime` | 1400000 | 3-tower independent list |
| `FourIndTowersTime` | 1800000 | 4-tower independent list |
| `TowersBuildTime` | 360000 | tower build timing; no `.vs` reader, engine-side **[I]** |

Support / heroes / build-list history:

| Key | Value | Meaning / reader |
|---|---:|---|
| `Level1Support` | 20 | support cap target at base level 1, read as `"Level"+(base_level+1)+"Support"` (`BASE.DEVELOP.VS:163,326`) |
| `Level2Support` | 20 | base level 2 |
| `Level3Support` | 30 | base level 3 |
| `Level4Support` | 30 | base level 4 |
| `Level5Support` | 30 | base level 5 |
| `MaxHistorySize` | 5 | build-list history length (`BASE.DEVELOP.VS:23`) |
| `HeroesAndSkillGlorySpendPerc` | 65 | share of glory for heroes/skills vs houses (`BASE.GLORY.VS:93,138`) |
| `HeroesGlorySpendOnOpen` | 3 | opening glory allowance subtracted from the hero budget (`BASE.GLORY.VS:94,135`) |
| `NewHeroesGlorySpentPerc` | 20 | share of the hero budget for new heroes vs skills (`:95,142`) |

### 2.3 Difficulty overrides

Only keys that differ are listed; every other key falls through to `[General]`.
Source: `DATA/AI/AIBASE.INI:96-158`. **[V]**

| Key | Easy | Normal | Hard | Effect |
|---|---:|---:|---:|---|
| `SecondGoldMineTime` | 1000000 | 240000 | 180000 | slower economy on Easy, faster on Hard |
| `SecondMagicWellTime` | 1000000 | 700000 | 600000 | same |
| `ExpandFirstTime` | 1500000 | 1000000 | 900000 | later expansion on Easy |
| `RevealerTime` | 270000 | 270000 | 270000 | same on all three |
| `HeroSleepAftetSkillUse` | 10000 | 6000 | 2000 | hero skill cadence |
| `MicroResponseTime` | 10000 | 2000 | 450 | unit reaction time |
| `OldUnitHPResetPeriod` | 10000 | 2000 | 1350 | micromanager HP reset period |
| `Level1Support` | 30 | 20 | 20 | Easy gets more support per level |
| `Level2Support` | 40 | 20 | 20 | |
| `Level3Support` | 50 | 30 | 30 | |
| `Level4Support` | 60 | 30 | 30 | |
| `Level5Support` | 70 | 30 | 30 | |
| `RetreatDiffvsPlayer` | -100 | — | — | Easy retreats sooner |
| `RetreatDiffonDefend` | -120 | — | — | Easy gives up defence sooner |
| `AttackTargetMinDiff` | -100 | — | — | Easy attacks weaker targets |
| `DevelopDelay` | 240000 | — | — | Easy techs slowly |
| `OpenScriptDelay` | 180000 | 20000 | — | Easy opens slowly |
| `AgressiveActionDelay` | 90000 | 30000 | — | Easy is passive |
| `RedZoneHealth` | 20 | — | — | deliberate Easy handicap, commented "screw up the retreating of units" (`:121`) |

`OldUnitHPResetPeriod` is absent from `[General]`; it exists only in the three
difficulty sections, so a missing section returns 0. **[V]**

### 2.4 `[Brutal]` (non-stock extension)

`[Brutal]` is not read by stock `RK.exe`; it is shipped by
`Tools\RK_VeryHardAI`. The mod hook mirrors these values in a built-in table
and reads stock `[Hard]`/`[General]` values directly from this file for other
keys. The full section is in `../../ai-difficulty.md:140-156`; keys:
`SecondGoldMineTime=120000`,
`SecondMagicWellTime=400000`, `ExpandFirstTime=600000`, `RevealerTime=270000`,
`HeroSleepAftetSkillUse=1000`, `MicroResponseTime=200`, `OldUnitHPResetPeriod=600`,
`Level1..5Support=20,20,30,30,30`. **[V]** for the mod, **[I]** for balance.

### 2.5 Adding or retuning a key

1. Add the key to `[General]` (global) or to the profile `AiBase.ini`
   `[General]`/difficulty section. Profile values shadow global values.
2. Read it with `AIGetConst(nPlayer, "ExactKey")`; a missing or mistyped key is
   `0`.
3. Keep the file CRLF. Test with a match, not by editing the INI in memory.
4. Do not expect a new key to affect engine-side behaviour unless a `.vs` reader
   exists (`03_ai_api_and_constants.md:256-260`).

## 3. `.BL` build lists

### 3.1 Format

- Location: `DATA/AI/BUILD LISTS/`. The manager is created with the literal
  `data/ai/Build lists/` path (`sub_426680` line 130, string `0x7B9584`). The
  folder only accepts `.bl` files (`sub_43C0F0` compares the extension with
  `.bl`, literal at `0x7BA548`). **[V]**
- 172 shipped `.BL` files, 957 non-empty lines, 117 distinct command ids. **[V]**
- One command id per line; blank lines ignored. Every shipped line matches
  `^(train|construct|upgrade)_\w+$` (`construct` 304 lines, `train` 461,
  `upgrade` 192). No other syntax, arguments, `#` or `;` comments were observed;
  comment support is **unverified**. **[V]** for the shipped content.
- Command ids are `<cmd id="...">` entries in `DATA/COMMANDS/*.XML`
  (e.g. `train_Pikeman` at `DATA/COMMANDS/HUMAN_TRAINING.XML:111`,
  `construct_human_barracks` at `DATA/COMMANDS/HUMAN_CONSTRUCTION.XML:75`).
  A line naming an undefined command is a data error. **[V]** for the mapping.
- Execution is sequential; `AIStartBuildlist` returns bool, and
  `AIIsBuildlistRunning(name, base)` gates the caller's wait loop
  (`OPENING_SCRIPT.VS:72-74`; `BASE.DEVELOP.VS:368-370`). **[V]** registration
  `0x427380` (3 args) and `0x427500` (4 args, optional builder).

Examples:

```text
HUMAN.START.1GOLD_MINE.BL:      construct_human_gold_mine
HUMAN.TRAIN.LEV.1.PIKEMAN.BL:   construct_human_barracks
                                train_Pikeman
                                train_Pikeman
                                train_Pikeman
                                train_Pikeman
FORESTER.OPEN.RANGERS.BL:       construct_forester_tower
                                upgrade_Advanced_Bowmaking
                                train_Ranger  x4
```

A build list is executed on a base object. `AIStartBuildlist(name, base,
priority[, builder])` binds the optional builder for remote construction
(`BASE.GUARD.VS:187-196`); `AIIsBuildlistRunning(name, base)` is the completion
test. **[V]**

### 3.2 Selection string in `base.develop.vs`

`base.develop.vs` builds `StrArray` entries of the form

```text
"<file>.bl, level:<N>, priority:<M>"
```

(`BASE.DEVELOP.VS:38-160`) and calls
`ChooseBuildlist(nPlayer, build_lists, base_level, suggest)` (`:347`). The
engine parser splits at the first comma and reads `level:` and `priority:`; a
missing `priority:` defaults to 1 (`sub_421770`, `0x421770`). **[V]**

### 3.3 `AIPriority*` constants

Registered as VM constants by the AI module (`sub_428510`,
`0x4286E0-0x4287CC`). Values are integers; higher means a more urgent claim on
shared resources. **[V]** for names/values; the "higher wins" direction is
**[I]** from the ordering of the names and `WaitForResources` use.

| Constant | Value | Typical user |
|---|---:|---|
| `AIPriorityHeroDevelop` | 200 | `BASE.GLORY.VS:178,210` |
| `AIPriorityHeal` | 190 | `AIH_HEAL.VS:243`; hero script `WaitForResources` |
| `AIPriorityGems` | 180 | `BASE.RESOURCES.VS:292` |
| `AIPriorityHouseBuild` | 175 | `BASE.GLORY.VS:172-246`; `BASE.DEVELOP.VS:376` |
| `AIPriorityBlockingArmy` | 170 | `OPENING_SCRIPT.VS:72,116,170`; `AIH_FORESTER_CAST_ALLSEEINGEYE.VS:84` |
| `AIPriorityGold` | 160 | `BASE.RESOURCES.VS:271` |
| `AIPriorityWorker` | 150 | `BASE.RESOURCES.VS:319` |
| `AIPriorityColonySpecial` | 145 | `ELVES.SKILLS.VS:29`, `SHADES.SKILLS.VS:31`, `TROLLS.SKILLS.VS:34` |
| `AIPriorityArmyHumanHeal` | 140 | `BASE.DEVELOP.VS:259` |
| `AIPriorityArmyReinforcement` | 135 | `BASE.DEVELOP.VS:243` |
| `AIPriorityArmyForced` | 130 | `BASE.DEVELOP.VS:189-331` |
| `AIPrioritySecondResources` | 120 | `BASE.RESOURCES.VS:274,283,294,460` |
| `AIPriorityArmy` | 110 | `BASE.DEVELOP.VS:177-184` |
| `AIPriorityDefence` | 110 | `BASE.GUARD.VS:108-196` |
| `AIPriorityNormal` | 100 | no stock user found |
| `AIPriorityUpgrade` | 90 | no stock `.vs` user; `../../diplomacy.md:117` notes the upgrade path |

`AIPriorityArmy` and `AIPriorityDefence` share 110;
do not assume a unique ordering between them. Difficulty constants are also
registered here:
`AIDifficultyEasy=0`, `AIDifficultyNormal=1`, `AIDifficultyHard=2`
(`0x4286B9-0x4286DB`). **[V]**

### 3.4 Failure modes

- Missing `.BL` or a command whose `<src obj>` cannot produce it: the build list
  stays "running", and `base.develop`/`base.guard` wait forever in their
  `AIIsBuildlistRunning` loop. **[I]** but matches `06_authoring_new_scripts.md:207`.
- Builder argument points at a dead unit: the list cannot finish (same loop).
- Case: scripts spell names lower-case while the files are upper-case; the VFS
  resolves them on Windows. Whether a case-sensitive pack behaves the same was
  not measured (`03_ai_api_and_constants.md:160-164`). **[I]**

## 4. Profiles and `DisplayName`

### 4.1 Discovery

At setup the game scans `data/ai/profiles/` (`sub_426540`), skips directory names
starting with `_` and `default`, and for each remaining profile reads
`AiBase.ini [General] DisplayName` (`../../ai-difficulty.md:20-31`). For the combo it
writes `DisplayName(easy)`, `DisplayName(normal)`, `DisplayName(hard)` using
locale suffix ids 2613528/2628209/2635328 (`:26-31`). The combo row is mapped
back with `selected % 3` to difficulty 0/1/2 (`ai-difficulty.md:45-60`). The
profile's directory name (`GENERAL`) is the AI player name; the localized label
is only UI (`../../ai-difficulty.md:79-81`). **[V]**

### 4.2 What this install ships

`DATA/AI/PROFILES/` contains:

```text
GENERAL/                 _DUMMY.TXT   ("Dummy file for HM packFS")
_GENERAL_HELPERS/        OPENING_SCRIPT.VS  (no-op stub)
```

There is **no** `DATA/AI/PROFILES/GENERAL/AiBase.ini` in the loose tree or in
`Packs\data.pak`. The AI constructor therefore fails the profile load and falls
back to the global `DATA/AI/AIBASE.INI` (`../../ai-difficulty.md:74-77`). The stock
display name comes from the built-in localized "Default" path rather than a
shipped `DisplayName` key; that last step is **[I]** (the locale ids are
documented, the exact fallback string was not read).

A working custom profile needs:

```text
DATA/AI/PROFILES/MYAI/AiBase.ini       [General] DisplayName=My AI
                                        [Easy]/[Normal]/[Hard] overrides
DATA/AI/PROFILES/MYAI/<script>.vs      optional script overrides
```

The profile name in the setup/player data is `MYAI`, not `My AI`.

### 4.3 Reserved `_general_helpers`

`_GENERAL_HELPERS` is not a selectable profile. `sub_42D940` creates an AI named
`_general_helpers` with `sub_426D20("_general_helpers", ...)` for engine-side
helper calls. Its `OPENING_SCRIPT.VS` is only `return;`, so the helper AI never
starts base/army scripts. The setup scanner skips `_`-prefixed names, so the
player never sees it. **[V]** (`0x42D940`; `DATA/AI/PROFILES/_GENERAL_HELPERS/OPENING_SCRIPT.VS:1-3`).

### 4.4 Script override

`sub_4259A0` resolves every AI script as
`data/ai/profiles/<profile>/<script>` first, then `data/ai/<script>`
(`../hero_ai_and_new_objects.md:17-18`; `03_ai_api_and_constants.md:32-36`). The
name is upper-cased before the VFS existence test, so path case is irrelevant.
A profile copy shadows the global file for that AI only. This applies to
`AIRunScript`, `Army::CallAIHelper`, `opening_script.vs`, `base.*`, `army.*` and
hero scripts. **[V]**

## 5. Map and player fields

### 5.1 `map.xml`

From a shipped `.bfhp` (`../../map_creation_and_scripted_matches.md:32-40`):

```xml
<map name="..." displayname="" descr="" objectives="" ...>
  <size x="6144" y="6144"/>
  <expl NoFog="0" NoExplore="0"/>
  <start_pt x="0" y="0"/>
</map>
```

| Field | Meaning |
|---|---|
| `<size x y>` | world size; 1024 units per tile (4x4=4096 … 16x16=16384) |
| `<expl NoFog NoExplore>` | fog-of-war / exploration disable flags |
| `<start_pt x y>` | default camera start point, not a player spawn |

### 5.2 `playerN.xml`

`N` is 0-15. Shipped example (`../../map_creation_and_scripted_matches.md:62-69`):

```xml
<playerdata
  id="0" name="Player 1" race="Random" plr_race="-5"
  control="Both" AI="" difficulty="0"
  startx="511" starty="2600"
  color="16717591" allied="0" bonus="-1"
  relations="000000350000..."/>
```

| Field | Meaning |
|---|---|
| `id` | slot index 0-15 |
| `name` | player name |
| `race` | race text (`Random`, `Human`, `Forester`, `Darkling`, …) |
| `plr_race` | numeric race id; `-5` = Random in the shipped example |
| `control` | editor control mode; shipped example `Both` |
| `AI` | AI profile directory name, e.g. `GENERAL`; empty for a human slot |
| `difficulty` | scenario AI difficulty slot. The engine passes `value - 1` to `sub_426D20` as the 0-based AI index (`sub_50C640` at `0x50C640`; `../../ai-difficulty.md:168`). Human/neutral slots use `0`; AI slots therefore use `1/2/3` for Easy/Normal/Hard. The 1-based mapping is **[I]** from the subtraction plus the setup-screen order; the subtraction itself is **[V]**. |
| `startx`, `starty` | starting position in world units |
| `color` | player colour (BGR/RGB packed integer) |
| `allied` | alliance index/mask |
| `bonus` | handicap bonus; `-1` = none in the example |
| `relations` | packed diplomacy bitstring |

The setup screen stores the per-player difficulty/profile selection separately
and at match start `sub_50C640` reads the scenario player record's `AI` string
and difficulty (`+68` and `+92` in the 192-byte record) and calls
`sub_426D20(profile, difficulty-1)` (`sub_50C640` `0x50C640`). **[V]**

Do not confuse the player-slot `difficulty` with the skirmish **Independent
Colony Strength** slider: the slider uses `VXCONST.INI [GamePlay] Diffs`,
`Diff1..3`, `DiffExpl1..3` and `mapdifficulty` in `player.ini`, a different
value chain (`../../ai-difficulty.md:12-18`).

### 5.3 `game.xml`

Fields relevant to scripts (`../../map_creation_and_scripted_matches.md:44-57`):

| Field | Meaning |
|---|---|
| `victory_condition` | key under `[VictoryCondition]` in `DATA/VXCONST.INI`; value is a script under `DATA/GAMESCRIPTS/` (`default_win.vs`) |
| `adventure` | `0` scenario/skirmish, `1` campaign adventure |
| `single_only` | restrict to single player |
| `start_map`, `start_player` | campaign start metadata |
| `name`, `author`, `description` | display metadata |
| `user_interface` | UI override flag |

## 6. Environment variables (`Env*`)

### 6.1 API shape

`DATA/AI` uses the player-scoped form almost everywhere:

```c
EnvWriteInt(nPlayer, "Key", value);
EnvWriteObj(nPlayer, "Key", object);
EnvReadInt(nPlayer, "Key");
EnvReadObj(nPlayer, "Key");
EnvReadString(nPlayer, "Key");
```

The engine registers overload sets: global `(key[, value])`, object-scoped
`(Obj, key[, value])`, and player-scoped `(int player, key[, value])`
(`sub_62D400`, `0x62D400`). The first argument is a *context*, not always a
player: `WORKER.SEND_TO_COLONY.VS:22` passes an `Obj` to get an object-scoped
store. A leading `/` makes a key global (`/ShowDebugInfo` in
`AIDEBUG_BEHAVIOUR.VS:14`; `03_ai_api_and_constants.md:296-298`). **[V]** for
the registration and observed calls.

### 6.2 Conventions

- Key names are case-sensitive strings; use the exact spelling everywhere.
  Stock mixes lower-case (`endangeredtime`) and CamelCase
  (`StrategyRequestReinforce`).
- Use `Int` for timestamps, flags, counts and coordinates; `Obj` for object
  handles; `String` for text/status.
- Env keys are per player by default. Two scripts for different players can use
  the same key without collision. Object-scoped keys (`worker_sent`) live on the
  object.
- Request flags are one-shot: writer sets `1`; the consumer reads and writes
  `0` (e.g. `StrategyRequestReinforce` at `ARMY.STRATEGY.VS:155` →
  `BASE.DEVELOP.VS:192-195`). A flag nobody clears is re-read forever.
- There is no automatic cleanup: initialise keys that need a sentinel
  (`OPENING_SCRIPT.VS:12-17` sets the colony special coordinates to `-1`).
- Missing-key read values were not measured; stock code initialises sentinels
  before use. Treat absent as `0`/empty/invalid and write defaults explicitly.
  **[I]**

### 6.3 Keys used by the AI director

| Key | Type | Writer → reader / purpose |
|---|---|---|
| `colony` | Obj | `OPENING_SCRIPT.VS:89,143` → army/base logic; nearest independent colony |
| `endangered`, `endangeredtime`, `endangeredvalue` | Obj, Int, Int | `BASE.GUARD.VS:84-89` → `BASE.GUARD.VS:126-133`, `ARMY.STRATEGY.VS`; colony under attack, when, how strong |
| `lastcaptured`, `lastcapturedtime` | Obj, Int | `BASE.GUARD.VS:65-66` → `:126-128`; defend the newest capture first |
| `enemiessightedtime`, `enemiessightedx`, `enemiessightedy` | Int | `ARMY.STRATEGY.VS:45,189-191` → `:187,284-286`; last enemy contact |
| `StrategyRequestReinforce` | Int | `ARMY.STRATEGY.VS:155` → `BASE.DEVELOP.VS:192-195`; ask for reinforcements |
| `StrategyRequestReveal` | Int | `ARMY.STRATEGY.VS:491,566` → `BASE.DEVELOP.VS:289-311`; ask for a revealer |
| `StrategyRequestRangers` | Int | `ARMY.STRATEGY.VS:505` → `BASE.DEVELOP.VS:247-251`; ask for ranged units |
| `StrategyRequestMonks` | Int | `AIH_HEAL.VS:130` → `BASE.DEVELOP.VS:254-258`; ask for monks |
| `StrategyRequestGoldGhost` | Int | `ARMY.STRATEGY.VS:424` → `BASE.DEVELOP.VS:185-190`; ask for Darkling gold spirits |
| `StrategyDarkMageRequest` | Int | `BASE.GUARD.VS:159`, `BASE.RESOURCES.VS:408` → `BASE.DEVELOP.VS:261-265`; ask for a Darkling builder |
| `ColonySpecialX/Y`, `ColonySpecialCannonX/Y`, `ColonySpecialAttackX/Y`, `ColonySpecialTeleportX/Y` | Int | `OPENING_SCRIPT.VS:12-17` → `<race>.SKILLS.VS`; colony special target points |
| `worker_sent` | Int (object scope) | `WORKER.SEND_TO_COLONY.VS:22`; builder bookkeeping on a colony |
| `Max_Soulwatchers` | Int | shade logic → `BASE.GLORY.VS:114`; glory accounting |
| `/ShowDebugInfo` | String (global) | `AIDEBUG_BEHAVIOUR.VS:14`; debug panel switch |

`03_ai_api_and_constants.md:281-294` has the longer list including CMDS/SUBAI
keys (`training_heroes`, `last_glory_increase`, `Houses_Built`, `Nomads_Bazar`,
`Dragons_Portal`).

## 7. Verification summary

| Item | Status | Evidence |
|---|---|---|
| AIBASE sections, keys, values, line numbers | **V** | `DATA/AI/AIBASE.INI:1-158` |
| Cascade profile→global, difficulty→general | **V** | `../../ai-difficulty.md:85-104`; `sub_424810` |
| CRLF requirement / LF rejection | **V** | `../../ai-difficulty.md:158-160` |
| `.BL` path, `.bl` filter, line grammar | **V** | `sub_426680` line 130; `sub_43C0F0`/`0x7BA548`; 172 files scanned |
| Command ids come from `DATA/COMMANDS` | **V** | `HUMAN_TRAINING.XML:111`; `HUMAN_CONSTRUCTION.XML:75` |
| Build-list selection suffix `level:/priority:` | **V** | `BASE.DEVELOP.VS:38-160,347`; `sub_421770` |
| `AIPriority*` names and numeric values | **V** | `sub_428510` `0x4286B9-0x4287CC` |
| Priority direction (higher wins) | **I** | naming order + `WaitForResources` use |
| Profile scan and `DisplayName` suffix ids | **V** | `../../ai-difficulty.md:20-31` |
| Stock `GENERAL` has no `AiBase.ini` | **V** | file listing; `_DUMMY.TXT` |
| Profile override resolver order | **V** | `sub_4259A0`; `../hero_ai_and_new_objects.md:17-18` |
| `_general_helpers` internal profile | **V** | `sub_42D940`; `_GENERAL_HELPERS/OPENING_SCRIPT.VS` |
| playerN.xml fields and scenario start path | **V** | `../../map_creation_and_scripted_matches.md:62-69`; `sub_50C640` |
| `difficulty` is 1-based on disk | **I** | `sub_50C640` subtracts 1; shipped human slot uses 0 |
| Env overloads and per-player default | **V** | `sub_62D400`; stock calls |
| Env missing-key return values | **I** | not measured |
| Keys with no `.vs` reader | **I** | grep over `DATA/AI` + `DATA/SUBAI` |

Known gaps:

- The stock `GENERAL` profile has no `AiBase.ini`; the exact `DisplayName`
  fallback string is not in the loose data.
- `colony.resources.vs` is referenced by `WORKER.SEND_TO_COLONY.VS:28` but is
  not shipped.
- Battle-list balance (whether 200 vs 190 matters in practice) was not measured;
  the values are engine constants, not script logic.
- `EnvRead*` behaviour for a missing key is inferred, not tested.
