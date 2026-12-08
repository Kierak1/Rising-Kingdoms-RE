# AI Logic: base.develop.vs

## Overview
`base.develop.vs` is a sub-script responsible for managing the AI's main base development. It handles townhall upgrades, determines which unit production sequences (`.bl` build list files) to run, and listens for SOS flags sent by the main army (e.g. requests for revealers, rangers, or reinforcements).

## Logic Flow
1.  **Initialization:** The script determines the race of the AI player (Darkling, Forester, Human) by checking the class of `oBase` (the Townhall).
2.  **Base Leveling:** It checks the current tech level (`base_level`) by evaluating available upgrades.
3.  **Build List Arrays:** Populates a large string array `build_lists` containing the names of `.bl` files mapped to specific tech levels and priorities. These `.bl` files are internal game macros that queue specific units and upgrades.
4.  **Main Loop:** Runs infinitely, waking up every `DevelopDelay` milliseconds.
5.  **Event Listeners (SOS Flags):** Checks environmental variables set by `ARMY.STRATEGY.VS`:
    -   `StrategyRequestGoldGhost`: Forces training of gold spirits (for Darklings to capture colonies).
    -   `StrategyRequestReinforce`: Forces the AI to rapidly spawn units from its history to defend or reinforce the main army.
    -   `StrategyRequestRangers`: Forces training of Rangers/Longbowmen (to defeat Dragon colonies).
    -   `StrategyRequestMonks`: Forces training of Monks.
    -   `StrategyRequestReveal`: Forces upgrading the base to level 1 and training Shamans/Oracles to deal with Shades.
6.  **Resource Triggers:** If the AI floats huge amounts of gold (>2000) but lacks gems (<20), it spams basic tier-1 gold units (Rangers, Swordsmen, Gold Spirits) to avoid stalling.
7.  **Upgrade Logic:** If enough time has passed (`time_for_the_next_upgrade`) and support (population) logic allows, it bumps `base_level` and triggers a base upgrade.
8.  **Execution & Waiting:** Chooses a build list via `ChooseBuildlist()` or from history, starts it via `AIStartBuildlist()`, and loops `Sleep(5000)` while waiting for it to finish. If an SOS flag is raised during the wait, it breaks the wait loop early.

## Key Variables
-   `base_level`: The current tech level of the townhall (0-4).
-   `build_lists`: An array containing weighted choices for unit production at various tech levels.
-   `suggest`: A forced override string specifying exactly which `.bl` file to run next.
-   `history`: An array remembering recently executed build lists, used to randomly select reinforcements without breaking army composition.
-   `priority`: The AI priority flag given to the build list (e.g. `AIPriorityArmy`, `AIPriorityArmyForced`).

## Modding Guide (How to Manipulate)

**1. Changing Army Compositions:**
-   You can completely change what units the AI builds by editing the strings in the `build_lists` array during initialization. 
-   The format is `"filename.bl, level:X, priority:Y"`. If you create a custom `.bl` file (e.g., `my_custom_army.bl`), add it to the array with a high priority (e.g., `priority:10`) to force the AI to prefer it.

**2. Tweaking Economic Balancing:**
-   Modify the "Resource Triggers" section (e.g., `GetRes(nPlayer, ResGold) > 2000`). If you are playing a high-resource mod, you might want to increase this threshold to 5000 so the AI doesn't prematurely spam tier-1 units when saving up for a massive tier-4 unit.

**3. Adjusting Upgrade Speed:**
-   The time between upgrades is hardcoded to `180000` ms (3 minutes). Find `time_for_the_next_upgrade = GetTime() + 180000;` and change it to a lower value (e.g., `60000`) for a faster-teching AI.
