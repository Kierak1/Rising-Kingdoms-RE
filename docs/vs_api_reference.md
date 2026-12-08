# Rising Kingdoms VS Engine API Reference

This document maps the entire Visual Scripting SDK exposed by the game engine, extracted by parsing all 1100+ `.vs` files.

> This is an **observed-usage** index, not a signature reference. For
> registration-verified signatures, call counts and authoring rules use
> `AI_Logic/VS_Scripting/02_function_reference.md` and
> `AI_Logic/VS_Scripting/08_engine_extension.md`.

## 1. Global Functions
### `AIBestTarget()`
- **Observed Arguments:** '"Trolls_BoulderThrower,Shades_AExecutioner,Hero,Elves_SpiritOfCreation",\n\t\t\t\t\t\t\t\t\t\t"Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t"", \n\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferAbout300Health+AIBestTargetNoStandartEval', '"Trolls_BoulderThrower,Shades_AExecutioner",\n\t\t\t\t\t\t\t\t\t\t\t"Dragons_RedDragon,Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t\t"Hero,Trolls_SmallTroll", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferHealth', '"Trolls_BoulderThrower,Shades_AExecutioner,Hero",\n\t\t\t\t\t\t\t\t\t\t\t"Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t\t"", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferHealth', '"Shades_AExecutioner",\t\n\t\t\t\t\t\t\t\t\t\t\t"Hero",\n\t\t\t\t\t\t\t\t\t\t\t"Trolls_SmallTroll", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferHealth', '"Trolls_BoulderThrower,Shades_AExecutioner,Hero,Elves_SpiritOfCreation",\n\t\t\t\t\t\t\t\t\t\t\t"Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t\t"", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferAbout300Health+AIBestTargetNoStandartEval'

### `AICommandTime()`
- **Observed Arguments:** 'GetTime'

### `AICreateArmy()`
- **Observed Arguments:** 'wounded_units', 'non_darklings', 'units_to_evacuate', 'ol.FilterUnderHealth(AIGetConst(.player, "RedZoneHealth"'

### `AIGetBestSplashTarget()`
- **Observed Arguments:** 'this, GetClassInt("Human_WizardOfTheBow_Flame", "sight"', 'u, u.splash_radius'

### `AIGetBestSplashTargetFriend()`
- **Observed Arguments:** 'empty, ol, GetClassInt("Darkling_Axemaster", "leap_attack_dmg_range"', 'friendly.GetObjList, ol, GetClassInt("Human_WizardOfTheBow_StarStorm", "sight"', 'empty, enemies, GetClassInt("Darkling_Axemaster", "leap_attack_dmg_range"'

### `AIGetBestSplashTargetRR()`
- **Observed Arguments:** 'enemies, GetClassInt("Darkling_Empath", "realityripple_range"'

### `AIGetConst()`
- **Observed Arguments:** 'nPlayer, "DontRebuildWellAfterSoMuchGems"', '.player, "OldUnitHPResetPeriod"', '.player, "ForceDefendDiff"', 'nPlayer, "HeroesAndSkillGlorySpendPerc"', '.player, "TwoIndTowersTime"'

### `AIGetHealTarget()`
- **Observed Arguments:** 'u, ol'

### `AIGetMassHealTarget()`
- **Observed Arguments:** 'ol, GetClassInt("Human_AltarOfHealing", "sight"', 'ol, u.sight, 0'

### `AIGetPlayerUnitCount()`
- **Observed Arguments:** 'enemy_units, 15'

### `AIGetRetreatPoint()`
- **Observed Arguments:** 'this, ol, Point(-1, -1', 'u, enemies, ai_retreat_point'

### `AIHeroes()`
- **Observed Arguments:** 'nPlayer, false', 'nPlayer, true'

### `AIHeroesSkillsCost()`
- **Observed Arguments:** 'nPlayer, true'

### `AIIsBuildlistRunning()`
- **Observed Arguments:** 'hero_buildup_buildlist, oBase', 'build_list, oBase', 'colony_buildlist, expand_gaika.GetCentralObj(', 'aHeroesBuildList[i], oBase', 'aHousesBuildlists[nHouses], oBase'

### `AIIsEndangered()`
- **Observed Arguments:** 'u, u.ai_hyper_protective_coef', 'u, dest, u.ai_hyper_protective_coef', 'h, item_holder.pos, 25'

### `AIObjListAttackEx()`
- **Observed Arguments:** 'units_to_command, enemies'

### `AIRememberLastAttackDir()`
- **Observed Arguments:** 'enemies_in_gaika.FilterClosest(.pos, 1'

### `AIRunScript()`
- **Observed Arguments:** '"base.resources.vs", oTradePost', '"base.glory.vs", oBase', 'strIndepRaces[r] + ".skills.vs", o', '"base.develop.vs", oBase', '"base.guard.vs", oTradePost'

### `AISetMode()`
- **Observed Arguments:** 'u, u.mb_lifesteal', 'u, u.mb_vitalize', 'u, u.mb_invisibility', 'u, u.mb_heal', 'u, u.mb_holyshield'

### `AISoulBurnTarget()`
- **Observed Arguments:** 'Intersect(ObjsInSight(this, "Unit", false'

### `AIStartBuildlist()`
- **Observed Arguments:** 'strDev, this, AIPriorityColonySpecial', 'aIndTowersBuildlist[0], obj_to_defend, AIPriorityDefence, builder', 'buildlist, oBase, AIPriorityBlockingArmy', 'colony_buildlist, expand_gaika.GetCentralObj(', '"darkling.temple.upgrade.2.bl", oBase, AIPriorityArmy'

### `AIStarted()`
- **Observed Arguments:** '.player'

### `Add()`
- **Observed Arguments:** '.wm_wolf1', 'u', 'oParam.meteor4', 'uWorker', 'olPlunder[i]'

### `AddCommand()`
- **Observed Arguments:** 'true, "stand_position"', 'true, "advance", oEnemy.pos', 'false, "fury", ptDest-a2', 'false, "fury", ptDest + b2', 'true, "onconstruct"'

### `AddCommandCmdID()`
- **Observed Arguments:** 'false, "build_crystal_tower", pt, sCmdId, cmdcost', 'true, "build_far_from_townhall", pt, sCmdId, cmdcost', 'false, "build_far_from_townhall", pt, sCmdId, cmdcost'

### `AddEffect()`
- **Observed Arguments:** '"strength_of_the_forest", 0, 0', '"reinfspears", 0, 0', '"shadows_of_the_night", .shadows_of_the_night_dmg_bonus, 0', '"exposed", GetClassInt("Human_WizardOfTheBow", "flare_dmg_inc_percent"', '"unit_in_shelter", 0, 0'

### `AddEffectObjParam()`
- **Observed Arguments:** '"flanking", 0, 0, this', '"evacuation", 0, 0, this', '"soullink", .soullink_rate, 0, this', '"mind_blend", 0, 0, this', '"fog_strike", 0, 0, this'

### `AddEffectTimeout()`
- **Observed Arguments:** '"ressurecting", 0, 0, .ressurect_time * .revenge_decrease_percent / 100', '"spirit", -1, -1, .spirit_lifetime', '"mind_control", u.player, 1, mind_control_time', '"holy_armor", .holyshield_damagemax, 0, .holyshileld_duration', '"lightningshield", 0, 0, .lightningshield_duration+.GetEffectParam("item_lightningshield_bonus", 1'

### `AddEffectTimeoutObjParam()`
- **Observed Arguments:** '"poison", venomdmg, h.venom_rain_sleep, h, h.venom_rain_effect_time', '"open_wounds_ranger", u.open_wound_damage, u.open_wound_interval, .proj_owner, u.open_wound_duration', '"disintegration", 0, 0, this, .disintegration_delay', '"poison", .seedkeeper.venom_rain_damage + .seedkeeper.AsUnit(', '"open_wounds", 0, 0, this, .open_wounds_time'

### `AddList()`
- **Observed Arguments:** 'target_gaika.GetEnemyBuildings(.player', 'gaika.GetEnemyBuildings(.player', 'ol'

### `AddToGroup()`
- **Observed Arguments:** 'strGroup', 'group_name', 'sGroupName'

### `ApplyPass()`

### `AreaCenter()`
- **Observed Arguments:** 'target_area'

### `AsBuilding()`

### `AsFlying()`

### `AsHero()`

### `AsParticleSystem()`

### `AsUnit()`

### `AttachTo()`
- **Observed Arguments:** 'hero'

### `Attack()`
- **Observed Arguments:** 'u, friendly', 'u', '.pos + pt', 'target, pt+ptDirToDest', 'target, false'

### `AttackArea()`
- **Observed Arguments:** 'qry, TargetArea'

### `AttackMove()`
- **Observed Arguments:** 'pt + ptDir, attack_point'

### `BestAxemanTargetInSquadSight()`
- **Observed Arguments:** 'class'

### `BestDarkMageTargetInSquadSight()`
- **Observed Arguments:** 'class'

### `BestGate()`
- **Observed Arguments:** 'ol[0].pos'

### `BestShamanFatigueTarget()`
- **Observed Arguments:** 'u.to_be_fatigued', '.to_be_fatigued', '.to_be_fatigued, class'

### `BestShamanVitalizeTarget()`
- **Observed Arguments:** 'u.to_be_vitalized', '.to_be_vitalized, class', '.to_be_vitalized'

### `BestTarget()`

### `BestTargetForPos()`

### `BestTargetInRange()`
- **Observed Arguments:** '.pos, .range', 'pt, range', 'pt, .GetRange', 'pt, .GetRange(', 'ptOrig, .GetRange('

### `BestTargetInRangeIgnoring()`
- **Observed Arguments:** 'pt, range, "BaseWorker"'

### `BestTargetInSquadSight()`
- **Observed Arguments:** '"Unit"', 'class'

### `BestTargetNoFlyers()`

### `BuildUnit()`
- **Observed Arguments:** '"Dragons_GreenDragon", .pos + Point(233, 351', '"Dragons_RedDragon", .pos + Point(220, 375', 'cmdparam, ptExit, this.player', 'cmdparam, ptExit, .player', '"Forester_Worker", .GetNearestEntityPoint(EntityPointEnter, .pos'

### `CalculateDamage()`
- **Observed Arguments:** 'DamageExplosive, o, CalculateSplash(.explosive_damage, dist, .meteor_splash_radius', 'this, enemy, .damage, enemy.armor', 'this, u, .damage, u.armor', 'me, enemy, me.damage, enemy.armor', 'dark_rider, .proj_target, .proj_owner.damage, .proj_target.armor'

### `CalculateDirectDamage()`
- **Observed Arguments:** '.proj_owner, .proj_target, dmg', 'me, enemy, dmg', '.starstorm_owner, o, .starstorm_owner.starstorm_dmg_per_sec + .starstorm_owner.AsUnit.GetEffectParam("item_starstorm_bonus", 1', 'this, u, .caltrop_damage', 'this, enemy, dmg'

### `CalculateSplash()`
- **Observed Arguments:** 'damage_orig, dist, splash_radius'

### `CallAIHelper()`
- **Observed Arguments:** '"aih_forester_cast_allseeingeye.vs", gaika_base, sleep_time', '"aih_heal.vs", gaika_base, sleep_time', '"aih_prep_move.vs", 0', '"aih_fight.vs", sleep_time', '"aih_attack_all.vs", target_gaika, sleep_time'

### `CanAttack()`
- **Observed Arguments:** 'objTarget', '.ht_target', '.the_target', 'target', 'u'

### `CanBackstab()`
- **Observed Arguments:** 'objTarget.AsUnit('

### `CanJoin()`
- **Observed Arguments:** 'a'

### `CannotDie()`

### `CantBeHealed()`

### `CantMove()`

### `Chain()`
- **Observed Arguments:** 'oParam', 'this'

### `ChangeScriptClass()`
- **Observed Arguments:** '.reequip_class1, false, true', '"Human_Oracle", true, true', 'classes[i], true, false', '.reequip_class2, false, true', '"Rat", true, false'

### `Choose()`
- **Observed Arguments:** '"Run", ListFolderEx("data/subai", ".vs"'

### `ChooseBuildlist()`
- **Observed Arguments:** 'nPlayer, build_lists, base_level, suggest'

### `ChooseRandom()`
- **Observed Arguments:** 'strTypes'

### `ClassPlayerObjs()`
- **Observed Arguments:** '"Human_Townhall,Human_TradePost", .player, true', '"Object", nPlayer, true', '"Darkling_Spirit", player, false', '"BaseShadeHouse", .player, false', '"Forester_WhiteWolf", me.player, true'

### `Clear()`

### `ClearCommands()`

### `ClearCustomAttackAnim()`

### `ClearDead()`

### `ClearDebug()`

### `ClearSelection()`
- **Observed Arguments:** '.player'

### `CmdCount()`

### `CmdDisable()`
- **Observed Arguments:** '"Learn_new_skill_ind"', '"upgrade_DarklingCrystalSpire"', '"upgrade_DarklingEmberTower"', '"upgrade_EntanglingTower"', '"upgrade_DarklingMagmaTower"'

### `CmdEnable()`
- **Observed Arguments:** '"Learn_new_skill_ind"', '"Develop_" + result, 26 + cmd', '"Leave_Crystal_Tower", .GetCmdPos("Crystal_Tower"', 'result, 26 + cmd', '"Unburrow", .GetCmdPos("Burrow"'

### `ColonyGuards()`
- **Observed Arguments:** 'tgt'

### `Color()`
- **Observed Arguments:** 'iRed, iGreen, iBlue'

### `ColorBlue()`
- **Observed Arguments:** '.clr_current', '.clr_end'

### `ColorGreen()`
- **Observed Arguments:** '.clr_current', '.clr_end'

### `ColorRed()`
- **Observed Arguments:** '.clr_current', '.clr_end'

### `Contains()`
- **Observed Arguments:** '.proj_target', 'heroes[i]'

### `ControllableObjs()`
- **Observed Arguments:** '.player, sClass'

### `CopyUnit()`
- **Observed Arguments:** 'u'

### `Count()`

### `CreateFeedback()`
- **Observed Arguments:** '"data/particles/PainChannelingFairy.part.xml", this, time, true', '"data/particles/Darkling_Born.part.xml", .pos, 1000', '"data/particles/LeapAttack.part.xml", this, 400, true', '"data/particles/PainChannelingFairy.part.xml", this, .pain_channeling_time, true', '"data/particles/Summon.part.xml", u, .reequip_feedback_time, true'

### `CreateFeedbackForPlayer()`
- **Observed Arguments:** '"Coin", other.pos, 1200, .player', '"CoinParticle", this, true, oAttacker.player', '"CoinParticle", other.pos, .player', '"Coin", this, 1200, true, oAttacker.player'

