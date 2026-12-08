# AI Logic: AIH_PREP_MOVE.VS

## Overview
`AIH_PREP_MOVE.VS` is a simple utility script (Army Helper) that runs just before an army begins a long march. Its purpose is to check the army for any units that are currently "deployed" or entrenched in a static stance, and command them to revert to a mobile state so they aren't left behind when the army moves.

## Logic Flow
1.  **Input Parameters:** Receives the `Army` object executing the script.
2.  **Unit Scan:** Iterates through every unit in the army.
3.  **Stalker Check:**
    -   Looks for units of class `Forester_Stalker`.
    -   Checks if they are currently burrowed (`burrowed == 1`). Stalkers burrow to become invisible and gain an ambush bonus, but cannot move while burrowed.
    -   If burrowed, it issues the `"Unburrow"` command.
4.  **Wizard Check:**
    -   Looks for units of class `Human_WizardOfTheBow`.
    -   Checks if they are currently deployed inside a crystal tower (`on_crystal_tower == 1`). Wizards can deploy to gain massive range, but cannot move.
    -   If deployed, it issues the `"Leave_Crystal_Tower"` command.
5.  **Animation Delay:**
    -   If the script issued any un-deploy commands, it sets a boolean flag (`wait = true`).
    -   At the end of the script, if the flag is true, it sleeps for 3 seconds (`Sleep(3000)`). This prevents the AI from immediately issuing a march command which the engine might ignore if the unit is still stuck playing its un-deploy animation.

## Key Variables
-   `wait`: A boolean flag ensuring the 3-second sleep penalty is only applied if it was actually needed.

## Modding Guide (How to Manipulate)

**1. Adding Custom Deployed Units:**
-   If you create a new unit or mod an existing one to have a deployed state (e.g., a siege tank that must siege up), you *must* add it to this script. Otherwise, when the AI decides to retreat or attack a new base, the deployed units will ignore the move command, get left behind, and likely die.
    ```c
    if(o.class == "My_Custom_SiegeTank")
    if(o.is_sieged == 1)
    {
        o.ExecCmd("Unsiege", true);
        wait = true;
        continue;
    } 
    ```
