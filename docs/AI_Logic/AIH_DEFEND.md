# AI Logic: AIH_DEFEND.VS

## Overview
`AIH_DEFEND.VS` is a tactical sub-script (Army Helper) dispatched by `ARMY.STRATEGY.VS` specifically to respond to attacks on the player's territory or allied bases. It marches the army to the endangered Gaika, engages the threat, and features specialized casualty evacuation logic depending on *what* it is defending (main base vs outpost).

## Logic Flow
1.  **Input Parameters:** Receives the `Army` object executing the script and the target `Gaika` containing the building under attack.
2.  **Context Analysis:**
    -   `should_retreat_building`: Evaluates to `true` if the army is defending a remote outpost or an allied base (i.e., not the player's main Townhall). 
    -   `should_heal`: Evaluates to `true` specifically if the army is defending a Forester Townhall belonging to the player, as Forester Townhalls provide a passive healing aura.
3.  **Marching Phase:**
    -   Issues a move command (`.MoveTo`) toward the target Gaika's center.
    -   Constantly checks the Gaika using `GetNearEnemiesCount`. If the enemies are wiped out (perhaps by static defenses or allies) before the army arrives, it aborts the march and returns control to the strategy loop.
    -   Stops marching and transitions to combat when within 1400 distance units.
4.  **Engagement Phase:**
    -   Executes `.StartMicromanager` to enable C++ engine combat micro.
    -   Issues a general `"attack"` command to the target location.
5.  **Combat Loop (Executes every 1s):**
    -   Runs as long as `GetNearEnemiesCount > 0`.
    -   *Slacker Check:* Finds any idle units and commands them to attack the nearest enemy.
    -   *Evacuation - Outpost Defense:* If `should_retreat_building` is true, the script proactively filters the army for units below `RedZoneHealth`. It strips these units from the fighting force, forms a new `retreating_army`, and orders them to retreat (presumably back to the main base where it is safer).
    -   *Evacuation - Forester Defense:* If `should_heal` is true (and the AI has > 200 gold to ensure the economy isn't dead), it specifically checks for the `const_micro_evacuate` flag (critical health). It strips these units and sends them to retreat, allowing them to benefit from the Forester Townhall's healing.
6.  **Post-Battle Phase:**
    -   Wait 6 seconds for heroes to loot items.
    -   `.StopMicromanager` and exit.

## Key Variables
-   `should_retreat_building`: Boolean flag determining if the battle is taking place far from the safety of the main base.
-   `should_heal`: Boolean flag determining if the battlefield has a native healing aura (Forester Townhall).
-   `RedZoneHealth`: An AI tuning constant dictating the health threshold at which units should flee an outpost defense.

## Modding Guide (How to Manipulate)

**1. Modifying Flee Thresholds:**
-   The AI uses `RedZoneHealth` to determine when units should abandon an outpost defense. You can change this constant in the AI configs to make the AI fight harder (lower value) or flee earlier (higher value).

**2. Adding Custom Townhall Healing:**
-   If you mod the Darkling or Human townhalls to also have a healing aura like the Foresters, you must update the `should_heal` logic:
    `should_heal = (gaika.GetCentralObj.class == "Forester_Townhall" || gaika.GetCentralObj.class == "Darkling_Townhall") && gaika.GetCentralObj.player == .player;`
    Otherwise, the AI will not properly utilize the new healing aura.