### `CreateFeedbackPlayerColor()`
- **Observed Arguments:** '"data/particles/ColonyCaptureTiny.part.xml", .pos-Point(70, 240', '"data/particles/ColonyCapture.part.xml", .pos-Point(70, 240'

### `CreateForesterBuildAnimation()`
- **Observed Arguments:** 'this'

### `CreateParticleFlow()`
- **Observed Arguments:** '.gem_flow, this, hall, .gem_flow_delay', '"ParticleFlow", this, b.pos, b.radius, 100', '.build_flow_obj, hall, .pos, .radius, .flow_creation_delay', 'strFlowUsed, this, hall, .gold_flow_delay', '.build_flow_obj, .townhall, .pos, .radius, .flow_creation_delay'

### `CreateParticleSystem()`
- **Observed Arguments:** '"AllSeeingEye_Building", this', '"HauntParticleSystem"', '"Data/Particles/Heal.part.xml", this', '"Data/Particles/Heal.part.xml"', '"data/particles/PainLink.part.xml"'

### `CreatePermanentFeedback()`
- **Observed Arguments:** '"AllSeeingEye", u', '"data/particles/FireArrow.part.xml", this', '"data/particles/SpiritTrail.part.xml", .AsUnit(', '"data/particles/FlareProjectile.part.xml", this'

### `CreateProjectile()`
- **Observed Arguments:** 'u, .projectile_class, .projectile_dist, .projectile_angle / 2', 'u, .projectile1, 30, 0', 'targetr, .proj_owner.projectile_class', 'u, "Forester_Overlord_VenomRainProjectile"', 'target, "Forester_SharpshooterGasShot"'

### `CreateProjectileFromPt()`
- **Observed Arguments:** 'u, h.frostarrows_minor_projectileclass, ptPos', 'u, .projectile_class, ptProjPos', 'this, .healprojectile, pt'

### `CreateRandomItem()`
- **Observed Arguments:** 'cost, slot, strSlotType, "", ""', 'cost, j, strSlotType, "", ""', 'item_cost, 0, "", heroes[rand(heroes.count', 'item_cost, 0, "", "", ""', '250+rand(750'

### `CreateShortcutIcon()`
- **Observed Arguments:** 'GetFromStr(cmdparam, "Skill"', 'skill, GetFromStr(GetCmdParam("Develop_"+skill'

### `Damage()`
- **Observed Arguments:** '.caster, damage, false', '.reserved_obj0, .reserved_obj0.haunt_building_damage_per_sec * times_to_damage, false', '.proj_owner, damage, true', 'me, CalculateDamage(me, enemy, me.damage * (100 + GetClassInt("Human_Pikeman", "damage_bonus_militia"', '.proj_owner, damage_carried, false'

### `DamageWithNoAttacker()`
- **Observed Arguments:** 'GetClassInt("Human_BattleAngel", "lightningstorm_damage"', 'param1/2', 'dif/me.health_lost_factor', '1', 'health*(100-h.GetEffectParam("item_soullink_bonus", 1'

### `DamageWithNoAttackers()`
- **Observed Arguments:** 'o[i].health'

### `DecRes()`
- **Observed Arguments:** 'player, ResGlory,\tGetCost(cmdcost, ResGlory', 'player, ResSupport, .support_points', 'player, ResGold,    GetCost(cmdcost, ResGold', 'player, ResGems,\t\tGetCost(cost, ResGems', '.player, ResGold, GetCost(cmdcost, ResGold'

### `Deselect()`

### `DestLockPossible()`
- **Observed Arguments:** 'this, pt', 'uRanger, pt'

### `DetachArmy()`

### `DetachFrom()`
- **Observed Arguments:** '.hero'

### `DevelopSkill()`
- **Observed Arguments:** 'cmdparam, 0', 'cmdparam, GetCost(cmdcost, SkillLevel'

### `Diff()`
- **Observed Arguments:** 'gaikaBest, true', 'false'

### `DiplGetCeaseFire()`
- **Observed Arguments:** '.player, i', 'player, .player', 'player, nPlayer'

### `DiplGetShareView()`
- **Observed Arguments:** '.player, i'

### `Dist()`
- **Observed Arguments:** '.mine.hatch3.GetNearestEntityPoint(EntityPointExit , .dest', '.center', 'pt2', 'target.pos', 'launch_pt'

### `DistTo()`
- **Observed Arguments:** 'ptDest', 'src', '.center', 'u', '.unit_to_attack'

### `DoneAddColonyGuard()`

### `DropDead()`

### `DropItem()`
- **Observed Arguments:** 'item, pt', '.GetItem(0', 'gem, RandomPoint(.pos, 40, 10', 'item, pt_to_drop', 'u.GetItem(i'

### `EnableHeroSpecials()`
- **Observed Arguments:** 'true', 'false'

### `EndGame()`
- **Observed Arguments:** 'player, true'

### `EnemiesInSquad()`

### `EnemyObjs()`
- **Observed Arguments:** 'oTarget.player, "Catapult"', '.player, "BaseGameObject", true', '.player, "Hero", false', '.player, "Object", true', 'h.player, "Unit", false'

### `EnemyObjsInRange()`
- **Observed Arguments:** 'u, "Forester_Spirit", 10, true', 'this, "Unit", .range, false', '.proj_owner, "BaseGameObject", .proj_owner.range, true', 'this, "BaseGameObject", .range, true', 'this, "Unit", .radius + 700, true'

### `EnemyObjsInSight()`
- **Observed Arguments:** 'this, "Human_Monk_HealProjectile", true', 'this, "Unit", false', 'this, "Unit", true'

### `EnemyToFollow()`
- **Observed Arguments:** 'follow_pos, .GetSight(', 'follow_pos, follow_range'

### `EnvReadInt()`
- **Observed Arguments:** 'nPlayer, "ColonySpecialTeleportY"', 'nPlayer, "ColonySpecialY"', '.player, "Nomads_Bazar"', 'nPlayer, "StrategyRequestReinforce"', 'nPlayer, "StrategyRequestMonks"'

### `EnvReadObj()`
- **Observed Arguments:** 'nPlayer, "endangered"', '.player, "colony"', 'nPlayer, "lastcaptured"'

### `EnvReadString()`
- **Observed Arguments:** 'player, strKey', '.player, strKey', 'o.player, "upgrade_upgrade_Nightweb"', 'oExecutor, "build_area"', '"/ShowDebugInfo"'

### `EnvWriteInt()`
- **Observed Arguments:** '.player, "ColonySpecialX", central_obj.pos.x', 'nPlayer, "endangeredtime", GetTime', '.player, "/HumanGoldMineEntity_Y", 0', 'nPlayer, "StrategyDarkMageRequest", 0', '.player, "Nomads_Bazar", EnvReadInt(.player, "Nomads_Bazar"'

### `EnvWriteObj()`
- **Observed Arguments:** 'nPlayer, "colony", oColony', '.player, "colony", gaikaBest.GetCentralObj', '.player, "colony", invalid_obj', 'player, "endangered", oColony', 'nPlayer, "lastcaptured", oColony'

### `EnvWriteString()`
- **Observed Arguments:** 'id, o.class', 'id, cur + "," + o.class', 'id, "***dead****"', 'this, "upgrade_status", "in progress"', '.player, strKey, ""'

### `Erase()`

### `ExecCmd()`
- **Observed Arguments:** '"ElectrostaticCocoon", true', '"move", builder.pos, true', '"attack", tgt.pos, true', '"Recharge", true', '"follow", this, true'

### `ExecDefaultCmd()`
- **Observed Arguments:** '.rally_object.pos, .rally_object.GetRallyTargetObj(', 'objRally.pos, objRally.GetRallyTargetObj('

### `ExecuteScript()`
- **Observed Arguments:** 'cmdparam', 'script'

### `ExistEffect()`
- **Observed Arguments:** '"fog_strike", this', '"mind_blend", fairy', '"salvation", .salvation_altar', '"guardianspirit"', '"item_forced_empathy_bonus"'

### `ExploreAll()`
- **Observed Arguments:** '.player'

### `Face()`
- **Observed Arguments:** '.worker_attacker', 'ptDest', 'u', 'u.pos+u.GetDir', '.new_building.pos'

### `FilterAIValue()`
- **Observed Arguments:** '3, true'

### `FilterClass()`
- **Observed Arguments:** '"Building"', '"Human_Monk"', '"Unit"', 'aHeroes[i]', '"Forester_Ranger,Human_Longbowman,Darkling_Disciple"'

### `FilterClosest()`
- **Observed Arguments:** 'obj_to_defend.pos, 1', '.pos, .global_increase_count', '.pos, 4', 'h.pos, 1', '.pos, .reequip_count-1'

### `FilterCommand()`
- **Observed Arguments:** '"idle,follow"', '"idle,move_cmd,follow"', '"gather_gems"', '"idle,move_cmd"', '"idle,follow,move_cmd"'

### `FilterEffect()`
- **Observed Arguments:** '"curse"'

### `FilterRace()`
- **Observed Arguments:** '"Darklings", false'

### `FilterUnderHealth()`
- **Observed Arguments:** '300'

### `FilterUnderHealthPerc()`
- **Observed Arguments:** 'GetClassInt("Human_WitchQueen", "consternating_touch_health"', '40', '100', '65'

### `FindHighestValue()`
- **Observed Arguments:** 'true,true', 'true, false', 'false, false'

### `FindItem()`
- **Observed Arguments:** '"lifegem"'

### `FindPassablePoint()`
- **Observed Arguments:** 'cannon.load_point, cannon.pos, 15'

### `FinishSummon()`
- **Observed Arguments:** 'ol', 'olResurrected'

### `FloatingText()`
- **Observed Arguments:** "Translate('[[]]-[[]]'", 'Translate("[[]]-[[]]"', 'Translate("[[]]+[[]]"'

### `FocusObject()`
- **Observed Arguments:** 'oStatue', 'newunit', 'this'

### `FormAcceptMove()`

### `FormKeepMoving()`
- **Observed Arguments:** '1000'

### `FriendlyObjs()`
- **Observed Arguments:** '.player, .reequip_class1, false', '.player, .reequip_class2, false', '.player, "Hero", false', '.player, "Human_GoldMine", true', '.player, "Forester_GoldMine", true'

### `FriendlyObjsInRange()`
- **Observed Arguments:** 'this, "Unit", .GetSight(', 'this, "Unit", .radius, true', 'this, "Unit", .radius + 80, false'

### `FriendlyObjsInSight()`
- **Observed Arguments:** 'this, "Unit", false', 'this, "Military", true'

### `GetAILog()`
- **Observed Arguments:** '"", .player'

### `GetAllItemsFrom()`
- **Observed Arguments:** 'other'

### `GetAnim()`

### `GetAnimDirs()`
- **Observed Arguments:** 'AnimSpecial1', 'AnimAttack'

### `GetAnimDuration()`
- **Observed Arguments:** '3', '2', 'AnimSpecial1', 'AnimScared', '1'

### `GetAnimFrame()`

### `GetAnimFrames()`
- **Observed Arguments:** 'AnimWalk1'

### `GetAnimWalkDist()`
- **Observed Arguments:** '1', 'AnimAttack1', 'AnimWalk2'

### `GetArmiesCount()`
- **Observed Arguments:** '.player'

### `GetArmy()`
- **Observed Arguments:** 'selu', 'u', 'lasttarget', '.player, i', 'this'

### `GetAttackTargetGaikas()`
- **Observed Arguments:** 'this, gaika, target_gaika_search_dist, \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t2000,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t1000,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t10,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t7000,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\trandom_range', 'this, gaika_base, target_gaika_search_dist, \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t2000,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t1000,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t10,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t7000,  \n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\trandom_range'

### `GetBuildings()`
- **Observed Arguments:** 'nPlayer', '.player'

### `GetCannotAttackFlag()`

### `GetCastPoint()`
- **Observed Arguments:** '.pos, 500, ol'

### `GetCentralObj()`

### `GetClassDisplayName()`
- **Observed Arguments:** '"Forester_Townhall", false', '"Human_Townhall", false', '"Darkling_Townhall", false'

### `GetClassInt()`
- **Observed Arguments:** '"Darkling_TowerUpgrade_Crystal", "hue_start"', 'strTownhallClass, "maxhealthafterlevel2"', 'GetFromStr(cmdparam, "MagicAreaClass"', '"Forester_Shaman", "fatigue_damage"', '"Nomad_Townhall", "plunder_area"'

### `GetClassStr()`
- **Observed Arguments:** 'cmdparam, "cost"', 'class_to_create, "cost"', 'sCmdParam, "cost"', 'cmdparam, "ritual_unit_class"', 'class, "cost"'

### `GetCmdEnable()`
- **Observed Arguments:** 'strDev'

### `GetCommandDisplayName()`
- **Observed Arguments:** '"upgrade_ForesterLevel1"', '"upgrade_HumanLevel3"', '"upgrade_DarklingLevel3"', '"upgrade_HumanLevel1"', '"upgrade_DarklingLevel1"'

### `GetConst()`
- **Observed Arguments:** '"HumanChampionEquipmentItemCostMin"', '"PotionDropPromPerPop"', '"DarklingGoldFlowBonus"', '"MaxForesterGoldMineWorkers"', '"DropCommonItemForHeroPromPerPop"'

### `GetCorpses()`
- **Observed Arguments:** 'pos, GetClassInt(.class, GetFromStr(cmdparam, "RadiusStaticInt"', 'pt, 50', 'pt, .resurrect_range', 'ptTarget, 50', 'ptTarget, GetClassInt("Darkling_Empath", "resurrect_range"'

### `GetCost()`
- **Observed Arguments:** 'cmdcost, ResGems', 'cmdcost, ResGlory', '.cost, ResSupport', 'cost, ResGems', '.cost, ResGold'

### `GetDefRallyPoint()`

### `GetDir()`

### `GetDisabledSpecial()`

### `GetEffectParam()`
- **Observed Arguments:** '"item_absorbsoul_bonus", 1', '"item_consternation_bonus", 1', '"item_reincarnate_bonus", 1', '"item_werewolf_bonus", 1', '"item_flank_bonus", 1'

### `GetEnemiesInSquadSight()`

### `GetEnemyCannotTargetFlag()`

### `GetEnemyTowers()`
- **Observed Arguments:** '.player'

### `GetEnemyUnits()`
- **Observed Arguments:** 'nPlayer', 'player', '.player'

### `GetEnterPoint()`
- **Observed Arguments:** 'this'

### `GetEntityPointByIndex()`
- **Observed Arguments:** '1, 0', 'cmdparam, EntityPointFramework2, i, pos', '"framework2", EntityPointEnter, 0, pt', 'EntityPointFramework2,i', 'sFrameworkClass, EntityPointEnter, 0, pt'

### `GetEntityPointsCount()`
- **Observed Arguments:** 'EntityPointFramework2', 'EntityPointFrameworkWork', 'EntityPointFramework1', 'EntityPointExit', 'cmdparam, EntityPointFramework1'

