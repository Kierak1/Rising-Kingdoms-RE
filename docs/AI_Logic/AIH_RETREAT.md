# AI Logic: AIH_RETREAT.VS

## Overview
`AIH_RETREAT.VS` is a simple tactical sub-script (Army Helper) that orders an army to flee from combat and run toward a designated safe zone (usually the Gaika containing the main base). It contains smart logic to abort the retreat early if the army successfully loses its pursuers.

## Logic Flow
1.  **Input Parameters:** Receives the `Army` object executing the script and the `Gaika` acting as the safe zone.
2.  **Initialization:** Sets the target destination to the Gaika's center point. Reads the `RetreatDistToBase` constant to determine how close to the base the army needs to get before it is considered "safe".
3.  **Retreat Loop (Executes every 500ms):**
    -   *Success Check:* If the army's distance to the target is less than `RetreatDistToBase`, the retreat is successful, and the loop breaks.
    -   *Pursuit Check:* Checks if there are any enemies currently visible (`.GetEnemies.count == 0`).
    -   *Timer Logic:*
        -   If no enemies are visible, it starts a timer (`StopRetreatAfterTime`). 
        -   If the timer expires, the script aborts and returns control to the strategy loop. The army realizes it has lost its pursuers and doesn't need to run all the way home.
        -   If enemies reappear before the timer expires, the timer is canceled (`time_to_end = -1`) and the army continues fleeing.
    -   *Override Check:* If the higher-level strategy script suddenly orders the army to turn around and fight (`.next_action == AIActionFight`), the retreat timer is started.
    -   Issues the `.MoveTo` command to keep the army running.

## Key Variables
-   `time_to_end`: An integer tracking the time at which the "safe" timer expires. Set to `-1` when inactive.
-   `dist`: The distance threshold (`RetreatDistToBase`) defining the perimeter of the safe zone.

## Modding Guide (How to Manipulate)

**1. Adjusting Flee Behavior:**
-   The AI uses `StopRetreatAfterTime` to decide how long to keep running after it can no longer see any enemies. 
    -   If you increase this constant in the AI configs, the AI will be much more skittish and will almost always run all the way back to its base once it decides to retreat.
    -   If you decrease this constant, the AI will stop fleeing almost immediately after losing line of sight. This makes the AI more aggressive and quicker to regroup, but also makes it vulnerable to being baited or chased down by faster units that briefly dip out of vision range.
