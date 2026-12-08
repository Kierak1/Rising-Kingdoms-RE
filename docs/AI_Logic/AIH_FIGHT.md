# AI Logic: AIH_FIGHT.VS

## Overview
`AIH_FIGHT.VS` is a general-purpose, ad-hoc combat sub-script (Army Helper). Unlike `AIH_ATTACK_ALL` or `AIH_DEFEND`, it does *not* target a specific Gaika (region). Instead, it is invoked when an army needs to engage enemies that are already in its immediate vicinity—for example, if the army is intercepted while marching, or if a retreating army is forced to fight.

## Logic Flow
1.  **Input Parameters:** Receives only the `Army` object executing the script.
2.  **Initial Engagement:**
    -   Immediately enables the C++ micromanager (`.StartMicromanager`).
    -   Scans the immediate area for enemies visible to the army (`.GetEnemyUnits()`).
    -   If enemies are found, it issues a blanket `"attack"` command toward the first enemy's position to start the engagement.
3.  **Combat Loop (Executes every 500ms):**
    -   Continually checks for enemies. If `enemies.count == 0`, the skirmish is over and the loop breaks.
    -   *Slacker Check:* Identifies any units that are `"idle"` or `"follow"` (which happens when their specific target dies). It forces these slackers to attack the next available enemy.
    -   *Casualty Evacuation:* Identifies units with the `const_micro_evacuate` flag (applied by the C++ engine when health is critically low). It pulls these units out of the fighting force, forms a new `retreating_army`, and sets their action to `AIActionRetreat` so they can run home.
4.  **Post-Battle Phase:**
    -   Finds the best hero in the army.
    -   If the hero sees dropped items (`ItemHolder`), the script sleeps for 6 seconds, allowing the still-active C++ micromanager to path the hero to pick up the loot.
    -   Disables the micromanager (`.StopMicromanager`) and exits, returning control to the higher-level strategy script.

## Key Variables
-   `idle_units`: A temporary list of units that need to be re-tasked during the chaotic melee.
-   `retreating_army`: A dynamically created army consisting solely of dying units trying to flee.

## Modding Guide (How to Manipulate)

**1. No Interrupts Allowed:**
-   Noticeably absent from this script (compared to `AIH_ATTACK_ALL` and `AIH_DEFEND`) is the `.next_action != AIActionNone` abort check. Once `AIH_FIGHT.VS` starts, the army *must* finish the skirmish or die trying. The higher-level strategy script cannot override them until the enemies are dead. If you want the AI to be able to flee a losing organic battle, you would need to add a threat assessment check here that aborts the script.

**2. Looting Behavior:**
-   Like the other combat scripts, the 6-second looting sleep is hardcoded. You can adjust this to make the AI spend more or less time gathering items after a random skirmish.