### `GetExitPoint()`
- **Observed Arguments:** '.rally_object.pos', 'target_point', '.pos'

### `GetFriendlyUnits()`
- **Observed Arguments:** '.player'

### `GetFromStr()`
- **Observed Arguments:** 'cmdparam, "SettlementPoint"', 'cmdparam, "DeadObjects"', 'cmdparam, "NoReplaceSelection"', 'cmdparam, "FriendlyObjects"', 'cmdparam, "Class"'

### `GetFromStrToEOL()`
- **Observed Arguments:** 'cmdparam, "ExecuteScript"'

### `GetGAIKA()`
- **Observed Arguments:** 'o'

### `GetGaika()`
- **Observed Arguments:** 'selb.pos', 'Point(EnvReadInt(.player, "enemiessightedx"', 'oBase.pos', 'GaikaTypeBase, nPlayer, i', 'GaikaTypeColony, nPlayer, i'

### `GetGaikaCount()`
- **Observed Arguments:** 'GaikaTypeColony, nPlayer', 'GaikaTypeBase, .player', 'GaikaTypeBase, nPlayer'

### `GetHeight()`

### `GetIllusionFlag()`

### `GetIndependentClassValue()`
- **Observed Arguments:** '.independent_unit_2', '.independent_unit_1'

### `GetIndependentGroupName()`

### `GetItem()`
- **Observed Arguments:** 'i', '(slot + i', 'slot', 'j'

### `GetLayersZOffset()`

### `GetLog()`
- **Observed Arguments:** '"<Micro>"', '"<Strat>"', '"<Helper>"'

### `GetMMItemSpawnPoint()`
- **Observed Arguments:** '.AsBuilding, invalid_obj', '.AsBuilding, ol[0]'

### `GetMana()`
- **Observed Arguments:** '.SkillName(i + 1', 'cmd', '"Deep_Gold_Mine"', 'cmdname', 'cmdid'

### `GetManaCost()`
- **Observed Arguments:** 'cmd', 'cmdname', 'cmdid', '"Deep_Gold_Mine"'

### `GetMapRect()`

### `GetMaxEnergy()`

### `GetMaxHealth()`

### `GetNamedObj()`
- **Observed Arguments:** 'TargetArea'

### `GetNearAllyGaikas()`
- **Observed Arguments:** 'base_gaika, .player', 'gaika, .player'

### `GetNearEnemiesCount()`
- **Observed Arguments:** '.player, 1, 50', 'nPlayer, 1, 50'

### `GetNearEnemiesValue()`
- **Observed Arguments:** 'nPlayer, 1'

### `GetNearGoldDeposit()`
- **Observed Arguments:** 'nPlayer'

### `GetNearTargetGaikas()`
- **Observed Arguments:** 'nPlayer, tries, 0, 0, 0, 1, 0', 'nPlayer, 2+tries, 0, 0, 0, 1, 0'

### `GetNearestEntityPoint()`
- **Observed Arguments:** 'EntityPointDefaultRally,ptTarget', 'EntityPointEnter, well.pos', 'EntityPointSettlementSpecial1, .pos', 'EntityPointExit, ptLadder', 'EntityPointExit, gemsdeposit.pos'

### `GetNoRandomItemFlag()`

### `GetNotificationText()`
- **Observed Arguments:** '"unit target only"', '"enemy target only"', '"unit out of range"', '"Unit cant be mind controlled"', '"Cannot Plant"'

### `GetNumStates()`

### `GetObjList()`

### `GetObjsInCircle()`
- **Observed Arguments:** '.pos, speed3, "Unit"', 'pos, GetConst("ForesterMagicWellRange"', '.pos, .radius + 20, "Hero"', '.pos, GetConst("ForesterMagicWellRange"', 'pos, nRadius, "BaseGoldDeposit"'

### `GetPadLayer()`

### `GetPathLen()`
- **Observed Arguments:** 'ptEnter, base_building.GetNearestEntityPoint(EntityPointExit, ptEnter', 'gold_mine.GetNearestEntityPoint(EntityPointEnter, base_building.pos', 'gold_deposit.pos, base_building.GetNearestEntityPoint(EntityPointExit, gold_deposit.pos', 'gold_mine.GetNearestEntityPoint(EntityPointExit, base_building.pos'

### `GetProcessedRolloverDesc()`
- **Observed Arguments:** 'cmdparam'

### `GetRadius()`
- **Observed Arguments:** 'cmdparam'

### `GetRandomItemCost()`
- **Observed Arguments:** '.player, SupportCost'

### `GetRandomPointInArea()`
- **Observed Arguments:** 'TargetArea'

### `GetRange()`

### `GetRes()`
- **Observed Arguments:** 'townhall.player, ResGems', '.player, ResSupport', 'player, ResSupport', 'townhall.player, ResGold', '.player, ResGlory'

### `GetResLimit()`
- **Observed Arguments:** 'townhall.player, ResGems', 'townhall.player, ResGold', 'nPlayer, ResSupport', 'well.player, ResGems', '.player, ResGold'

### `GetRunPosition()`
- **Observed Arguments:** '.pos, -1, 30, q, false'

### `GetSelection()`

### `GetSettlement()`
- **Observed Arguments:** 'Target'

### `GetShadowLayer()`

### `GetSight()`

### `GetSkillNumber()`

### `GetSlotType()`
- **Observed Arguments:** 'rand(4', 'slot'

### `GetState()`

### `GetStillFrame()`

### `GetSummonPt()`
- **Observed Arguments:** '"Forester_WhiteWolf", .last_passable_pos, 200, .player', '"Forester_WhiteWolf", target.pos, 200, .player', '"Forester_WhiteWolf", target.AsUnit.last_passable_pos, 200, .player', '.class, pt, oShelter.radius + 200, 0', '"Forester_WhiteWolf", .pos, 200, .player'

### `GetTerrainHeight()`
- **Observed Arguments:** 'pt'

### `GetTime()`

### `GetTowers()`
- **Observed Arguments:** '.player'

### `GetUnexploredPoint()`
- **Observed Arguments:** '-1'

### `GetUnits()`
- **Observed Arguments:** 'nPlayer', '.player'

### `GetVisible()`

### `GetVisibleDir()`
- **Observed Arguments:** 'this'

### `GetVisionTranslucency()`

### `GiveItem()`
- **Observed Arguments:** 'item, other'

### `Goto()`
- **Observed Arguments:** 'pt, nRadius + 1500 , 1020, false, -1', 'pt, nRadius + .shelter_radius, 300, false, -1', 'ptGoto, 100, 2000, true, 0', 'pt, 0, 2000, false,0', 'u.pos, 600, 0'

### `GotoAttack()`
- **Observed Arguments:** 'that1, 500, false, 300', 'target, 500, false, 300', '.reserved_obj5, 200, true, 1000', 'u, 1500, true, -1', 'u, 1000, false, delay'

### `GotoEnter()`
- **Observed Arguments:** 'goldmine.pos, 200, 2000, false, -1', 'ptEnter, 0, 1000, false, -1', 'pt, 0, 1000, false, -1', 'pt, 0, 2000, true, 0', 'pt, 0, 2000, false, -1'

### `GotoEntityPoint()`
- **Observed Arguments:** 'bdNew, EntityPointMeleeAttack, 300, false, -1', 'goldmine, EntityPointEnter, 500, false, -1'

### `GotoForm()`
- **Observed Arguments:** 'pt, 0, 2000, true', 'pt,500,5000,false', 'u,.range,5000,false', 'pt, 0, 1000, false', 'other, 250, 2000, true'

### `GotoStraight()`
- **Observed Arguments:** 'oFramework.GetEntityPointByIndex(EntityPointExit,0', 'ptRemember, false', 'pt, true', 'ptEdge, false', 'oFramework.GetEntityPointByIndex(EntityPointFrameworkWork, nPoint'

### `Group()`
- **Observed Arguments:** 'GroupName', 'guards_name', 'group_name', 'sGroupName'

### `GuardToSpawn()`

### `HasAnim()`
- **Observed Arguments:** 'AnimDie + 1', 'AnimSpecial1', '.dying_anim', 'AnimScared', 'AnimFall'

### `HasCommand()`
- **Observed Arguments:** '"appear"', '"build_far_from_townhall"', '"spawn"', '"build_crystal_tower"'

### `HasPath()`

### `HasUpgradeInQueue()`

### `Heal()`
- **Observed Arguments:** '.heal_amount', '1', '100000, "Heal_Sound_"', 'damage * .GetEffectParam("item_werewolf_lifesteal_bonus", 1', '.skill_heal_amount, "Heal_Sound_"'

### `HealthPerc()`
- **Observed Arguments:** '.player'

### `HeroesDevelopment()`
- **Observed Arguments:** '"", nPlayer, h, level'

### `Highlight()`

### `ISRestoration()`
- **Observed Arguments:** 'ptDest, .player'

### `Idle()`
- **Observed Arguments:** '2000'

### `InMap()`
- **Observed Arguments:** 'new_pos', 'ptNewPos'

### `InRange()`
- **Observed Arguments:** 'u'

### `InRect()`
- **Observed Arguments:** 'GetMapRect(', 'mrc', 'map_rect', 'GetMapRect', 'rc'

### `IncRes()`
- **Observed Arguments:** 'player, ResGlory,\tGetCost(cmdcost, ResGlory', '.player, ResGlory, GetConst("Glory_PickItem"', 'townhall.player, ResGold, amount', '.player, ResGlory, 1 * ResGloryFactor', 'player, ResGlory, GetCost(cmdcost, ResGlory'

### `IncResNoLimit()`
- **Observed Arguments:** '.player, ResSupport, GetCost(u.cost, ResSupport', '.player, ResSupport, GetCost(dragon.cost, ResSupport', 'that2.player, ResSupport, GetCost(that2.cost, ResSupport', '.player, ResSupport, GetCost(new_unit.cost, ResSupport', '.player, ResSupport, GetCost(newunit.cost, ResSupport'

### `InsertCommand()`
- **Observed Arguments:** '"stun"', '"dichotimize_split", new', '"move", pt + ptVector', '"init_meteors"', '"appear"'

### `Int()`
- **Observed Arguments:** 'sqrt(ptDir.x * ptDir.x + ptDir.y * ptDir.y', 'fZ', 'fY'

### `Intersect()`
- **Observed Arguments:** 'ObjsInCircle(ptTarget, h.confuse_radius, "Unit", false', 'ObjsInSight(this, "Building", true', 'ObjsInRange(this, "Forester_Shaman", .GetRange(', 'ObjsInSight(this, class, true', 'Union(ObjsInCircle(tgt.pos, radius, "Unit", false'

### `IntoRect()`
- **Observed Arguments:** 'GetMapRect(', 'GetMapRect', 'rc'

### `IsAlive()`

### `IsBuilt()`

### `IsCharm()`

### `IsCmdDisabled()`
- **Observed Arguments:** 'aHeroesBuildList[i], nPlayer'

### `IsDarkMageVictim()`

### `IsDead()`

### `IsEmpty()`

### `IsEnemy()`
- **Observed Arguments:** 'objTarget', 'hero', 'oTarget', 'obj', 'o'

### `IsEnemyValidToFollow()`
- **Observed Arguments:** '.reserved_obj5.AsUnit('

### `IsExecutingPointCommand()`

### `IsFlagSet()`
- **Observed Arguments:** 'u.user_flags1, u.cant_be_stunned', 'other.user_flags1, other.to_be_fatigued', 'u.user_flags1, u.to_be_fatigued', 'other.user_flags1, other.to_be_vitalized', 'u.user_flags1, u.to_be_vitalized'

### `IsGhost()`

### `IsHeirOf()`
- **Observed Arguments:** '"Darkling_Spirit"', '"Nomad_Plunderer"', '"Hero"', '"BaseTownBuilding"', '"BaseWorker"'

### `IsHeroArmyFull()`

### `IsHidden()`

### `IsInAir()`

### `IsIndependentGuardian()`

### `IsInterruptableCommand()`
- **Observed Arguments:** 'u', 'ol[i]', 'o'

### `IsInvulnerable()`

### `IsLocked()`

### `IsMagicExposedHit()`

### `IsPassable()`
- **Observed Arguments:** '.pos', 'ptDest', 'golddeposit.pos + ptVector', 'pt + ptVector', 'ptDir'

### `IsPassableToPlace()`
- **Observed Arguments:** 'bdNew.class, bdNew.pos, this', '.new_building.class, .new_building.pos, this', '.class, .pos, olWorkers', 'cmdparam, pt, this'

### `IsPassableToPlaceByMovingUnits()`
- **Observed Arguments:** 'cmdparam, pos, nPlayer', '"framework2", pt, nPlayer', '"framework1", pt, nPlayer', 'cmdparam, pos, objs[0].player', 'cmdparam, pos, oExecutor.player'

### `IsPointInArea()`
- **Observed Arguments:** 'u.pos, target_area', 'pos, sArea'

### `IsPointInside()`
- **Observed Arguments:** 'pt - b.pos - Point(0, height'

### `IsPtRevealed()`
- **Observed Arguments:** 'ptTarget, .player'

### `IsRanged()`

### `IsRecharging()`
- **Observed Arguments:** 'cmdname', 'cmdid', 'name'

### `IsRevealed()`
- **Observed Arguments:** '.player'

### `IsSetBlockCommand()`

### `IsSkillAvailable()`
- **Observed Arguments:** '"Consternating_Touch"', '"Reincarnate"', '"Mind_Blend"', '"PainLink"', '"Thorns"'

### `IsSkillDeveloped()`
- **Observed Arguments:** '"Blood_Lust"', 'GetFromStr(cmdparam, "Skill"', '"Mind_Blend"', '"Bazaar"', '"MagicExposure"'

### `IsSkillMaxCharged()`
- **Observed Arguments:** '"Plant_Beast"', '"Forester_Overlord"', '"Cactus_Trap"'

### `IsSkillReady()`
- **Observed Arguments:** '"GuardianSpirit"', '"Consternating_Touch"', '"SoulBurn"', '"MindBlaze"', '"Crystal_Tower"'

### `IsSpiritualized()`

### `IsUncontrollable()`

### `IsUpgradeAvailable()`
- **Observed Arguments:** '.player, "upgrade_Nightfall"', 'me.player, "upgrade_Clodhopper_Strength_Training"', '.player, "upgrade_DeathBlow"', 'u.player, upgrade_Vitalize', '.player, "upgrade_Moon_Blade"'

### `IsUpgradeInProgress()`
- **Observed Arguments:** '.player, "upgrade_Advanced_Bowmaking"'

### `IsValid()`

### `IsValidForArrowSplit()`
- **Observed Arguments:** 'u, targetr, false', 'u, targetl, true', 'u, tgt, true', 'u, tgt, false'

