# Script Hierarchy Map

This document maps the entire hierarchical execution flow of `.vs` scripts in the Rising Kingdoms engine.

## Root Scripts

The following scripts are considered 'Master' or 'Root' scripts because they are triggered directly by XML files or by the hardcoded engine, and act as the starting point for execution trees.

```text
aidebug_behaviour.vs  <-- [Triggered by: basetownhall.sc.xml, independent_settlement.sc.xml, unit.sc.xml]

army.strategy.vs  <-- [Engine Hardcoded Trigger]
├── aih_attack_all.vs
├── aih_defend.vs
├── aih_fight.vs
├── aih_forester_cast_allseeingeye.vs
├── aih_heal.vs
├── aih_join.vs
├── aih_prep_move.vs
├── aih_retreat.vs
└── aih_take_colony_small_army.vs

base_framework_die.vs  <-- [Triggered by: base_framework.sc.xml]

basedeposit_init.vs  <-- [Triggered by: basedeposit.sc.xml]

basedyingbuilding_idle.vs  <-- [Triggered by: basedyingbuilding.sc.xml]

basedyingbuilding_init.vs  <-- [Triggered by: basedyingbuilding.sc.xml]

basegameobject_init.vs  <-- [Triggered by: basegameobject.sc.xml]

basegemsdeposit_init.vs  <-- [Triggered by: basegemsdeposit.sc.xml]

basehouse_init.vs  <-- [Triggered by: forester_mage_tower.sc.xml, human_supportbuilding.sc.xml]

basehouse_onconstruct.vs  <-- [Triggered by: forester_mage_tower.sc.xml, human_supportbuilding.sc.xml]

basehouse_ondie.vs  <-- [Triggered by: human_supportbuilding.sc.xml]

basehouse_onsetplayer.vs  <-- [Triggered by: forester_mage_tower.sc.xml, human_supportbuilding.sc.xml]

baseindependenthouse_idle.vs  <-- [Triggered by: baseindependenthouse.sc.xml]

baseindependenthouse_init.vs  <-- [Triggered by: baseindependenthouse.sc.xml]

baseplant_set_plant_target.vs  <-- [Triggered by: baseplant.sc.xml]

basetownbuilding_waiting_to_be_built.vs  <-- [Triggered by: basetownbuilding.sc.xml]

basetownhall_behavior_gold_glory.vs  <-- [Triggered by: basetownhall.sc.xml]

basetownhall_init.vs  <-- [Triggered by: basetownhall.sc.xml]
└── basetownhall_ondie.vs

basetownhall_ondie.vs  <-- [Triggered by: basetownhall.sc.xml]

basetownhall_setplayer.vs  <-- [Triggered by: basetownhall.sc.xml]

baseworker_ondamage.vs  <-- [Triggered by: baseworker.sc.xml]

baseworker_ondie.vs  <-- [Triggered by: baseworker.sc.xml]

building_being_restored.vs  <-- [Triggered by: building.sc.xml]

building_cancel_build.vs  <-- [Triggered by: basic.xml]

building_cancel_build_verify.vs  <-- [Triggered by: basic.xml]

building_init.vs  <-- [Triggered by: building.sc.xml]

building_oncancelbuild.vs  <-- [Triggered by: building.sc.xml]

building_onconstruct.vs  <-- [Triggered by: building.sc.xml]

building_ondie.vs  <-- [Triggered by: building.sc.xml]

building_placing_drag.vs  <-- [Triggered by: _templates.xml]

building_placing_drag_far_from_townhall.vs  <-- [Triggered by: _templates.xml]

building_placing_drag_gold_mine.vs  <-- [Triggered by: darkling_construction.xml, forester_construction.xml]

building_placing_drag_human_gold_mine.vs  <-- [Triggered by: human_construction.xml]

building_placing_drag_magic_area.vs  <-- [Triggered by: forester_construction.xml]

building_placing_drag_magic_well.vs  <-- [Triggered by: forester_construction.xml]

building_placing_drag_shelter.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

building_set_rally.vs  <-- [Triggered by: building.sc.xml, basic.xml]

building_setplayer.vs  <-- [Triggered by: building.sc.xml]

building_train.vs  <-- [Triggered by: building.sc.xml]
└── train.vs

building_train_hero.vs  <-- [Triggered by: darkling_townhall.sc.xml, forester_townhall.sc.xml, human_townhall.sc.xml]
└── train.vs

building_upgrade_onfinish.vs  <-- [Triggered by: building.sc.xml]

building_upgrade_verify.vs  <-- [Triggered by: _templates.xml]

buildingupgrade.vs  <-- [Triggered by: building.sc.xml]

buildingupgrade_candie.vs  <-- [Triggered by: building.sc.xml]

buildingupgradeprogress_idle.vs  <-- [Triggered by: buildingupgradeprogress.sc.xml]

buildingupgradereverse.vs  <-- [Triggered by: buildingupgrade.sc.xml]

butterfly_idle.vs  <-- [Triggered by: butterfly.sc.xml]

butterfly_init.vs  <-- [Triggered by: butterfly.sc.xml]

chest_init.vs  <-- [Triggered by: basechest.sc.xml]

colonyunit_level1_verify.vs  <-- [Triggered by: dragons_commands.xml, _templates.xml]

colonyunit_level2_verify.vs  <-- [Triggered by: dragons_commands.xml, _templates.xml]

cost_default.vs  <-- [Triggered by: elves_commands.xml, human_hero_wizard_of_the_bow.xml, shades_commands.xml...]

cost_house.vs  <-- [Triggered by: forester_construction.xml, human_construction.xml]

cost_independent.vs  <-- [Triggered by: dragons_commands.xml, _templates.xml]

costcheck_default.vs  <-- [Triggered by: elves_commands.xml, forester_construction.xml, human_hero_wizard_of_the_bow.xml...]

crystalspire_verify.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_alchemistguild_ondie.vs  <-- [Triggered by: darkling_alchemistguild.sc.xml]

darkling_angelofdeath_doattack.vs  <-- [Triggered by: darkling_angelofdeath.sc.xml]

darkling_angelofdeath_init.vs  <-- [Triggered by: darkling_angelofdeath.sc.xml]

darkling_apostleofdeath_doattack.vs  <-- [Triggered by: darkling_apostleofdeath.sc.xml]

darkling_apostleofdeath_init.vs  <-- [Triggered by: darkling_apostleofdeath.sc.xml]

darkling_apostleofdeath_ondie.vs  <-- [Triggered by: darkling_apostleofdeath.sc.xml]

darkling_apostleofdeathghost_divine_journey_end.vs  <-- [Triggered by: darkling_apostleofdeathghost.sc.xml]

darkling_apostleofdeathghost_ghost_appear.vs  <-- [Triggered by: darkling_apostleofdeathghost.sc.xml]

darkling_apostleofdeathghost_init.vs  <-- [Triggered by: darkling_apostleofdeathghost.sc.xml]

darkling_apostleofdeathghost_oninside.vs  <-- [Triggered by: darkling_apostleofdeathghost.sc.xml]

darkling_axemaster_bash.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_bash_verify.vs  <-- [Triggered by: darkling_hero_axemaster.xml]

darkling_axemaster_behavior_glow.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_death_blow.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_death_blow_verify.vs  <-- [Triggered by: darkling_hero_axemaster.xml]

darkling_axemaster_doattack.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_ghost_appear.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_init.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_invincibility.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_leap_attack.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_revenge.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_axemaster_revenge_shockwave.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

darkling_basebuildanimation_disappear.vs  <-- [Triggered by: darkling_basebuildanimation.sc.xml]

darkling_basebuildanimation_idle.vs  <-- [Triggered by: darkling_basebuildanimation.sc.xml]

darkling_basetownbuilding_being_built.vs  <-- [Triggered by: darkling_basetownbuilding.sc.xml, darkling_tower.sc.xml]

darkling_basetownbuilding_being_built_far.vs  <-- [Triggered by: darkling_basetownbuilding.sc.xml, darkling_tower.sc.xml]

darkling_basetownbuilding_ondie.vs  <-- [Triggered by: darkling_basetownbuilding.sc.xml, darkling_tower.sc.xml]

darkling_building_oncancelbuild.vs  <-- [Triggered by: darkling_basetownbuilding.sc.xml, darkling_tower.sc.xml]

darkling_buildingupgrade_appear.vs  <-- [Triggered by: darklingbuildingupgrade.sc.xml]

darkling_buildingupgrade_idle.vs  <-- [Triggered by: darklingbuildingupgrade.sc.xml]

darkling_cannoneer_proj_idle.vs  <-- [Triggered by: darkling_cannoneer_proj.sc.xml]

darkling_crystalspire.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_crystalspire_gemcollection.vs  <-- [Triggered by: darkling_towerupgrade_crystalspire.sc.xml]

darkling_crystalspire_ondie.vs  <-- [Triggered by: darkling_towerupgrade_crystalspire.sc.xml]

darkling_dark_mage_build_far_from_townhall.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_dark_mage_continue_building.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_dark_mage_continue_building_onfinish.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_dark_mage_continue_building_verify.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_advance.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_attack.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_doattack.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_engage.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_engage_unit_type.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_gold_essence.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_gold_essence_onfinish.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_gold_essence_verify.vs  <-- [Triggered by: darkling_units.xml]

darkling_darkmage_idle.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_init.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_ondie.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_projectile_idle.vs  <-- [Triggered by: darkling_darkmage_projectile.sc.xml]

darkling_darkmage_repair.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_repair_verify.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkmage_repairprojectile_idle.vs  <-- [Triggered by: darkling_darkmage_repairprojectile.sc.xml]

darkling_darkmage_stand_position.vs  <-- [Triggered by: darkling_darkmage.sc.xml]

darkling_darkrider_behavior.vs  <-- [Triggered by: darkling_darkrider.sc.xml]

darkling_darkrider_proj_idle.vs  <-- [Triggered by: darkling_darkrider_projectile.sc.xml]

darkling_disciple_init.vs  <-- [Triggered by: darkling_disciple.sc.xml]

darkling_disciple_ondie.vs  <-- [Triggered by: darkling_disciple.sc.xml]

darkling_disciple_projectile_idle.vs  <-- [Triggered by: darkling_discipleaxe.sc.xml]

darkling_disciple_strengthoffaith.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_embertower.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_embertower_oninside.vs  <-- [Triggered by: darkling_towerupgrade_ember.sc.xml]

darkling_empath_dichotimize.vs  <-- [Triggered by: darkling_empath.sc.xml]

darkling_empath_disintegrate.vs  <-- [Triggered by: darkling_empath.sc.xml]

darkling_empath_divinejourney.vs  <-- [Triggered by: darkling_empath.sc.xml]

darkling_empath_mindblaze.vs  <-- [Triggered by: darkling_empath.sc.xml]

darkling_empath_possession.vs  <-- [Triggered by: darkling_empath.sc.xml]

darkling_empath_realityripple.vs  <-- [Triggered by: darkling_empath.sc.xml]

darkling_empath_resurrect.vs  <-- [Triggered by: darkling_empath.sc.xml]

darkling_fanatic_behavior_energy.vs  <-- [Triggered by: darkling_fanatic.sc.xml]

darkling_fanatic_engage.vs  <-- [Triggered by: darkling_fanatic.sc.xml]

darkling_fanatic_engage_unit_type.vs  <-- [Triggered by: darkling_fanatic.sc.xml]

darkling_fanatic_idle.vs  <-- [Triggered by: darkling_fanatic.sc.xml]

darkling_fanatic_init.vs  <-- [Triggered by: darkling_fanatic.sc.xml]

darkling_fanatic_ondie.vs  <-- [Triggered by: darkling_fanatic.sc.xml]

darkling_ghost_appear.vs  <-- [Triggered by: darkling_ghost.sc.xml]

darkling_goldmine_behavior.vs  <-- [Triggered by: darkling_goldmine.sc.xml]

darkling_goldmine_ondie.vs  <-- [Triggered by: darkling_goldmine.sc.xml]

darkling_goldmine_train.vs  <-- [Triggered by: darkling_goldmine.sc.xml]

darkling_goldspirit_lifebond.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_goldspirit_ondie.vs  <-- [Triggered by: darkling_goldspirit.sc.xml]

darkling_magmatower.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_magmatower_behavior.vs  <-- [Triggered by: darkling_tower.sc.xml]

darkling_meditation.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_meteor_behavior.vs  <-- [Triggered by: darkling_meteor.sc.xml]

darkling_meteor_devastate.vs  <-- [Triggered by: darkling_meteor.sc.xml]

darkling_meteor_evacuate.vs  <-- [Triggered by: darkling_meteor.sc.xml]

darkling_meteor_idle.vs  <-- [Triggered by: darkling_meteor.sc.xml]

darkling_meteor_init.vs  <-- [Triggered by: darkling_meteor.sc.xml]

darkling_meteor_ondie.vs  <-- [Triggered by: darkling_meteor.sc.xml]

darkling_nightassassin_angelofdeath.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_backstab.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_cloudofdarkness.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

darkling_nightassassin_cloudofdarkness_undev.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

darkling_nightassassin_confuse.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_ghost_appear.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_idle.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_init.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_onenterarea.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_onexitarea.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_oninsidearea.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_onresurrect.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_painlink_behavior.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_shadewalk.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_shadowsofthenight.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

darkling_nightassassin_shadowsofthenight_behavior.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

darkling_nightassassin_shadowsofthenight_undev.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

darkling_nightfall.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_nightfall_onenterarea.vs  <-- [Triggered by: darkling_alchemistguild.sc.xml]

darkling_nightfall_onexitarea.vs  <-- [Triggered by: darkling_alchemistguild.sc.xml]

darkling_nightfall_oninsidearea.vs  <-- [Triggered by: darkling_alchemistguild.sc.xml]

darkling_nightweb.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_realityripple_behavior.vs  <-- [Triggered by: realityripplearea.sc.xml]

darkling_realityripple_oninsidearea.vs  <-- [Triggered by: realityripplearea.sc.xml]

darkling_soulbond.vs  <-- [Triggered by: darkling_townhall.sc.xml]

darkling_soulbond_cost.vs  <-- [Triggered by: darkling_upgrades.xml]

darkling_soulmonger_absorbsoul.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulmonger_behavior_replenish.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulmonger_init.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulmonger_onexitarea.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulmonger_projectileheal_idle.vs  <-- [Triggered by: darkling_soulmonger_projectileheal.sc.xml]

darkling_soulmonger_projectilenova_idle.vs  <-- [Triggered by: darkling_soulmonger_projectilenova.sc.xml]

darkling_soulmonger_recharge.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulmonger_replenish.vs  <-- [Triggered by: darkling_hero_soulmonger.xml]

darkling_soulmonger_replenish_undev.vs  <-- [Triggered by: darkling_hero_soulmonger.xml]

darkling_soulmonger_soulburn.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulmonger_soullink.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulmonger_soulnova.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

darkling_soulwatcher_init.vs  <-- [Triggered by: darkling_soulwatcher.sc.xml]

darkling_soulwatcher_ondamage.vs  <-- [Triggered by: darkling_soulwatcher.sc.xml]

darkling_soulwatcher_ondie.vs  <-- [Triggered by: darkling_soulwatcher.sc.xml]

darkling_spire_placedone.vs  <-- [Triggered by: darkling_construction.xml]

darkling_spire_placeinit.vs  <-- [Triggered by: darkling_construction.xml]

darkling_spirit_divine_journey_end.vs  <-- [Triggered by: darkling_spirit.sc.xml]

darkling_spirit_init.vs  <-- [Triggered by: darkling_spirit.sc.xml]

darkling_stoneshaper_attack.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_attack_onfinish.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_behavior.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_divine_journey_end.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_divine_journey_start.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_engage.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_engage_unit_type.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_init.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_init_meteors.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_ondie.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_onenterarea.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_onexitarea.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_oninsidearea.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_setplayer.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_stand_position.vs  <-- [Triggered by: darkling_stoneshaper.sc.xml]

darkling_stoneshaper_unmark_meteors.vs  <-- [Triggered by: darkling_units.xml]

darkling_tower_behavior.vs  <-- [Triggered by: darkling_tower.sc.xml]

darkling_tower_crystalspire_appear.vs  <-- [Triggered by: darkling_towerupgrade_crystalspire.sc.xml]

darkling_tower_crystalspire_init.vs  <-- [Triggered by: darkling_towerupgrade_crystalspire.sc.xml]

darkling_tower_init.vs  <-- [Triggered by: darkling_tower.sc.xml]

darkling_tower_magmaspire_init.vs  <-- [Triggered by: darkling_towerupgrade_magma.sc.xml]

darkling_tower_setattacktarget.vs  <-- [Triggered by: darkling_tower.sc.xml]

darkling_tower_setattacktarget_verify.vs  <-- [Triggered by: darkling_tower.sc.xml]

darkling_towerflame_idle.vs  <-- [Triggered by: darkling_towerflame.sc.xml]

darkling_towerflame_init.vs  <-- [Triggered by: darkling_towerflame.sc.xml]

darkling_townhall_construct.vs  <-- [Triggered by: darkling_fake_building_queuer.sc.xml]

darkling_townhall_idle.vs  <-- [Triggered by: darkling_townhall.sc.xml]

darkling_townhall_init.vs  <-- [Triggered by: darkling_townhall.sc.xml]

darkling_townhall_ondie.vs  <-- [Triggered by: darkling_townhall.sc.xml]

darkling_townhall_repair.vs  <-- [Triggered by: basic.xml]

darkling_townhall_repair_behavior.vs  <-- [Triggered by: darkling_townhall.sc.xml]

darkling_townhall_spawn_behavior.vs  <-- [Triggered by: darkling_townhall.sc.xml]

darkling_unit_spawn.vs  <-- [Triggered by: basedarklingunit.sc.xml, darkling_axemaster.sc.xml, darkling_empath.sc.xml...]

develop_independent_special.vs  <-- [Triggered by: independent_settlement.sc.xml]
└── develop_skill.vs

develop_independent_special_onfinish.vs  <-- [Triggered by: independent_settlement.sc.xml]

develop_skill.vs  <-- [Triggered by: _templates.xml]

dragon_eye_behavior.vs  <-- [Triggered by: dragons_townhall.sc.xml]

dragon_stun.vs  <-- [Triggered by: dragons_greendragon.sc.xml, dragons_reddragon.sc.xml]

dragons_greendragon_exit_idle.vs  <-- [Triggered by: dragons_greendragon_exit.sc.xml]

dragons_greendragonfire_idle.vs  <-- [Triggered by: dragons_greendragonfire.sc.xml]

dragons_hire.vs  <-- [Triggered by: dragons_townhall.sc.xml]
└── train.vs

dragons_reddragon_attack.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragon_engage.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragon_engage_unit_type.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragon_exit_idle.vs  <-- [Triggered by: dragons_reddragon_exit.sc.xml]

dragons_reddragon_fury.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragon_group_rejoin.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragon_init.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragon_rotate.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragon_stand_position.vs  <-- [Triggered by: dragons_reddragon.sc.xml]

dragons_reddragonfire_idle.vs  <-- [Triggered by: dragons_reddragonfire.sc.xml]

dragons_takeoff.vs  <-- [Triggered by: dragons_greendragon.sc.xml, dragons_reddragon.sc.xml]

dragons_townhall_candie.vs  <-- [Triggered by: dragons_townhall.sc.xml]

dragons_townhall_eye.vs  <-- [Triggered by: dragons_fake_queuer.sc.xml]

dragons_townhall_fury.vs  <-- [Triggered by: dragons_fake_queuer.sc.xml]

dragons_townhall_init.vs  <-- [Triggered by: dragons_townhall.sc.xml]

dragons_townhall_ondie.vs  <-- [Triggered by: dragons_townhall.sc.xml]

dragons_townhall_portal.vs  <-- [Triggered by: dragons_fake_queuer.sc.xml, dragons_commands.xml]

dragons_townhall_teleport.vs  <-- [Triggered by: dragons_fake_queuer.sc.xml]

dragons_townhall_upgrade_die.vs  <-- [Triggered by: dragons_eye.sc.xml, dragons_portal.sc.xml, dragons_stonedragon.sc.xml]

dragons_townhall_upgrade_stone_idle.vs  <-- [Triggered by: dragons_stonedragon.sc.xml]

dragscript_altarofsalvation.vs  <-- [Triggered by: human_hero_battle_angel.xml]

dragscript_queen_wolfmastery.vs  <-- [Triggered by: forester_hero_queen_of_the_wolves.xml]

dragscript_unithighlight.vs  <-- [Triggered by: darkling_hero_axemaster.xml, darkling_hero_empath.xml, darkling_hero_night_assasin.xml...]

dragscript_unithighlight_snap.vs  <-- [Triggered by: forester_hero_sharpshooter.xml]

dummy_method_pt.vs  <-- [Triggered by: baseplant.sc.xml]

dummy_object_idle.vs  <-- [Triggered by: dummy_object.sc.xml]

dummy_script.vs  <-- [Triggered by: darkling_hero_axemaster.xml, darkling_hero_night_assasin.xml, darkling_hero_soulmonger.xml...]

effect_ambush_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_ambush_ondealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_ambush_prepare_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_behavior_curse.vs  <-- [Triggered by: uniteffects.xml]

effect_charm_recharge_add.vs  <-- [Triggered by: uniteffects.xml]

effect_charm_restoration_add.vs  <-- [Triggered by: uniteffects.xml]

effect_die_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_divinejourney_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_electrococoon_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_energy_burn_ondealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_evacuation_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_evacuation_ondealtdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_exposed_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_flanking_dealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_fogstrike_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_frozen_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_goldenshield_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_guardianspirit_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_hatred_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_immortal_ondealtdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_item_chosenone_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_item_exorcism_ondealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_item_regeneration_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_item_returndamage_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_itemmanasteal_dealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_itemmindcontrol_dealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_leadership_attacked_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_liferegen_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_lightning_dealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_lightningshield_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_lightningstorm_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_magicexposure_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_magicsword_onnadd.vs  <-- [Triggered by: uniteffects.xml]

effect_magicsword_onremove.vs  <-- [Triggered by: uniteffects.xml]

effect_magicswords_ondealtdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_mind_twist_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_pain_channeling_ondealtdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_painlink_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_possession_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_promotable_dealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_realityripple_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_reinfspears_damage.vs  <-- [Triggered by: uniteffects.xml]

effect_salvation_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_salvation_ondealtdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_shadows_of_the_night_ondealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_shadows_of_the_night_ondealtdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_slow_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_soullink_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_soullink_hero_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_soullink_ondamagedealt.vs  <-- [Triggered by: uniteffects.xml]

effect_stealth_behavior.vs  <-- [Triggered by: uniteffects.xml]

effect_stealth_ondealdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_stealth_ondealtdamage.vs  <-- [Triggered by: uniteffects.xml]

effect_strengthoftheforest_onadd.vs  <-- [Triggered by: uniteffects.xml]

elves_cost.vs  <-- [Triggered by: elves_commands.xml]

elves_magicmarket_behavior.vs  <-- [Triggered by: elves_magicmarket.sc.xml]

elves_magicmarket_buyitem.vs  <-- [Triggered by: elves_magicmarket.sc.xml]

elves_settlement_init.vs  <-- [Triggered by: elves_settlement.sc.xml]

elves_settlement_spring_of_life.vs  <-- [Triggered by: elves_fake_queuer.sc.xml]

elves_special_visual_die.vs  <-- [Triggered by: elves_spiritofcreationvisual.sc.xml, elves_springoflife.sc.xml]

elves_spirit_oninside.vs  <-- [Triggered by: elves_spiritofcreation.sc.xml]

elves_springoflife_idle.vs  <-- [Triggered by: elves_springoflife.sc.xml]

elves_townhall_init_market.vs  <-- [Triggered by: elves_commands.xml]

entangle_feedback_init.vs  <-- [Triggered by: entanglefeedback.sc.xml]

entangle_feedback_remove_init.vs  <-- [Triggered by: entanglefeedbackremove.sc.xml]

fire_fire.vs  <-- [Triggered by: fire.sc.xml]

fire_idle.vs  <-- [Triggered by: fire.sc.xml]

fire_ondie.vs  <-- [Triggered by: fire.sc.xml]

fire_smoke.vs  <-- [Triggered by: fire.sc.xml]

forester_airshield_idle.vs  <-- [Triggered by: forester_airshield.sc.xml]

forester_airshield_oninside.vs  <-- [Triggered by: forester_airshield.sc.xml]

forester_basetownbuilding_being_built.vs  <-- [Triggered by: forester_basetownbuilding.sc.xml, forester_mage_tower.sc.xml, forester_tower.sc.xml...]

forester_cactus_projectile_idle.vs  <-- [Triggered by: forester_cactus_thorns.sc.xml]

forester_cactus_trap_idle.vs  <-- [Triggered by: forester_cactus_trap.sc.xml]

forester_cactus_trap_init.vs  <-- [Triggered by: forester_cactus_trap.sc.xml]

forester_cactus_venom_particle_idle.vs  <-- [Triggered by: forester_cactus_particle.sc.xml]

forester_clodhopper_armor.vs  <-- [Triggered by: forester_upgrades.xml]

forester_clodhopper_doattack.vs  <-- [Triggered by: forester_clodhopper.sc.xml]

forester_clodhopper_init.vs  <-- [Triggered by: forester_clodhopper.sc.xml]

forester_den_upgrade_knife_throwing.vs  <-- [Triggered by: forester_den.sc.xml, forester_upgrades.xml]

forester_entanglingtower.vs  <-- [Triggered by: forester_upgrades.xml]

forester_fairy_ghost_appear.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_illusion.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_init.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_mind_blend.vs  <-- [Triggered by: forester_fairy.sc.xml, forester_hero_fairy.xml]

forester_fairy_mind_blend_undev.vs  <-- [Triggered by: forester_hero_fairy.xml]

forester_fairy_mind_control.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_onenter.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_onexit.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_oninside.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_onresurrect.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairy_pain_channeling.vs  <-- [Triggered by: forester_fairy.sc.xml, forester_hero_fairy.xml]

forester_fairy_pain_channeling_undev.vs  <-- [Triggered by: forester_hero_fairy.xml]

forester_fairy_rage_impulse.vs  <-- [Triggered by: forester_fairy.sc.xml]

forester_fairypainchannelingprojectile_idle.vs  <-- [Triggered by: forester_fairypainchannelingprojectile.sc.xml]

forester_goldmine_basehatch_idle.vs  <-- [Triggered by: forester_goldmine_basehatch.sc.xml]

forester_goldmine_basehatch_open.vs  <-- [Triggered by: forester_goldmine_basehatch.sc.xml]

forester_goldmine_idle.vs  <-- [Triggered by: forester_goldmine.sc.xml]

forester_goldmine_init.vs  <-- [Triggered by: forester_goldmine.sc.xml]

forester_graywolf_advance.vs  <-- [Triggered by: forester_graywolf.sc.xml]

forester_graywolf_doattack.vs  <-- [Triggered by: forester_graywolf.sc.xml]

forester_graywolf_engage.vs  <-- [Triggered by: forester_graywolf.sc.xml]

forester_graywolf_idle.vs  <-- [Triggered by: forester_graywolf.sc.xml]

forester_graywolf_init.vs  <-- [Triggered by: forester_graywolf.sc.xml]

forester_graywolf_return_to_master.vs  <-- [Triggered by: forester_graywolf.sc.xml]

forester_healing_area_idle.vs  <-- [Triggered by: forester_healing_area.sc.xml]

forester_healing_area_oninside.vs  <-- [Triggered by: forester_healing_area.sc.xml]

forester_house_cast.vs  <-- [Triggered by: forester_construction.xml]

forester_house_createarea.vs  <-- [Triggered by: forester_construction.xml]

forester_house_idle.vs  <-- [Triggered by: forester_mage_tower.sc.xml]

forester_house_ondie.vs  <-- [Triggered by: forester_mage_tower.sc.xml]

forester_hunter_boomerang_idle.vs  <-- [Triggered by: forester_hunterboomerang.sc.xml]

forester_hunter_boomerang_windaway.vs  <-- [Triggered by: forester_hunterboomerang.sc.xml]

forester_huntingparties_behavior.vs  <-- [Triggered by: forester_townhall.sc.xml]

forester_hut_upgrade_idle.vs  <-- [Triggered by: forester_hut_upgrade.sc.xml]

forester_magic_well_idle.vs  <-- [Triggered by: forester_magicwell.sc.xml]

forester_magic_well_init.vs  <-- [Triggered by: forester_magicwell.sc.xml]

forester_overlord_behavior_entangle.vs  <-- [Triggered by: forester_overlord.sc.xml]

forester_overlord_behavior_specials.vs  <-- [Triggered by: forester_overlord.sc.xml]

forester_overlord_cactusbomb.vs  <-- [Triggered by: forester_overlord.sc.xml]

forester_overlord_idle.vs  <-- [Triggered by: forester_overlord.sc.xml]

forester_overlord_init.vs  <-- [Triggered by: forester_overlord.sc.xml]

forester_overlord_plantbeast.vs  <-- [Triggered by: forester_overlord.sc.xml]

forester_overlord_thorns.vs  <-- [Triggered by: forester_overlord.sc.xml]

forester_queen_airshield.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_behavior_werewolf.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_divine_journey_end.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_divine_journey_start.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_doattack.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_ghost_appear.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_ghost_wolves.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml, forester_hero_queen_of_the_wolves.xml]

forester_queen_ghost_wolves_undev.vs  <-- [Triggered by: forester_hero_queen_of_the_wolves.xml]

forester_queen_idle.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_init.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_post_teleport.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_projectile_idle.vs  <-- [Triggered by: forester_queenofthewolves_projectile.sc.xml]

forester_queen_revive_obj.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_revive_pt.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_stand_position.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_stun.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_summon_assasin.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_summon_behavior.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_werewolf_form.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_queen_werewolf_form_leave.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

forester_ranger_init.vs  <-- [Triggered by: forester_ranger.sc.xml]

forester_ranger_strength_training.vs  <-- [Triggered by: forester_upgrades.xml]

forester_rangerarrow_idle.vs  <-- [Triggered by: forester_rangerarrow.sc.xml]

forester_shaman_advance.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_attack.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_attack_onfinish.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_attack_verify.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_behavior_rangerecalc.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_channel.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_channel_onfinish.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_engage.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_engage_unit_type.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_fatigue.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_fatigue_onfinish.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_idle.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_init.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_move_cmd.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_stand_position.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_switch_fatigue.vs  <-- [Triggered by: forester_units.xml]

forester_shaman_switch_vitalize.vs  <-- [Triggered by: forester_units.xml]

forester_shaman_vitalize.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shaman_vitalize_onfinish.vs  <-- [Triggered by: forester_shaman.sc.xml]

forester_shamanbaseprojectile_idle.vs  <-- [Triggered by: forester_shamanbaseprojectile.sc.xml]

forester_shamanchannelprojectile_idle.vs  <-- [Triggered by: forester_shamanprojectilechannel.sc.xml]

forester_sharpshooter_aimed_shot.vs  <-- [Triggered by: forester_sharpshooter.sc.xml]

forester_sharpshooter_ambush_special.vs  <-- [Triggered by: forester_sharpshooter.sc.xml]

forester_sharpshooter_corrosive_gas_shot.vs  <-- [Triggered by: forester_sharpshooter.sc.xml]

forester_sharpshooter_eagle_eye.vs  <-- [Triggered by: forester_sharpshooter.sc.xml, forester_hero_sharpshooter.xml]

forester_sharpshooter_eagle_eye_undev.vs  <-- [Triggered by: forester_hero_sharpshooter.xml]

forester_sharpshooter_entangling_shot.vs  <-- [Triggered by: forester_sharpshooter.sc.xml]

forester_sharpshooter_fog_idle.vs  <-- [Triggered by: forester_sharpshooter_fog.sc.xml]

forester_sharpshooter_fog_onexit.vs  <-- [Triggered by: forester_sharpshooter_fog.sc.xml]

forester_sharpshooter_fog_oninside.vs  <-- [Triggered by: forester_sharpshooter_fog.sc.xml]

forester_sharpshooter_fog_strike.vs  <-- [Triggered by: forester_sharpshooter.sc.xml]

forester_sharpshooter_splittingarrow_idle.vs  <-- [Triggered by: forester_sharpshootersplittingarrow.sc.xml]

forester_sharpshooter_splittingarrows_dev.vs  <-- [Triggered by: forester_hero_sharpshooter.xml]

forester_sharpshooter_splittingarrows_undev.vs  <-- [Triggered by: forester_hero_sharpshooter.xml]

forester_sharpshooteraimedarrow_idle.vs  <-- [Triggered by: forester_sharpshooteraimedarrow.sc.xml]

forester_sharpshootercorrosivegas_oninside.vs  <-- [Triggered by: forester_sharpshootercorrosivegas.sc.xml]

forester_sharpshootercorrosivegas_selfdestruct.vs  <-- [Triggered by: forester_sharpshootercorrosivegas.sc.xml]

forester_sharpshootergasshot_idle.vs  <-- [Triggered by: forester_sharpshootergasshot.sc.xml]

forester_sharpshooterimmobilizearrow_idle.vs  <-- [Triggered by: forester_sharpshooterimmobilizearrow.sc.xml]

forester_sparklingspy_idle.vs  <-- [Triggered by: forester_sparklingspy.sc.xml]

forester_sparklingspy_init.vs  <-- [Triggered by: forester_sparklingspy.sc.xml]

forester_sparklingspy_ondie.vs  <-- [Triggered by: forester_sparklingspy.sc.xml]

forester_spirit_attack.vs  <-- [Triggered by: forester_spirit.sc.xml]

forester_spirit_attack_onfinish.vs  <-- [Triggered by: forester_spirit.sc.xml]

forester_spirit_engage.vs  <-- [Triggered by: forester_spirit.sc.xml]

forester_spirit_init.vs  <-- [Triggered by: forester_spirit.sc.xml]

forester_spirit_invisibility.vs  <-- [Triggered by: forester_upgrades.xml]

forester_spirit_land.vs  <-- [Triggered by: forester_spirit.sc.xml]

forester_spirit_wait_for_death.vs  <-- [Triggered by: forester_spirit.sc.xml]

forester_stalker_behavior_burrowed.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_behavior_sparklingspy.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_burrow.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_burrow_verify.vs  <-- [Triggered by: forester_hero_stalker.xml]

forester_stalker_develop_burrow.vs  <-- [Triggered by: forester_stalker.sc.xml, forester_hero_stalker.xml]

forester_stalker_forester_overlord.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_ghost_appear.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_idle.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_init.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_plantbeast.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_plantcactustrap.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_post_teleport.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_projectile_behavior.vs  <-- [Triggered by: forester_overlord_venomrainprojectile.sc.xml, forester_stalker_venomrainprojectile.sc.xml]

forester_stalker_setburrowtarget.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_setburrowtarget_verify.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_special_onfinish.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_thorns.vs  <-- [Triggered by: forester_stalker.sc.xml]

forester_stalker_unburrow.vs  <-- [Triggered by: forester_stalker.sc.xml, forester_hero_stalker.xml]

forester_stalker_unburrow_verify.vs  <-- [Triggered by: forester_hero_stalker.xml]

forester_stalker_venom.vs  <-- [Triggered by: forester_hero_stalker.xml]

forester_stalker_venom_undev.vs  <-- [Triggered by: forester_hero_stalker.xml]

forester_stalker_vines_chase.vs  <-- [Triggered by: forester_seedkeeper_vines.sc.xml]

forester_stalkerplant_idle.vs  <-- [Triggered by: forester_stalkerplant.sc.xml]

forester_stalkerplant_init.vs  <-- [Triggered by: forester_stalkerplant.sc.xml]

forester_strenghtoftheforest.vs  <-- [Triggered by: forester_upgrades.xml]

forester_tower_behavior.vs  <-- [Triggered by: forester_tower.sc.xml]

forester_tower_ondie.vs  <-- [Triggered by: forester_tower.sc.xml]

forester_tower_set_target.vs  <-- [Triggered by: forester_tower.sc.xml]

forester_tower_set_target_verify.vs  <-- [Triggered by: forester_tower.sc.xml]

forester_tower_train_ranger.vs  <-- [Triggered by: forester_tower.sc.xml]

forester_townhall_construct.vs  <-- [Triggered by: forester_fake_building_queuer.sc.xml]

forester_townhall_idle.vs  <-- [Triggered by: forester_townhall.sc.xml]

forester_townhall_init.vs  <-- [Triggered by: forester_townhall.sc.xml]

forester_townhall_ondie.vs  <-- [Triggered by: forester_townhall.sc.xml]

forester_townhall_train_worker.vs  <-- [Triggered by: forester_townhall.sc.xml]

forester_tradepost_init.vs  <-- [Triggered by: forester_tradepost.sc.xml]

forester_tradepost_ondie.vs  <-- [Triggered by: forester_tradepost.sc.xml]

forester_tradepost_onsetplayer.vs  <-- [Triggered by: forester_tradepost.sc.xml]

forester_tradepost_train_worker.vs  <-- [Triggered by: forester_tradepost.sc.xml]

forester_train_spirit.vs  <-- [Triggered by: forester_shamanshut.sc.xml]

forester_treeofsprites_openclose.vs  <-- [Triggered by: forester_shamanshut_upgrade.sc.xml]

forester_werewolf_behavior_add_damage.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_behavior_state.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_doattack.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_idle.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_init.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_ondie.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_stun.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_turn_big.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_werewolf_turn_small.vs  <-- [Triggered by: forester_werewolf.sc.xml]

forester_white_wolf_doattack.vs  <-- [Triggered by: forester_whitewolf.sc.xml]

forester_white_wolf_idle.vs  <-- [Triggered by: forester_whitewolf.sc.xml]

forester_white_wolf_ondie.vs  <-- [Triggered by: forester_whitewolf.sc.xml]

forester_wolfmaster_behavior_summon_wolves.vs  <-- [Triggered by: forester_wolfmaster.sc.xml]

forester_wolfmaster_divine_journey_end.vs  <-- [Triggered by: forester_wolfmaster.sc.xml]

forester_wolfmaster_divine_journey_start.vs  <-- [Triggered by: forester_wolfmaster.sc.xml]

forester_wolfmaster_init.vs  <-- [Triggered by: forester_wolfmaster.sc.xml]

forester_wolfmaster_post_teleport.vs  <-- [Triggered by: forester_wolfmaster.sc.xml]

forester_wolfmaster_scout.vs  <-- [Triggered by: forester_wolfmaster.sc.xml]

forester_wolfmaster_scout_verify.vs  <-- [Triggered by: forester_units.xml]

forester_wolfmaster_setplayer.vs  <-- [Triggered by: forester_wolfmaster.sc.xml]

forester_worker_behavior_gather.vs  <-- [Triggered by: forester_worker.sc.xml]

forester_worker_build_far_from_townhall.vs  <-- [Triggered by: forester_worker.sc.xml]

forester_worker_build_far_from_townhall_onfinish.vs  <-- [Triggered by: forester_worker.sc.xml]

forester_worker_gather_gems.vs  <-- [Triggered by: forester_worker.sc.xml]

forester_worker_gather_gems_onfinish.vs  <-- [Triggered by: forester_worker.sc.xml]

forester_worker_gather_gold.vs  <-- [Triggered by: forester_worker.sc.xml]

forester_worker_gather_gold_onfinish.vs  <-- [Triggered by: forester_worker.sc.xml]

forester_worker_uncontrolable_construct.vs  <-- [Triggered by: forester_worker_uncontrollable.sc.xml]

forester_worker_uncontrolable_construct_onfinish.vs  <-- [Triggered by: forester_worker_uncontrollable.sc.xml]

forester_worker_uncontrolable_ondie.vs  <-- [Triggered by: forester_worker_uncontrollable.sc.xml]

frog.vs  <-- [Triggered by: frog.sc.xml]

gems_idle.vs  <-- [Triggered by: gems.sc.xml]

gems_ondie.vs  <-- [Triggered by: gems.sc.xml]

gold_idle.vs  <-- [Triggered by: basegolddeposit.sc.xml]

gold_ondie.vs  <-- [Triggered by: basegolddeposit.sc.xml]

hero.axemaster.vs  <-- [Triggered by: darkling_axemaster.sc.xml]

hero.bangel.vs  <-- [Triggered by: human_battleangel.sc.xml]

hero.fairy.vs  <-- [Triggered by: forester_fairy.sc.xml]

hero.nassasin.vs  <-- [Triggered by: darkling_nightassassin.sc.xml]

hero.seedkeeper.vs  <-- [Triggered by: forester_stalker.sc.xml]

hero.soulmonger.vs  <-- [Triggered by: darkling_soulmonger.sc.xml]

hero.wizardofbow.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

hero.wqueen.vs  <-- [Triggered by: human_witchqueen.sc.xml]

hero_advance.vs  <-- [Triggered by: hero.sc.xml]

hero_attack.vs  <-- [Triggered by: hero.sc.xml]

hero_attack_unit_type.vs  <-- [Triggered by: hero.sc.xml]

hero_develop_verify_level_1.vs  <-- [Triggered by: _templates.xml]

hero_develop_verify_level_2.vs  <-- [Triggered by: _templates.xml]

hero_develop_verify_level_3.vs  <-- [Triggered by: _templates.xml]

hero_engage.vs  <-- [Triggered by: hero.sc.xml]

hero_engage_unit_type.vs  <-- [Triggered by: hero.sc.xml]

hero_fall.vs  <-- [Triggered by: hero.sc.xml]

hero_getitems.vs  <-- [Triggered by: hero.sc.xml]

hero_getitems_special.vs  <-- [Triggered by: hero.sc.xml]

hero_ghost_appear.vs  <-- [Triggered by: hero.sc.xml]

hero_herodie.vs  <-- [Triggered by: hero.sc.xml]

hero_leave_army.vs  <-- [Triggered by: hero.sc.xml]

hero_move.vs  <-- [Triggered by: hero.sc.xml]

hero_onresurrect.vs  <-- [Triggered by: hero.sc.xml]

hero_ressurect.vs  <-- [Triggered by: hero.sc.xml, basic.xml]

hero_ressurect_behavior.vs  <-- [Triggered by: hero.sc.xml]

hero_ressurect_cost.vs  <-- [Triggered by: basic.xml]

hero_skill_heal.vs  <-- [Triggered by: hero.sc.xml]

hero_skill_illusion.vs  <-- [Triggered by: hero.sc.xml]

hero_skill_invisibility.vs  <-- [Triggered by: hero.sc.xml]

hero_skill_resurrect.vs  <-- [Triggered by: hero.sc.xml]

hero_skill_secondsight.vs  <-- [Triggered by: hero.sc.xml]

hero_skill_shock.vs  <-- [Triggered by: hero.sc.xml]

hero_skill_verify.vs  <-- [Triggered by: darkling_hero_axemaster.xml, darkling_hero_empath.xml, darkling_hero_night_assasin.xml...]

hero_sneak.vs  <-- [Triggered by: hero.sc.xml]

hero_sneak_verify.vs  <-- [Triggered by: hero.sc.xml]

hero_special_onfinish.vs  <-- [Triggered by: darkling_axemaster.sc.xml, darkling_empath.sc.xml, darkling_nightassassin.sc.xml...]

heroes.queen_of_wolves.vs  <-- [Triggered by: forester_queenofthewolves.sc.xml]

house_fade_to_visobj.vs  <-- [Triggered by: baseindependenthouse.sc.xml]

house_verify.vs  <-- [Triggered by: forester_construction.xml, human_construction.xml]

human_altarofhealing_idle.vs  <-- [Triggered by: human_altarofhealing.sc.xml]

human_altarofhealing_oninside.vs  <-- [Triggered by: human_altarofhealing.sc.xml]

human_altarofsalvation_idle.vs  <-- [Triggered by: human_altarofsalvation.sc.xml]

human_barracks_onconstruct.vs  <-- [Triggered by: human_barracks.sc.xml]

human_barracks_train.vs  <-- [Triggered by: human_barracks.sc.xml]

human_barracks_train_onfinish.vs  <-- [Triggered by: human_barracks.sc.xml]

human_basetownbuilding_being_built.vs  <-- [Triggered by: human_basetownbuilding.sc.xml, human_tower.sc.xml, human_tradepost.sc.xml]

human_basetownbuilding_being_built_far.vs  <-- [Triggered by: human_goldmine.sc.xml, human_tower.sc.xml, human_tradepost.sc.xml]

human_battleangel_altarofhealing.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_ghost_appear.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_guardianspirit.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_init.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_lightningshield.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_lightningstorm.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_magicexposure.vs  <-- [Triggered by: human_hero_battle_angel.xml]

human_battleangel_magicexposure_undev.vs  <-- [Triggered by: human_hero_battle_angel.xml]

human_battleangel_magicswords.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_onenterarea.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_onexitarea.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_oninsidearea.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_onresurrect.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_battleangel_salvation.vs  <-- [Triggered by: human_battleangel.sc.xml]

human_builder_build_all.vs  <-- [Triggered by: human_builder_uncontrollable.sc.xml]

human_builder_uncontrollable_move.vs  <-- [Triggered by: human_builder_uncontrollable.sc.xml]

human_building_oncancelbuild.vs  <-- [Triggered by: human_basetownbuilding.sc.xml, human_tower.sc.xml]

human_caltrop_init.vs  <-- [Triggered by: human_caltrop.sc.xml]

human_caltrop_oninsidearea.vs  <-- [Triggered by: human_caltrop.sc.xml]

human_caltrop_selfdestroy.vs  <-- [Triggered by: human_caltrop.sc.xml]

human_cavalry_advarmor.vs  <-- [Triggered by: human_upgrades.xml]

human_cavalry_gallop.vs  <-- [Triggered by: human_cavalry.sc.xml, human_heavycavalry.sc.xml, human_windrider.sc.xml]

human_cavalry_gallop_onfinish.vs  <-- [Triggered by: human_cavalry.sc.xml, human_heavycavalry.sc.xml, human_windrider.sc.xml]

human_cavalry_idle.vs  <-- [Triggered by: human_cavalry.sc.xml]

human_cavalry_init.vs  <-- [Triggered by: human_cavalry.sc.xml, human_heavycavalry.sc.xml]

human_cavalry_ondie.vs  <-- [Triggered by: human_heavycavalry.sc.xml]

human_cavalry_promote.vs  <-- [Triggered by: human_cavalry.sc.xml]

human_cavalry_stealth.vs  <-- [Triggered by: human_upgrades.xml]

human_championsequipment.vs  <-- [Triggered by: human_upgrades.xml]

human_complongbows.vs  <-- [Triggered by: human_upgrades.xml]

human_crystal_tower_being_built.vs  <-- [Triggered by: human_wizardofthebow_crystaltower.sc.xml]

human_crystal_tower_idle.vs  <-- [Triggered by: human_wizardofthebow_crystaltower.sc.xml]

human_crystal_tower_ondie.vs  <-- [Triggered by: human_wizardofthebow_crystaltower.sc.xml]

human_explosivearrows.vs  <-- [Triggered by: human_upgrades.xml]

human_framework_idle.vs  <-- [Triggered by: framework1.sc.xml, framework2.sc.xml]

human_goldmine_init.vs  <-- [Triggered by: human_goldmine.sc.xml]

human_goldmine_onconstruct.vs  <-- [Triggered by: human_goldmine.sc.xml]

human_goldmine_workingpart_idle.vs  <-- [Triggered by: human_goldmineworkingpart.sc.xml]

human_hauntdummy_idle.vs  <-- [Triggered by: buildinghauntdummy.sc.xml]

human_ldoor_openclose.vs  <-- [Triggered by: human_barracks_ldoor.sc.xml]

human_lightningshield_projectile_idle.vs  <-- [Triggered by: human_lightningshield_projectile.sc.xml]

human_lightningstormprojectile_idle.vs  <-- [Triggered by: human_lightningstormprojectile.sc.xml]

human_longbowman_explarrow_idle.vs  <-- [Triggered by: human_longbowman_explosivearrow.sc.xml]

human_longbowman_init.vs  <-- [Triggered by: human_longbowman.sc.xml]

human_monk_advance.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_advance_verify.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_attack.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_attack_onfinish.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_attack_verify.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_engage.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_engage_unit_type.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_follow_verify.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_healprojectile_idle.vs  <-- [Triggered by: human_monk_healprojectile.sc.xml]

human_monk_healprojectile_init.vs  <-- [Triggered by: human_monk_healprojectile.sc.xml]

human_monk_idle.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_init.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_lifesteal.vs  <-- [Triggered by: human_upgrades.xml]

human_monk_projectile_idle.vs  <-- [Triggered by: human_monk_projectile.sc.xml]

human_monk_promote.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_promote_cancel.vs  <-- [Triggered by: human_units.xml]

human_monk_promote_changeclass.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_promote_verify.vs  <-- [Triggered by: human_units.xml]

human_monk_promotecancel_verify.vs  <-- [Triggered by: human_units.xml]

human_monk_stand_position.vs  <-- [Triggered by: human_monk.sc.xml]

human_monk_switch_heal.vs  <-- [Triggered by: human_units.xml]

human_monk_switch_lifesteal.vs  <-- [Triggered by: human_units.xml]

human_oracle_advance.vs  <-- [Triggered by: human_oracle.sc.xml]

human_oracle_attack.vs  <-- [Triggered by: human_oracle.sc.xml]

human_oracle_attack_verify.vs  <-- [Triggered by: human_oracle.sc.xml]

human_oracle_engage.vs  <-- [Triggered by: human_oracle.sc.xml]

human_oracle_exorcism.vs  <-- [Triggered by: human_upgrades.xml]

human_oracle_holyarmor_cast.vs  <-- [Triggered by: human_oracle.sc.xml]

human_oracle_holyshield.vs  <-- [Triggered by: human_upgrades.xml]

human_oracle_idle.vs  <-- [Triggered by: human_oracle.sc.xml]

human_oracle_init.vs  <-- [Triggered by: human_oracle.sc.xml]

human_oracle_projectile_idle.vs  <-- [Triggered by: human_oracle_projectile.sc.xml]

human_oracle_stand_position.vs  <-- [Triggered by: human_oracle.sc.xml]

human_paladin_attack.vs  <-- [Triggered by: human_paladin.sc.xml]

human_paladin_doattack.vs  <-- [Triggered by: human_paladin.sc.xml]

human_paladin_engage.vs  <-- [Triggered by: human_paladin.sc.xml]

human_paladin_engage_unit_type.vs  <-- [Triggered by: human_paladin.sc.xml]

human_paladin_init.vs  <-- [Triggered by: human_paladin.sc.xml]

human_paladin_oninsidearea.vs  <-- [Triggered by: human_paladin.sc.xml]

human_pikeman_behavior_glow.vs  <-- [Triggered by: human_pikeman.sc.xml]

human_pikeman_doattack.vs  <-- [Triggered by: human_pikeman.sc.xml]

human_pikeman_goldenshield.vs  <-- [Triggered by: human_upgrades.xml]

human_pikeman_init.vs  <-- [Triggered by: human_pikeman.sc.xml]

human_pikeman_reinfspears.vs  <-- [Triggered by: human_upgrades.xml]

human_prophet_advance.vs  <-- [Triggered by: human_prophet.sc.xml]

human_prophet_attack.vs  <-- [Triggered by: human_prophet.sc.xml]

human_prophet_engage.vs  <-- [Triggered by: human_prophet.sc.xml]

human_prophet_idle.vs  <-- [Triggered by: human_prophet.sc.xml]

human_prophet_init.vs  <-- [Triggered by: human_prophet.sc.xml]

human_prophet_stand_position.vs  <-- [Triggered by: human_prophet.sc.xml]

human_reinforcedarrows.vs  <-- [Triggered by: human_upgrades.xml]

human_shelter_attack.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_attack_verify.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_behavior.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_being_built.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_die_idle.vs  <-- [Triggered by: human_shelter_die.sc.xml]

human_shelter_everyone_out.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_everyone_out_verify.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_hit_idle.vs  <-- [Triggered by: human_shelter_base_hit.sc.xml]

human_shelter_idle.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_ondamage.vs  <-- [Triggered by: human_shelter.sc.xml]

human_shelter_ondie.vs  <-- [Triggered by: human_shelter.sc.xml]

human_stable_train_cavalry.vs  <-- [Triggered by: human_stable.sc.xml]

human_swordsman_init.vs  <-- [Triggered by: human_swordsman.sc.xml]

human_swordsman_stamina.vs  <-- [Triggered by: human_upgrades.xml]

human_tower_behavior.vs  <-- [Triggered by: human_tower.sc.xml]

human_tower_ondie.vs  <-- [Triggered by: human_tower.sc.xml]

human_tower_set_target.vs  <-- [Triggered by: human_tower.sc.xml]

human_tower_set_target_verify.vs  <-- [Triggered by: human_tower.sc.xml]

human_towersentry.vs  <-- [Triggered by: human_upgrades.xml]

human_townhall_construct.vs  <-- [Triggered by: human_fake_building_queuer.sc.xml]

human_townhall_init.vs  <-- [Triggered by: human_townhall.sc.xml]

human_tradepost_init.vs  <-- [Triggered by: human_tradepost.sc.xml]

human_tradepost_ondie.vs  <-- [Triggered by: human_tradepost.sc.xml]

human_tradepost_onsetplayer.vs  <-- [Triggered by: human_tradepost.sc.xml]

human_windrider_caltrops.vs  <-- [Triggered by: human_windrider.sc.xml]

human_windrider_charge_dev.vs  <-- [Triggered by: human_hero_wind_rider.xml]

human_windrider_charge_undev.vs  <-- [Triggered by: human_hero_wind_rider.xml]

human_windrider_flank_dev.vs  <-- [Triggered by: human_hero_wind_rider.xml]

human_windrider_gallop.vs  <-- [Triggered by: human_windrider.sc.xml]

human_windrider_init.vs  <-- [Triggered by: human_windrider.sc.xml]

human_windrider_onenterarea.vs  <-- [Triggered by: human_windrider.sc.xml]

human_windrider_onexitarea.vs  <-- [Triggered by: human_windrider.sc.xml]

human_windrider_oninsidearea.vs  <-- [Triggered by: human_windrider.sc.xml]

human_windrider_promotion_dev.vs  <-- [Triggered by: human_hero_wind_rider.xml]

human_windrider_promotion_undev.vs  <-- [Triggered by: human_hero_wind_rider.xml]

human_windrider_windwalk.vs  <-- [Triggered by: human_windrider.sc.xml]

human_witch_attack.vs  <-- [Triggered by: human_witch.sc.xml]

human_witch_attack_verify.vs  <-- [Triggered by: human_witch.sc.xml]

human_witch_engage.vs  <-- [Triggered by: human_witch.sc.xml]

human_witch_engage_unit_type.vs  <-- [Triggered by: human_witch.sc.xml]

human_witch_ondamage.vs  <-- [Triggered by: human_witch.sc.xml]

human_witch_projectile_idle.vs  <-- [Triggered by: human_witch_projectile.sc.xml]

human_witchqueen_advance.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_airattack.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_ascend.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_ascend_verify.vs  <-- [Triggered by: human_hero_witch_queen.xml]

human_witchqueen_attack.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_consume.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_descend.vs  <-- [Triggered by: human_witchqueen.sc.xml, human_hero_witch_queen.xml]

human_witchqueen_descend_verify.vs  <-- [Triggered by: human_hero_witch_queen.xml]

human_witchqueen_develop_levitation.vs  <-- [Triggered by: human_witchqueen.sc.xml, human_hero_witch_queen.xml]

human_witchqueen_ghost_appear.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_hauntbuilding.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_idle.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_init.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_onenterarea.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_onexitarea.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_oninsidearea.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_polymorph.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_polymorphbehavior.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_post_teleport.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_projectile_idle.vs  <-- [Triggered by: human_witchqueen_projectile.sc.xml]

human_witchqueen_setattacktarget.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_setattacktarget_verify.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_special_onfinish.vs  <-- [Triggered by: human_witchqueen.sc.xml]

human_witchqueen_voiceofdamnation.vs  <-- [Triggered by: human_hero_witch_queen.xml]

human_witchqueen_voiceofdamnation_undev.vs  <-- [Triggered by: human_hero_witch_queen.xml]

human_witchqueen_withbreeze_dev.vs  <-- [Triggered by: human_hero_witch_queen.xml]

human_wizard_frostarrow_idle.vs  <-- [Triggered by: human_wizardofthebow_frostprojectile.sc.xml]

human_wizard_frostarrowminor_idle.vs  <-- [Triggered by: human_wizardofthebow_frostprojectileminor.sc.xml]

human_wizardofthebow_build_crystal_tower.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_build_crystal_tower_onfinish.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_build_shelter.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_build_shelter_onfinish.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_cocoon.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_crystal_tower_placing.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_crystal_tower_verify.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_crystaltower_die_idle.vs  <-- [Triggered by: human_wizardofthebow_crystaltower_die.sc.xml]

human_wizardofthebow_develop_crystal_tower.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_electroprojectile_idle.vs  <-- [Triggered by: human_wizardofthebow_electroprojectile.sc.xml]

human_wizardofthebow_flame_init.vs  <-- [Triggered by: human_wizardofthebow_flame.sc.xml]

human_wizardofthebow_flame_onenter.vs  <-- [Triggered by: human_wizardofthebow_flame.sc.xml]

human_wizardofthebow_flame_onexit.vs  <-- [Triggered by: human_wizardofthebow_flame.sc.xml]

human_wizardofthebow_flame_selfdestruct.vs  <-- [Triggered by: human_wizardofthebow_flame.sc.xml]

human_wizardofthebow_flare.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_frostarrows_dev.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_frostarrows_undev.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_ghost_appear.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_idle.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_leave_crystal_tower.vs  <-- [Triggered by: human_wizardofthebow.sc.xml, human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_leave_crystal_tower_verify.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_onconstruct_crystal_tower.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]
├── cost_default.vs
├── human_wizardofthebow_onconstruct.vs
│   ├── cost_default.vs
│   └── wizaordofthebow_onconstruct.vs
└── wizaordofthebow_onconstruct.vs

human_wizardofthebow_onconstruct_shelter.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]
├── cost_default.vs
├── human_wizardofthebow_onconstruct.vs
│   ├── cost_default.vs
│   └── wizaordofthebow_onconstruct.vs
└── wizaordofthebow_onconstruct.vs

human_wizardofthebow_onresurrect.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_post_teleport.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_projectile_flare_init.vs  <-- [Triggered by: human_wizardofthebowprojectileflare.sc.xml]

human_wizardofthebow_projectile_flare_ondie.vs  <-- [Triggered by: human_wizardofthebowprojectileflare.sc.xml]

human_wizardofthebow_reequip.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_set_the_target.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_set_the_target_verify.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_shelter_verify.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

human_wizardofthebow_special_onfinish.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_starstorm.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_starstorm_onfinish.vs  <-- [Triggered by: human_wizardofthebow.sc.xml]

human_wizardofthebow_starstorm_oninside.vs  <-- [Triggered by: human_wizardofthebow_starstorm.sc.xml]

human_wizardofthebow_starstorm_selfdestruct.vs  <-- [Triggered by: human_wizardofthebow_starstorm.sc.xml]

human_worker_behavior_gather.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_behavior_repair.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_build_far_from_townhall.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_build_far_from_townhall_onfinish.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_continue_building.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_continue_building_onfinish.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_continue_building_verify.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_gather_gems.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_gather_gems_onfinish.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_gather_gold.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_gather_gold_onfinish.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_init.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_repair.vs  <-- [Triggered by: human_worker.sc.xml]

human_worker_repair_verify.vs  <-- [Triggered by: human_worker.sc.xml]

independent_develop_verify.vs  <-- [Triggered by: _templates.xml]

independent_execute_for_fake_queuer.vs  <-- [Triggered by: independent_settlement.sc.xml, dragons_commands.xml, elves_commands.xml...]

independent_special_visual_die.vs  <-- [Triggered by: baseindependentspecialvisual.sc.xml, elves_magicmarket.sc.xml, nomads_bazaar.sc.xml]

independent_special_visual_idle.vs  <-- [Triggered by: baseindependentspecialvisual.sc.xml, elves_spiritofcreationvisual.sc.xml, shades_throne.sc.xml]

independent_special_visual_idle2.vs  <-- [Triggered by: dragons_eye.sc.xml, dragons_portal.sc.xml]

independentsettlement_cast_behavior.vs  <-- [Triggered by: independent_settlement.sc.xml]

independentsettlement_gold_behavior.vs  <-- [Triggered by: independent_settlement.sc.xml]

independentsettlement_guard_behavior.vs  <-- [Triggered by: independent_settlement.sc.xml]

independentsettlement_hire.vs  <-- [Triggered by: independent_settlement.sc.xml]
└── train.vs

independentsettlement_init.vs  <-- [Triggered by: independent_settlement.sc.xml]

independentsettlement_legendary_train.vs  <-- [Triggered by: base_fake_building_queuer.sc.xml]
└── train.vs

independentsettlement_ondie.vs  <-- [Triggered by: independent_settlement.sc.xml]

independentsettlement_onsetplayer.vs  <-- [Triggered by: independent_settlement.sc.xml]

independentsettlement_regenerate_behavior.vs  <-- [Triggered by: independent_settlement.sc.xml]

independentsettlement_spawn_behavior.vs  <-- [Triggered by: independent_settlement.sc.xml]

invisible_init.vs  <-- [Triggered by: shades_aexecutioner.sc.xml, shades_bowman.sc.xml]

itemdrop_idle.vs  <-- [Triggered by: healcharm.sc.xml, healcharmlarge.sc.xml, healcharmsmall.sc.xml...]

magmaspire_verify.vs  <-- [Triggered by: darkling_upgrades.xml]

nomad_plunder_behavior.vs  <-- [Triggered by: nomad_townhall.sc.xml]

nomad_plunderer_doattack.vs  <-- [Triggered by: nomad_plunderer.sc.xml]

nomad_plunderer_plunder.vs  <-- [Triggered by: nomad_plunderer.sc.xml]

nomad_spearman_init.vs  <-- [Triggered by: nomad_spearman.sc.xml]

nomad_townhall_init.vs  <-- [Triggered by: nomad_townhall.sc.xml]

nomad_townhall_plunder.vs  <-- [Triggered by: nomads_fake_queuer.sc.xml]

nomad_townhall_restoration.vs  <-- [Triggered by: nomads_fake_queuer.sc.xml]

nomads_fountainactive_die.vs  <-- [Triggered by: nomads_fountainactive.sc.xml]
└── independenthouse_idle.vs

nomads_fountainactive_idle.vs  <-- [Triggered by: nomads_fountainactive.sc.xml]

nomads_fountainrainbow_die.vs  <-- [Triggered by: nomads_fountainrainbow.sc.xml]

nomads_fountainrainbow_show.vs  <-- [Triggered by: nomads_fountainrainbow.sc.xml]

nomads_tower_blowhorn.vs  <-- [Triggered by: nomads_tower.sc.xml]

nomads_tower_climb.vs  <-- [Triggered by: nomads_tower.sc.xml]

nomads_tower_create.vs  <-- [Triggered by: nomads_tower.sc.xml]

nomads_tower_die.vs  <-- [Triggered by: nomads_tower.sc.xml]

nomads_tower_idle.vs  <-- [Triggered by: nomads_tower.sc.xml]

nomads_tower_init.vs  <-- [Triggered by: nomads_tower.sc.xml]

nomads_tower_lookabout.vs  <-- [Triggered by: nomads_tower.sc.xml]

nomads_townhall_init_bazar.vs  <-- [Triggered by: nomads_commands.xml]

nomads_townhall_init_fountain.vs  <-- [Triggered by: nomads_commands.xml]

object_idle.vs  <-- [Triggered by: nomads_tower_unit.sc.xml, object.sc.xml]

object_wait.vs  <-- [Triggered by: object.sc.xml]

onaddremove_construct_default.vs  <-- [Triggered by: _templates.xml]

onaddremove_construct_far_from_townhall.vs  <-- [Triggered by: darkling_construction.xml, human_hero_wizard_of_the_bow.xml, _templates.xml]

onaddremove_construct_house.vs  <-- [Triggered by: forester_construction.xml, human_construction.xml]

onaddremove_default.vs  <-- [Triggered by: elves_commands.xml, forester_construction.xml, human_units.xml]

onaddremove_effecttarget.vs  <-- [Triggered by: forester_construction.xml]

onaddremove_independentspecial.vs  <-- [Triggered by: _templates.xml]

onaddremove_upgrade.vs  <-- [Triggered by: _templates.xml]

onaddremove_upgrade_global.vs  <-- [Triggered by: _templates.xml]

onfinish_upgrade.vs  <-- [Triggered by: building.sc.xml]

onfinish_upgrade_local.vs  <-- [Triggered by: building.sc.xml]

opening_script.vs  <-- [Engine Hardcoded Trigger]
├── base.develop.vs
├── base.glory.vs
├── base.guard.vs
└── base.resources.vs
    ├── .skills.vs
    └── base.guard.vs

particlesystem_follow.vs  <-- [Triggered by: particlesystem.sc.xml, particlefeedback.sc.xml]

particlesystem_selfdestruct.vs  <-- [Triggered by: particlesystem.sc.xml]

particlesystem_selfdestruct_obj.vs  <-- [Triggered by: particlesystem.sc.xml]

paths_to_glory_verify.vs  <-- [Triggered by: basic.xml]

peaceful_attack.vs  <-- [Triggered by: peaceful.sc.xml]

peaceful_idle.vs  <-- [Triggered by: peaceful.sc.xml]

peaceful_move.vs  <-- [Triggered by: human_prophet.sc.xml, peaceful.sc.xml]

projectile_idle.vs  <-- [Triggered by: basenonparticleprojectile.sc.xml]

projectile_idle_for_ps.vs  <-- [Triggered by: baseparticleprojectile.sc.xml]

projectile_windaway.vs  <-- [Triggered by: basenonparticleprojectile.sc.xml]

projectile_windaway_for_ps.vs  <-- [Triggered by: baseparticleprojectile.sc.xml]

ressurect_addremove.vs  <-- [Triggered by: basic.xml]

rollover_default.vs  <-- [Triggered by: basic.xml, elves_commands.xml, forester_construction.xml...]

rollover_train_build_default.vs  <-- [Triggered by: dragons_commands.xml, elves_commands.xml, shades_commands.xml...]

selectverify_allseeingeyes.vs  <-- [Triggered by: forester_construction.xml]

selectverify_axemaster_leapattack.vs  <-- [Triggered by: darkling_hero_axemaster.xml]

selectverify_battleangel_altar_passable.vs  <-- [Triggered by: human_hero_battle_angel.xml]

selectverify_battleangel_altar_salvation.vs  <-- [Triggered by: human_hero_battle_angel.xml]

selectverify_dichotimize.vs  <-- [Triggered by: darkling_hero_empath.xml]

selectverify_divine_journey.vs  <-- [Triggered by: darkling_hero_empath.xml]

selectverify_emapth_possession.vs  <-- [Triggered by: darkling_hero_empath.xml]

selectverify_enemiesinrange.vs  <-- [Triggered by: basic.xml, darkling_units.xml]

selectverify_enemy_land_unit.vs  <-- [Triggered by: forester_hero_queen_of_the_wolves.xml]

selectverify_enemy_revealed.vs  <-- [Triggered by: forester_hero_sharpshooter.xml]

selectverify_enemy_unit.vs  <-- [Triggered by: darkling_hero_soulmonger.xml]

selectverify_enemy_unit_revealed.vs  <-- [Triggered by: darkling_hero_empath.xml, forester_hero_sharpshooter.xml]

selectverify_entanglingshot.vs  <-- [Triggered by: forester_hero_sharpshooter.xml]

selectverify_fairy_illusion.vs  <-- [Triggered by: forester_hero_fairy.xml]

selectverify_fairy_mindcontrol.vs  <-- [Triggered by: forester_hero_fairy.xml]

selectverify_friendly_building.vs  <-- [Triggered by: basic.xml]

selectverify_friendly_nonhero.vs  <-- [Triggered by: darkling_hero_soulmonger.xml]

selectverify_friendly_nonhero_nonmessenger.vs  <-- [Triggered by: darkling_hero_empath.xml, darkling_hero_soulmonger.xml]

selectverify_friendly_unit.vs  <-- [Triggered by: forester_hero_fairy.xml, human_hero_battle_angel.xml]

selectverify_haunt_building.vs  <-- [Triggered by: human_hero_witch_queen.xml]

selectverify_hero_heal.vs  <-- [Triggered by: powerstones.xml]

selectverify_hero_resurrect.vs  <-- [Triggered by: powerstones.xml]

selectverify_hero_shock.vs  <-- [Triggered by: powerstones.xml]

selectverify_humanwindrider_windwalk.vs  <-- [Triggered by: human_hero_wind_rider.xml]

selectverify_immortality.vs  <-- [Triggered by: shades_commands.xml]

selectverify_nightassassin_angel_passable.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

selectverify_nightassassin_backstab.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

selectverify_nightassassin_confuse.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

selectverify_nightassassin_shadewalk.vs  <-- [Triggered by: darkling_hero_night_assasin.xml]

selectverify_objects_in_range_from_air.vs  <-- [Triggered by: human_hero_witch_queen.xml]

selectverify_queen_wolfmastery.vs  <-- [Triggered by: forester_hero_queen_of_the_wolves.xml]

selectverify_realityripple.vs  <-- [Triggered by: darkling_hero_empath.xml]

selectverify_resurrect.vs  <-- [Triggered by: darkling_hero_empath.xml]

selectverify_soullink.vs  <-- [Triggered by: darkling_hero_soulmonger.xml]

selectverify_stalker_plant_passable.vs  <-- [Triggered by: forester_hero_stalker.xml]

selectverify_stalker_thorns.vs  <-- [Triggered by: forester_hero_stalker.xml]

selectverify_wizardofthebow_crystal_tower.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

selectverify_wizardofthebow_flare.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

selectverify_wizardofthebow_reequip.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

selectverify_wizardofthebow_shelter.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

selectverify_wizardofthebow_starstorm.vs  <-- [Triggered by: human_hero_wizard_of_the_bow.xml]

shades_immortality.vs  <-- [Triggered by: shades_fake_queuer.sc.xml]

shades_scollector_callbacksoul.vs  <-- [Triggered by: shades_scollector.sc.xml]
├── army.micromanager.vs
│   ├── shade_scollector_callbacksoul.vs
│   └── shades_scollector_removesoul.vs
│       └── shades_scollector_callbacksoul.vs
│           └── [Recursive Call Loop]
└── shades_scollector_removesoul.vs
    └── shades_scollector_callbacksoul.vs
        └── [Recursive Call Loop]

shades_scollector_idle.vs  <-- [Triggered by: shades_scollector.sc.xml]

shades_scollector_init.vs  <-- [Triggered by: shades_scollector.sc.xml]

shades_scollector_move.vs  <-- [Triggered by: shades_scollector.sc.xml]

shades_scollector_move_cmd.vs  <-- [Triggered by: shades_scollector.sc.xml]

shades_scollector_ondie.vs  <-- [Triggered by: shades_scollector.sc.xml]

shades_scollector_removesoul.vs  <-- [Triggered by: shades_scollector.sc.xml]
└── shades_scollector_callbacksoul.vs
    ├── army.micromanager.vs
    │   ├── shade_scollector_callbacksoul.vs
    │   └── shades_scollector_removesoul.vs
    │       └── [Recursive Call Loop]
    └── shades_scollector_removesoul.vs
        └── [Recursive Call Loop]

shades_settlement_init.vs  <-- [Triggered by: shades_settlement.sc.xml]

shades_special_visual_die.vs  <-- [Triggered by: shades_throne.sc.xml, shades_tower.sc.xml, shades_well.sc.xml]

shades_tower_idle.vs  <-- [Triggered by: shades_tower.sc.xml]

shades_townhall_init_well.vs  <-- [Triggered by: shades_commands.xml]

shades_unit_born.vs  <-- [Triggered by: shades_aexecutioner.sc.xml, shades_bowman.sc.xml, shades_scollector.sc.xml...]

shades_unit_spawn.vs  <-- [Triggered by: shades_aexecutioner.sc.xml, shades_bowman.sc.xml, shades_scollector.sc.xml...]

shades_warrior_init.vs  <-- [Triggered by: shades_warrior.sc.xml]

shades_well_idle.vs  <-- [Triggered by: shades_well.sc.xml]

stun_doattack.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

thorn_idle.vs  <-- [Triggered by: thorn_2.sc.xml, thorn_base.sc.xml]

tower_init.vs  <-- [Triggered by: tower.sc.xml]

townhall_execute_for_fake_queuer.vs  <-- [Triggered by: _templates.xml]

townhall_upgrade.vs  <-- [Triggered by: darkling_upgrades.xml, forester_upgrades.xml, human_upgrades.xml]

train_addremove.vs  <-- [Triggered by: dragons_commands.xml, _templates.xml]

train_hero_addremove.vs  <-- [Triggered by: _templates.xml]

train_legendary_addremove.vs  <-- [Triggered by: elves_commands.xml, shades_commands.xml, trolls_commands.xml]

trolls_boulder_thrower_proj_idle.vs  <-- [Triggered by: trolls_boulder.sc.xml]

trolls_cannon_idle.vs  <-- [Triggered by: trolls_cannon.sc.xml]

trolls_cannon_init.vs  <-- [Triggered by: trolls_cannon.sc.xml]

trolls_cannon_launch.vs  <-- [Triggered by: trolls_cannon.sc.xml]

trolls_cannon_unfade.vs  <-- [Triggered by: trolls_cannon.sc.xml]

trolls_mountaintroll_doattack.vs  <-- [Triggered by: trolls_mountaintroll.sc.xml]

trolls_settlement_cannon_launch.vs  <-- [Triggered by: trolls_fake_queuer.sc.xml]

trolls_settlement_init.vs  <-- [Triggered by: trolls_settlement.sc.xml]

trolls_settlement_ondie.vs  <-- [Triggered by: trolls_settlement.sc.xml]

trolls_settlement_train_boulder_thrower.vs  <-- [Triggered by: trolls_fake_queuer.sc.xml]
└── train.vs

trolls_smalltroll_attack.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltroll_engage.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltroll_engage_unit_type.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltroll_init.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltroll_load_cannon.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltroll_ondie.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltroll_play_unroll_anim.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltroll_rolling_onfinish.vs  <-- [Triggered by: trolls_smalltroll.sc.xml]

trolls_smalltrollflying_fly.vs  <-- [Triggered by: trolls_smalltrollflying.sc.xml]

trolls_smalltrollflying_init.vs  <-- [Triggered by: trolls_smalltrollflying.sc.xml]

trolls_upgrade_mine_behaviour.vs  <-- [Triggered by: trolls_upgrade_mine.sc.xml]

trolls_upgrade_statue_behaviour.vs  <-- [Triggered by: trolls_upgrade_statue.sc.xml]

trollsettlement_behavior_treasury.vs  <-- [Triggered by: trolls_settlement.sc.xml]

unit_addpatrol.vs  <-- [Triggered by: unit.sc.xml]

unit_advance.vs  <-- [Triggered by: human_witchqueen.sc.xml, unit.sc.xml]

unit_angelwings_onfinish.vs  <-- [Triggered by: unit.sc.xml]

unit_angelwings_save.vs  <-- [Triggered by: unit.sc.xml]

unit_attack.vs  <-- [Triggered by: human_witchqueen.sc.xml, unit.sc.xml]

unit_attack_unit_type.vs  <-- [Triggered by: human_monk.sc.xml, human_witch.sc.xml, unit.sc.xml]

unit_attack_verify.vs  <-- [Triggered by: darkling_darkmage.sc.xml, darkling_fanatic.sc.xml, darkling_stoneshaper.sc.xml...]

unit_behavior_manaregen.vs  <-- [Triggered by: unit.sc.xml]

unit_dichotimize_split.vs  <-- [Triggered by: unit.sc.xml]

unit_dichotomize_copy.vs  <-- [Triggered by: unit.sc.xml]

unit_disintegrate.vs  <-- [Triggered by: unit.sc.xml]

unit_dismiss.vs  <-- [Triggered by: unit.sc.xml]

unit_divine_journey_end.vs  <-- [Triggered by: unit.sc.xml]

unit_divine_journey_start.vs  <-- [Triggered by: unit.sc.xml]

unit_doattack.vs  <-- [Triggered by: unit.sc.xml]

unit_dropitem.vs  <-- [Triggered by: hero.sc.xml]

unit_engage.vs  <-- [Triggered by: unit.sc.xml]

unit_engage_unit_type.vs  <-- [Triggered by: unit.sc.xml]

unit_enter_shelter.vs  <-- [Triggered by: unit.sc.xml]

unit_enter_shelter_verify.vs  <-- [Triggered by: unit.sc.xml]

unit_exit_shelter.vs  <-- [Triggered by: unit.sc.xml]

unit_explore.vs  <-- [Triggered by: hero.sc.xml, unit.sc.xml]

unit_face.vs  <-- [Triggered by: unit.sc.xml]

unit_false_enter.vs  <-- [Triggered by: unit.sc.xml]

unit_follow.vs  <-- [Triggered by: human_monk.sc.xml, unit.sc.xml]

unit_follow_verify.vs  <-- [Triggered by: unit.sc.xml]

unit_getitems.vs  <-- [Triggered by: hero.sc.xml, unit.sc.xml, basic.xml]

unit_giveitem.vs  <-- [Triggered by: hero.sc.xml]

unit_hibernate.vs  <-- [Triggered by: unit.sc.xml]

unit_idle.vs  <-- [Triggered by: unit.sc.xml]

unit_init.vs  <-- [Triggered by: unit.sc.xml]

unit_move.vs  <-- [Triggered by: unit.sc.xml]

unit_move_cmd.vs  <-- [Triggered by: unit.sc.xml]

unit_move_retreat.vs  <-- [Triggered by: unit.sc.xml]

unit_move_single.vs  <-- [Triggered by: unit.sc.xml]

unit_move_straight.vs  <-- [Triggered by: unit.sc.xml]

unit_moveitem.vs  <-- [Triggered by: hero.sc.xml]

unit_ondie.vs  <-- [Triggered by: unit.sc.xml]

unit_onremovecolonyguard.vs  <-- [Triggered by: unit.sc.xml]

unit_open_chest.vs  <-- [Triggered by: unit.sc.xml]

unit_patrol.vs  <-- [Triggered by: unit.sc.xml]

unit_post_teleport.vs  <-- [Triggered by: unit.sc.xml]

unit_ritual.vs  <-- [Triggered by: unit.sc.xml]

unit_selfdestroy.vs  <-- [Triggered by: unit.sc.xml]

unit_sellitem.vs  <-- [Triggered by: hero.sc.xml]

unit_setplayer.vs  <-- [Triggered by: unit.sc.xml]

unit_stand_position.vs  <-- [Triggered by: unit.sc.xml]

unit_stand_position_onfinish.vs  <-- [Triggered by: darkling_darkmage.sc.xml, darkling_stoneshaper.sc.xml, dragons_reddragon.sc.xml...]

unit_stun.vs  <-- [Triggered by: unit.sc.xml]

unit_test_attack.vs  <-- [Triggered by: unit.sc.xml]

unit_unhibernate.vs  <-- [Triggered by: unit.sc.xml]

unit_wander.vs  <-- [Triggered by: unit.sc.xml]

upgrade.vs  <-- [Triggered by: building.sc.xml, darkling_townhall.sc.xml]

upgrade_local.vs  <-- [Triggered by: building.sc.xml]

upgrade_local_verify.vs  <-- [Triggered by: _templates.xml]

upgrade_verify.vs  <-- [Triggered by: _templates.xml]

upgrade_verify_townhallupgrade1.vs  <-- [Triggered by: darkling_upgrades.xml, forester_upgrades.xml, human_upgrades.xml]

upgrade_verify_townhallupgrade2.vs  <-- [Triggered by: darkling_upgrades.xml, forester_upgrades.xml, human_upgrades.xml]

upgrade_verify_townhallupgrade3.vs  <-- [Triggered by: darkling_upgrades.xml, forester_upgrades.xml, human_upgrades.xml]

venomrain_behavior.vs  <-- [Triggered by: uniteffects.xml]

verifier_hero_learn_skill.vs  <-- [Triggered by: basic.xml]

watcheyelightningstorm_idle.vs  <-- [Triggered by: watcheyelightningstorm.sc.xml]

worker.send_to_colony.vs  <-- [Engine Hardcoded Trigger]
└── colony.resources.vs

worker_onconstruct.vs  <-- [Triggered by: _templates.xml]
└── cost_default.vs

```
