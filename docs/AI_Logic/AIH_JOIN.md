# AI Logic: AIH_JOIN.VS

## Overview
`AIH_JOIN.VS` is a sub-script (Army Helper) responsible for merging armies together. Because the AI continually produces units at its base, those units are initially grouped into small, weak armies. This script handles the logistics of marching those reinforcements across the map to join the main fighting force.

## Logic Flow
1.  **Input Parameters:** Receives only the `Army` object executing the script (`this`).
2.  **Validation:** If this is the only army the player owns on the map, it immediately aborts (there is no one to join).
3.  **Target Selection Phase:**
    -   Iterates through all armies owned by the player.
    -   Filters out invalid targets: dead armies, closed armies (armies that refuse new members), and armies that have moved off the playable map area.
    -   Calculates the distance to each valid army.
    -   **Hero Priority:** It heavily prioritizes joining an army that is led by a Hero. If a potential target army lacks a Hero, an artificial penalty of 3000 units is added to its distance calculation, making it much less attractive.
    -   *Exception:* If the current army consists *entirely* of Human Monks, the Hero penalty is ignored, as Monks just need to find wounded troops to heal, regardless of leadership.
4.  **Intercept Phase:**
    -   Once a target army (`army_found`) is selected, the script enters a loop to march toward it.
    -   Because the target army might be moving (e.g., attacking an enemy base), the script re-calculates the target's center point every 5 seconds and updates the move command to intercept.
    -   It actively checks for pathing failures (`o.command != "move_cmd"`).
5.  **Merge Phase:**
    -   Once the two armies are within 200 units of each other, the script checks if the engine permits the merge (`.CanJoin(a)`).
    -   If permitted, it issues a `follow` command to ensure the units transition smoothly into the new formation.
    -   It executes `.JoinWith(a)`. This transfers all units from the reinforcement army into the target army, and then permanently deletes the reinforcement army object.

## Key Variables
-   `monks`: A boolean flag determining if this army is an exclusive healing squad (which changes target priority).
-   `best_dist`: The calculated distance (plus penalties) used to determine the most optimal army to join.
-   `adjust_dir_time`: A timer used to periodically update the intercept vector.

## Modding Guide (How to Manipulate)

**1. Changing Merge Priorities:**
-   If you add a new "Commander" unit type that isn't technically a Hero but you still want armies to rally to it, you would need to modify the distance penalty logic:
    `if(!a.GetBestHero.IsValid && !monks && a.GetUnits.FilterClass("My_Custom_Commander").count == 0)`

**2. Preventing Merges:**
-   If you want the AI to run multiple independent strike forces instead of forming one massive "deathball", you can manipulate `AIH_JOIN.VS` to abort based on army size. For example: `if (a.GetUnits.count > 15) continue;` This would prevent the AI from merging into an army that already has 15 units, forcing it to maintain separate squads.