### `IsValidTarget()`
- **Observed Arguments:** 'src', 'target', 'u', '.plant_target', 'other'

### `IsWeakened()`

### `JoinWith()`
- **Observed Arguments:** 'a'

### `KillCommand()`

### `LastAttacker()`

### `Len()`

### `LevelSkillsCount()`
- **Observed Arguments:** '3', '2', '1'

### `MakeUpgradeAvailable()`
- **Observed Arguments:** '.player, cmdid'

### `MapObjErase()`

### `MeteorSetPos()`
- **Observed Arguments:** 'ptPos', '.start_pt + ptDir'

### `MoveTo()`
- **Observed Arguments:** 'pt, 200', 'ptTarget, 1000', 'ptTarget, small_army_approach', 'target_gaika.center, 400', 'area.pos, 200'

### `ObjFromPoint()`
- **Observed Arguments:** 'pos'

### `ObjsInCircle()`
- **Observed Arguments:** 'golddeposit.pos, 50, "Human_GoldMine", true', '.pos, splash_radius+250, "BaseGameObject", false', '.pos, .radius+20, "Unit", false', '.builder_mine.pos, GetConst("TradePostBuildDistance"', 'pos, GetClassInt(.class, GetFromStr(cmdparam, "RadiusStaticInt"'

### `ObjsInRange()`
- **Observed Arguments:** 'this, .independent_unit_2, .init_search_for_guardians_rad, true', 'this, "BaseGemsDeposit", nSeekRange, true', 'this, "Darkling_TowerUpgrade_Magma", 10, true', 'pos, cmdparam, "BaseGemsDeposit", GetConst("TradePostBuildDistance"', "this, 'Forester_Spirit', 3, true"

### `ObjsInRect()`
- **Observed Arguments:** 'GetMapRect ,"Independent_Settlement", false', 'GetMapRect, "Independent_Settlement", false'

### `ObjsInSight()`
- **Observed Arguments:** 'this, "Forester_Cactus_Trap", true', 'this, "Forester_Shaman", true', 'this, "Human_HeavyCavalry", false', 'this, "Darkling_SoulWatcher", true', 'this, "Unit", true'

### `OnBuildingDeathMoment()`

### `ParseStr()`
- **Observed Arguments:** 'cmds, cmds', 'content, content'

### `PassablePointNear()`
- **Observed Arguments:** '.pos, 30, 25, false', 'pt, .forester_overlord_radius*2, .forester_overlord_tries, true', 'pt, 40, 10, true', '.pos, 2 * .sight / 3, .plant_cactus_tries, true', '.init_pos, .area_radius, .pass_point_tries, false'

### `PassableSegment()`
- **Observed Arguments:** '.pos, .pos + ptDir, .check_passable_dist', '.pos, ptDest, .move_distance'

### `PathTo()`
- **Observed Arguments:** 'target, 60, 40'

### `Place()`
- **Observed Arguments:** '"Forester_Airshield", .pos, .player', '"Trolls_SmallTrollFlying", .pos + ptDir, .player', '"Darkling_GoldSpirit", pt, .player', '"Forester_GrayWolf", pt, .player', '"Nomads_Fake_Queuer", .pos, .player'

### `PlacePassability()`

### `PlacePassableBuilding()`
- **Observed Arguments:** 'cmdparam, pt, .player', 'cmdparam, pt, player'

### `PlayAnim()`
- **Observed Arguments:** '3', 'AnimSpecial2, .pos', '20', '2, .pos + ptDir', '1'

### `PlayAnimRandomly()`
- **Observed Arguments:** '-.constantly_idle_played, .check_for_target_time + rand(100', 'AnimIdle, 2000, 10', '-.constantly_idle_played, 1900 + rand(100', '-.constantly_idle_played, 400 + rand(100', 'AnimIdle, n2, 10'

### `PlaySound()`
- **Observed Arguments:** 'u.pos, "assets/sounds/HeroSkills/Human BattleAngel/BattleAngel_LightningShield.wav"', '.proj_owner.pos, .proj_owner.life_steal_sound', '.pos, "Data/Sound Entities/Human_Tower_Attack.xml"', 'pt, "assets/sounds/HeroSkills/Forester Sharpshooter/Sharpshooter_FogStrike.wav"', '.pos, "assets/sounds/HeroSkills/Forester Queen/Forester_ReviveWolves.wav"'

### `Point()`
- **Observed Arguments:** '0, nRadius', 'dir.y, -dir.x', '-ptDirOrg.x, -ptDirOrg.y', 'ptVector.x, 0', 'Int(fX'

### `Pos()`
- **Observed Arguments:** '" +  ", " +  "'

### `PrintBuildlists()`
- **Observed Arguments:** 'this'

### `PrintSpendingQueue()`
- **Observed Arguments:** '.player'

### `Progress()`
- **Observed Arguments:** '(time + cur_time', '.cmddelay', 'd', 'time, d, UpgradeFinishTime(.player, "upgrade_Advanced_Bowmaking"'

### `PutItem()`
- **Observed Arguments:** 'item, target'

### `RallyPointCreated()`
- **Observed Arguments:** '.rally_object'

### `RandomPoint()`
- **Observed Arguments:** '.dragon_townhall.pos, 500, 5', '.pos, 500, 5', 'ps.pos, 50, 8', 'b.pos, b.radius, 8'

### `RegSubObj()`
- **Observed Arguments:** 'owner.building_upgrade', '.building_upgrade', '.hatch3', 'oBuildAnim', '.gold_flow_obj'

### `Remove()`
- **Observed Arguments:** 'targets[n]', 'u', 'ol[i]', 'gold_deposit', 'objs[i]'

### `RemoveAllEffects()`

### `RemoveEffect()`
- **Observed Arguments:** "'ambush', param1, param2, oParam", '"promote", 0, 0', '"shadows_of_the_night", .shadows_of_the_night_dmg_bonus, 0', "'electro_cocoon', 0, 0", '"pain_channeling", me.pain_channeling_percent, 0'

### `RemoveFromGroup()`
- **Observed Arguments:** 'group_name', 'sGroupName'

### `RemoveFromMap()`

### `RemoveItem()`
- **Observed Arguments:** '0', 'pt.x'

### `RemoveList()`
- **Observed Arguments:** 'objs', 'olDamaged'

### `ReorderItems()`

### `ResetHighlightedObjs()`

### `ReturnToMap()`
- **Observed Arguments:** 'pt'

### `Rot()`
- **Observed Arguments:** '90-rand(180', 'rand(360', 'angle', '.angle', '.meteor3.angle'

### `Run()`
- **Observed Arguments:** '"data/subai/" + choice'

### `SPFCalcConnectHighRes_Quant()`

### `SPFDone()`

### `SPFFindAreas_Quant()`

### `SPFIncreaseConnect()`

### `SPFIncreaseConnect_Quant()`

### `SPFInitConnectData()`

### `SPFInitData()`

### `SPFInitDirectionData()`

### `SPFInitPointToAreaData()`

### `SearchCorpse()`
- **Observed Arguments:** '.center, 700, -1', 'pos, 75, .player, "Forester_WolfMaster,Forester_Werewolf"', 'pt, 75, .player, "Forester_WolfMaster,Forester_Werewolf"', '.pos, .sight, -1', '.pos, 700, .player, "Forester_WolfMaster,Forester_Werewolf"'

### `SearchCorpseNotForSpiritualize()`
- **Observed Arguments:** '.pos, .sight, -1'

### `SearchCorpseWithMaxEnemies()`
- **Observed Arguments:** '.pos, .sight, .spiritual_fire_radius2'

### `SearchDeadBuilding()`
- **Observed Arguments:** '.pos, .player'

### `SearchForHealing()`
- **Observed Arguments:** '.pos, .guard_range2, ol'

### `SearchPosWithMaxEnemies()`
- **Observed Arguments:** 'this, .GetSight('

### `Select()`
- **Observed Arguments:** '.player'

### `Set()`
- **Observed Arguments:** 'i,j', '0, oTarget.radius+rand(60', 'ptGo.x, -ptGo.y', 'rc.left+50, rc.top+50, rc.right-50, rc.bottom-50', 'x,y'

### `SetAddHealthBarOffset()`
- **Observed Arguments:** '.addhealthbaroffset + (iZOffsetToReach - .addhealthbaroffset', 'iZOffsetToReach', 'iZOffsetToReach * iCurTime / iTime'

### `SetAttackSpeedFactor()`
- **Observed Arguments:** 'h.attack_speed_factor + h.attack_speed_penalty', 'h.attack_speed_factor - h.attack_speed_penalty', 'u.attack_speed_factor + GetClassInt("Human_Swordsman", "stamina_attackspeed_bonus"'

### `SetAttackTarget()`
- **Observed Arguments:** '.player, true', '.player, false'

### `SetBlockCommand()`
- **Observed Arguments:** 'true', 'false'

### `SetBlurred()`
- **Observed Arguments:** 'true', 'false'

### `SetBuilt()`
- **Observed Arguments:** 'true', 'false'

### `SetCannotAttackFlag()`
- **Observed Arguments:** 'true', 'false'

### `SetCannotDie()`
- **Observed Arguments:** 'true', 'false'

### `SetCantAddEffect()`
- **Observed Arguments:** 'true', 'false'

### `SetCantBeHealed()`
- **Observed Arguments:** 'true', 'false'

### `SetCantMove()`
- **Observed Arguments:** 'true', 'false'

### `SetCmdEnable()`
- **Observed Arguments:** 'true'

### `SetColorizedLayer()`
- **Observed Arguments:** '2, .clr_current'

### `SetCommand()`
- **Observed Arguments:** '"show_rainbow"', '"move_straight", ptBest', '"windaway", me', '"advance", olAttackers[j].pos', '"advance", target_point'

### `SetCommandOffset()`
- **Observed Arguments:** '"advance", oTarget.pos + Point(200, 200', '"advance", olAttackers[0].pos'

### `SetCurrentAction()`
- **Observed Arguments:** 'AIActionJustFinished', 'AIActionCastEye', 'AIActionRetreat', 'AIActionHeal', '.next_action'

### `SetCustomAttackAnim()`
- **Observed Arguments:** 'AnimSpecial5', 'AnimSpecial1', 'AnimAttack2', 'AnimAttack1'

### `SetDarkMageVictim()`
- **Observed Arguments:** 'true', 'false'

### `SetDeadAnim()`
- **Observed Arguments:** 'AnimSpecial1', 'AnimSpecial7', 'AnimNoAnim', 'AnimDie', 'AnimSpecial4'

### `SetDebug()`
- **Observed Arguments:** 'true'

### `SetDefaultTab()`
- **Observed Arguments:** '0', '11'

### `SetDisableRangedAttack()`
- **Observed Arguments:** 'true', 'false'

### `SetEnemyCannotTargetFlag()`
- **Observed Arguments:** 'true', 'false'

### `SetEnergy()`
- **Observed Arguments:** '.energy - .raise_spirits_energy', '.proj_target.energy - dmg', '.energy - .holyshield_energy_cost', '.energy - 1', '.energy - .energy_to_cast_needed'

### `SetEnergyRegenerationRate()`
- **Observed Arguments:** '0', '.energy_inc_rate', '.energy_dec_rate'

### `SetFlag()`
- **Observed Arguments:** 'new_unit.user_flags1, new_unit.dont_return_population, true', '.user_flags1, .cant_be_stunned, false', 'u.user_flags1, u.dont_return_population, true', '.user_flags1, .dont_return_population, true', 'new.user_flags1, new.dont_return_population, true'

### `SetHealth()`
- **Observed Arguments:** 'olTemp[0].GetMaxHealth * .ressurected_health_perc / 100', '1', '.GetMaxHealth(', '(u.health + 1', 'h.GetMaxHealth'

### `SetHeight()`
- **Observed Arguments:** '-400', '-45', '-150', 'b.nightfall_ps_height', '-40'

### `SetHidden()`
- **Observed Arguments:** 'true', 'false'

### `SetIllusionFlag()`
- **Observed Arguments:** '.GetIllusionFlag('

### `SetInAir()`
- **Observed Arguments:** 'true', 'false'

### `SetIndependentGuardian()`
- **Observed Arguments:** 'true'

### `SetInvulnerable()`
- **Observed Arguments:** 'true', 'false'

### `SetItemCost()`
- **Observed Arguments:** 'item, item.cost/2'

### `SetLayerTrans()`
- **Observed Arguments:** 'nLayer, 0', '0, 100', '2, .militia_glow_trans', '1, 0', '2, .glow_trans'

### `SetLayersZOffset()`
- **Observed Arguments:** 'nZOffsetToReach * nTime / nBuiltTime', '-.initial_z', 'nZOffsetToReach', '0', '.hero_z_on_bottom + (.hero_z_on_top - .hero_z_on_bottom'

### `SetLen()`
- **Observed Arguments:** '200', 'iLen / 4', '.anim_play_distance', 'fly_step', 'j + nRadius*2'

### `SetLinearInterpolationState()`
- **Observed Arguments:** 'GetConst("CrystalSpireColor"'

### `SetMagicExposureHit()`
- **Observed Arguments:** 'false'

### `SetMana()`
- **Observed Arguments:** '"Burrow", 0', '.SkillName(i + 1', 'cmd, new_mana', '"Deep_Gold_Mine", .GetMana("Deep_Gold_Mine"', '"Crystal_Tower", 0'

### `SetMaxHealth()`
- **Observed Arguments:** 'ghost.GetMaxHealth * bonus / 100', 'altar.health + .GetEffectParam("item_altar_bonus", 1', 'that1.GetMaxHealth(', '.state_big_max_health', 'wolf.maxhealth + .AsUnit('

### `SetMinRange()`
- **Observed Arguments:** '.crystal_tower_min_range', '.hero_of_the_dead.min_range'

### `SetMinimapFlag()`
- **Observed Arguments:** 'true', 'false'

### `SetModalButton()`
- **Observed Arguments:** '.mb_mind_twist', 'u.mb_lifesteal', '.mb_channeling', 'u.mb_holyshield', '.mb_invisibility'

### `SetNextAction()`
- **Observed Arguments:** 'AIActionAttackAll', 'AIActionDefend', 'AIActionCastEye', 'AIActionRetreat', 'AIActionHeal'

### `SetNoCollisionCheck()`
- **Observed Arguments:** 'true', 'false'

### `SetNoFog()`
- **Observed Arguments:** '.player, true', '.player, false'

### `SetNoRandomItemFlag()`
- **Observed Arguments:** 'true', 'false'

### `SetNoTransparent()`
- **Observed Arguments:** 'true', 'false'

### `SetNoselectFlag()`
- **Observed Arguments:** 'true', 'false'

### `SetPartDesc()`
- **Observed Arguments:** '"data/particles/PainLink.part.xml"', '"data/particles/SoulLinkOnDamage.part.xml"', '"data/particles/SoulLink.part.xml"', '"data/particles/PainLinkOnDamage.part.xml"'

