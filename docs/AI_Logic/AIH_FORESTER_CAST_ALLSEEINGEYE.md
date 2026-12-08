# AI Logic: AIH_FORESTER_CAST_ALLSEEINGEYE.VS

## Overview
`AIH_FORESTER_CAST_ALLSEEINGEYE.VS` is a specialized tactical sub-script (Army Helper) used exclusively by the Forester race. Its purpose is to solve the AI's problem of dealing with invisible units. It orders the army to return to base, find a Magic House, and pay for the "All-Seeing Eye" spell to be cast on the army's Hero. This spell grants the "Revealer" trait, allowing the hero (and thus the army) to see invisible enemies.

## Logic Flow
1.  **Input Parameters:** Receives the `Army` object executing the script and the `Gaika` representing the region where the base is located.
2.  **Prerequisites:** Checks if the Forester Level 1 upgrade has been researched (`upgrade_ForesterLevel1`). This upgrade is required to unlock the All-Seeing Eye spell. If not researched, the script aborts immediately.
3.  **Marching Phase:**
    -   Issues a move command (`.MoveTo`) toward the base.
    -   Aborts if the strategy script gives a new order (`.next_action != AIActionNone`).
4.  **Casting Phase:**
    -   Finds the best hero in the army. If no valid hero exists, the script aborts (the spell can only be cast on heroes).
    -   Checks if the hero already has the buff (`h.IsRevealer`). If so, the script succeeds and aborts.
    -   Queries the local area for a completed `Forester_MagicHouse`.
    -   Orders the army (and specifically the hero) to move to the house.
    -   Once the hero is within range (`h.DistTo(house) < house.sight`), the script attempts to secure 100 gold.
    -   It uses `WaitForResources` with `AIPriorityBlockingArmy`, which effectively steals priority from `base.develop.vs` and `base.resources.vs` to ensure the army gets the gold it needs.
    -   Once funded, it issues the command directly to the house: `house.ExecCmd("cast_eye", h, true)`.

## Key Variables
-   `ptTarget`: The location of the central object in the Gaika (usually the Townhall).
-   `qhouse`: A Query object pre-configured to search for Forester Magic Houses.
-   `h`: The hero targeted to receive the buff.

## Modding Guide (How to Manipulate)

**1. Changing the Spell Cost:**
-   The script hardcodes a reservation of 100 gold: `WaitForResources(.player, AIPriorityBlockingArmy, 100, 0, 5000)`. If you mod the game data to change the cost of the All-Seeing Eye spell (e.g., to 250 gold or 50 glory), you **must** update this script. If you increase the cost in the game data but don't change it here, the AI will reserve 100 gold, fail to cast the spell because it actually costs 250, and get stuck in an infinite loop.

**2. Adding Revealers to Other Races:**
-   This script is hardcoded for Foresters (`Forester_MagicHouse`, `upgrade_ForesterLevel1`). Darklings and Humans handle invisible units differently (usually through passive traits on specific units or towers). If you wanted to give Humans a similar spell cast from a Barracks, you would need to duplicate this script, change the class strings, and update `ARMY.STRATEGY.VS` to call your new script when playing as Humans.
