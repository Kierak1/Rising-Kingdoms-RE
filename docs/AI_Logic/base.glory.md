# AI Logic: base.glory.vs

## Overview
`base.glory.vs` is a base management sub-script specifically dedicated to handling the AI's expenditure of "Glory", the secondary resource in Rising Kingdoms. Glory is primarily used for three things: increasing the population cap (Houses/Soul Bond), training Heroes, and upgrading Hero skills. This script balances those three needs based on a mathematical ratio defined in the AI constants.

## Logic Flow
1.  **Initialization:** Determines the AI's race. It sets up arrays mapping exactly which `.bl` files build houses, which heroes can be trained, and what `.bl` file to call to train them. Darklings use `upgrade_SoulBond` instead of building physical houses.
2.  **Constant Loading:** It loads percentage ratios that dictate behavior, such as `HeroesAndSkillGlorySpendPerc` (how much glory should go to heroes vs houses) and `NewHeroesGlorySpentPerc` (how much glory goes to *new* heroes vs *upgrading* existing ones).
3.  **The Audit (Every 60s):** The main loop periodically recounts exactly how much glory is currently "on the field". It calculates the total glory spent on living heroes, purchased skills, and existing houses (house costs scale triangularly: 1k, 3k, 6k, 10k).
4.  **Ratio Evaluation:** 
    -   If the ratio dictates the AI needs more population limit (or if heroes are maxed), it waits for enough Glory and then starts a House build list.
    -   If the ratio dictates the AI needs more Hero power, it branches to the Hero sub-logic.
5.  **Hero Decision (New vs Upgrade):**
    -   Using `new_heroes_glory_spent_perc`, it decides whether to spawn a new hero or upgrade an existing one.
    -   **New Hero:** Picks a random hero from the available pool that the AI doesn't already own, waits for 2000 Glory, and trains them.
    -   **Upgrade Hero:** Calls `HeroesDevelopment()` to ask the engine which skill is optimal to purchase next, determines the cost (1k, 3k, or 4k), waits for the Glory, and executes the upgrade.
6.  **Panic Housing:** While waiting for Glory to accumulate for a hero or a skill, if the AI detects that its population limit has hit the absolute cap (`ResSupport <= 0` or `<= 2`), it will temporarily bypass the ratio checks and force a house to be built to unblock unit production.

## Key Variables
-   `houses_glory_spent`: A calculated tracker of how much glory is invested in houses.
-   `heroes_glory`: A calculated tracker of how much glory is invested in heroes.
-   `aHeroes` & `aHeroesBuildList`: Arrays storing the string names of hero classes and the build list required to train them.
-   `nHouses`: Counter tracking the current number of house upgrades the AI has completed (max 7).

## Modding Guide (How to Manipulate)

**1. Hero Composition:**
-   You can change the hero arrays at initialization to restrict the AI from building certain heroes, or to add new custom heroes to the pool. Just update `aHeroes` and `aHeroesBuildList` and make sure `nHeroes` is accurate.

**2. Changing Spending Priorities:**
-   Modify the constants fetched from the engine (`HeroesAndSkillGlorySpendPerc`, `NewHeroesGlorySpentPerc`). If you want an AI that spams out all 3 heroes at level 1 before upgrading any of them, set `NewHeroesGlorySpentPerc` very high. If you want an AI that builds a massive army before getting a hero, decrease `HeroesAndSkillGlorySpendPerc`.

**3. Removing the Cap:**
-   The AI is currently hardcoded to stop at 7 houses (`nHouses == 7`). If you've modified the game to allow higher population caps (e.g. 10 or 15 houses), you need to change all instances of `7` in this script to your new maximum, and expand the `aHousesBuildlists` array initialization to include indexes up to your new maximum.