### `SetPlayer()`
- **Observed Arguments:** 'me.player', 'last_player_found', '15', '.townhall.player', 'player'

### `SetPos()`
- **Observed Arguments:** '.pos', 'b.pos', 'oFramework.GetEntityPointByIndex(EntityPointExit,0', 'target', 'linked.exact_pos'

### `SetProjectileClass()`
- **Observed Arguments:** 'GetClassStr("Human_Longbowman", "projectile_class"', '""', '"Human_MonkProjectile"', '.frostarrows_projectileclass', '"Forester_Stalker_Projectile"'

### `SetRallyTarget()`
- **Observed Arguments:** 'pt', 'obj'

### `SetRange()`
- **Observed Arguments:** 'u.range', '.werewolf_state_range', '.init_close_combat_range', '.range * 2', '.hero_of_the_dead.GetRange('

### `SetRecharging()`
- **Observed Arguments:** 'cmdid, false', 'cmdname, true', 'cmdname, false', 'name, true'

### `SetRegenerationRate()`
- **Observed Arguments:** '"Darkling_DarkRider", player, regen, dark_rider_nigthweb_regen', '"Darkling_Disciple", player, regen, 0', '"Darkling_ApostleOfDeath", player, regen, 0', '"Darkling_Fanatic", player, regen, 0', '"Darkling_Cannoneer", player, regen, 0'

### `SetRes()`
- **Observed Arguments:** '.player, ResGold, GetRes(.player, ResGold'

### `SetResLimit()`
- **Observed Arguments:** 'player, ResSupport, GetResLimit(player, ResSupport', '.player, ResGold, 10000', '.player, ResSupport, GetResLimit(.player, ResSupport', 'This.player, ResSupport, GetResLimit(This.player, ResSupport', '.player, ResGold, reslimit'

### `SetRevealer()`
- **Observed Arguments:** 'true'

### `SetSelectionCommand()`
- **Observed Arguments:** 'objs, "teleport", ptDest'

### `SetSight()`
- **Observed Arguments:** '.burrowed_sight', '.hero_of_the_dead.GetSight(', '.GetSight(', '.sight'

### `SetSightEx()`
- **Observed Arguments:** '0', '90', '.sight'

### `SetSpeedFactor()`
- **Observed Arguments:** '.speed_factor/3', '.speed_factor*3', '100', '.factor * .speed_factor', 'u.speed_factor + GetClassInt("Human_Swordsman", "stamina_speed_bonus"'

### `SetSpiritFX()`
- **Observed Arguments:** 'true'

### `SetSpiritualized()`
- **Observed Arguments:** 'true'

### `SetState()`
- **Observed Arguments:** '2', '1', '4'

### `SetStatePlayingAnims()`
- **Observed Arguments:** '.GetState('

### `SetStillFrame()`
- **Observed Arguments:** '0', 'frame', 'nFrame'

### `SetTranslucency()`
- **Observed Arguments:** 'step', '20', '100-nPercent', '100', '0'

### `SetUnbuiltState()`

### `SetUncontrollableFlag()`
- **Observed Arguments:** 'true', 'false'

### `SetUnitSounds()`
- **Observed Arguments:** 'true', 'false'

### `SetVisible()`
- **Observed Arguments:** 'true', 'false'

### `SetWalkAnim()`
- **Observed Arguments:** 'AnimSpecial6', 'AnimWalk1', 'AnimSpecial7', 'AnimWalk2'

### `SetZ()`
- **Observed Arguments:** 'GetTerrainHeight(.pos', 'newunit.AsFlying.z + nZ', 'n - (i / 5', '.start_z'

### `ShouldGotoForm()`
- **Observed Arguments:** 'u.pos', 'pt'

### `ShowHint()`
- **Observed Arguments:** 'Translate("[[]]"+s+"[[]]"'

### `Siege()`
- **Observed Arguments:** 'oTarget, 1, 0'

### `SkillName()`
- **Observed Arguments:** '4', 's + 1'

### `Sleep()`
- **Observed Arguments:** '200', '20', '.time_between_casts', '.owner.gas_time_effect/2', '.proj_time + 50'

### `SpawnItem()`
- **Observed Arguments:** '0, strPotions[i]'

### `StartAnim()`
- **Observed Arguments:** '3', '7', '1', '4', '1, .pos + ((.GetDir('

### `StartFadeAway()`

### `Stop()`
- **Observed Arguments:** '200', '1000', '2000'

### `StopEmitters()`

### `StopParticleFlow()`
- **Observed Arguments:** '.gem_flow_obj', '.repair_flow', '.gold_flow_obj', '.building_flow'

### `Str2Int()`
- **Observed Arguments:** 'GetFromStr(cmdparam, "MagicAreaCharge"', 'GetFromStr(cmdparam, "EffectTimeout"', 'GetFromStr(cmdparam, "Param1"', 'GetFromStr(cmdparam, "Param2"'

### `StrLen()`
- **Observed Arguments:** 'choice', '.building_upgrade_prs_class', 'owner.building_upgrade_class'

### `StrStr()`
- **Observed Arguments:** 'cmdid, "Forester"', 'cmdid, "Darkling"', 'cmdid, "Human"'

### `Substract()`
- **Observed Arguments:** 'ObjsInSight(this, "Unit", true', 'FriendlyObjsInSight(this, "Unit", true'

### `Summon()`
- **Observed Arguments:** 'u.class, 1, u.pos, 100, .player, "Summon_Sound_"', '"Forester_GrayWolf", 1, .pos, .sight/2, .player', 'u.class, 1, u.pos, 50, .player, "data/particles/summon.part.xml", 1000, "Summon_Sound_"', 'that1.class, illusion_units, that1.posRH, 100, that1.player', 'u.class, 1, u.posRH, 100, u.player'

### `SwapItems()`
- **Observed Arguments:** 'pt.x, pt.y'

### `SwitchTab()`
- **Observed Arguments:** 'player, 11'

### `Teleport()`
- **Observed Arguments:** 'ol, .pos(', 'olUnits, ptTarget, max_radius', 'objs, ptTarget, max_radius', 'ol, ptPos, .evacuate_townhall_radius', 'olUnits, .pos, .sight'

### `TimePastLastAttack()`

### `TimeToActionMoment()`

### `TimeToAnimFinish()`

### `TimeWithoutAttack()`

### `TimeWithoutWalking()`

### `Translate()`
- **Observed Arguments:** '"[[10923205]]Your Champion is currently being resurrected.[[]]"', '"[[10631340]]Cannot build there. Please select empty terrain.[[]]"', '"[[10815281]]The Champion is in ghost form and cannot use skills[[]]"', '"[[11145842]]Cannot upgrade further.[[]]"', '"[[10617758]]Can not build there. Please select a place away from the gold deposit[[]]"'

### `Translatef()`
- **Observed Arguments:** '"[[11113785]]%s1 %s2 are required to make this ritual[[]]", nCount, GetClassDisplayName(sClass, true', '"[[10766546]](upgrade at %s1', '"[[11105941]]A %s1 is required to make this ritual[[]]", GetClassDisplayName(sClass, false'

### `TurnDirsNeeded()`
- **Observed Arguments:** 'AnimSpecial1, ptSrcDir, ptDestDir'

### `Union()`
- **Observed Arguments:** 'ClassPlayerObjs("Human_Cavalry", player, true', 'ObjsInRange(pos, cmdparam, "BaseGoldDeposit", GetConst("TradePostBuildDistance"', 'ClassPlayerObjs("Forester_Mage_Tower", .player, true', 'Intersect(\n\t\t\tClassPlayerObjs("BaseTradePost", .player, true', 'ClassPlayerObjs("BaseTownhall", .player, true'

### `UnregSubObj()`
- **Observed Arguments:** '.building_upgrade', 'this'

### `UpdateItemEffects()`
- **Observed Arguments:** 'true', 'false'

### `UpgradeFinishTime()`
- **Observed Arguments:** '.player, "upgrade_Advanced_Bowmaking"'

### `UserNotification()`
- **Observed Arguments:** '"there can be only one hero", Translate("[[11135072]]There can be only one Champion of this type.[[]]"', '"common", Translate("[[25086149]]You must plant a Magic Well in order to collect gems.[[]]"', '"common", Translate("[[25050429]]Can\'t revive unit, not enough space[[]]"', '"Friendly target only", "", Point(-1, -1', '"not enough glory", "", Point(-1, -1'

### `UserNotificationRace()`
- **Observed Arguments:** '"not enough houses", "", Point(-1, -1'

### `UsingCustomAttackAnim()`

### `WRand()`
- **Observed Arguments:** '2, 1', 'u.ai_concentrate_chance, vitalize_chance, fatigue_chance'

### `WaitForResources()`
- **Observed Arguments:** '.player, AIPriorityHeal, house_cost, 0, 5000', 'nPlayer, AIPriorityHeal, 300, 0, 300000', '.player, AIPriorityBlockingArmy, 100, 0, 5000', '.player, AIPriorityHeal, GetCost(cost, ResGold', 'nPlayer, AIPriorityHeal, 300, 0, 5000'

### `WaitNonEmptyQuery()`
- **Observed Arguments:** 'enemy, -1', 'target, time_left'

### `WaterPointNear()`
- **Observed Arguments:** '.pos, 300, 15'

## 2. Object Methods
### `.AIBestTarget()`
- **Observed Arguments:** '"Trolls_BoulderThrower,Shades_AExecutioner,Hero,Elves_SpiritOfCreation",\n\t\t\t\t\t\t\t\t\t\t"Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t"", \n\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferAbout300Health+AIBestTargetNoStandartEval', '"Trolls_BoulderThrower,Shades_AExecutioner",\n\t\t\t\t\t\t\t\t\t\t\t"Dragons_RedDragon,Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t\t"Hero,Trolls_SmallTroll", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferHealth', '"Trolls_BoulderThrower,Shades_AExecutioner,Hero",\n\t\t\t\t\t\t\t\t\t\t\t"Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t\t"", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferHealth', '"Shades_AExecutioner",\t\n\t\t\t\t\t\t\t\t\t\t\t"Hero",\n\t\t\t\t\t\t\t\t\t\t\t"Trolls_SmallTroll", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferHealth', '"Trolls_BoulderThrower,Shades_AExecutioner,Hero,Elves_SpiritOfCreation",\n\t\t\t\t\t\t\t\t\t\t\t"Forester_Hunter",\t\t\t\n\t\t\t\t\t\t\t\t\t\t\t"", \n\t\t\t\t\t\t\t\t\t\t\tAIBestTargetPreferAbout300Health+AIBestTargetNoStandartEval'

### `.AICommandTime()`
- **Observed Arguments:** 'GetTime'

### `.AIRememberLastAttackDir()`
- **Observed Arguments:** 'enemies_in_gaika.FilterClosest(.pos, 1'

### `.Add()`
- **Observed Arguments:** '.wm_wolf1', 'u', 'oParam.meteor4', 'uWorker', 'olPlunder[i]'

### `.AddCommand()`
- **Observed Arguments:** 'true, "stand_position"', 'true, "advance", oEnemy.pos', 'false, "fury", ptDest-a2', 'false, "fury", ptDest + b2', 'true, "onconstruct"'

### `.AddCommandCmdID()`
- **Observed Arguments:** 'false, "build_crystal_tower", pt, sCmdId, cmdcost', 'true, "build_far_from_townhall", pt, sCmdId, cmdcost', 'false, "build_far_from_townhall", pt, sCmdId, cmdcost'

### `.AddEffect()`
- **Observed Arguments:** '"strength_of_the_forest", 0, 0', '"reinfspears", 0, 0', '"shadows_of_the_night", .shadows_of_the_night_dmg_bonus, 0', '"exposed", GetClassInt("Human_WizardOfTheBow", "flare_dmg_inc_percent"', '"unit_in_shelter", 0, 0'

### `.AddEffectObjParam()`
- **Observed Arguments:** '"flanking", 0, 0, this', '"evacuation", 0, 0, this', '"soullink", .soullink_rate, 0, this', '"mind_blend", 0, 0, this', '"fog_strike", 0, 0, this'

### `.AddEffectTimeout()`
- **Observed Arguments:** '"ressurecting", 0, 0, .ressurect_time * .revenge_decrease_percent / 100', '"spirit", -1, -1, .spirit_lifetime', '"mind_control", u.player, 1, mind_control_time', '"holy_armor", .holyshield_damagemax, 0, .holyshileld_duration', '"lightningshield", 0, 0, .lightningshield_duration+.GetEffectParam("item_lightningshield_bonus", 1'

### `.AddEffectTimeoutObjParam()`
- **Observed Arguments:** '"poison", venomdmg, h.venom_rain_sleep, h, h.venom_rain_effect_time', '"open_wounds_ranger", u.open_wound_damage, u.open_wound_interval, .proj_owner, u.open_wound_duration', '"disintegration", 0, 0, this, .disintegration_delay', '"poison", .seedkeeper.venom_rain_damage + .seedkeeper.AsUnit(', '"open_wounds", 0, 0, this, .open_wounds_time'

### `.AddList()`
- **Observed Arguments:** 'target_gaika.GetEnemyBuildings(.player', 'gaika.GetEnemyBuildings(.player', 'ol'

### `.AddToGroup()`
- **Observed Arguments:** 'strGroup', 'group_name', 'sGroupName'

### `.ApplyPass()`

### `.AsBuilding()`

### `.AsFlying()`

### `.AsHero()`

### `.AsParticleSystem()`

### `.AsUnit()`

### `.AttachTo()`
- **Observed Arguments:** 'hero'

### `.Attack()`
- **Observed Arguments:** 'u, friendly', 'u', '.pos + pt', 'target, pt+ptDirToDest', 'target, false'

### `.AttackMove()`
- **Observed Arguments:** 'pt + ptDir, attack_point'

### `.BestAxemanTargetInSquadSight()`
- **Observed Arguments:** 'class'

### `.BestDarkMageTargetInSquadSight()`
- **Observed Arguments:** 'class'

### `.BestGate()`
- **Observed Arguments:** 'ol[0].pos'

### `.BestShamanFatigueTarget()`
- **Observed Arguments:** 'u.to_be_fatigued', '.to_be_fatigued', '.to_be_fatigued, class'

### `.BestShamanVitalizeTarget()`
- **Observed Arguments:** 'u.to_be_vitalized', '.to_be_vitalized, class', '.to_be_vitalized'

### `.BestTarget()`

### `.BestTargetForPos()`

### `.BestTargetInRange()`
- **Observed Arguments:** '.pos, .range', 'pt, range', 'pt, .GetRange', 'pt, .GetRange(', 'ptOrig, .GetRange('

### `.BestTargetInRangeIgnoring()`
- **Observed Arguments:** 'pt, range, "BaseWorker"'

