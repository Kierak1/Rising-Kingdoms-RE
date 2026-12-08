# VS Function and Call-Site Reference

Every function, method, property and constant touched by the 1,106 `.vs` files
shipped under `TestGame\DATA`, resolved against the engine script registrations
and the API notes already in this SDK.

**Companion data.** `data/function_usage.csv` holds the full extraction: one row
per function + kind + class, with `usage_count`, the first example path/line, a
trimmed argument sample and the definition source. This page explains the method,
lists every global function, groups methods by object class, and calls out the AI,
dynamic-script, constant and unknown-name cases.

Paths in examples are relative to `TestGame\` (`AI/...` means
`D:\Dev\RK\TestGame\DATA\AI\...`). Lines are 1-based and refer to the file as
shipped. Counts are call sites, not files; a file that calls `Sleep` ten times adds 10.

## 1. Extraction method and confidence

### 1.1 Inputs

- **Scripts:** recursive scan of `TestGame\DATA` for `*.vs` (case-insensitive),
  1,106 files. The count matches the kit README (1,106).
- **Registrations:** the decompilation database (`Decompilation\work\decomp\functions.sqlite`)
  was scanned for the three registration helpers:
  - `0x61BB80` (`RegisterScriptFunction`) - 40 registrar functions reference it;
  - `0x61BE70` - method/global registrar used by the `Obj`, `Unit`, `Flying` and core modules;
  - `0x61BCF0` - registrar that takes a full signature string (`"bool, Unit this"`).
  Parsing yields 1,223 registration entries / 1,049 distinct script names, with handler
  VA, return-type id and argument count. Examples: `AIGetConst` -> `0x4276B0` (2 args),
  `Obj::PlayAnim` -> five overloads at `0x57B3D0`... (`2`-`4` args).
- **Docs:** `vs_api_reference.md`, `vs_oop_api.md`, `script_vm.md`, the `AI_Logic`
  topic notes, and `03_ai_api_and_constants.md` for AI semantics and buildlists.

### 1.2 Parser

1. Comments (`//`) and string bodies are blanked with a same-length mask, so byte
   offsets and line numbers stay valid and text inside strings cannot look like code.
2. Calls are found as `name(`, `.name(` and bare `.name` with a receiver expression.
   Argument counts come from the balanced parentheses; the sample is cut from the
   original (unmasked) text.
3. The type of `this` comes from the entry comment (`//void, Obj this`), parameter
   types from the same comment, and locals from declarations such as
   `ObjList ol;`, `Hero h;`, `point pt;`. Array elements (`ol[i]`) resolve to the
   element type (`Obj` for `ObjList`).
4. Receiver chains are resolved with registration return ids: `GetGaika(...)` is a
   `Gaika`, `u.AsUnit` is a `Unit`, `gaika.center` is a `point`.
5. A method's class is the registration namespace (`Unit::Attack` -> `Unit`); the
   base namespace `Obj::` is displayed as **BaseObj**, matching `vs_oop_api.md`.
   When the same name exists in several classes, the receiver type and argument
   count pick the overload; an `Obj`-typed receiver falls back to BaseObj.
6. Properties are accesses without `(`. VS permits dropping the parentheses on
   zero-argument methods (`obj.IsValid`, `ol.count`); a parenless access is
   classified as a method when the name is a registered method, otherwise as a
   property/field. Both `ol.count()` and `ol.count` therefore appear under `count`,
   as separate `method` and `property` rows.

### 1.3 Confidence

| Level | Applies to | Basis |
| :--- | :--- | :--- |
| **Verified** | function/method exists, handler VA, arg count | registration call in `RK.exe`; the handler VA is in the CSV source column |
| **Verified** | call-site name, line, argument sample | direct parse of the shipped script |
| **Inferred** | receiver class, overload choice, parenless method vs field | type declarations + registration return ids; may fail on chains and shadowed locals |
| **Unknown** | names with no registration (`observed-only`) | listed in section 8; semantics marked as observed |

The 1,223-entry registry is not the whole VM. Some parser/debug builtins
(`rand`, `abs`, `cls`, `_pr`), XML-class methods (`GetSettlement`, `BestGate`,
`Siege`) and a few modules outside the 40 registrar functions are absent; those
rows are still valid call sites but may have no handler VA.

### 1.4 Coverage

| Kind | Distinct names | Rows (name+class) | Call sites | With handler | In SDK docs |
| :--- | ---: | ---: | ---: | ---: | ---: |
| dynamic script | 4 | 4 | 24 | 23 (3 rows) | 24 (4 rows) |
| global | 201 | 201 | 5,904 | 5,770 (190 rows) | 5,385 (184 rows) |
| method | 362 | 390 | 10,400 | 10,388 (382 rows) | 10,118 (341 rows) |
| property | 827 | 1036 | 9,857 | 5,239 (50 rows) | 8,891 (613 rows) |
| constant | 75 | 75 | 1,440 | 0 (0 rows) | 58 (14 rows) |

Properties are the weak spot for registrations: most are stat/behaviour fields read
from the XML class definition, not getters registered into the VM. Their names and
defaults exist in `RK_XML_SDK.h` (e.g. `aether_blade_min_energy` at line 1882,
`crystalspire_collectrange` at line 1714), which is why they are indexed as
`observed-only` in the CSV.

## 2. Global functions

201 distinct global names, 5,904 call sites.
`Source` is the handler VA from the registration plus doc flags:
**A** = `vs_api_reference.md`, **O** = `vs_oop_api.md`; `obs` = no registration
and no doc entry. Full source strings (including `03_ai_api_and_constants.md`)
are in the CSV.

The heaviest are `Sleep` (938), `Point` (352), `rand` (316), `GetTime` (297),
`GetCost` (268), `UserNotification` (208), `Translate` (180), `GetConst` (152),
`SetFlag` (138), `Intersect` (134) and `Place` (132). `GetTime` is counted 297
times: 146 real `GetTime()` calls plus 151 bare `GetTime` value references
(`EnvWriteInt(..., GetTime)`, `AICommandTime(GetTime)`). `Sleep` (`0x6161F0`)
and `rand` (`0x4BE1F0`) are registered builtins; `abs` and `_pr` have no registrar entry.

