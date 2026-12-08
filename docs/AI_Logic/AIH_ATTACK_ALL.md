# AI Logic: AIH_ATTACK_ALL.VS

## Overview
`AIH_ATTACK_ALL.VS` is a tactical sub-script (Army Helper) dispatched by `ARMY.STRATEGY.VS`. Its sole purpose is to march an army into a designated region (Gaika), wipe out all enemy units and structures within it, and then loot any dropped items before returning control to the higher-level strategy loop.

## Logic Flow
1.  **Input Parameters:** Receives the `Army` object executing the script and the target `Gaika`.
2.  **Marching Phase:**
    -   Issues a move command (`.MoveTo`) toward the Gaika's center.
    -   While marching, it constantly checks if it has crossed the `small_army_retreat` distance threshold. When it does, it saves that exact coordinate as `army_pos` (presumably a safe fall-back point, though this specific script doesn't actively use it to run away).
    -   It stops marching and breaks into the combat phase once the army is within `small_army_approach` distance of the target.
    -   *Interrupt Handling:* Checks `.next_action` every 100ms. If the main strategy script overrides its current orders (e.g., base is under attack, must defend), it aborts the march immediately.
3.  **Engagement Phase:**
    -   Executes `.StartMicromanager`, surrendering frame-by-frame control of unit positioning, ability usage, and targeting to the C++ engine.
    -   Issues a blanket `"attack"` command to the target location.
4.  **Combat Loop (Executes every 500ms):**
    -   Checks if any enemy units or buildings remain in the Gaika. If none are left, the battle is won and the loop breaks.
    -   *Slacker Check:* Finds any units in the army that are currently `"idle"` or `"follow"`. If they exist, it forces them to attack the nearest enemy.
    -   *Casualty Evacuation:* Iterates through all units checking for the engine-assigned `const_micro_evacuate` flag (applied when a unit drops to critical health). It strips these dying units out of the main army, forms a new `retreating_army` with them, and sets their action to `AIActionRetreat`.
5.  **Post-Battle Phase:**
    -   Finds the best hero in the army. If that hero can see dropped items (`ItemHolder`), the script pauses for 6 seconds. Because `.StartMicromanager` is still active, the C++ engine will automatically path the hero to pick up the items during this sleep cycle.
    -   Calls `.StopMicromanager` to return control to the script engine and exits.

## Key Variables
-   `ptTarget`: The geometric center of the target Gaika.
-   `small_army_approach`: The distance at which the army transitions from "marching" to "fighting".
-   `retreating_army`: A temporary army object created dynamically during combat to evacuate wounded units.
-   `const_micro_evacuate`: A magic constant set by the game engine when a unit's health drops low enough to trigger self-preservation instincts.

## Modding Guide (How to Manipulate)

**1. Stopping Unit Evacuation:**
-   If you want the AI's army to fight to the death without splintering off wounded units, you can comment out or delete the entire block labeled `CASUALTY EVACUATION`.

**2. Speeding up Engagement:**
-   You can change the `small_army_approach` constant. If set very high, the army will spread out and start searching for targets earlier instead of clumping up all the way to the region's center.

**3. Looting Behavior:**
-   The 6-second sleep (`Sleep(6000)`) at the end of the battle is entirely hardcoded. If heroes are consistently missing items because they are too far away, increase this sleep time. Conversely, if you want a hyper-aggressive AI that ignores loot to immediately attack the next base, remove this sleep block.