### `.BestTargetInSquadSight()`
- **Observed Arguments:** '"Unit"', 'class'

### `.BestTargetNoFlyers()`

### `.CallAIHelper()`
- **Observed Arguments:** '"aih_forester_cast_allseeingeye.vs", gaika_base, sleep_time', '"aih_heal.vs", gaika_base, sleep_time', '"aih_prep_move.vs", 0', '"aih_fight.vs", sleep_time', '"aih_attack_all.vs", target_gaika, sleep_time'

### `.CanAttack()`
- **Observed Arguments:** 'objTarget', '.ht_target', '.the_target', 'target', 'u'

### `.CanBackstab()`
- **Observed Arguments:** 'objTarget.AsUnit('

### `.CanJoin()`
- **Observed Arguments:** 'a'

### `.CannotDie()`

### `.CantBeHealed()`

### `.CantMove()`

### `.Chain()`
- **Observed Arguments:** 'oParam', 'this'

### `.ChangeScriptClass()`
- **Observed Arguments:** '.reequip_class1, false, true', '"Human_Oracle", true, true', 'classes[i], true, false', '.reequip_class2, false, true', '"Rat", true, false'

### `.Clear()`

### `.ClearCommands()`

### `.ClearCustomAttackAnim()`

### `.ClearDead()`

### `.CmdCount()`

### `.CmdDisable()`
- **Observed Arguments:** '"Learn_new_skill_ind"', '"upgrade_DarklingCrystalSpire"', '"upgrade_DarklingEmberTower"', '"upgrade_EntanglingTower"', '"upgrade_DarklingMagmaTower"'

### `.CmdEnable()`
- **Observed Arguments:** '"Learn_new_skill_ind"', '"Develop_" + result, 26 + cmd', '"Leave_Crystal_Tower", .GetCmdPos("Crystal_Tower"', 'result, 26 + cmd', '"Unburrow", .GetCmdPos("Burrow"'

### `.Contains()`
- **Observed Arguments:** '.proj_target', 'heroes[i]'

### `.Count()`

### `.CreateProjectile()`
- **Observed Arguments:** 'u, .projectile_class, .projectile_dist, .projectile_angle / 2', 'u, .projectile1, 30, 0', 'targetr, .proj_owner.projectile_class', 'u, "Forester_Overlord_VenomRainProjectile"', 'target, "Forester_SharpshooterGasShot"'

### `.CreateProjectileFromPt()`
- **Observed Arguments:** 'u, h.frostarrows_minor_projectileclass, ptPos', 'u, .projectile_class, ptProjPos', 'this, .healprojectile, pt'

### `.CreateRandomItem()`
- **Observed Arguments:** 'cost, slot, strSlotType, "", ""', 'cost, j, strSlotType, "", ""', 'item_cost, 0, "", heroes[rand(heroes.count', 'item_cost, 0, "", "", ""', '250+rand(750'

### `.CreateShortcutIcon()`
- **Observed Arguments:** 'GetFromStr(cmdparam, "Skill"', 'skill, GetFromStr(GetCmdParam("Develop_"+skill'

### `.Damage()`
- **Observed Arguments:** '.caster, damage, false', '.reserved_obj0, .reserved_obj0.haunt_building_damage_per_sec * times_to_damage, false', '.proj_owner, damage, true', 'me, CalculateDamage(me, enemy, me.damage * (100 + GetClassInt("Human_Pikeman", "damage_bonus_militia"', '.proj_owner, damage_carried, false'

### `.DamageWithNoAttacker()`
- **Observed Arguments:** 'GetClassInt("Human_BattleAngel", "lightningstorm_damage"', 'param1/2', 'dif/me.health_lost_factor', '1', 'health*(100-h.GetEffectParam("item_soullink_bonus", 1'

### `.DamageWithNoAttackers()`
- **Observed Arguments:** 'o[i].health'

### `.Deselect()`

### `.DetachArmy()`

### `.DetachFrom()`
- **Observed Arguments:** '.hero'

### `.DevelopSkill()`
- **Observed Arguments:** 'cmdparam, 0', 'cmdparam, GetCost(cmdcost, SkillLevel'

### `.Diff()`
- **Observed Arguments:** 'gaikaBest, true', 'false'

### `.Dist()`
- **Observed Arguments:** '.mine.hatch3.GetNearestEntityPoint(EntityPointExit , .dest', '.center', 'pt2', 'target.pos', 'launch_pt'

### `.DistTo()`
- **Observed Arguments:** 'ptDest', 'src', '.center', 'u', '.unit_to_attack'

### `.DoneAddColonyGuard()`

### `.DropDead()`

### `.DropItem()`
- **Observed Arguments:** 'item, pt', '.GetItem(0', 'gem, RandomPoint(.pos, 40, 10', 'item, pt_to_drop', 'u.GetItem(i'

### `.EnableHeroSpecials()`
- **Observed Arguments:** 'true', 'false'

### `.EnemiesInSquad()`

### `.EnemyToFollow()`
- **Observed Arguments:** 'follow_pos, .GetSight(', 'follow_pos, follow_range'

### `.Erase()`

### `.ExecCmd()`
- **Observed Arguments:** '"ElectrostaticCocoon", true', '"move", builder.pos, true', '"attack", tgt.pos, true', '"Recharge", true', '"follow", this, true'

### `.ExecDefaultCmd()`
- **Observed Arguments:** '.rally_object.pos, .rally_object.GetRallyTargetObj(', 'objRally.pos, objRally.GetRallyTargetObj('

### `.ExecuteScript()`
- **Observed Arguments:** 'cmdparam', 'script'

### `.ExistEffect()`
- **Observed Arguments:** '"fog_strike", this', '"mind_blend", fairy', '"salvation", .salvation_altar', '"guardianspirit"', '"item_forced_empathy_bonus"'

### `.Face()`
- **Observed Arguments:** '.worker_attacker', 'ptDest', 'u', 'u.pos+u.GetDir', '.new_building.pos'

### `.FilterAIValue()`
- **Observed Arguments:** '3, true'

### `.FilterClass()`
- **Observed Arguments:** '"Building"', '"Human_Monk"', '"Unit"', 'aHeroes[i]', '"Forester_Ranger,Human_Longbowman,Darkling_Disciple"'

### `.FilterClosest()`
- **Observed Arguments:** 'obj_to_defend.pos, 1', '.pos, .global_increase_count', '.pos, 4', 'h.pos, 1', '.pos, .reequip_count-1'

### `.FilterCommand()`
- **Observed Arguments:** '"idle,follow"', '"idle,move_cmd,follow"', '"gather_gems"', '"idle,move_cmd"', '"idle,follow,move_cmd"'

### `.FilterEffect()`
- **Observed Arguments:** '"curse"'

### `.FilterRace()`
- **Observed Arguments:** '"Darklings", false'

### `.FilterUnderHealth()`
- **Observed Arguments:** '300', 'AIGetConst(.player, "RedZoneHealth"'

### `.FilterUnderHealthPerc()`
- **Observed Arguments:** 'GetClassInt("Human_WitchQueen", "consternating_touch_health"', '40', '100', '65'

### `.FindHighestValue()`
- **Observed Arguments:** 'true,true', 'true, false', 'false, false'

### `.FindItem()`
- **Observed Arguments:** '"lifegem"'

### `.FormAcceptMove()`

### `.FormKeepMoving()`
- **Observed Arguments:** '1000'

### `.GetAllItemsFrom()`
- **Observed Arguments:** 'other'

### `.GetAnim()`

### `.GetAnimDirs()`
- **Observed Arguments:** 'AnimSpecial1', 'AnimAttack'

### `.GetAnimDuration()`
- **Observed Arguments:** '3', '2', 'AnimSpecial1', 'AnimScared', '1'

### `.GetAnimFrame()`

### `.GetAnimFrames()`
- **Observed Arguments:** 'AnimWalk1'

### `.GetAnimWalkDist()`
- **Observed Arguments:** '1', 'AnimAttack1', 'AnimWalk2'

### `.GetBuildings()`
- **Observed Arguments:** 'nPlayer', '.player'

### `.GetCannotAttackFlag()`

### `.GetCentralObj()`

### `.GetCmdEnable()`
- **Observed Arguments:** 'strDev'

### `.GetDefRallyPoint()`

### `.GetDir()`

### `.GetDisabledSpecial()`

### `.GetEffectParam()`
- **Observed Arguments:** '"item_absorbsoul_bonus", 1', '"item_consternation_bonus", 1', '"item_reincarnate_bonus", 1', '"item_werewolf_bonus", 1', '"item_flank_bonus", 1'

### `.GetEnemiesInSquadSight()`

### `.GetEnemyCannotTargetFlag()`

### `.GetEnemyTowers()`
- **Observed Arguments:** '.player'

### `.GetEnemyUnits()`
- **Observed Arguments:** 'nPlayer', 'player', '.player'

### `.GetEnterPoint()`
- **Observed Arguments:** 'this'

### `.GetEntityPointByIndex()`
- **Observed Arguments:** '1, 0', 'EntityPointFramework2,i', 'EntityPointSettlementSpecial3, 0', 'EntityPointFramework1,i', 'EntityPointFrameworkWork,i'

### `.GetEntityPointsCount()`
- **Observed Arguments:** 'EntityPointFramework2', 'EntityPointFrameworkWork', 'EntityPointFramework1', 'EntityPointExit', 'EntityPointEnter'

### `.GetExitPoint()`
- **Observed Arguments:** '.rally_object.pos', 'target_point', '.pos'

### `.GetFriendlyUnits()`
- **Observed Arguments:** '.player'

### `.GetHeight()`

### `.GetIllusionFlag()`

### `.GetIndependentGroupName()`

### `.GetItem()`
- **Observed Arguments:** 'i', '(slot + i', 'slot', 'j'

### `.GetLayersZOffset()`

### `.GetLog()`
- **Observed Arguments:** '"<Micro>"', '"<Strat>"', '"<Helper>"'

### `.GetMana()`
- **Observed Arguments:** '.SkillName(i + 1', 'cmd', '"Deep_Gold_Mine"', 'cmdname', 'cmdid'

### `.GetManaCost()`
- **Observed Arguments:** 'cmd', 'cmdname', 'cmdid', '"Deep_Gold_Mine"'

### `.GetMaxEnergy()`

### `.GetMaxHealth()`

### `.GetNearEnemiesCount()`
- **Observed Arguments:** '.player, 1, 50', 'nPlayer, 1, 50'

### `.GetNearEnemiesValue()`
- **Observed Arguments:** 'nPlayer, 1'

### `.GetNearGoldDeposit()`
- **Observed Arguments:** 'nPlayer'

### `.GetNearTargetGaikas()`
- **Observed Arguments:** 'nPlayer, tries, 0, 0, 0, 1, 0', 'nPlayer, 2+tries, 0, 0, 0, 1, 0'

### `.GetNearestEntityPoint()`
- **Observed Arguments:** 'EntityPointExit, gemsdeposit.pos', 'EntityPointEnter, gemsdeposit.pos', 'EntityPointEnter, pos', 'nPointIndex, .pos', 'EntityPointSettlementSpecial3, .pos'

### `.GetNoRandomItemFlag()`

### `.GetNumStates()`

### `.GetObjList()`

### `.GetPadLayer()`

### `.GetRange()`

### `.GetShadowLayer()`

### `.GetSight()`

### `.GetSkillNumber()`

### `.GetSlotType()`
- **Observed Arguments:** 'rand(4', 'slot'

### `.GetState()`

### `.GetStillFrame()`

### `.GetTowers()`
- **Observed Arguments:** '.player'

### `.GetUnexploredPoint()`
- **Observed Arguments:** '-1'

### `.GetUnits()`
- **Observed Arguments:** 'nPlayer', '.player'

### `.GetVisible()`

### `.GetVisionTranslucency()`

### `.GiveItem()`
- **Observed Arguments:** 'item, other'

### `.Goto()`
- **Observed Arguments:** 'pt, nRadius + 1500 , 1020, false, -1', 'pt, nRadius + .shelter_radius, 300, false, -1', 'ptGoto, 100, 2000, true, 0', 'pt, 0, 2000, false,0', 'u.pos, 600, 0'

### `.GotoAttack()`
- **Observed Arguments:** 'that1, 500, false, 300', 'target, 500, false, 300', '.reserved_obj5, 200, true, 1000', 'u, 1500, true, -1', 'u, 1000, false, delay'

### `.GotoEnter()`
- **Observed Arguments:** 'goldmine.pos, 200, 2000, false, -1', 'ptEnter, 0, 1000, false, -1', 'pt, 0, 1000, false, -1', 'pt, 0, 2000, true, 0', 'pt, 0, 2000, false, -1'

### `.GotoEntityPoint()`
- **Observed Arguments:** 'bdNew, EntityPointMeleeAttack, 300, false, -1', 'goldmine, EntityPointEnter, 500, false, -1'

### `.GotoForm()`
- **Observed Arguments:** 'pt, 0, 2000, true', 'pt,500,5000,false', 'u,.range,5000,false', 'pt, 0, 1000, false', 'other, 250, 2000, true'

### `.GotoStraight()`
- **Observed Arguments:** 'oFramework.GetEntityPointByIndex(EntityPointExit,0', 'ptRemember, false', 'pt, true', 'ptEdge, false', 'oFramework.GetEntityPointByIndex(EntityPointFrameworkWork, nPoint'

### `.GuardToSpawn()`

### `.HasAnim()`
- **Observed Arguments:** 'AnimDie + 1', 'AnimSpecial1', '.dying_anim', 'AnimScared', 'AnimFall'

### `.HasCommand()`
- **Observed Arguments:** '"appear"', '"build_far_from_townhall"', '"spawn"', '"build_crystal_tower"'

### `.HasPath()`

### `.HasUpgradeInQueue()`

### `.Heal()`
- **Observed Arguments:** '.heal_amount', '1', '100000, "Heal_Sound_"', 'damage * .GetEffectParam("item_werewolf_lifesteal_bonus", 1', '.skill_heal_amount, "Heal_Sound_"'

### `.HealthPerc()`
- **Observed Arguments:** '.player'

### `.Highlight()`

### `.Idle()`
- **Observed Arguments:** '2000'

### `.InRange()`
- **Observed Arguments:** 'u'

### `.InRect()`
- **Observed Arguments:** 'GetMapRect(', 'mrc', 'map_rect', 'GetMapRect', 'rc'

### `.InsertCommand()`
- **Observed Arguments:** '"stun"', '"dichotimize_split", new', '"move", pt + ptVector', '"init_meteors"', '"appear"'

### `.IntoRect()`
- **Observed Arguments:** 'GetMapRect(', 'GetMapRect', 'rc'

### `.IsAlive()`

### `.IsBuilt()`

### `.IsCharm()`

### `.IsDarkMageVictim()`

### `.IsDead()`

