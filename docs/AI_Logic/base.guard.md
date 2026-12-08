# AI Logic: base.guard.vs

## Overview
`base.guard.vs` is a sub-script attached to townhalls and colonies that manages static defenses. It acts as the AI's early warning radar, detecting incoming enemies and sounding the alarm for the main army. When not under immediate threat, it handles the slow construction of guard towers around the main base and dispatches builders to fortify outposts.

## Logic Flow
1.  **Initialization:** Determines the AI's race and maps the appropriate `.bl` files for building towers (`aTowersBuildlist` for the main base, `aIndTowersBuildlist` for colonies/outposts). Defines the specific worker class required to build them (Dark Mages for Darklings, Workers for Humans/Foresters).
2.  **Main Loop:** Runs infinitely as long as the townhall/colony is alive.
3.  **Threat Detection (Radar):**
    -   It polls the current Gaika (region) for enemies using `GetNearEnemiesValue()`.
    -   If enemies are present, it sets environmental SOS flags (`endangered`, `endangeredtime`, `endangeredvalue`) that tell the main army (`ARMY.STRATEGY.VS`) to come back and defend.
    -   It also records the vector direction of the attack (`AIRememberLastAttackDir`) so that future towers are built facing the threat.
4.  **Base Fortification:**
    -   If there is no immediate threat, the script builds static defenses.
    -   At the main base, it uses timers (`OneTowerTime` up to `FiveTowersTime`) to trigger the sequential construction of up to 5 guard towers around the main townhall.
5.  **Colony Fortification (Dispatching Builders):**
    -   It checks for recently captured colonies or endangered colonies.
    -   If it finds one, it searches the local area for an idle worker. For Darklings, it specifically pulls Dark Mages out of the army (`u.AISetNoAIFlag` removes them from the AI's standard micro). If Darklings have no Dark Mages, it sets `StrategyDarkMageRequest` so the townhall trains one.
    -   The selected builder is commanded to walk to the colony.
    -   Once the builder arrives, they construct independent guard towers (`aIndTowersBuildlist`) based on how long the game has been running (`OneIndTowerTime` to `FourIndTowersTime`).

## Key Variables
-   `value`: The calculated combat strength of enemies currently invading the base's region.
-   `aTowersBuildlist` & `aIndTowersBuildlist`: Arrays containing the build list commands for constructing static defenses.
-   `obj_to_defend`: The specific colony object that the AI has designated for fortification.
-   `builder`: The specific Unit object detached from normal duties to go build towers.
-   `refresh_attack_dir`: A boolean ensuring the AI only logs the attack direction once per invasion wave.

## Modding Guide (How to Manipulate)

**1. Faster Tower Building:**
-   The timing for towers is dictated by `AIGetConst(.player, "OneTowerTime")` etc. You can lower these constants in the AI configuration files, or hardcode them here (e.g., `if (GetTime > 60000)` to force a tower after 1 minute).

**2. Disabling Outpost Fortification:**
-   If you don't want the AI wasting workers running across the map to build towers at random colonies, you can comment out or delete the entire `if(next_builder_send_time < GetTime)` block. This will restrict the AI to only defending its main base.

**3. Changing Worker Logic:**
-   If you created a new builder unit for Darklings (instead of using Dark Mages), you must update the `worker_class = "Darkling_DarkMage"` line and the specific `if(oColony.class == "Darkling_Townhall")` block where it specifically searches for the `Darkling_DarkMage` string.