| Function | Ret | Args | Uses | First example (file:line, args) | Source |
| :--- | :--- | ---: | ---: | :--- | :--- |
| `_GetSelection` | ObjList | 0 | 2 | `SUBAI/DBGKILL.VS:5` | 0x589420 |
| `_pr` | ? | ? | 100 | `AI/HERO.AXEMASTER.VS:13` `"hero is invalid"` | obs |
| `_strip` | str | 1 | 3 | `AI/ARMY.MICROMANAGER.VS:270` `u.display_name` | 0x629950 |
| `abs` | ? | ? | 18 | `SUBAI/DARKLING_DARKMAGE_GOLD_ESSENCE.VS:71` `ptVector.x` | obs |
| `AICreateArmy` | Army | 1 | 8 | `AI/AIH_ATTACK_ALL.VS:88` `units_to_evacuate` | 0x42D890 A O |
| `AIGetBestSplashTarget` | Obj | 2 | 2 | `AI/ARMY.MICROMANAGER.VS:369` `u, u.splash_radius` | 0x41F380 A O |
| `AIGetBestSplashTargetFriend` | Obj | 4 | 5 | `AI/HERO.AXEMASTER.VS:55` `empty, ol, GetClassInt("Darkling_Axemas...` | 0x41F440 A O |
| `AIGetBestSplashTargetRR` | Obj | 3 | 2 | `AI/HERO.EMPATH.VS:56` `enemies, GetClassInt("Darkling_Empath",...` | 0x41FCB0 A O |
| `AIGetConst` | int | 2 | 104 | `AI/AIH_ATTACK_ALL.VS:16` `.player, "AISmallArmyAppraoch"` | 0x4276B0 A O |
| `AIGetHealTarget` | Obj | 2 | 1 | `AI/ARMY.MICROMANAGER.VS:352` `u, ol` | 0x41FF80 A O |
| `AIGetMassHealTarget` | Obj | 3 | 2 | `AI/ARMY.MICROMANAGER.VS:425` `ol, u.sight, 0` | 0x4201F0 A O |
| `AIGetPlayerUnitCount` | int | 2 | 1 | `AI/ARMY.STRATEGY.VS:131` `enemy_units, 15` | 0x41E760 A O |
| `AIGetRetreatPoint` | point | 3 | 2 | `AI/ARMY.MICROMANAGER.VS:277` `u, enemies, ai_retreat_point` | 0x41ED60 A O |
| `AIHeroes` | ObjList | 2 | 3 | `AI/BASE.GLORY.VS:107` `nPlayer, true` | 0x41C750 A O |
| `AIHeroesSkillsCost` | int | 2 | 1 | `AI/BASE.GLORY.VS:110` `nPlayer, true` | 0x41C920 A O |
| `AIIsBuildlistRunning` | bool | 2 | 10 | `AI/BASE.DEVELOP.VS:210` `suggest, oBase` | 0x427290 A O |
| `AIIsEndangered` | bool | 2 | 3 | `AI/ARMY.MICROMANAGER.VS:194` `u, u.ai_hyper_protective_coef` | 0x41EB40 A O |
| `ailog` | void | 2 | 61 | `AI/BASE.DEVELOP.VS:170` `"support limit : " + support_limit + " ...` | 0x428070 |
| `AIObjListAttackEx` | Obj | 2 | 1 | `AI/ARMY.MICROMANAGER.VS:482` `units_to_command, enemies` | 0x41E0B0 A O |
| `aipoint` | void | 2 | 1 | `AI/AIH_ATTACK_ALL.VS:28` `"purple", army_pos` | 0x428360 |
| `AISetMode` | void | 2 | 12 | `AI/AIH_HEAL.VS:155` `u, u.mb_heal` | 0x4204D0 A O |
| `AISoulBurnTarget` | Obj | 4 | 1 | `AI/HERO.SOULMONGER.VS:67` `Intersect(ObjsInSight(this, "Unit", fal...` | 0x41F900 A O |
| `AIStartBuildlist` | bool | 3 | 35 | `AI/BASE.DEVELOP.VS:177` `"darkling.temple.upgrade.2.bl", oBase, ...` | 0x427380 A O |
| `AIStarted` | bool | 1 | 1 | `AI/AIDEBUG_BEHAVIOUR.VS:32` `.player` | 0x427010 A O |
| `AreaCenter` | point | 1 | 2 | `AI/AIH_GUARD_AREA.VS:15` `target_area` | 0x4CCD20 A O |
| `AreaObjs` | ObjList | 3 | 2 | `AI/AIH_GUARD_AREA.VS:16` `target_area, "Unit", false` | 0x555680 |
| `AttackArea` | void | 2 | 1 | `AI HELPERS/GUARD AREA.VS:26` `qry, TargetArea` | 0x559DD0 A O |
| `BuildUnit` | Obj | 3 | 14 | `SUBAI/BUILDING_TRAIN.VS:13` `cmdparam, ptExit, this.player` | 0x588F10 A O |
| `CalculateDamage` | int | 4 | 45 | `SUBAI/DARKLING_ANGELOFDEATH_DOATTACK.VS:5` `me, enemy, me.damage, enemy.armor` | 0x63BE50 A O |
| `CalculateDirectDamage` | int | 3 | 24 | `SUBAI/DARKLING_ANGELOFDEATH_DOATTACK.VS:11` `me, enemy, me.critical_damage` | 0x63C120 A O |
| `CalculateSplash` | int | 3 | 3 | `SUBAI/DARKLING_CANNONEER_PROJ_IDLE.VS:31` `damage_orig, dist, splash_radius` | 0x643A60 A O |
| `Choose` | ? | ? | 2 | `SUBAI/DBGPLAYSOUND.VS:2` `"Choose Sound", ListFolder("assets/soun...` | A O |
| `ChooseBuildlist` | str | 4 | 1 | `AI/BASE.DEVELOP.VS:347` `nPlayer, build_lists, base_level, suggest` | 0x421950 A O |
| `ChooseRandom` | str | 1 | 2 | `SUBAI/ELVES_MAGICMARKET_BEHAVIOR.VS:41` `strTypes` | 0x643AB0 A O |
| `ClassPlayerObjs` | ObjList | 3 | 84 | `AI/BASE.GLORY.VS:116` `house_class, nPlayer, false` | 0x554530 A O |
| `ClearDebug` | void | 0 | 1 | `SUBAI/DEBUG_SELECTION.VS:5` | 0x588CE0 A O |
| `ClearSelection` | void | 1 | 3 | `SUBAI/INDEPENDENTSETTLEMENT_LEGENDARY_TRAIN.VS:37` `.player` | 0x58BAB0 A O |
| `cls` | ? | ? | 1 | `SUBAI/DEBUG_SELECTION.VS:12` | obs |
| `ColonyGuards` | ObjList | 1 | 4 | `AI/AIH_TAKE_COLONY_SMALL_ARMY.VS:75` `tgt` | 0x557800 A O |
| `Color` | int | 3 | 1 | `SUBAI/DARKLING_AXEMASTER_BEHAVIOR_GLOW.VS:143` `iRed, iGreen, iBlue` | 0x6428B0 A O |
| `ColorBlue` | int | 1 | 2 | `SUBAI/DARKLING_AXEMASTER_BEHAVIOR_GLOW.VS:65` `.clr_current` | 0x642890 A O |
| `ColorGreen` | int | 1 | 2 | `SUBAI/DARKLING_AXEMASTER_BEHAVIOR_GLOW.VS:64` `.clr_current` | 0x642870 A O |
| `ColorRed` | int | 1 | 2 | `SUBAI/DARKLING_AXEMASTER_BEHAVIOR_GLOW.VS:63` `.clr_current` | 0x642850 A O |
| `ControllableObjs` | ObjList | 2 | 1 | `CMDS/START_RITUAL_VERIFY.VS:13` `.player, sClass` | 0x555300 A O |
| `CopyUnit` | Unit | 1 | 1 | `SUBAI/DARKLING_EMPATH_DICHOTIMIZE.VS:46` `u` | 0x5A72D0 A O |
| `CreateFeedback` | void | 4 | 93 | `SUBAI/DARKLING_APOSTLEOFDEATHGHOST_ONINSIDE.VS:16` `"data/particles/ApostleOfDeathGhostDama...` | 0x5045C0 A O |
| `CreateFeedbackForPlayer` | void | 5 | 14 | `SUBAI/BUILDING_ONDIE.VS:11` `"Coin", this, 1200, true, oAttacker.player` | 0x504AE0 A O |
| `CreateFeedbackPlayerColor` | void | 4 | 3 | `SUBAI/INDEPENDENTSETTLEMENT_GUARD_BEHAVIOR.VS:66` `"data/particles/ColonyCaptureTiny.part....` | 0x504C40 A O |
| `CreateForesterBuildAnimation` | void | 1 | 1 | `SUBAI/FORESTER_BASETOWNBUILDING_BEING_BUILT.VS:11` `this` | 0x636830 A O |
| `CreateParticleFlow` | Obj | 5 | 5 | `SUBAI/DARKLING_BASETOWNBUILDING_BEING_BUILT.VS:19` `.build_flow_obj, hall, .pos, .radius, ....` | 0x5FD000 A O |
| `CreateParticleSystem` | ParticleSystem | 1 | 21 | `CMDS/DARKLING_NIGHTFALL.VS:12` `"Data/Particles/Heal.part.xml"` | 0x5FE320 A O |
| `CreatePermanentFeedback` | void | 2 | 5 | `SUBAI/DARKLING_SOULWATCHER_INIT.VS:11` `"AllSeeingEye", u` | 0x504010 A O |
| `DecRes` | void | 3 | 73 | `CMDS/DEVELOP_SKILL.VS:34` `player, ResGold, GetCost(cmdcost, ResGo...` | 0x54A5E0 A O |
| `DestLockPossible` | bool | 2 | 3 | `SUBAI/HUMAN_SHELTER_BEHAVIOR.VS:72` `uRanger, pt` | 0x63CDB0 A O |
| `DiplGetCeaseFire` | bool | 2 | 3 | `AI/ARMY.STRATEGY.VS:186` `player, .player` | 0x549D40 A O |
| `DiplGetShareView` | bool | 2 | 1 | `SUBAI/INDEPENDENTSETTLEMENT_GUARD_BEHAVIOR.VS:106` `.player, i` | 0x549ED0 A O |
| `Dist` | int | 2 | 2 | `SUBAI/BUTTERFLY_IDLE.VS:17` `.pos, ptDest` | 0x618A30 A O |
| `EndGame` | void | 2 | 1 | `GAMESCRIPTS/DEFAULT_WIN.VS:11` `player, true` | 0x4BE930 A O |
| `EnemyObjs` | ObjList | 2 | 47 | `AI HELPERS/GUARD.VS:30` `oTarget.player(),"Unit"` | 0x555140 A O |
| `EnemyObjsInRange` | ObjList | 4 | 5 | `SUBAI/DARKLING_EMPATH_DIVINEJOURNEY.VS:45` `u, "Forester_Spirit", 10, true` | 0x557230 A O |
| `EnemyObjsInSight` | ObjList | 3 | 4 | `SUBAI/DARKLING_DARKRIDER_BEHAVIOR.VS:22` `this, "Human_Monk_HealProjectile", true` | 0x556E80 A O |
| `EnvReadInt` | int | 2 | 77 | `AI/AIH_HEAL.VS:128` `.player, "StrategyRequestMonksLastTime"` | 0x62C7C0 A O |
| `EnvReadObj` | Obj | 2 | 4 | `AI/ARMY.STRATEGY.VS:274` `.player, "endangered"` | 0x62CF50 A O |
| `EnvReadString` | str | 1 | 39 | `AI/AIDEBUG_BEHAVIOUR.VS:14` `"/ShowDebugInfo"` | 0x62BEC0 A O |
| `EnvWriteInt` | void | 3 | 72 | `AI/AIH_HEAL.VS:130` `.player, "StrategyRequestMonks", 1` | 0x62CBC0 A O |
| `EnvWriteObj` | void | 3 | 8 | `AI/ARMY.STRATEGY.VS:385` `.player, "colony", invalid_obj` | 0x62D2C0 A O |
| `EnvWriteString` | void | 3 | 28 | `CMDS/DARKLING_SOULBOND.VS:9` `this, "upgrade_status", ""` | 0x62CAA0 A O |
| `ExploreAll` | void | 1 | 1 | `SUBAI/DRAGONS_TOWNHALL_EYE.VS:21` `.player` | 0x6257D0 A O |
| `FindPassablePoint` | point | 3 | 1 | `SUBAI/TROLLS_SMALLTROLL_LOAD_CANNON.VS:13` `cannon.load_point, cannon.pos, 15` | 0x63D190 A O |
| `FinishSummon` | void | 1 | 2 | `SUBAI/DARKLING_EMPATH_RESURRECT.VS:62` `olResurrected` | 0x5AC7A0 A O |
| `FloatingText` | void | 4 | 39 | `SUBAI/BASETOWNHALL_BEHAVIOR_GOLD_GLORY.VS:23` `Translate("[[]]+[[]]") + gold, This.pos...` | 0x4C1D40 A O |
| `FocusObject` | void | 1 | 3 | `SUBAI/ELVES_SETTLEMENT_SPRING_OF_LIFE.VS:24` `this` | 0x6404D0 A O |
| `FriendlyObjs` | ObjList | 3 | 62 | `AI/HERO.BANGEL.VS:64` `.player, "Unit", false` | 0x5554C0 A O |
| `FriendlyObjsInRange` | ObjList | 4 | 4 | `SUBAI/HUMAN_PROPHET_ENGAGE.VS:20` `this, "Unit", .GetSight(), true` | 0x557050 A O |
| `FriendlyObjsInSight` | ObjList | 3 | 8 | `AI/HERO.FAIRY.VS:42` `this, "Unit", false` | 0x556CB0 A O |
| `GetAILog` | str | 2 | 2 | `AI/AIDEBUG_BEHAVIOUR.VS:61` `"", .player` | 0x428190 A O |
| `GetArmiesCount` | int | 1 | 2 | `AI/AIH_JOIN.VS:13` `.player` | 0x42B020 A O |
| `GetArmy` | Army | 1 | 13 | `AI/AIDEBUG_BEHAVIOUR.VS:33` `selu` | 0x42B2C0 A O |
| `GetAttackTargetGaikas` | Gaika | 8 | 2 | `AI/ARMY.STRATEGY.VS:451` `this, gaika, target_gaika_search_dist, ...` | 0x443710 A O |
| `GetCastPoint` | point | 3 | 1 | `AI/HERO.SEEDKEEPER.VS:72` `.pos, 500, ol` | 0x41BE30 A O |
| `GetClassDisplayName` | str | 2 | 8 | `CMDS/COLONYUNIT_LEVEL1_VERIFY.VS:58` `"Human_Townhall", false` | 0x4C1DD0 A O |
| `GetClassInt` | int | 2 | 139 | `AI/AIH_HEAL.VS:13` `"Forester_Healing_Area", "place_distance"` | 0x63C440 A O |
| `GetClassStr` | str | 2 | 19 | `AI/AIH_HEAL.VS:211` `"Forester_MagicHouse", "cost"` | 0x63C200 A O |
| `GetCmdParam` | str | 1 | 1 | `SUBAI/INDEPENDENTSETTLEMENT_ONSETPLAYER.VS:68` `"Develop_"+skill` | 0x5897A0 |
| `GetCommandDisplayName` | str | 1 | 6 | `CMDS/COLONYUNIT_LEVEL1_VERIFY.VS:58` `"upgrade_HumanLevel1"` | 0x4C1F10 A O |
| `GetConst` | int | 1 | 152 | `AI/AIH_FORESTER_CAST_ALLSEEINGEYE.VS:12` `"BuildDistance"` | 0x4BE160 A O |
| `GetCorpses` | ObjList | 2 | 6 | `CMDS/DRAGSCRIPT_UNITHIGHLIGHT.VS:17` `pos, GetClassInt(.class, GetFromStr(cmd...` | 0x5924D0 A O |
| `GetCost` | int | 2 | 268 | `AI/AIH_HEAL.VS:211` `GetClassStr("Forester_MagicHouse", "cos...` | 0x54A7C0 A O |
| `GetDifficulty` | int | 0 | 1 | `AI/BASE.RESOURCES.VS:371` *(value reference)* | 0x4BEE20 |
| `GetEntityPointByIndex` | point | 4 | 6 | `CMDS/BUILDING_PLACING_DRAG_CONSIDERING_FRAMEWORK.VS:28` `cmdparam, EntityPointFramework1, i, pos` | 0x57C7C0 A O |
| `GetEntityPointsCount` | int | 2 | 2 | `CMDS/BUILDING_PLACING_DRAG_CONSIDERING_FRAMEWORK.VS:26` `cmdparam, EntityPointFramework1` | 0x57CD30 A O |
| `GetFromStr` | str | 2 | 30 | `CMDS/BUILDING_PLACING_DRAG_MAGIC_AREA.VS:3` `cmdparam, "MagicAreaClass"` | 0x6171B0 A O |
| `GetFromStrToEOL` | str | 2 | 2 | `CMDS/DEVELOP_SKILL.VS:40` `cmdparam, "ExecuteScript"` | 0x617320 A O |
| `GetGAIKA` | ? | ? | 1 | `AI HELPERS/SIEGE.VS:119` `o` | A O |
| `GetGaika` | Gaika | 1 | 25 | `AI/AIDEBUG_BEHAVIOUR.VS:29` `selu.pos` | 0x4418A0 A O |
| `GetGaikaCount` | int | 2 | 3 | `AI/ARMY.STRATEGY.VS:46` `GaikaTypeBase, .player` | 0x441A80 A O |
| `GetIndependentClassValue` | int | 1 | 6 | `SUBAI/INDEPENDENTSETTLEMENT_GUARD_BEHAVIOR.VS:19` `.independent_unit_1` | 0x6436C0 A O |
| `GetMapRect` | rect | 0 | 72 | `AI/AIH_JOIN.VS:25` | 0x4BEE40 A O |
| `GetMMItemSpawnPoint` | point | 2 | 2 | `SUBAI/ELVES_MAGICMARKET_BUYITEM.VS:17` `.AsBuilding, ol[0]` | 0x646740 A O |
| `GetNamedObj` | NamedObj | 1 | 1 | `AI HELPERS/GUARD AREA.VS:23` `TargetArea` | 0x53C250 A O |
| `GetNearAllyGaikas` | Gaika | 2 | 2 | `AI/AIH_HEAL.VS:74` `base_gaika, .player` | 0x443CA0 A O |
| `GetNearestEntityPoint` | point | 4 | 1 | `SUBAI/DARKLING_DARK_MAGE_BUILD_FAR_FROM_TOWNHALL.VS:46` `cmdparam, EntityPointMeleeAttack, .pos, pt` | 0x57CB20 A O |
| `GetNotificationText` | str | 1 | 124 | `CMDS/SELECTVERIFY_ALLSEEINGEYES.VS:13` `"unit target only"` | 0x53E630 A O |
| `GetObjsInCircle` | ObjList | 3 | 13 | `CMDS/BUILDING_PLACING_DRAG.VS:28` `pos, nRadius, "BaseGoldDeposit"` | 0x63DA60 A O |
| `GetPathLen` | int | 2 | 4 | `AI/BASE.RESOURCES.VS:178` `gold_deposit.pos, base_building.GetNear...` | 0x62DA70 A O |
| `GetProcessedRolloverDesc` | str | 1 | 3 | `CMDS/COLONYUNIT_LEVEL1_VERIFY.VS:78` `cmdparam` | 0x5732A0 A O |
| `GetRadius` | int | 1 | 5 | `SUBAI/DARKLING_DARK_MAGE_BUILD_FAR_FROM_TOWNHALL.VS:25` `cmdparam` | 0x592110 A O |
| `GetRandomItemCost` | int | 2 | 1 | `SUBAI/UNIT_ONDIE.VS:69` `.player, SupportCost` | 0x643CC0 A O |
| `GetRandomPointInArea` | point | 1 | 3 | `AI HELPERS/GUARD AREA.VS:16` `TargetArea` | 0x4CD430 A O |
| `GetRes` | int | 2 | 120 | `AI/AIDEBUG_BEHAVIOUR.VS:22` `.player, ResGold` | 0x54A510 A O |
| `GetResLimit` | int | 2 | 21 | `AI/BASE.DEVELOP.VS:321` `nPlayer, ResSupport` | 0x54A710 A O |
| `GetRunPosition` | point | 5 | 1 | `SUBAI/FROG.VS:41` `.pos, -1, 30, q, false` | 0x63D2C0 A O |
| `GetSelection` | ? | ? | 1 | `SUBAI/DEBUG_DUMP.VS:5` | A O |
| `GetSettlement` | ? | ? | 2 | `AI HELPERS/GUARD.VS:19` `Target` | A O |
| `GetSummonPt` | point | 4 | 16 | `AI/HERO.BANGEL.VS:50` `"Human_AltarOfSalvation", pt, 300, .player` | 0x5AD210 A O |
| `GetTerrainHeight` | int | 1 | 2 | `SUBAI/FORESTER_SPIRIT_LAND.VS:46` `pt` | 0x505E70 A O |
| `GetTime` | ? | 0 | 297 | `AI/AIH_GUARD_AREA.VS:42` *(value reference)* | 0x4BE910 A O |
| `GetVisibleDir` | point | 1 | 1 | `SUBAI/HUMAN_CAVALRY_GALLOP.VS:23` `this` | 0x645C50 A O |
| `Group` | ObjList | 1 | 26 | `AI HELPERS/GUARD AREA.VS:21` `GroupName` | 0x553BD0 A O |
| `HeroesDevelopment` | str | 4 | 1 | `AI/BASE.GLORY.VS:189` `"", nPlayer, h, level` | 0x41C0B0 A O |
| `IncRes` | void | 3 | 111 | `CMDS/BUILDING_CANCEL_BUILD.VS:15` `player, ResGold, GetCost(bld.cost, ResG...` | 0x54A580 A O |
| `IncResNoLimit` | void | 3 | 10 | `SUBAI/DRAGONS_GREENDRAGON_EXIT_IDLE.VS:20` `.player, ResSupport, GetCost(dragon.cos...` | 0x54A640 A O |
| `InMap` | bool | 1 | 5 | `SUBAI/FORESTER_HUNTER_BOOMERANG_IDLE.VS:33` `ptNewPos` | 0x4C1CD0 A O |
| `Int` | ? | ? | 6 | `SUBAI/DARKLING_STONESHAPER_BEHAVIOR.VS:217` `sqrt(ptDir.x * ptDir.x + ptDir.y * ptDi...` | A O |
| `Intersect` | ObjList | 2 | 134 | `AI HELPERS/GUARD.VS:30` `ProtectiveArea,EnemyObjs(oTarget.player...` | 0x554B20 A O |
| `IsCmdDisabled` | bool | 2 | 2 | `AI/BASE.GLORY.VS:150` `aHeroesBuildList[i], nPlayer` | 0x6458C0 A O |
| `IsFlagSet` | bool | 2 | 9 | `SUBAI/DARKLING_STONESHAPER_SETPLAYER.VS:4` `.user_flags1, .dont_return_population` | 0x619EE0 A O |
| `IsInterruptableCommand` | bool | 1 | 11 | `SUBAI/DARKLING_DARKMAGE_GOLD_ESSENCE.VS:61` `ol[i]` | 0x644440 A O |
| `IsPassable` | bool | 1 | 39 | `CMDS/SELECTVERIFY_AXEMASTER_LEAPATTACK.VS:11` `ptTarget` | 0x4C15E0 A O |
| `IsPassableToPlace` | bool | 3 | 17 | `SUBAI/DARKLING_DARK_MAGE_BUILD_FAR_FROM_TOWNHALL.VS:91` `cmdparam, pt, this` | 0x548230 A O |
| `IsPassableToPlaceByMovingUnits` | bool | 3 | 13 | `CMDS/BUILDING_PLACING_DRAG.VS:19` `cmdparam, pos, oExecutor.player` | 0x548730 A O |
| `IsPointInArea` | bool | 2 | 7 | `AI/AIH_GUARD_AREA.VS:75` `u.pos, target_area` | 0x4CD520 A O |
| `IsPtRevealed` | bool | 2 | 1 | `CMDS/SELECTVERIFY_HUMANWINDRIDER_WINDWALK.VS:6` `ptTarget, .player` | 0x591D70 A O |
| `ISRestoration` | ObjList | 2 | 1 | `SUBAI/NOMAD_TOWNHALL_RESTORATION.VS:18` `ptDest, .player` | 0x6413F0 A O |
| `IsUpgradeAvailable` | bool | 2 | 100 | `AI/AIH_FORESTER_CAST_ALLSEEINGEYE.VS:19` `.player, "upgrade_ForesterLevel1"` | 0x58AAE0 A O |
| `IsUpgradeInProgress` | bool | 2 | 1 | `SUBAI/FORESTER_TOWER_TRAIN_RANGER.VS:16` `.player, "upgrade_Advanced_Bowmaking"` | 0x58AC30 A O |
| `ListFolder` | ? | ? | 1 | `SUBAI/DBGPLAYSOUND.VS:2` `"assets/sounds"` | obs |
| `ListFolderEx` | ? | ? | 1 | `SUBAI/DBGRUNSCRIPT.VS:3` `"data/subai", ".vs"` | obs |
| `MakeUpgradeAvailable` | void | 2 | 1 | `SUBAI/UPGRADE.VS:19` `.player, cmdid` | 0x58ACC0 A O |
| `MapDifficulty` | int | 0 | 4 | `SUBAI/INDEPENDENTSETTLEMENT_ONSETPLAYER.VS:56` *(value reference)* | 0x6419B0 |
| `ObjFromPoint` | Obj | 1 | 2 | `CMDS/DRAGSCRIPT_QUEEN_WOLFMASTERY.VS:9` `pos` | 0x593B50 A O |
| `ObjsInCircle` | ObjList | 3 | 118 | `AI HELPERS/GUARD.VS:79` `oTarget.pos, oTarget.sight+550,"Object"` | 0x555B30 A O |
| `ObjsInRange` | ObjList | 5 | 35 | `CMDS/BUILDING_PLACING_DRAG_FAR_FROM_TOWNHALL.VS:31` `pos, cmdparam, "BaseGoldDeposit", GetCo...` | 0x556070 A O |
| `ObjsInRect` | ObjList | 3 | 2 | `AI/NOMADS.SKILLS.VS:33` `GetMapRect ,"Independent_Settlement", f...` | 0x555970 A O |
| `ObjsInSight` | ObjList | 2 | 45 | `AI HELPERS/GUARD.VS:29` `oTarget,"Unit"` | 0x555CD0 A O |
| `ParseStr` | str | 2 | 5 | `AI/ARMY.MICROMANAGER.VS:396` `content, content` | 0x617530 A O |
| `PassablePointNear` | point | 4 | 33 | `CMDS/SELECTVERIFY_BATTLEANGEL_ALTAR_PASSABLE.VS:6` `ptTarget, GetClassInt("Human_BattleAnge...` | 0x63CD50 A O |
| `PassableSegment` | point | 3 | 2 | `SUBAI/BUTTERFLY_IDLE.VS:14` `.pos, ptDest, .move_distance` | 0x63CF30 A O |
| `Place` | Obj | 3 | 132 | `CMDS/DARKLING_CRYSTALSPIRE.VS:8` `"Darkling_TowerUpgrade_Crystal", .pos, ...` | 0x588CF0 A O |
| `PlacePassableBuilding` | Building | 3 | 3 | `CMDS/ONADDREMOVE_CONSTRUCT_DEFAULT.VS:39` `cmdparam, pt, player` | 0x4D3880 A O |
| `PlaySound` | void | 2 | 86 | `SUBAI/DARKLING_APOSTLEOFDEATHGHOST_ONINSIDE.VS:21` `.pos, .mass_damage_sound` | 0x4BBE00 A O |
| `Point` | point | 2 | 352 | `AI HELPERS/GUARD.VS:145` `200, 200` | 0x6186E0 A O |
| `pr` | void | 1 | 2 | `SUBAI/BASEINDEPENDENTHOUSE_INIT.VS:9` `Translate("[[24960449]]Warning - a buil...` | 0x4C2390 |
| `PrintBuildlists` | str | 1 | 3 | `AI/AIDEBUG_BEHAVIOUR.VS:39` `this` | 0x427CF0 A O |
| `PrintSpendingQueue` | str | 1 | 1 | `AI/AIDEBUG_BEHAVIOUR.VS:86` `.player` | 0x427E50 A O |
| `rand` | int | 1 | 316 | `AI HELPERS/GUARD AREA.VS:17` `360` | 0x4BE1F0 |
| `RandomPoint` | point | 3 | 11 | `SUBAI/DARKLING_TOWNHALL_SPAWN_BEHAVIOR.VS:42` `.pos, 500, 5` | 0x63CE40 A O |
| `ResetHighlightedObjs` | void | 0 | 3 | `CMDS/DRAGSCRIPT_QUEEN_WOLFMASTERY.VS:5` | 0x593B40 A O |
| `SearchCorpse` | Unit | 3 | 10 | `AI/ARMY.MICROMANAGER.VS:413` `.center, 700, -1` | 0x63E670 A O |
| `SearchCorpseNotForSpiritualize` | Unit | 3 | 7 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:32` `.pos, .sight, -1` | 0x63F260 A O |
| `SearchCorpseWithMaxEnemies` | Unit | 3 | 4 | `SUBAI/HUMAN_PROPHET_ADVANCE.VS:49` `.pos, .sight, .spiritual_fire_radius2` | 0x63EE70 A O |
| `SearchDeadBuilding` | Building | 2 | 1 | `SUBAI/BASEDYINGBUILDING_INIT.VS:5` `.pos, .player` | 0x643600 A O |
| `SearchForHealing` | Unit | 3 | 1 | `SUBAI/INDEPENDENTSETTLEMENT_GUARD_BEHAVIOR.VS:172` `.pos, .guard_range2, ol` | 0x63E4E0 A O |
| `SearchPosWithMaxEnemies` | point | 4 | 1 | `SUBAI/DARKLING_STONESHAPER_BEHAVIOR.VS:171` `this, .GetSight(), GetClassInt("Darklin...` | 0x63F740 A O |
| `SetFlag` | int | 3 | 138 | `SUBAI/DARKLING_AXEMASTER_BASH.VS:23` `.user_flags1, .cant_be_stunned, true` | 0x619F00 A O |
| `SetItemCost` | void | 2 | 3 | `SUBAI/ELVES_MAGICMARKET_BEHAVIOR.VS:42` `item, item.cost/2` | 0x643C70 A O |
| `SetNoFog` | void | 2 | 3 | `SUBAI/DRAGONS_TOWNHALL_EYE.VS:23` `.player, true` | 0x54A8A0 A O |
| `SetRegenerationRate` | void | 4 | 15 | `CMDS/DARKLING_MEDITATION.VS:8` `"Darkling_ApostleOfDeath", player, rege...` | 0x644550 A O |
| `SetRes` | void | 3 | 1 | `SUBAI/TROLLSETTLEMENT_BEHAVIOR_TREASURY.VS:17` `.player, ResGold, GetRes(.player, ResGo...` | 0x54A4B0 A O |
| `SetResLimit` | void | 3 | 17 | `SUBAI/BASEHOUSE_ONCONSTRUCT.VS:3` `.player, ResSupport, GetResLimit(.playe...` | 0x54A6C0 A O |
| `ShowHint` | void | 1 | 2 | `AI/AIDEBUG_BEHAVIOUR.VS:71` `Translate("[[]]"+s+"[[]]")` | 0x6261C0 A O |
| `Sleep` | void | 1 | 938 | `AI HELPERS/GUARD AREA.VS:85` `750` | 0x6161F0 A O |
| `SPFCalcConnectHighRes_Quant` | bool | 0 | 1 | `PATHFINDERINIT.VS:32` | 0x411E30 A O |
| `SPFDone` | void | 0 | 1 | `PATHFINDERINIT.VS:47` | 0x411D30 A O |
| `SPFFindAreas_Quant` | bool | 0 | 1 | `PATHFINDERINIT.VS:7` | 0x411DC0 A O |
| `SPFIncreaseConnect` | void | 0 | 1 | `PATHFINDERINIT.VS:38` | 0x411E80 A O |
| `SPFIncreaseConnect_Quant` | bool | 0 | 1 | `PATHFINDERINIT.VS:42` | 0x411EB0 A O |
| `SPFInitConnectData` | void | 0 | 1 | `PATHFINDERINIT.VS:28` | 0x411DF0 A O |
| `SPFInitData` | void | 0 | 1 | `PATHFINDERINIT.VS:13` | 0x411D70 A O |
| `SPFInitDirectionData` | void | 0 | 1 | `PATHFINDERINIT.VS:18` | 0x411D80 A O |
| `SPFInitPointToAreaData` | void | 0 | 1 | `PATHFINDERINIT.VS:23` | 0x411DA0 A O |
| `sqrt` | float | 1 | 4 | `SUBAI/DARKLING_STONESHAPER_BEHAVIOR.VS:215` `2.0 * fFallTime / 9.8` | 0x617FA0 |
| `StopParticleFlow` | void | 1 | 14 | `SUBAI/DARKLING_BASETOWNBUILDING_BEING_BUILT.VS:38` `.building_flow` | 0x5FD230 A O |
| `Str2Int` | int | 1 | 7 | `CMDS/ONADDREMOVE_EFFECTTARGET.VS:25` `GetFromStr(cmdparam, "EffectTimeout")` | 0x617AF0 A O |
| `StrLen` | int | 1 | 4 | `SUBAI/BUILDINGUPGRADE.VS:13` `.building_upgrade_prs_class` | 0x617BF0 A O |
| `StrStr` | bool | 2 | 3 | `CMDS/TOWNHALL_UPGRADE.VS:9` `cmdid, "Human"` | 0x617C80 A O |
| `Substract` | ObjList | 2 | 6 | `SUBAI/HUMAN_ORACLE_ADVANCE.VS:43` `FriendlyObjsInSight(this, "Unit", true)...` | 0x554D20 A O |
| `Summon` | ObjList | 8 | 16 | `SUBAI/DARKLING_EMPATH_RESURRECT.VS:47` `u.class, 1, u.pos, 50, .player, "data/p...` | 0x5AC360 A O |
| `SwitchTab` | void | 2 | 1 | `CMDS/ONADDREMOVE_INDEPENDENTSPECIAL.VS:35` `player, 11` | 0x642800 A O |
| `Teleport` | ObjList | 3 | 10 | `SUBAI/DARKLING_METEOR_EVACUATE.VS:37` `ol, ptPos, .evacuate_townhall_radius` | 0x5AC8D0 A O |
| `Translate` | str | 1 | 180 | `AI/AIDEBUG_BEHAVIOUR.VS:71` `"[[]]"+s+"[[]]"` | 0x4C00F0 A O |
| `Translatef` | str | 2 | 8 | `CMDS/COLONYUNIT_LEVEL1_VERIFY.VS:58` `"[[10766546]](upgrade at %s1)[[]]", Get...` | 0x4C03F0 A O |
| `Union` | ObjList | 2 | 11 | `AI HELPERS/GUARD.VS:79` `EnemyObjs(oTarget.player, "Unit"), Enem...` | 0x554920 A O |
| `UnitsAroundSettlement` | ? | ? | 1 | `AI HELPERS/GUARD.VS:144` `Target, "Unit"` | obs |
| `UpgradeFinishTime` | int | 2 | 2 | `SUBAI/FORESTER_TOWER_TRAIN_RANGER.VS:16` `.player, "upgrade_Advanced_Bowmaking"` | 0x58AB70 A O |
| `UserNotification` | void | 4 | 208 | `CMDS/COSTCHECK_DEFAULT.VS:5` `"not enough gold", "", Point(-1, -1), p...` | 0x53E4A0 A O |
| `UserNotificationRace` | void | 4 | 15 | `CMDS/COSTCHECK_DEFAULT.VS:15` `"not enough houses", "", Point(-1, -1),...` | 0x53E8A0 A O |
| `WaitForResources` | ? | 5 | 14 | `AI/AIH_FORESTER_CAST_ALLSEEINGEYE.VS:84` `.player, AIPriorityBlockingArmy, 100, 0...` | 0x427080 A O |
| `WaitNonEmptyQuery` | void | 2 | 2 | `SUBAI/FORESTER_CACTUS_TRAP_IDLE.VS:25` `enemy, -1` | 0x5BE4F0 A O |
| `WaterPointNear` | point | 3 | 1 | `SUBAI/FROG.VS:16` `.pos, 300, 15` | 0x63C5A0 A O |
| `WRand` | int | 3 | 2 | `AI/ARMY.MICROMANAGER.VS:446` `u.ai_concentrate_chance, vitalize_chanc...` | 0x4BE300 A O |

## 3. Object methods by class

362 distinct method names in 390 name+class rows,
10,400 uses. Class is the registration namespace; **BaseObj**
is the engine `Obj::` namespace and is the shared method set inherited by units,
buildings, heroes and items. `Query` results expose `GetObjList`, `IsEmpty`
and `SetPlayer`.

The largest classes by use are BaseObj (7,227), Unit (1,332), point (394), ObjList (393), Army (388), Query (292).

### 3.1 BaseObj

169 names, 7,227 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `IsAlive` | bool | 0 | 835 | `AI HELPERS/GUARD AREA.VS:36` |
| `AsUnit` | Unit | 0 | 757 | `AI HELPERS/GUARD AREA.VS:34` *(no parens)* |
| `IsValid` | bool | 0 | 585 | `AI HELPERS/GUARD AREA.VS:34` *(no parens)* |
| `AsHero` | Hero | 0 | 294 | `AI HELPERS/SIEGE.VS:42` *(no parens)* |
| `PlayAnim` | void | 2 | 261 | `SUBAI/BASE_FRAMEWORK_DIE.VS:3` `AnimSpecial2, .pos` |
| `AsBuilding` | Building | 0 | 206 | `AI/AIH_TAKE_COLONY_SMALL_ARMY.VS:17` *(no parens)* |
| `AddCommand` | void | 3 | 199 | `AI HELPERS/GUARD AREA.VS:69` `true, "advance", target.pos` |
| `SetCommand` | void | 2 | 198 | `AI HELPERS/GUARD AREA.VS:61` `"move", GetRandomPointInArea(TargetArea)` |
| `SetBlockCommand` | void | 1 | 167 | `CMDS/DRAGONS_TOWNHALL_PORTAL.VS:42` `false` |
| `Erase` | void | 0 | 161 | `CMDS/ONADDREMOVE_CONSTRUCT_DEFAULT.VS:56` |
| `IsEnemy` | bool | 1 | 148 | `AI HELPERS/SIEGE.VS:57` `ol[0]` |
| `GetAnim` | int | 0 | 144 | `AI/HERO.SEEDKEEPER.VS:94` *(no parens)* |
| `DistTo` | int | 1 | 136 | `AI/AIH_FORESTER_CAST_ALLSEEINGEYE.VS:82` `house` |
| `ExecCmd` | void | 3 | 128 | `AI/AIH_ATTACK_ALL.VS:42` `"attack", ptTarget, true` |
| `Face` | void | 1 | 121 | `SUBAI/DARKLING_APOSTLEOFDEATH_ONDIE.VS:10` `.exact_pos + .GetDir()` |
| `Goto` | ? | 5 | 114 | `SUBAI/DARKLING_DARKMAGE_GOLD_ESSENCE.VS:39` `golddeposit.pos, 0, 2000, false, -1` |
| `GetMaxHealth` | int | 0 | 102 | `AI/HERO.AXEMASTER.VS:65` *(no parens)* |
| `IsDead` | bool | 0 | 98 | `AI/AIH_HEAL.VS:45` *(no parens)* |
| `StartAnim` | void | 1 | 98 | `SUBAI/BASEDYINGBUILDING_IDLE.VS:11` `.dying_anim` |
| `Damage` | bool | 3 | 97 | `SUBAI/BASEINDEPENDENTHOUSE_IDLE.VS:16` `this,.health - nHealth, true` |
| `TimeToAnimFinish` | int | 0 | 93 | `AI/HERO.SEEDKEEPER.VS:95` *(no parens)* |
| `IsValidTarget` | bool | 1 | 87 | `SUBAI/DARKLING_DARKMAGE_ATTACK.VS:20` `u` |
| `SetMana` | void | 2 | 84 | `CMDS/TRAIN_LEGENDARY_VERIFY.VS:13` `cmdname, 0` |
| `SetTranslucency` | void | 1 | 81 | `CMDS/ONADDREMOVE_CONSTRUCT_DEFAULT.VS:44` `0` |
| `GetMana` | int | 1 | 80 | `CMDS/TRAIN_LEGENDARY_ADDREMOVE.VS:11` `cmdname` |
| `GetManaCost` | int | 1 | 77 | `CMDS/TRAIN_LEGENDARY_ADDREMOVE.VS:11` `cmdname` |
| `Clear` | void | 0 | 70 | `AI/AIH_HEAL.VS:31` *(no parens)* |
| `IsHeirOf` | bool | 1 | 67 | `AI/ARMY.STRATEGY.VS:518` `"Independent_Settlement"` |
| `Heal` | void | 1 | 58 | `SUBAI/BASEINDEPENDENTHOUSE_IDLE.VS:14` `nHealth - .health` |
| `TimeToActionMoment` | int | 0 | 57 | `SUBAI/BASEDYINGBUILDING_IDLE.VS:14` |
| `IsSkillAvailable` | bool | 1 | 55 | `CMDS/HERO_RESSURECT_COST.VS:11` `"Revenge"` |
| `GetDir` | point | 0 | 54 | `AI/HERO.SEEDKEEPER.VS:109` *(no parens)* |
| `IsSkillReady` | bool | 1 | 51 | `AI/DRAGONS.SKILLS.VS:33` `strDev` |
| `Attack` | void | 2 | 50 | `SUBAI/DARKLING_DARKMAGE_ATTACK.VS:28` `u, true` |
| `SetEnergy` | void | 1 | 50 | `SUBAI/DARKLING_APOSTLEOFDEATH_DOATTACK.VS:10` `0` |
| `IsBuilt` | bool | 0 | 49 | `AI HELPERS/GUARD.VS:93` *(no parens)* |
| `GetNearestEntityPoint` | point | 2 | 46 | `AI/BASE.RESOURCES.VS:178` `EntityPointExit, gold_deposit.pos` |
| `GetSight` | int | 0 | 42 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:9` |
| `KillCommand` | void | 0 | 42 | `AI HELPERS/GUARD AREA.VS:70` |
| `AsParticleSystem` | ParticleSystem | 0 | 39 | `SUBAI/DARKLING_CANNONEER_PROJ_IDLE.VS:10` |

Also used: `CreateProjectile` (38), `InsertCommand` (38), `DamageWithNoAttacker` (37), `GetRange` (36), `ClearCommands` (34), `SetDeadAnim` (33), `DropDead` (32), `SetHidden` (32), `SetVisible` (32), `CanAttack` (30), `SetMaxHealth` (29), `PlayAnimRandomly` (28), `CmdCount` (27), `SetLayerTrans` (27), `SetRange` (27), `IsRevealed` (26), `SetPlayer` (25), `HasAnim` (24), `SetBuilt` (24), `GetVisible` (23), `GetAnimDuration` (22), `IsSkillDeveloped` (20), `SetPos` (20), `SetProjectileClass` (20), `IsInAir` (19), `Progress` (18), `ExecDefaultCmd` (17), `GetRallyTargetObj` (17), `GetEntityPointsCount` (15), `HasCommand` (14), `IsInvulnerable` (14), `GetItem` (13), `CmdDisable` (12), `GetAnimWalkDist` (11), `SetInvulnerable` (11), `SetState` (11), `SetLayersZOffset` (10), `SetModalButton` (10), `SkillName` (10), `GetEntityPointByIndex` (9), `GetState` (9), `CmdEnable` (8), `CreateRandomItem` (8), `GetSkillNumber` (8), `LevelSkillsCount` (8), `SetSight` (8), `AddToGroup` (7), `AsFlying` (6), `DropItem` (6), `GetVisionTranslucency` (6), `IsValidForArrowSplit` (6), `SetHealth` (6), `SetRevealer` (6), `GetCmdEnable` (5), `IsHidden` (5), `IsRecharging` (5), `SetEnergyRegenerationRate` (5), `SetRecharging` (5), `SetStillFrame` (5), `AddCommandCmdID` (4), `GetDisabledSpecial` (4), `GetMaxEnergy` (4), `GetSlotType` (4), `Highlight` (4), `SetAddHealthBarOffset` (4), `SetDefaultTab` (4), `SetSightEx` (4), `CreateProjectileFromPt` (3), `DoneAddColonyGuard` (3), `GetAllItemsFrom` (3), `GetCmdPos` (3), `IsSkillMaxCharged` (3), `pos` (3), `Select` (3), `CreateShortcutIcon` (2), `danger` (2), `DevelopSkill` (2), `GetAnimDirs` (2), `GetAnimFrames` (2), `GetDefRallyPoint` (2), `GetHeight` (2), `GetLayersZOffset` (2), `GetMaxMana` (2), `GetStillFrame` (2), `GuardToSpawn` (2), `IsExecutingPointCommand` (2), `IsPointInside` (2), `MeteorSetPos` (2), `RemoveFromGroup` (2), `RemoveItem` (2), `ReorderItems` (2), `SetLinearInterpolationState` (2), `SetMinRange` (2), `SetRallyTarget` (2), `UpdateItemEffects` (2).

Single-use names (34) are in the CSV.


### 3.2 Unit

92 names, 1,332 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `ExistEffect` | bool | 1 | 157 | `AI/HERO.AXEMASTER.VS:65` `"invincibility"` |
| `BestTargetInSquadSight` | Obj | 0 | 108 | `AI HELPERS/GUARD AREA.VS:51` *(no parens)* |
| `AddEffectTimeout` | void | 4 | 62 | `CMDS/DARKLING_GOLDSPIRIT_LIFEBOND.VS:11` `"spirit", -1, -1, ol[i].spirit_bond_lif...` |
| `RemoveEffect` | void | 3 | 62 | `SUBAI/DARKLING_NIGHTASSASSIN_SHADOWSOFTHENIGHT_BEHAVIOR.VS:20` `"shadows_of_the_night", .shadows_of_the...` |
| `GotoAttack` | ? | 4 | 60 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:67` `.reserved_obj5, 200, true, 1000` |
| `Stop` | void | 1 | 59 | `SUBAI/DARKLING_DARKMAGE_IDLE.VS:12` `1000` |
| `AddEffect` | void | 3 | 58 | `CMDS/DARKLING_AXEMAN_CONSECRATED_AXES.VS:14` `"consecrated_axes", GetClassInt("Darkli...` |
| `GetEffectParam` | int | 2 | 52 | `SUBAI/DARKLING_AXEMASTER_BASH.VS:14` `"item_bash_bonus", 1` |
| `GotoForm` | ? | 4 | 46 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:53` `pt, 0, 2000, true` |
| `SetUncontrollableFlag` | void | 1 | 43 | `SUBAI/DARKLING_STONESHAPER_BEHAVIOR.VS:99` `true` |
| `InRange` | bool | 1 | 42 | `SUBAI/DARKLING_DARKMAGE_ATTACK.VS:15` `u` |
| `IsEnemyValidToFollow` | bool | 2 | 30 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:9` `.reserved_obj5.AsUnit(), .GetSight()` |
| `SetWalkAnim` | void | 1 | 27 | `SUBAI/FORESTER_QUEEN_GHOST_APPEAR.VS:34` `AnimWalk1` |
| `TimeWithoutWalking` | int | 0 | 27 | `SUBAI/DARKLING_DARKMAGE_GOLD_ESSENCE.VS:43` |
| `CantBeHealed` | bool | 0 | 26 | `SUBAI/DARKLING_NIGHTFALL_ONENTERAREA.VS:14` |
| `BestTargetInRange` | Obj | 2 | 22 | `SUBAI/DARKLING_DARKMAGE_STAND_POSITION.VS:26` `pt, .GetRange()` |
| `AddEffectObjParam` | void | 4 | 19 | `SUBAI/DARKLING_NIGHTFALL_ONENTERAREA.VS:16` `"nightfall_heal_visualize", 0, 0, this` |
| `SetSpeedFactor` | void | 1 | 19 | `CMDS/HUMAN_CAVALRY_ADVARMOR.VS:12` `u.speed_factor + u.adv_armor_speed_bonus` |
| `EnemiesInSquad` | bool | 0 | 17 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:44` |
| `IsRanged` | bool | 0 | 16 | `AI/AIH_TAKE_COLONY_SMALL_ARMY.VS:103` *(no parens)* |
| `IsUncontrollable` | bool | 0 | 16 | `CMDS/DRAGONS_TOWNHALL_PORTAL.VS:28` |
| `EnemyToFollow` | Unit | 2 | 15 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:48` `follow_pos, .GetSight()` |
| `GotoEnter` | ? | 5 | 14 | `SUBAI/FORESTER_WORKER_GATHER_GEMS.VS:87` `ptEnter, 0, 1000, false, -1` |
| `GotoStraight` | void | 2 | 14 | `SUBAI/FORESTER_SPIRIT_ATTACK.VS:42` `u.pos + ptVector, false` |
| `SetNoselectFlag` | void | 1 | 14 | `SUBAI/EFFECT_DIVINEJOURNEY_BEHAVIOR.VS:21` `true` |
| `SetNoTransparent` | void | 1 | 14 | `SUBAI/FORESTER_WORKER_GATHER_GOLD.VS:96` `false` |
| `ShouldGotoForm` | bool | 1 | 14 | `SUBAI/DARKLING_DARKMAGE_ATTACK.VS:11` `u.pos` |
| `TimeWithoutAttack` | int | 0 | 14 | `AI HELPERS/GUARD AREA.VS:44` *(no parens)* |

Also used: `GetEnemiesInSquadSight` (13), `IsSpiritualized` (13), `SetEnemyCannotTargetFlag` (13), `IsIndependentGuardian` (12), `ClearCustomAttackAnim` (11), `SetCustomAttackAnim` (11), `SetNoRandomItemFlag` (11), `AddEffectTimeoutObjParam` (9), `SetCantAddEffect` (9), `SetDisableRangedAttack` (9), `BestAxemanTargetInSquadSight` (8), `SetIndependentGuardian` (8), `BestDarkMageTargetInSquadSight` (7), `SetCantMove` (7), `AIBestTarget` (6), `BestShamanFatigueTarget` (6), `BestShamanVitalizeTarget` (6), `ChangeScriptClass` (6), `StartFadeAway` (6), `GetCannotAttackFlag` (5), `GetIllusionFlag` (5), `HasPath` (5), `SetSpiritualized` (5), `AICommandTime` (4), `BestTargetForPos` (4), `SetAttackSpeedFactor` (4), `SetBlurred` (4), `SetCannotAttackFlag` (4), `SetCantBeHealed` (4), `SetInAir` (4), `IsInAir` (3), `SetMinimapFlag` (3), `AISetNoAIFlag` (2), `GetNoRandomItemFlag` (2), `Goto` (2), `GotoEntityPoint` (2), `IsDarkMageVictim` (2), `SetDarkMageVictim` (2), `SetNoCollisionCheck` (2), `SetUnitSounds` (2).

Single-use names (24) are in the CSV.


### 3.3 ObjList

36 names, 393 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `count` | int | 0 | 152 | `AI HELPERS/GUARD AREA.VS:31` |
| `Add` | void | 1 | 50 | `AI/ARMY.MICROMANAGER.VS:330` `u` |
| `FilterClosest` | ObjList | 2 | 43 | `AI/AIH_DEFEND.VS:43` `gaika.center, 1` |
| `FilterClass` | ObjList | 1 | 19 | `AI/AIH_HEAL.VS:29` `"Darkling_TempleOfNightfall"` |
| `Clear` | void | 0 | 17 | `AI/AIH_ATTACK_ALL.VS:78` *(no parens)* |
| `ClearDead` | void | 0 | 13 | `AI HELPERS/GUARD AREA.VS:58` |
| `Remove` | void | 1 | 13 | `AI/BASE.RESOURCES.VS:196` `gold_deposit` |
| `FilterCommand` | ObjList | 1 | 12 | `AI/AIH_ATTACK_ALL.VS:67` `"idle,follow"` |
| `Set` | void | 2 | 10 | `SUBAI/DARKLING_STONESHAPER_BEHAVIOR.VS:50` `j, ol[j+1]` |
| `ExecCmd` | void | 3 | 8 | `AI/AIH_ATTACK_ALL.VS:70` `"attack", enemies[0].pos, true` |
| `AddList` | void | 1 | 5 | `AI/AIH_ATTACK_ALL.VS:60` `gaika.GetEnemyBuildings(.player)` |
| `FilterUnderHealthPerc` | ObjList | 1 | 5 | `AI/AIH_HEAL.VS:80` `65` |
| `FilterRevealers` | ObjList | 0 | 4 | `AI/ARMY.STRATEGY.VS:393` *(no parens)* |
| `FindHighestValue` | Obj | 2 | 4 | `AI/HERO.AXEMASTER.VS:77` `false, false` |
| `SetCommand` | void | 2 | 4 | `AI HELPERS/GUARD.VS:27` `"advanceenter", set.GetCentralBuilding` |
| `Siege` | ? | ? | 4 | `AI HELPERS/SIEGE.VS:54` `oTarget, 1, 0` |
| `FilterAttacking` | ObjList | 0 | 3 | `AI/AIH_GUARD_AREA.VS:36` *(no parens)* |
| `FilterReadyBuildings` | ObjList | 0 | 3 | `AI/AIH_FORESTER_CAST_ALLSEEINGEYE.VS:64` *(no parens)* |
| `Center` | point | 0 | 2 | `AI/AIH_JOIN.VS:60` *(no parens)* |
| `Contains` | bool | 1 | 2 | `SUBAI/FORESTER_SHARPSHOOTERIMMOBILIZEARROW_IDLE.VS:17` `.proj_target` |

Also used: `FilterAIEnabled` (2), `FilterUnderHealth` (2), `RemoveList` (2), `SetCommandOffset` (2).

Single-use names (12) are in the CSV.


### 3.4 Army

28 names, 388 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `log` | void | 1 | 138 | `AI/AIH_ATTACK_ALL.VS:31` `"<Helper>going to attack target"` |
| `GetUnits` | ObjList | 0 | 38 | `AI/AIH_ATTACK_ALL.VS:42` *(no parens)* |
| `IsEmpty` | bool | 0 | 23 | `AI/AIH_DEFEND.VS:14` *(no parens)* |
| `MoveTo` | void | 2 | 22 | `AI/AIH_ATTACK_ALL.VS:30` `ptTarget, small_army_approach` |
| `SetNextAction` | void | 1 | 22 | `AI/AIH_ATTACK_ALL.VS:90` `AIActionRetreat` |
| `IsValid` | bool | 0 | 20 | `AI/AIDEBUG_BEHAVIOUR.VS:34` |
| `SetCurrentAction` | void | 1 | 16 | `AI/AIH_DEFEND.VS:53` `AIActionRetreat` |
| `HealthPerc` | int | 0 | 15 | `AI/AIH_HEAL.VS:41` *(no parens)* |
| `logu` | void | 2 | 12 | `AI/ARMY.MICROMANAGER.VS:153` `u, "<Micro><yellow>m.action : <white>" ...` |
| `GetBestHero` | Hero | 0 | 11 | `AI/AIH_ATTACK_ALL.VS:95` *(no parens)* |
| `GetEnemies` | ObjList | 0 | 11 | `AI/AIH_DEFEND.VS:37` *(no parens)* |
| `GetEnemyUnits` | ObjList | 0 | 9 | `AI/AIH_FIGHT.VS:11` |
| `StopMicromanager` | void | 0 | 8 | `AI/AIH_ATTACK_ALL.VS:101` *(no parens)* |
| `Add` | void | 1 | 7 | `AI/AIH_ATTACK_ALL.VS:85` `u` |
| `StartMicromanager` | void | 0 | 7 | `AI/AIH_ATTACK_ALL.VS:41` *(no parens)* |
| `EnableHeroSpecials` | void | 1 | 6 | `AI/AIH_GUARD_AREA.VS:27` `true` |
| `Remove` | void | 1 | 5 | `AI/BASE.GUARD.VS:157` `u` |
| `GetLog` | str | 1 | 3 | `AI/AIDEBUG_BEHAVIOUR.VS:41` `"<Strat>"` |
| `GetRect` | rect | 0 | 3 | `AI/AIH_JOIN.VS:60` *(no parens)* |
| `CanJoin` | bool | 1 | 2 | `AI/AIH_JOIN.VS:93` `a` |
| `Diff` | int | 1 | 2 | `AI/ARMY.STRATEGY.VS:130` `false` |
| `GetTotalHealth` | int | 0 | 2 | `AI/AIH_ATTACK_ALL.VS:50` *(no parens)* |

Single-use names (6) are in the CSV.


### 3.5 Gaika

14 names, 91 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `IsValid` | bool | 0 | 29 | `AI/AIH_HEAL.VS:28` *(no parens)* |
| `GetCentralObj` | Obj | 0 | 26 | `AI/AIH_DEFEND.VS:11` *(no parens)* |
| `GetEnemyUnits` | ObjList | 1 | 6 | `AI/AIDEBUG_BEHAVIOUR.VS:52` `.player` |
| `GetEnemyTowers` | ObjList | 1 | 5 | `AI/AIDEBUG_BEHAVIOUR.VS:54` `.player` |
| `GetUnits` | ObjList | 1 | 4 | `AI/AIDEBUG_BEHAVIOUR.VS:51` `.player` |
| `GetBuildings` | ObjList | 1 | 3 | `AI/AIH_HEAL.VS:29` `.player` |
| `GetEnemyBuildings` | ObjList | 1 | 3 | `AI/AIH_ATTACK_ALL.VS:60` `.player` |
| `GetNearEnemiesCount` | int | 3 | 3 | `AI/AIH_DEFEND.VS:18` `.player, 1, 50` |
| `GetNearTargetGaikas` | Gaika | 7 | 3 | `AI/OPENING_SCRIPT.VS:35` `nPlayer, tries, 0, 0, 0, 1, 0` |
| `GetTowers` | ObjList | 1 | 3 | `AI/AIDEBUG_BEHAVIOUR.VS:53` `.player` |
| `GetNearGoldDeposit` | Gaika | 1 | 2 | `AI/BASE.RESOURCES.VS:392` `nPlayer` |
| `SetAttackTarget` | void | 2 | 2 | `AI/ARMY.STRATEGY.VS:536` `.player, true` |
| `GetFriendlyUnits` | ObjList | 1 | 1 | `AI/AIH_TAKE_COLONY_SMALL_ARMY.VS:239` `.player` |
| `GetNearEnemiesValue` | int | 2 | 1 | `AI/BASE.GUARD.VS:74` `nPlayer, 1` |

### 3.6 Hero

8 names, 77 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `IsGhost` | bool | 0 | 67 | `AI/HERO.AXEMASTER.VS:22` *(no parens)* |
| `army` | ObjList | 0 | 3 | `AI HELPERS/SIEGE.VS:43` *(no parens)* |
| `TimePastLastAttack` | int | 0 | 2 | `SUBAI/HERO_SNEAK.VS:16` |
| `AIManageItems` | void | 0 | 1 | `AI/ARMY.MICROMANAGER.VS:320` *(no parens)* |
| `DetachArmy` | void | 0 | 1 | `SUBAI/HERO_LEAVE_ARMY.VS:2` |
| `IsHeroArmyFull` | bool | 0 | 1 | `SUBAI/UNIT_ATTACH.VS:26` |

Also used: `LastAttacker` (1), `Ressurect` (1).

Single-use names (2) are in the CSV.


### 3.7 Building

12 names, 85 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `RegSubObj` | void | 1 | 23 | `CMDS/DARKLING_CRYSTALSPIRE.VS:10` `.building_upgrade` |
| `GetExitPoint` | point | 1 | 18 | `SUBAI/BUILDING_TRAIN.VS:12` `.rally_object.pos` |
| `SetCannotDie` | void | 1 | 17 | `SUBAI/FORESTER_TOWNHALL_CONSTRUCT.VS:47` `true` |
| `HasUpgradeInQueue` | bool | 0 | 8 | `CMDS/BUILDING_UPGRADE_VERIFY.VS:17` |
| `PlacePassability` | void | 0 | 6 | `SUBAI/DARKLING_TOWNHALL_CONSTRUCT.VS:60` |
| `BestTarget` | Obj | 0 | 3 | `SUBAI/DARKLING_MAGMATOWER_BEHAVIOR.VS:21` |
| `UnregSubObj` | void | 1 | 3 | `SUBAI/BUILDINGUPGRADEREVERSE.VS:12` `this` |
| `GetEnterPoint` | point | 1 | 2 | `SUBAI/FORESTER_WORKER_GATHER_GEMS.VS:134` `this` |

Also used: `SetUnbuiltState` (2), `Attack` (1), `BestTargetNoFlyers` (1), `CannotDie` (1).

Single-use names (3) are in the CSV.


### 3.8 Item

2 names, 15 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `IsValid` | bool | 0 | 13 | `CMDS/HUMAN_CHAMPIONSEQUIPMENT.VS:21` |
| `IsCharm` | bool | 0 | 2 | `CMDS/UNIT_GETITEMS.VS:29` |

### 3.9 ParticleSystem

6 names, 68 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `StopEmitters` | void | 0 | 36 | `SUBAI/DARKLING_ALCHEMISTGUILD_ONDIE.VS:10` |
| `SetHeight` | void | 1 | 9 | `CMDS/DARKLING_NIGHTFALL.VS:14` `b.nightfall_ps_height` |
| `SetPos` | void | 1 | 9 | `CMDS/DARKLING_NIGHTFALL.VS:13` `b.pos` |
| `Goto` | void | 3 | 7 | `SUBAI/DARKLING_DISCIPLE_PROJECTILE_IDLE.VS:25` `.proj_target.pos, 600, 0` |
| `SetPartDesc` | void | 1 | 4 | `SUBAI/DARKLING_NIGHTASSASSIN_PAINLINK_BEHAVIOR.VS:61` `"data/particles/PainLinkOnDamage.part.xml"` |
| `Chain` | void | 1 | 3 | `SUBAI/DARKLING_NIGHTASSASSIN_PAINLINK_BEHAVIOR.VS:50` `this` |

### 3.10 Settlement

1 name, 1 use.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `BestGate` | ? | ? | 1 | `AI HELPERS/SIEGE.VS:107` `ol[0].pos` |

### 3.11 point

8 names, 394 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `SetLen` | void | 1 | 121 | `AI/ARMY.MICROMANAGER.VS:218` `dist - u.range` |
| `Dist` | int | 1 | 72 | `AI HELPERS/GUARD.VS:40` `o.pos` |
| `Rot` | void | 1 | 71 | `AI HELPERS/SIEGE.VS:195` `rand(360)` |
| `InRect` | bool | 1 | 53 | `AI/AIH_JOIN.VS:32` `map_rect` |
| `Len` | int | 0 | 35 | `AI HELPERS/SIEGE.VS:85` *(no parens)* |
| `Set` | point | 2 | 22 | `AI HELPERS/GUARD.VS:171` `-pt.x, pt.y` |
| `IntoRect` | void | 1 | 19 | `SUBAI/BASEWORKER_ONDAMAGE.VS:18` `GetMapRect()` |
| `OffsetToward` | point | 2 | 1 | `AI/AIH_HEAL.VS:245` `.center, place_dist` |

### 3.12 rect

4 names, 10 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `bottom` | int | 0 | 4 | `SUBAI/BUILDING_INIT.VS:23` *(no parens)* |
| `right` | int | 0 | 4 | `SUBAI/BUILDING_INIT.VS:18` *(no parens)* |
| `Center` | point | 0 | 1 | `AI/AIH_JOIN.VS:75` *(no parens)* |
| `Set` | void | 4 | 1 | `SUBAI/DRAGONS_REDDRAGON_ROTATE.VS:10` `rc.left+50, rc.top+50, rc.right-50, rc....` |

### 3.13 Query

3 names, 292 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `GetObjList` | ObjList | 0 | 269 | `AI HELPERS/GUARD AREA.VS:30` |
| `IsEmpty` | bool | 0 | 22 | `AI/BASE.RESOURCES.VS:218` |
| `SetPlayer` | void | 1 | 1 | `SUBAI/INDEPENDENTSETTLEMENT_ONSETPLAYER.VS:14` `.player` |

### 3.14 Flying

3 names, 16 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `IsInAir` | bool | 0 | 8 | `CMDS/HUMAN_WITCHQUEEN_ASCEND_VERIFY.VS:14` |
| `SetZ` | void | 1 | 4 | `SUBAI/FORESTER_SPIRIT_LAND.VS:30` `n - (i / 5)` |
| `z` | int | 0 | 4 | `SUBAI/FORESTER_SPIRIT_LAND.VS:26` *(no parens)* |

### 3.15 NamedObj

1 name, 1 use.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `obj` | Obj | 0 | 1 | `AI HELPERS/GUARD AREA.VS:23` *(no parens)* |

### 3.16 IntArray

1 name, 7 uses.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `resize` | void | 1 | 7 | `SUBAI/ELVES_MAGICMARKET_BEHAVIOR.VS:15` `3` |

### 3.17 StrArray

1 name, 1 use.

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `size` | int | 0 | 1 | `AI/BASE.RESOURCES.VS:373` |

### 3.18 (unclassified)

Documented methods whose handler could not be found in the registrar scan:

| Method | Ret | Args | Uses | First example |
| :--- | :--- | ---: | ---: | :--- |
| `Idle` | ? | ? | 2 | `SUBAI/HERO_IDLE.VS:34` `2000` |

## 4. Object properties

827 distinct property names in 1036 name+class rows,
9,857 accesses. A property's class is the receiver type
(`BaseObj` when the script's own `this` is an `Obj`), not a guess from the field name;
the same field can therefore appear under several classes.
`pos` alone is 1,146 accesses and `player` 1,121.

| Class | Property names | Accesses |
| :--- | ---: | ---: |
| BaseObj | 707 | 7,788 |
| ObjList | 1 | 438 |
| (unknown) | 155 | 382 |
| point | 2 | 376 |
| Unit | 101 | 359 |
| Army | 5 | 226 |
| Hero | 36 | 107 |
| Item | 1 | 69 |
| Building | 18 | 45 |
| Query | 1 | 22 |
| Gaika | 2 | 20 |
| rect | 2 | 12 |
| Settlement | 2 | 10 |
| Flying | 2 | 2 |
| ParticleSystem | 1 | 1 |

Top 45 by access count (the complete 827-name list is in the CSV):

| Property | Class | Uses | First example |
| :--- | :--- | ---: | :--- |
| `pos` | BaseObj | 1146 | `AI HELPERS/GUARD AREA.VS:69` |
| `player` | BaseObj | 1023 | `AI HELPERS/GUARD.VS:79` |
| `count` | ObjList | 438 | `AI HELPERS/GUARD AREA.VS:82` |
| `class` | BaseObj | 275 | `AI HELPERS/GUARD.VS:21` |
| `command` | BaseObj | 203 | `AI HELPERS/GUARD AREA.VS:38` |
| `x` | point | 193 | `AI HELPERS/GUARD.VS:171` |
| `y` | point | 183 | `AI HELPERS/GUARD.VS:171` |
| `proj_owner` | BaseObj | 177 | `SUBAI/DARKLING_CANNONEER_PROJ_IDLE.VS:11` |
| `proj_target` | BaseObj | 176 | `SUBAI/DARKLING_DARKMAGE_PROJECTILE_IDLE.VS:11` |
| `user_flags1` | BaseObj | 160 | `SUBAI/BASEGAMEOBJECT_INIT.VS:5` |
| `health` | BaseObj | 135 | `AI HELPERS/GUARD.VS:84` |
| `sight` | BaseObj | 133 | `AI HELPERS/GUARD.VS:40` |
| `cant_be_stunned` | BaseObj | 119 | `SUBAI/DARKLING_AXEMASTER_BASH.VS:23` |
| `energy` | BaseObj | 114 | `SUBAI/DARKLING_APOSTLEOFDEATH_DOATTACK.VS:7` |
| `player` | Army | 98 | `AI/AIH_ATTACK_ALL.VS:16` |
| `modal_button` | BaseObj | 92 | `AI/ARMY.MICROMANAGER.VS:339` |
| `damage` | BaseObj | 72 | `CMDS/HUMAN_REINFORCEDARROWS.VS:10` |
| `cost` | Item | 69 | `CMDS/BUILDING_CANCEL_BUILD.VS:15` |
| `rally_object` | BaseObj | 61 | `SUBAI/BUILDING_INIT.VS:29` |
| `reserved_obj5` | BaseObj | 60 | `SUBAI/DARKLING_DARKMAGE_ADVANCE.VS:9` |
| `exact_pos` | BaseObj | 59 | `CMDS/DRAGSCRIPT_UNITHIGHLIGHT_SNAP.VS:18` |
| `proj_time` | BaseObj | 59 | `SUBAI/DARKLING_CANNONEER_PROJ_IDLE.VS:19` |
| `next_command` | BaseObj | 58 | `SUBAI/FORESTER_SPIRIT_ATTACK.VS:85` |
| `new_building` | BaseObj | 54 | `SUBAI/FORESTER_WORKER_UNCONTROLABLE_CONSTRUCT.VS:22` |
| `building_upgrade` | BaseObj | 51 | `CMDS/BUILDING_UPGRADE_VERIFY.VS:24` |
| `armor` | BaseObj | 49 | `CMDS/FORESTER_CLODHOPPER_ARMOR.VS:10` |
| `constantly_idle_played` | BaseObj | 43 | `SUBAI/DARKLING_DARKMAGE_IDLE.VS:61` |
| `angle` | BaseObj | 41 | `SUBAI/DARKLING_METEOR_BEHAVIOR.VS:78` |
| `current_action` | Army | 40 | `AI/ARMY.STRATEGY.VS:123` |
| `on_crystal_tower` | BaseObj | 38 | `AI/AIH_PREP_MOVE.VS:21` |
| `range` | BaseObj | 35 | `AI HELPERS/GUARD.VS:100` |
| `townhall` | BaseObj | 35 | `SUBAI/BASEINDEPENDENTHOUSE_IDLE.VS:8` |
| `mine` | BaseObj | 32 | `SUBAI/FORESTER_WORKER_GATHER_GEMS.VS:73` |
| `next_action` | Army | 31 | `AI/AIH_ATTACK_ALL.VS:34` |
| `hero_of_the_dead` | BaseObj | 31 | `SUBAI/HUMAN_CRYSTAL_TOWER_ONDIE.VS:8` |
| `radius` | BaseObj | 31 | `AI HELPERS/SIEGE.VS:85` |
| `wm_wolf1` | BaseObj | 31 | `SUBAI/FORESTER_QUEEN_REVIVE_OBJ.VS:101` |
| `wm_wolf2` | BaseObj | 31 | `SUBAI/FORESTER_QUEEN_REVIVE_OBJ.VS:101` |
| `wm_wolf3` | BaseObj | 31 | `SUBAI/FORESTER_QUEEN_REVIVE_OBJ.VS:101` |
| `burrowed` | BaseObj | 30 | `AI/AIH_PREP_MOVE.VS:14` |
| `special_visual_obj` | BaseObj | 30 | `SUBAI/DEVELOP_INDEPENDENT_SPECIAL.VS:45` |
| `center` | Army | 29 | `AI/AIH_ATTACK_ALL.VS:21` |
| `meteor1` | BaseObj | 29 | `CMDS/DARKLING_STONESHAPER_UNMARK_METEORS.VS:7` |
| `reserved_int0` | BaseObj | 29 | `SUBAI/DARKLING_METEOR_BEHAVIOR.VS:42` |
| `count` | Army | 28 | `AI/AIDEBUG_BEHAVIOUR.VS:46` |

Notes:

- `count` is both: 438 property accesses (`ol.count`) and 152 method calls
  (`ol.count()`), reported as separate rows.
- `player` is split 1,023 BaseObj + 98 Army; `pos` is 1,146 BaseObj plus point
  uses. `current_action`/`next_action` are the Army strategy state fields (40/31).
- 382 accesses have no receiver type (class empty). They are usually chained
  expressions such as `GetObjList().pos` or fields reached through a function
  return the parser could not type; the name and example are still reliable.
- Behaviour/stat fields (`ai_micro_action`, `cant_be_stunned`, `user_flags1`)
  are declared in `RK_XML_SDK.h`; they are not VM getters and have no handler VA.

## 5. AI-specific functions

The AI surface is documented in `03_ai_api_and_constants.md` (owned by another
workspace agent). This section only lists what the shipped scripts actually call,
so the two pages can be read together without duplicating the semantics.

| Function/method | Ret | Args | Uses | First example | Source |
| :--- | :--- | ---: | ---: | :--- | :--- |
| `AIGetConst` | int | 2 | 104 | `AI/AIH_ATTACK_ALL.VS:16` `.player, "AISmallArmyAppraoch"` | 0x4276B0 A O |
| `ailog` | void | 2 | 61 | `AI/BASE.DEVELOP.VS:170` `"support limit : " + support_limit + " ...` | 0x428070 |
| `AIStartBuildlist` | bool | 3 | 35 | `AI/BASE.DEVELOP.VS:177` `"darkling.temple.upgrade.2.bl", oBase, ...` | 0x427380 A O |
| `WaitForResources` | ? | 5 | 14 | `AI/AIH_FORESTER_CAST_ALLSEEINGEYE.VS:84` `.player, AIPriorityBlockingArmy, 100, 0...` | 0x427080 A O |
| `AISetMode` | void | 2 | 12 | `AI/AIH_HEAL.VS:155` `u, u.mb_heal` | 0x4204D0 A O |
| `AIIsBuildlistRunning` | bool | 2 | 10 | `AI/BASE.DEVELOP.VS:210` `suggest, oBase` | 0x427290 A O |
| `AICreateArmy` | Army | 1 | 8 | `AI/AIH_ATTACK_ALL.VS:88` `units_to_evacuate` | 0x42D890 A O |
| `AIGetBestSplashTargetFriend` | Obj | 4 | 5 | `AI/HERO.AXEMASTER.VS:55` `empty, ol, GetClassInt("Darkling_Axemas...` | 0x41F440 A O |
| `AIHeroes` | ObjList | 2 | 3 | `AI/BASE.GLORY.VS:107` `nPlayer, true` | 0x41C750 A O |
| `AIIsEndangered` | bool | 2 | 3 | `AI/ARMY.MICROMANAGER.VS:194` `u, u.ai_hyper_protective_coef` | 0x41EB40 A O |
| `PrintBuildlists` | str | 1 | 3 | `AI/AIDEBUG_BEHAVIOUR.VS:39` `this` | 0x427CF0 A O |
| `AIGetBestSplashTarget` | Obj | 2 | 2 | `AI/ARMY.MICROMANAGER.VS:369` `u, u.splash_radius` | 0x41F380 A O |
| `AIGetBestSplashTargetRR` | Obj | 3 | 2 | `AI/HERO.EMPATH.VS:56` `enemies, GetClassInt("Darkling_Empath",...` | 0x41FCB0 A O |
| `AIGetMassHealTarget` | Obj | 3 | 2 | `AI/ARMY.MICROMANAGER.VS:425` `ol, u.sight, 0` | 0x4201F0 A O |
| `AIGetRetreatPoint` | point | 3 | 2 | `AI/ARMY.MICROMANAGER.VS:277` `u, enemies, ai_retreat_point` | 0x41ED60 A O |
| `GetAILog` | str | 2 | 2 | `AI/AIDEBUG_BEHAVIOUR.VS:61` `"", .player` | 0x428190 A O |
| `AIGetHealTarget` | Obj | 2 | 1 | `AI/ARMY.MICROMANAGER.VS:352` `u, ol` | 0x41FF80 A O |
| `AIGetPlayerUnitCount` | int | 2 | 1 | `AI/ARMY.STRATEGY.VS:131` `enemy_units, 15` | 0x41E760 A O |
| `AIHeroesSkillsCost` | int | 2 | 1 | `AI/BASE.GLORY.VS:110` `nPlayer, true` | 0x41C920 A O |
| `AIObjListAttackEx` | Obj | 2 | 1 | `AI/ARMY.MICROMANAGER.VS:482` `units_to_command, enemies` | 0x41E0B0 A O |
| `aipoint` | void | 2 | 1 | `AI/AIH_ATTACK_ALL.VS:28` `"purple", army_pos` | 0x428360 |
| `AISoulBurnTarget` | Obj | 4 | 1 | `AI/HERO.SOULMONGER.VS:67` `Intersect(ObjsInSight(this, "Unit", fal...` | 0x41F900 A O |
| `AIStarted` | bool | 1 | 1 | `AI/AIDEBUG_BEHAVIOUR.VS:32` `.player` | 0x427010 A O |
| `ChooseBuildlist` | str | 4 | 1 | `AI/BASE.DEVELOP.VS:347` `nPlayer, build_lists, base_level, suggest` | 0x421950 A O |
| `GetDifficulty` | int | 0 | 1 | `AI/BASE.RESOURCES.VS:371` *(value reference)* | 0x4BEE20 |
| `HeroesDevelopment` | str | 4 | 1 | `AI/BASE.GLORY.VS:189` `"", nPlayer, h, level` | 0x41C0B0 A O |
| `.StopMicromanager` (Army) | void | 0 | 8 | `AI/AIH_ATTACK_ALL.VS:101` *(no parens)* | 0x42D0A0 |
| `.StartMicromanager` (Army) | void | 0 | 7 | `AI/AIH_ATTACK_ALL.VS:41` *(no parens)* | 0x42D060 |
| `.AIBestTarget` (Unit) | Obj | 4 | 6 | `AI/HERO.NASSASIN.VS:52` `"Trolls_BoulderThrower,Shades_AExecutio...` | 0x421430 A O |
| `.AICommandTime` (Unit) | void | 1 | 4 | `AI/ARMY.MICROMANAGER.VS:264` `GetTime` | 0x5AE890 A O |
| `.FilterAIEnabled` (ObjList) | ObjList | 0 | 2 | `AI/BASE.GUARD.VS:146` *(no parens)* | 0x546EC0 |
| `.AISetNoAIFlag` (Unit) | void | 0 | 2 | `AI/BASE.GUARD.VS:154` *(no parens)* | 0x421EF0 |
| `.AIValue` (Army) | int | 0 | 1 | `AI/ARMY.STRATEGY.VS:57` *(no parens)* | 0x420520 |
| `.AIRememberLastAttackDir` (BaseObj) | void | 1 | 1 | `AI/BASE.GUARD.VS:96` `enemies_in_gaika.FilterClosest(.pos, 1)...` | 0x4D3DF0 A O |
| `.AIManageItems` (Hero) | void | 0 | 1 | `AI/ARMY.MICROMANAGER.VS:320` *(no parens)* | 0x420600 |
| `.AIValue` (ObjList) | int | 0 | 1 | `AI/ARMY.STRATEGY.VS:339` *(no parens)* | 0x420570 |
| `.FilterAIValue` (ObjList) | ObjList | 2 | 1 | `AI/HERO.WQUEEN.VS:91` `3, true` | 0x546650 A O |
| `.AIGetThornsTarget` (Unit) | Obj | 0 | 1 | `AI/HERO.SEEDKEEPER.VS:61` *(no parens)* | 0x420E30 |
| `.AIGetVenomTarget` (Unit) | Obj | 0 | 1 | `AI/HERO.SEEDKEEPER.VS:96` *(no parens)* | 0x420EE0 |

Key points:

- `AIGetConst` (104) is the only way scripts read `AIBASE.INI` / profile keys;
  `AIStartBuildlist` (35), `AIIsBuildlistRunning` (10) and `WaitForResources` (14)
  are the buildlist gate; `ailog` (61) and `aipoint` (1) are AI debug output.
- `Army.CallAIHelper` (9) is the helper-script gate used by `ARMY.STRATEGY.VS`;
  its handler is `0x42B430`, and it returns true when the helper script ends.
- `Unit::AIBestTarget` / `ObjList::FilterAIValue` are the target-scoring pair;
  `AIBestTarget` is registered at `0x421430` with 5 args.
- `GetDifficulty` (`0x4BEE20`) is the script-set world difficulty, not the per-AI
  difficulty returned by `AIGetConst`; see `03_ai_api_and_constants.md` section 2.

## 6. Dynamic script calls and callbacks

Four script-executing functions are actually used:

| Call | Kind/class | Handler | Uses | Example |
| :--- | :--- | :--- | ---: | :--- |
| `AIRunScript` | dynamic_script | 0x427A10 A O | 11 | `AI/BASE.RESOURCES.VS:370` `"base.guard.vs", o` |
| `CallAIHelper` | dynamic_script/Army | 0x42B430 A O | 9 | `AI/ARMY.STRATEGY.VS:604` `"aih_prep_move.vs", 0` |
| `ExecuteScript` | dynamic_script/BaseObj | 0x591EC0 A O | 3 | `CMDS/DEVELOP_SKILL.VS:42` `script` |
| `Run` | dynamic_script | A O | 1 | `SUBAI/DBGRUNSCRIPT.VS:5` `"data/subai/" + choice` |

- `AIRunScript("base.guard.vs", oBase)` (`0x427A10`) queues a script with
  `This = obj` and `nPlayer = obj.player`; the stock scripts use it for the base
  modules (11 sites, e.g. `BASE.RESOURCES.VS:370`).
- `Army.CallAIHelper("aih_heal.vs", gaika, sleep)` (`0x42B430`) runs a helper with
  the army as `This` and returns true when it finishes (9 sites,
  `ARMY.STRATEGY.VS:604`).
- `Obj.ExecuteScript(script)` (`0x591EC0`) runs a callback script from a command
  definition (3 sites, e.g. `CMDS/DEVELOP_SKILL.VS:42`).
- `Run("data/subai/" + choice)` is the debug runner (`DBGRUNSCRIPT.VS:5`); it has
  no registrar entry in the decompilation and is observed-only.

Registered but unused by the shipped scripts: `AIStopScript` (`0x427BE0`),
`RunAIHelper` (`0x4C8A70`; overloads 2-9 args), `StartAIHelper` (`0x42BAE0`,
`0x42BCA0`), `StartAIBehavior`/`StopAIBehavior` (army registrar). `CallAIHelper`
is registered as `Army::CallAIHelper` with 3/4 args.

Callback patterns are not ordinary call sites: `DATA/CMDS/*.VS` and
`DATA/SUBAI/*_ON*.VS` are attached to commands/events in the XML class data and
invoked by the engine. `ChangeScriptClass("Human_HeavyCavalry", true, true)`
(`0x5A7360`, 6 uses, e.g. `SUBAI/HUMAN_MONK_PROMOTE_CHANGECLASS.VS:3`) swaps the
class handler at runtime. The call graph of these edges is in
`../vs_call_graph.md` and `04_script_inventory_and_roles.md` (another agent).

## 7. Constants

75 distinct constant names, 1,440 uses. Constants are not script functions and have no registrar entry; they are VM enum values or
engine-global names. Most are opaque - use the symbolic name. `AIPriority*`
numeric values are recovered in `07_data_formats.md` §3.3.

**Resources:** `ResSupport` (240), `ResGold` (163), `ResGems` (132), `ResGlory` (91), `ResGloryFactor` (49).

**Animations:** `AnimSpecial1` (98), `AnimIdle` (64), `AnimSpecial2` (54), `AnimSpecial3` (40), `AnimDie` (28), `AnimAttack1` (26), `AnimWalk1` (25), `AnimSpecial4` (22), `AnimFall` (17), `AnimSpecial5` (16), `AnimScared` (13), `AnimSpecial6` (13), `AnimStandup` (12), `AnimAttack2` (11), `AnimWalk2` (10), `AnimIdle1` (5), `AnimIdle2` (5), `AnimSpecial7` (5), `AnimAttack` (3), `AnimNoAnim` (1).

**AI actions:** `AIActionNone` (35), `AIActionFight` (12), `AIActionHeal` (12), `AIActionJustFinished` (12), `AIActionRetreat` (10), `AIActionDefend` (7), `AIActionAttackAll` (5), `AIActionCastEye` (5), `AIActionTakeColony` (2), `AIActionExternalHelper` (1), `AIActionExternalHelperStop` (1).

**AI buildlist priorities:** `AIPriorityHeal` (13), `AIPriorityDefence` (9), `AIPriorityArmyForced` (7), `AIPriorityHouseBuild` (6), `AIPriorityColonySpecial` (5), `AIPriorityBlockingArmy` (4), `AIPrioritySecondResources` (4), `AIPriorityArmy` (3), `AIPriorityHeroDevelop` (2), `AIPriorityArmyHumanHeal` (1), `AIPriorityArmyReinforcement` (1), `AIPriorityGems` (1), `AIPriorityGold` (1), `AIPriorityWorker` (1).

**AI target flags:** `AIBestTargetPreferHealth` (4), `AIBestTargetNoStandartEval` (2), `AIBestTargetPreferAbout300Health` (2).

**Races:** `Race_Darklings` (11), `Race_Humans` (6), `Race_Foresters` (1).

**Gaika types:** `GaikaTypeBase` (4), `GaikaTypeColony` (2).

**Entity points:** `EntityPointExit` (28), `EntityPointEnter` (23), `EntityPointSettlementSpecial1` (10), `EntityPointFramework1` (4), `EntityPointFramework2` (4), `EntityPointFrameworkWork` (4), `EntityPointSettlementSpecial3` (4), `EntityPointMeleeAttack` (3), `EntityPointSettlementSpecial2` (2), `EntityPointDefaultRally` (1).

**Other:** `PlayerIndexNeutral` (13), `DamageExplosive` (3), `CriticalDamageColor` (2), `ExorcismDamageColor` (1), `Forester_Cactus_Trap` (1), `Forester_Spirit` (1), `SkillLevel` (1).

`AIPriority*` values only gain meaning when passed to `AIStartBuildlist` or
`WaitForResources`; the priority table and buildlist format are in
`03_ai_api_and_constants.md` sections 4-5. `PlayerIndexNeutral` (13) is the
neutral-player index; `DamageExplosive` (3) and `CriticalDamageColor` (2) are
damage/UI enums.

## 8. Unknown or undocumented calls

20 non-dynamic names have no handler in the 1,223-entry registry (`Run`, the
dynamic runner in section 6, is a 21st). Most are documented in the API notes
but were registered outside the scanned modules (XML class methods), or are
debug/parser builtins. None of the call sites are invented; each has a file:line
example in the CSV. The assessments are inferred unless a doc flag is shown.

| Name | Kind | Uses | First example | Assessment |
| :--- | :--- | ---: | :--- | :--- |
| `_pr` | global | 100 | `AI/HERO.AXEMASTER.VS:13` `"hero is invalid"` | debug print builtin (same role as `.pr`); no registrar or doc entry. |
| `abs` | global | 18 | `SUBAI/DARKLING_DARKMAGE_GOLD_ESSENCE.VS:71` `ptVector.x` | numeric builtin, not a registered function. |
| `Int` | global | 6 | `SUBAI/DARKLING_STONESHAPER_BEHAVIOR.VS:217` `sqrt(ptDir.x * ptDir.x + ptDir.y * ptDi...` | documented cast-like global (`Int(x)`); builtin. |
| `Siege` | method/ObjList | 4 | `AI HELPERS/SIEGE.VS:54` `oTarget, 1, 0` | documented ObjList method (`SIEGE.VS`, 4 uses); XML class method. |
| `Choose` | global | 2 | `SUBAI/DBGPLAYSOUND.VS:2` `"Choose Sound", ListFolder("assets/soun...` | documented global; picks a value from `ListFolder(...)`; debug only in stock. |
| `GetSettlement` | global | 2 | `AI HELPERS/GUARD.VS:19` `Target` | documented global; likely XML class method; returns settlement for a point/object. |
| `Idle` | method | 2 | `SUBAI/HERO_IDLE.VS:34` `2000` | documented BaseObj method; handler not found in the registrar scan. |
| `cls` | global | 1 | `SUBAI/DEBUG_SELECTION.VS:12` | debug clear-screen builtin (`DEBUG_SELECTION.VS:12`). |
| `GetGAIKA` | global | 1 | `AI HELPERS/SIEGE.VS:119` `o` | all-caps variant of `GetGaika` in `SIEGE.VS:119`; no separate registration, so lookup is presumably case-insensitive. |
| `GetSelection` | global | 1 | `SUBAI/DEBUG_DUMP.VS:5` | documented global; debug helper, no registrar. |
| `ListFolder` | global | 1 | `SUBAI/DBGPLAYSOUND.VS:2` `"assets/sounds"` | debug builtin returning a `StrArray` of files (`DBGPLAYSOUND.VS:2`). |
| `ListFolderEx` | global | 1 | `SUBAI/DBGRUNSCRIPT.VS:3` `"data/subai", ".vs"` | debug builtin, filtered folder listing (`DBGRUNSCRIPT.VS:3`). |
| `UnitsAroundSettlement` | global | 1 | `AI HELPERS/GUARD.VS:144` `Target, "Unit"` | observed helper (`GUARD.VS:144`); no doc or registrar. |
| `DamageWithNoAttackers` | method/BaseObj | 1 | `SUBAI/DBGKILL.VS:10` `o[i].health` | documented BaseObj method; handler not found in the registrar scan. |
| `FormAcceptMove` | method/BaseObj | 1 | `SUBAI/UNIT_FORM_MOVE.VS:8` | documented BaseObj method; tiny stock use (`UNIT_FORM_MOVE.VS:8`). |
| `FormKeepMoving` | method/BaseObj | 1 | `SUBAI/UNIT_FORM_MOVE.VS:11` `1000` | documented BaseObj method; tiny stock use (`UNIT_FORM_MOVE.VS:11`). |
| `PutItem` | method/BaseObj | 1 | `SUBAI/UNIT_PUTITEM.VS:8` `item, target` | documented Unit method; tiny stock use (`UNIT_PUTITEM.VS:8`). |
| `Count` | method/ObjList | 1 | `SUBAI/DEBUG_DUMP.VS:6` | capital-C variant of `count` (`DEBUG_DUMP.VS:6`); no separate registration, so it only works if lookup ignores case. |
| `BestGate` | method/Settlement | 1 | `AI HELPERS/SIEGE.VS:107` `ol[0].pos` | documented Settlement method; XML class method (`SIEGE.VS:107`). |

The two `_GetSelection`/`GetSelection` variants are a useful example:
`_GetSelection` has handler `0x589420` and 2 uses; `GetSelection` has no
registrar entry but 1 use in a debug script. Use `_GetSelection` in new code.

## 9. Gaps and next checks

- **Handlers not decompiled.** Signatures come from the registration calls; the
  handler bodies were not read for every function. For gameplay effect, read the
  handler VA from the CSV and follow the usual IDA rules.
- **Missing registrars.** 20 names in section 8 are outside the 40 functions that
  call `0x61BB80`; the XML class factory (`CXMLClassDef::CreateMethod`) is the
  likely registration path for `GetSettlement`, `BestGate`, `Siege` and `PutItem`.
- **Constants have no values.** `ResGold`, `Anim*`, `AIPriority*` cannot be resolved
  from the decompilation strings; keep using the names.
- **Receiver inference.** Chained calls and `Get*` returns whose type id is not in
  the map (4, 30, 34, 46, 47) can leave the class empty. 382 property accesses and
  a handful of methods fall in that bucket; the CSV marks them with an empty class.
- **Overloads.** `PlayAnim`, `Attack`, `Goto`, `GetGaika` and `RunAIHelper` have
  several registrations; `usage_count` merges them by name+class. Use the example
  argument count to pick the overload, or re-run the extractor with the call-site
  `argc` if exact per-overload counts are needed.

---

Maintenance: the extractor is a throwaway parse over `TestGame\DATA`; no game or
binary file was modified. Re-run it after the script set changes and regenerate the
CSV before trusting the counts.