### `.IsEmpty()`

### `.IsEnemy()`
- **Observed Arguments:** 'objTarget', 'hero', 'oTarget', 'obj', 'o'

### `.IsEnemyValidToFollow()`
- **Observed Arguments:** '.reserved_obj5.AsUnit('

### `.IsExecutingPointCommand()`

### `.IsGhost()`

### `.IsHeirOf()`
- **Observed Arguments:** '"Darkling_Spirit"', '"Nomad_Plunderer"', '"Hero"', '"BaseTownBuilding"', '"BaseWorker"'

### `.IsHeroArmyFull()`

### `.IsHidden()`

### `.IsInAir()`

### `.IsIndependentGuardian()`

### `.IsInvulnerable()`

### `.IsLocked()`

### `.IsMagicExposedHit()`

### `.IsPointInside()`
- **Observed Arguments:** 'pt - b.pos - Point(0, height'

### `.IsRanged()`

### `.IsRecharging()`
- **Observed Arguments:** 'cmdname', 'cmdid', 'name'

### `.IsRevealed()`
- **Observed Arguments:** '.player'

### `.IsSetBlockCommand()`

### `.IsSkillAvailable()`
- **Observed Arguments:** '"Consternating_Touch"', '"Reincarnate"', '"Mind_Blend"', '"PainLink"', '"Thorns"'

### `.IsSkillDeveloped()`
- **Observed Arguments:** '"Blood_Lust"', 'GetFromStr(cmdparam, "Skill"', '"Mind_Blend"', '"Bazaar"', '"MagicExposure"'

### `.IsSkillMaxCharged()`
- **Observed Arguments:** '"Plant_Beast"', '"Forester_Overlord"', '"Cactus_Trap"'

### `.IsSkillReady()`
- **Observed Arguments:** '"GuardianSpirit"', '"Consternating_Touch"', '"SoulBurn"', '"MindBlaze"', '"Crystal_Tower"'

### `.IsSpiritualized()`

### `.IsUncontrollable()`

### `.IsValid()`

### `.IsValidForArrowSplit()`
- **Observed Arguments:** 'u, targetr, false', 'u, targetl, true', 'u, tgt, true', 'u, tgt, false'

### `.IsValidTarget()`
- **Observed Arguments:** 'src', 'target', 'u', '.plant_target', 'other'

### `.IsWeakened()`

### `.JoinWith()`
- **Observed Arguments:** 'a'

### `.KillCommand()`

### `.LastAttacker()`

### `.Len()`

### `.LevelSkillsCount()`
- **Observed Arguments:** '3', '2', '1'

### `.MapObjErase()`

### `.MeteorSetPos()`
- **Observed Arguments:** 'ptPos', '.start_pt + ptDir'

### `.MoveTo()`
- **Observed Arguments:** 'pt, 200', 'ptTarget, 1000', 'ptTarget, small_army_approach', 'target_gaika.center, 400', 'area.pos, 200'

### `.OnBuildingDeathMoment()`

### `.PathTo()`
- **Observed Arguments:** 'target, 60, 40'

### `.PlacePassability()`

### `.PlayAnim()`
- **Observed Arguments:** '3', 'AnimSpecial2, .pos', '20', '2, .pos + ptDir', '1'

### `.PlayAnimRandomly()`
- **Observed Arguments:** '-.constantly_idle_played, .check_for_target_time + rand(100', 'AnimIdle, 2000, 10', '-.constantly_idle_played, 1900 + rand(100', '-.constantly_idle_played, 400 + rand(100', 'AnimIdle, n2, 10'

### `.Progress()`
- **Observed Arguments:** '(time + cur_time', '.cmddelay', 'd', 'time, d, UpgradeFinishTime(.player, "upgrade_Advanced_Bowmaking"'

### `.PutItem()`
- **Observed Arguments:** 'item, target'

### `.RallyPointCreated()`
- **Observed Arguments:** '.rally_object'

### `.RegSubObj()`
- **Observed Arguments:** 'owner.building_upgrade', '.building_upgrade', '.hatch3', 'oBuildAnim', '.gold_flow_obj'

### `.Remove()`
- **Observed Arguments:** 'targets[n]', 'u', 'ol[i]', 'gold_deposit', 'objs[i]'

### `.RemoveAllEffects()`

### `.RemoveEffect()`
- **Observed Arguments:** "'ambush', param1, param2, oParam", '"promote", 0, 0', '"shadows_of_the_night", .shadows_of_the_night_dmg_bonus, 0', "'electro_cocoon', 0, 0", '"pain_channeling", me.pain_channeling_percent, 0'

### `.RemoveFromGroup()`
- **Observed Arguments:** 'group_name', 'sGroupName'

### `.RemoveFromMap()`

### `.RemoveItem()`
- **Observed Arguments:** '0', 'pt.x'

### `.RemoveList()`
- **Observed Arguments:** 'objs', 'olDamaged'

### `.ReorderItems()`

### `.ReturnToMap()`
- **Observed Arguments:** 'pt'

### `.Rot()`
- **Observed Arguments:** '90-rand(180', 'rand(360', 'angle', '.angle', '.meteor3.angle'

### `.Select()`
- **Observed Arguments:** '.player'

### `.Set()`
- **Observed Arguments:** 'i,j', '0, oTarget.radius+rand(60', 'ptGo.x, -ptGo.y', 'rc.left+50, rc.top+50, rc.right-50, rc.bottom-50', 'x,y'

### `.SetAddHealthBarOffset()`
- **Observed Arguments:** '.addhealthbaroffset + (iZOffsetToReach - .addhealthbaroffset', 'iZOffsetToReach', 'iZOffsetToReach * iCurTime / iTime'

### `.SetAttackSpeedFactor()`
- **Observed Arguments:** 'h.attack_speed_factor + h.attack_speed_penalty', 'h.attack_speed_factor - h.attack_speed_penalty', 'u.attack_speed_factor + GetClassInt("Human_Swordsman", "stamina_attackspeed_bonus"'

### `.SetAttackTarget()`
- **Observed Arguments:** '.player, true', '.player, false'

### `.SetBlockCommand()`
- **Observed Arguments:** 'true', 'false'

### `.SetBlurred()`
- **Observed Arguments:** 'true', 'false'

### `.SetBuilt()`
- **Observed Arguments:** 'true', 'false'

### `.SetCannotAttackFlag()`
- **Observed Arguments:** 'true', 'false'

### `.SetCannotDie()`
- **Observed Arguments:** 'true', 'false'

### `.SetCantAddEffect()`
- **Observed Arguments:** 'true', 'false'

### `.SetCantBeHealed()`
- **Observed Arguments:** 'true', 'false'

### `.SetCantMove()`
- **Observed Arguments:** 'true', 'false'

### `.SetCmdEnable()`
- **Observed Arguments:** 'true'

### `.SetColorizedLayer()`
- **Observed Arguments:** '2, .clr_current'

### `.SetCommand()`
- **Observed Arguments:** '"show_rainbow"', '"move_straight", ptBest', '"windaway", me', '"advance", olAttackers[j].pos', '"advance", target_point'

### `.SetCommandOffset()`
- **Observed Arguments:** '"advance", oTarget.pos + Point(200, 200', '"advance", olAttackers[0].pos'

### `.SetCurrentAction()`
- **Observed Arguments:** 'AIActionJustFinished', 'AIActionCastEye', 'AIActionRetreat', 'AIActionHeal', '.next_action'

### `.SetCustomAttackAnim()`
- **Observed Arguments:** 'AnimSpecial5', 'AnimSpecial1', 'AnimAttack2', 'AnimAttack1'

### `.SetDarkMageVictim()`
- **Observed Arguments:** 'true', 'false'

### `.SetDeadAnim()`
- **Observed Arguments:** 'AnimSpecial1', 'AnimSpecial7', 'AnimNoAnim', 'AnimDie', 'AnimSpecial4'

### `.SetDebug()`
- **Observed Arguments:** 'true'

### `.SetDefaultTab()`
- **Observed Arguments:** '0', '11'

### `.SetDisableRangedAttack()`
- **Observed Arguments:** 'true', 'false'

### `.SetEnemyCannotTargetFlag()`
- **Observed Arguments:** 'true', 'false'

### `.SetEnergy()`
- **Observed Arguments:** '.energy - .raise_spirits_energy', '.proj_target.energy - dmg', '.energy - .holyshield_energy_cost', '.energy - 1', '.energy - .energy_to_cast_needed'

### `.SetEnergyRegenerationRate()`
- **Observed Arguments:** '0', '.energy_inc_rate', '.energy_dec_rate'

### `.SetHealth()`
- **Observed Arguments:** 'olTemp[0].GetMaxHealth * .ressurected_health_perc / 100', '1', '.GetMaxHealth(', '(u.health + 1', 'h.GetMaxHealth'

### `.SetHeight()`
- **Observed Arguments:** '-400', '-45', '-150', 'b.nightfall_ps_height', '-40'

### `.SetHidden()`
- **Observed Arguments:** 'true', 'false'

### `.SetIllusionFlag()`
- **Observed Arguments:** '.GetIllusionFlag('

### `.SetInAir()`
- **Observed Arguments:** 'true', 'false'

### `.SetIndependentGuardian()`
- **Observed Arguments:** 'true'

### `.SetInvulnerable()`
- **Observed Arguments:** 'true', 'false'

### `.SetLayerTrans()`
- **Observed Arguments:** 'nLayer, 0', '0, 100', '2, .militia_glow_trans', '1, 0', '2, .glow_trans'

### `.SetLayersZOffset()`
- **Observed Arguments:** 'nZOffsetToReach * nTime / nBuiltTime', '-.initial_z', 'nZOffsetToReach', '0', '.hero_z_on_bottom + (.hero_z_on_top - .hero_z_on_bottom'

### `.SetLen()`
- **Observed Arguments:** '200', 'iLen / 4', '.anim_play_distance', 'fly_step', 'j + nRadius*2'

### `.SetLinearInterpolationState()`
- **Observed Arguments:** 'GetConst("CrystalSpireColor"'

### `.SetMagicExposureHit()`
- **Observed Arguments:** 'false'

### `.SetMana()`
- **Observed Arguments:** '"Burrow", 0', '.SkillName(i + 1', 'cmd, new_mana', '"Deep_Gold_Mine", .GetMana("Deep_Gold_Mine"', '"Crystal_Tower", 0'

### `.SetMaxHealth()`
- **Observed Arguments:** 'ghost.GetMaxHealth * bonus / 100', 'altar.health + .GetEffectParam("item_altar_bonus", 1', 'that1.GetMaxHealth(', '.state_big_max_health', 'wolf.maxhealth + .AsUnit('

### `.SetMinRange()`
- **Observed Arguments:** '.crystal_tower_min_range', '.hero_of_the_dead.min_range'

### `.SetMinimapFlag()`
- **Observed Arguments:** 'true', 'false'

### `.SetModalButton()`
- **Observed Arguments:** '.mb_mind_twist', 'u.mb_lifesteal', '.mb_channeling', 'u.mb_holyshield', '.mb_invisibility'

### `.SetNextAction()`
- **Observed Arguments:** 'AIActionAttackAll', 'AIActionDefend', 'AIActionCastEye', 'AIActionRetreat', 'AIActionHeal'

### `.SetNoCollisionCheck()`
- **Observed Arguments:** 'true', 'false'

### `.SetNoRandomItemFlag()`
- **Observed Arguments:** 'true', 'false'

### `.SetNoTransparent()`
- **Observed Arguments:** 'true', 'false'

### `.SetNoselectFlag()`
- **Observed Arguments:** 'true', 'false'

### `.SetPartDesc()`
- **Observed Arguments:** '"data/particles/PainLink.part.xml"', '"data/particles/SoulLinkOnDamage.part.xml"', '"data/particles/SoulLink.part.xml"', '"data/particles/PainLinkOnDamage.part.xml"'

### `.SetPlayer()`
- **Observed Arguments:** 'me.player', 'last_player_found', '15', '.townhall.player', 'player'

### `.SetPos()`
- **Observed Arguments:** '.pos', 'b.pos', 'oFramework.GetEntityPointByIndex(EntityPointExit,0', 'target', 'linked.exact_pos'

### `.SetProjectileClass()`
- **Observed Arguments:** 'GetClassStr("Human_Longbowman", "projectile_class"', '""', '"Human_MonkProjectile"', '.frostarrows_projectileclass', '"Forester_Stalker_Projectile"'

### `.SetRallyTarget()`
- **Observed Arguments:** 'pt', 'obj'

### `.SetRange()`
- **Observed Arguments:** 'u.range', '.werewolf_state_range', '.init_close_combat_range', '.range * 2', '.hero_of_the_dead.GetRange('

### `.SetRecharging()`
- **Observed Arguments:** 'cmdid, false', 'cmdname, true', 'cmdname, false', 'name, true'

### `.SetRevealer()`
- **Observed Arguments:** 'true'

### `.SetSelectionCommand()`
- **Observed Arguments:** 'objs, "teleport", ptDest'

### `.SetSight()`
- **Observed Arguments:** '.burrowed_sight', '.hero_of_the_dead.GetSight(', '.GetSight(', '.sight'

### `.SetSightEx()`
- **Observed Arguments:** '0', '90', '.sight'

### `.SetSpeedFactor()`
- **Observed Arguments:** '.speed_factor/3', '.speed_factor*3', '100', '.factor * .speed_factor', 'u.speed_factor + GetClassInt("Human_Swordsman", "stamina_speed_bonus"'

### `.SetSpiritFX()`
- **Observed Arguments:** 'true'

### `.SetSpiritualized()`
- **Observed Arguments:** 'true'

### `.SetState()`
- **Observed Arguments:** '2', '1', '4'

### `.SetStatePlayingAnims()`
- **Observed Arguments:** '.GetState('

### `.SetStillFrame()`
- **Observed Arguments:** '0', 'frame', 'nFrame'

### `.SetTranslucency()`
- **Observed Arguments:** 'step', '20', '100-nPercent', '100', '0'

### `.SetUnbuiltState()`

### `.SetUncontrollableFlag()`
- **Observed Arguments:** 'true', 'false'

### `.SetUnitSounds()`
- **Observed Arguments:** 'true', 'false'

### `.SetVisible()`
- **Observed Arguments:** 'true', 'false'

### `.SetWalkAnim()`
- **Observed Arguments:** 'AnimSpecial6', 'AnimWalk1', 'AnimSpecial7', 'AnimWalk2'

### `.SetZ()`
- **Observed Arguments:** 'GetTerrainHeight(.pos', 'newunit.AsFlying.z + nZ', 'n - (i / 5', '.start_z'

### `.ShouldGotoForm()`
- **Observed Arguments:** 'u.pos', 'pt'

### `.Siege()`
- **Observed Arguments:** 'oTarget, 1, 0'

