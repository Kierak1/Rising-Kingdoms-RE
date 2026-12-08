# AI Logic: ARMY.STRATEGY.VS

## Overview
`ARMY.STRATEGY.VS` is the central brain and root strategy script for any AI army in Rising Kingdoms. It runs a continuous while-loop that evaluates the army's surroundings, health, enemy strength, and current objectives, deciding when to fight, retreat, heal, capture colonies, or request reinforcements.

## Logic Flow
The script continuously executes inside a `while (!.IsEmpty())` loop. 
The logic is divided into the following major phases per tick:
1.  **Variable Update & Threat Assessment:** 
    - Calculates distance to base.
    - Evaluates the army's health and dynamically adjusts courage parameters (e.g. `retreat_diff_vs_player`, `retreat_diff_on_defend`).
2.  **Combat & Retreat Logic (`The empire state`):**
    - Identifies nearby enemies (players vs neutral colonies).
    - If the enemy is too strong (`army_diff < retreat_diff_...`), it triggers a retreat.
    - If defending or near the home base, retreat thresholds are much stricter, and foresters can heal directly without fleeing.
    - Responds to environmental SOS flags (`endangeredtime`, `enemiessightedtime`) from allies or attacked colonies.
3.  **Healing Checks:**
    - Checks if the army is wounded.
    - If near base (especially Forester bases), naturally switches to `AIActionHeal`.
    - Human townhalls have an immediate heal action trigger.
4.  **Aggression & Expansion:**
    - If the army is strong enough (`ai_value >= 15`), it searches for colonies to capture based on the `colony` environmental variable.
    - Has specific logic for Shade colonies (requires revealers) and Dragon colonies (requires 3 ranged units).
    - Selects player targets or independent colonies using `GetAttackTargetGaikas` based on calculated preferences and randomness.
5.  **State Rotator:**
    - Stops current micro-management if an action change is forced.
    - Transfers `.next_action` to `.current_action` and resets state flags.
    - Calls `aih_prep_move.vs` to handle immediate transition logistics.
6.  **State Executor:**
    - Dispatches execution to specific sub-scripts (`aih_fight.vs`, `aih_retreat.vs`, `aih_take_colony_small_army.vs`, etc.) using `.CallAIHelper`.
    - Sleeps based on `StrategyResponseTime` before the next loop tick.

## Key Variables
-   `ai_value`: The overall combat strength evaluation of the army.
-   `health_perc`: The current health percentage of the army.
-   `retreat_diff_*`: Threshold variables determining when the AI should flee from battle. These scale down if the army is badly wounded.
-   `gaika`, `gaika_base`, `target_gaika`: Variables pointing to different regions (Gaikas) on the map.
-   `aggressive_time`: A timer that limits how often the AI searches for new targets to attack.
-   `.current_action` & `.next_action`: Internal state identifiers (e.g., `AIActionFight`, `AIActionRetreat`).

## Modding Guide (How to Manipulate)

**1. Making the AI More Aggressive:**
-   Lower the values of `RetreatDiffvsPlayer` and `RetreatDiffvsColony` inside the AI constants file (or override them here), or hardcode `diff_factor_perc` to stay high even when health is low.
-   Reduce the `aggressive_time` delay (e.g. `AIGetConst(.player, "AgressiveActionDelay")`) so the AI picks targets more frequently.

**2. Altering Target Preferences:**
-   In the `GetAttackTargetGaikas` call, change the weighting parameters:
    -   `prefer_player_gaika` (currently 2000)
    -   `prefer_player_expand` (currently 1000)
    -   `prefer_player_colony_gaika` (currently 10)
    -   `prefer_ind_colony_gaika` (currently 7000 - AI loves neutral colonies!)
-   Increase `prefer_player_gaika` to make the AI ignore neutrals and focus strictly on destroying the human player.

**3. Removing Specific Race Limitations:**
-   The AI is hardcoded to avoid Shade colonies if it lacks revealers (`.GetUnits.FilterRevealers.count == 0`), and Dragon colonies if it lacks Rangers (`.GetUnits.FilterClass("Forester_Ranger...").count < 3`).
-   You can remove these `if` blocks to force the AI to attack anyway, or adjust them if you've given standard units revealing/ranged capabilities in a mod.