### `.SkillName()`
- **Observed Arguments:** '4', 's + 1'

### `.SpawnItem()`
- **Observed Arguments:** '0, strPotions[i]'

### `.StartAnim()`
- **Observed Arguments:** '3', '7', '1', '4', '1, .pos + ((.GetDir('

### `.StartFadeAway()`

### `.Stop()`
- **Observed Arguments:** '200', '1000', '2000'

### `.StopEmitters()`

### `.SwapItems()`
- **Observed Arguments:** 'pt.x, pt.y'

### `.TimePastLastAttack()`

### `.TimeToActionMoment()`

### `.TimeToAnimFinish()`

### `.TimeWithoutAttack()`

### `.TimeWithoutWalking()`

### `.TurnDirsNeeded()`
- **Observed Arguments:** 'AnimSpecial1, ptSrcDir, ptDestDir'

### `.UnregSubObj()`
- **Observed Arguments:** '.building_upgrade', 'this'

### `.UpdateItemEffects()`
- **Observed Arguments:** 'true', 'false'

### `.UsingCustomAttackAnim()`

## 3. Object Properties
| Property | Occurrences |
| :--- | :--- |
| `.pos` | 1142 |
| `.player` | 1120 |
| `.count` | 488 |
| `.class` | 274 |
| `.bl` | 222 |
| `.command` | 203 |
| `.proj_owner` | 177 |
| `.proj_target` | 176 |
| `.user_flags1` | 160 |
| `.sight` | 145 |
| `.health` | 135 |
| `.cant_be_stunned` | 128 |
| `.energy` | 114 |
| `.xml` | 111 |
| `.part` | 107 |
| `.train` | 98 |
| `.lev` | 93 |
| `.modal_button` | 92 |
| `.damage` | 72 |
| `.cost` | 69 |
| `.rally_object` | 68 |
| `.reserved_obj5` | 60 |
| `.proj_time` | 59 |
| `.exact_pos` | 58 |
| `.next_command` | 58 |
| `.new_building` | 58 |
| `.townhall` | 55 |
| `.wav` | 54 |
| `.angle` | 53 |
| `.range` | 51 |
| `.armor` | 51 |
| `.building_upgrade` | 51 |
| `.ai_micro_action` | 50 |
| `.center` | 46 |
| `.vs` | 46 |
| `.start` | 46 |
| `.radius` | 44 |
| `.on_crystal_tower` | 43 |
| `.constantly_idle_played` | 43 |
| `.current_action` | 40 |
| `.bmp` | 36 |
| `.burrowed` | 36 |
| `.wm_wolf1` | 36 |
| `.wm_wolf2` | 36 |
| `.wm_wolf3` | 36 |
| `.special_visual_obj` | 34 |
| `.mine` | 34 |
| `.reserved_int0` | 33 |
| `.next_action` | 31 |
| `.hero_of_the_dead` | 31 |
| `.wm_wolf4` | 30 |
| `.in_shelter` | 30 |
| `.meteor1` | 29 |
| `.evacuating` | 28 |
| `.meteor2` | 28 |
| `.fake_queuer_townhall` | 28 |
| `.meteor3` | 27 |
| `.meteor4` | 27 |
| `.independent_glory` | 27 |
| `.special_visual_obj2` | 27 |
| `.commanded_army` | 27 |
| `.builder_mine` | 27 |
| `.support_points` | 26 |
| `.queen_state` | 25 |
| `.owner` | 24 |
| `.attack_angle_parts` | 24 |
| `.rolling` | 24 |
| `.hero` | 23 |
| `.idle_anim_percent` | 23 |
| `.stand_pos_end_time` | 23 |
| `.independent_unit_1` | 23 |
| `.parent_building` | 22 |
| `.fake_unit1` | 22 |
| `.fake_unit2` | 22 |
| `.maxhealth` | 21 |
| `.promille_ready` | 21 |
| `.target_to_heal` | 21 |
| `.angle_to_reach` | 20 |
| `.number_wolves` | 20 |
| `.ressurection_began` | 19 |
| `.upgrade_finish_state` | 19 |
| `.building_owner` | 19 |
| `.speed` | 19 |
| `.projectile_class` | 19 |
| `.dragon_townhall` | 19 |
| `.tower_unit` | 19 |
| `.race` | 18 |
| `.dont_return_population` | 18 |
| `.independent_unit_1_glory` | 18 |
| `.wolf_master` | 18 |
| `.speed_factor` | 17 |
| `.amount` | 17 |
| `.independent_unit_2_glory` | 17 |
| `.shelter_radius` | 17 |
| `.mb_heal` | 16 |
| `.dest` | 16 |
| `.race_str` | 16 |
| `.building_upgrade_prs` | 16 |
| `.glow_trans` | 16 |
| `.wolf_state` | 16 |
| `.army_value_to_spawn` | 16 |
| `.tower` | 15 |
| `.open` | 15 |
| `.plant_target` | 15 |
| `.building_flow` | 15 |
| `.queen_of_the_wolves` | 15 |
| `.ind_fake_queuer` | 14 |
| `.meteor_radius` | 14 |
| `.target_pt` | 14 |
| `.curse_owner` | 14 |
| `.seedkeeper` | 14 |
| `.shelter_target` | 14 |
| `.independent_unit_2` | 14 |
| `.ai_specials_enabled` | 13 |
| `.mb_channeling` | 13 |
| `.build_time` | 13 |
| `.attacking` | 13 |
| `.in_air` | 13 |
| `.militia_glow_trans` | 13 |
| `.lasttarget` | 12 |
| `.ind_tower` | 12 |
| `.activated_bash` | 12 |
| `.activated_death_blow` | 12 |
| `.check_for_target_time` | 12 |
| `.min_gold_per_repair` | 12 |
| `.item_count` | 12 |
| `.sent_by_auto_gather` | 12 |
| `.militia_applied` | 12 |
| `.max_army_value` | 12 |
| `.mb_mind_twist` | 11 |
| `.mb_exorcism` | 11 |
| `.mb_holyshield` | 11 |
| `.deposit_busy` | 11 |
| `.activated_glow` | 11 |
| `.raise_spirits_energy` | 11 |
| `.disabled` | 11 |
| `.hatch1` | 11 |
| `.werewolf_state` | 11 |
| `.stalker_master` | 11 |
| `.thorn_do_damage` | 11 |
| `.in_attack` | 11 |
| `.unit_attacked` | 11 |
| `.working_part` | 11 |
| `.starstorm` | 11 |
| `.collector_id` | 10 |
| `.to_be_vitalized` | 10 |
| `.to_be_fatigued` | 10 |
| `.cannon` | 10 |
| `.legendary_unit` | 10 |
| `.fake_queuer` | 10 |
| `.initial_damage` | 10 |
| `.passability_placed` | 10 |
| `.clr_end` | 10 |
| `.caster` | 10 |
| `.repair_flow` | 10 |
| `.stun_time` | 10 |
| `.salvation_altar` | 10 |
| `.nearby_buildings` | 10 |
| `.mb_raise_spirits` | 9 |
| `.rangers` | 9 |
| `.wolfmasters` | 9 |
| `.max_items` | 9 |
| `.mind_twist_energy` | 9 |
| `.defence_type` | 9 |
| `.unit_to_attack` | 9 |
| `.user_target1` | 9 |
| `.repair_target` | 9 |
| `.attack_last_time` | 9 |
| `.cactus_owner` | 9 |
| `.destination` | 9 |
| `.chasing` | 9 |
| `.magicexposure_just_developed` | 9 |
| `.heal_return_to_pos` | 9 |
| `.energy_heal` | 9 |
| `.energy_to_cast_needed` | 9 |
| `.souls_collected` | 9 |
| `.ai_time_last_commanded` | 8 |
| `.mb_vitalize` | 8 |
| `.mb_fatigue` | 8 |
| `.darkmage` | 8 |
| `.oracle` | 8 |
| `.builders` | 8 |
| `.flying` | 8 |
| `.attack_duration` | 8 |
| `.fixed` | 8 |
| `.attack_angle` | 8 |
| `.projectile_dist` | 8 |
| `.projectile_angle` | 8 |
| `.ps` | 8 |
| `.mind_blend_just_developed` | 8 |
| `.has_mind_blend` | 8 |
| `.killer` | 8 |
| `.hatch2` | 8 |
| `.hatch3` | 8 |
| `.mage_tower` | 8 |
| `.dist_travelled` | 8 |
| `.max_number_wolves` | 8 |
| `.shamans_channeled` | 8 |
| `.energy_vitalize` | 8 |
| `.energy_fatigue` | 8 |
| `.unit_possessed` | 8 |
| `.workers_townhall` | 8 |
| `.user_attack_target` | 8 |
| `.starstorm_owner` | 8 |
| `.factor` | 8 |
| `.mb_invisibility` | 7 |
| `.ai_guard_is_running` | 7 |
| `.workers` | 7 |
| `.collectors` | 7 |
| `.crystal_tower` | 7 |
| `.raise_spirits_pause` | 7 |
| `.user_target2` | 7 |
| `.cloudofdarkness_justdeveloped` | 7 |
| `.painlink_damagetarget` | 7 |
| `.natural_growth` | 7 |
| `.salvation_owner` | 7 |
| `.werewolf_ghost_process` | 7 |
| `.the_seedkeeper` | 7 |
| `.state` | 7 |
| `.the_target` | 7 |
| `.l_door` | 7 |
| `.has_magic_exposure` | 7 |
| `.the_hero` | 7 |
| `.energy_lifesteal` | 7 |
| `.exorcism_energy_cost` | 7 |
| `.ht_target` | 7 |
| `.attack_energy` | 7 |
| `.next_target` | 7 |
| `.gather_after_repair` | 7 |
| `.ai_danger` | 6 |
| `.ai_value` | 6 |
| `.disciple` | 6 |
| `.spirit` | 6 |
| `.monk` | 6 |
| `.far_building` | 6 |
| `.legendary` | 6 |
| `.left` | 6 |
| `.top` | 6 |
| `.clr_current` | 6 |
| `.glow_color_change` | 6 |
| `.raise_spirits_effect` | 6 |
| `.health_repair` | 6 |
| `.health_fract_repair` | 6 |
| `.gold_repair_percent` | 6 |
| `.stolen_status` | 6 |
| `.gold_flow_obj` | 6 |
| `.tangent_search_deg_step` | 6 |
| `.repair_check_time` | 6 |
| `.dragon_exit_glory` | 6 |
| `.destroy_dragon_townhall` | 6 |
| `.damage_protection` | 6 |
| `.valid_for_spiritualization` | 6 |
| `.spiritualize_unit_value` | 6 |
| `.valid_for_spiritualization_uncontrollable` | 6 |
| `.start_pos` | 6 |
| `.thorn_size` | 6 |
| `.time_between_thorns` | 6 |
| `.last_passable_pos` | 6 |
| `.shaman_last_attack_time` | 6 |
| `.gather_start_time` | 6 |
| `.framework_class` | 6 |
| `.dismantle_framework` | 6 |
| `.altar_just_placed` | 6 |
| `.heal_return_pos` | 6 |
| `.spiritual_fire_radius2` | 6 |
| `.invisible_time_effect` | 6 |
| `.spiritual_fire_effect` | 6 |
| `.charge_just_developed` | 6 |
| `.flank_just_developed` | 6 |
| `.promotion_just_developed` | 6 |
| `.glory_already_captured` | 6 |
| `.glory_already_captured_div` | 6 |
| `.tower_unit_on_position` | 6 |
| `.tower_created` | 6 |
| `.attack_dist` | 6 |
| `.recharge_bonus` | 6 |

## 4. AI Constants (`AIGetConst`)
- `AISmallArmyAppraoch`
- `AISmallArmyRetreatPoint`
- `AgressiveActionDelay`
- `AttackTargetPlayerMinDiff`
- `AwayFromCentralObjDist`
- `BuilderSendInterval`
- `DevelopDelay`
- `DontRebuildWellAfterSoMuchGems`
- `ExpandFirstTime`
- `ExpandSendNextWorkerAfter`
- `FiveTowersTime`
- `ForceDefendDiff`
- `FourIndTowersTime`
- `FourTowersTime`
- `GloryResponseTime`
- `HeroResponseTime`
- `HeroSleepAftetSkillUse`
- `HeroesAndSkillGlorySpendPerc`
- `HeroesGlorySpendOnOpen`
- `MaxHistorySize`
- `MicroResponseTime`
- `MinBattleDuration`
- `ModesUpdatePeriodFixed`
- `ModesUpdatePeriodRandom`
- `NewHeroesGlorySpentPerc`
- `OldUnitHPResetPeriod`
- `OneIndTowerTime`
- `OneTowerTime`
- `OpenScriptDelay`
- `RedZoneHealth`
- `RetreatDiffonDefend`
- `RetreatDiffvsColony`
- `RetreatDiffvsPlayer`
- `RetreatDistToBase`
- `RetreatFactorOn30PercHealth`
- `RetreatFactorOn45PercHealth`
- `RetreatFactorOn65PercHealth`
- `RevealerTime`
- `SecondGoldMineTime`
- `SecondMagicWellTime`
- `StopRetreatAfterTime`
- `StrategyRequestsRepostTime`
- `StrategyResponseTime`
- `TargetChooseRandomnessIncrease`
- `ThreeIndTowersTime`
- `ThreeTowersTime`
- `TimeoutModeAdjust`
- `TwoIndTowersTime`
- `TwoTowersTime`

## 5. Environment Variables (`EnvRead/Write`)
- `/HumanGoldMineEntity_X`
- `/HumanGoldMineEntity_Y`
- `ColonySpecialAttackX`
- `ColonySpecialAttackY`
- `ColonySpecialCannonX`
- `ColonySpecialCannonY`
- `ColonySpecialTeleportX`
- `ColonySpecialTeleportY`
- `ColonySpecialX`
- `ColonySpecialY`
- `Dragons_Portal`
- `Houses_Built`
- `Max_Soulwatchers`
- `Nomads_Bazar`
- `Race_Elves`
- `Race_Nomads`
- `Race_Shades`
- `Race_Trolls`
- `Soulwatcher_LastSummonTime`
- `StrategyDarkMageRequest`
- `StrategyRequestGoldGhost`
- `StrategyRequestMonks`
- `StrategyRequestMonksLastTime`
- `StrategyRequestRangers`
- `StrategyRequestRangersLastTime`
- `StrategyRequestReinforce`
- `StrategyRequestReinforceLastTime`
- `StrategyRequestReveal`
- `StrategyRequestRevealLastTime`
- `TownhallUpgrades/`
- `colony`
- `endangered`
- `endangeredtime`
- `endangeredvalue`
- `enemiessightedtime`
- `enemiessightedx`
- `enemiessightedy`
- `last_glory_increase`
- `lastcaptured`
- `lastcapturedtime`
- `training_heroes`
- `worker_sent`
