# AI Logic: aih_take_colony_small_army.vs

## Overview
`aih_take_colony_small_army.vs` is a highly specialized tactical sub-script (Army Helper). It is invoked by the AI when it wants to capture a neutral Independent Colony, but its assigned army is relatively small or weak. Instead of ordering a direct, potentially suicidal frontal assault on the colony's guards, this script attempts a classic MMO-style "pull". It sends a single Hero out to grab aggro, runs the Hero back to the main army, and ambushes the guards.

## Logic Flow
1.  **Input Parameters:** Receives the `Army` object executing the script and the `Gaika` where the target colony is located.
2.  **Marching Phase:**
    -   The army marches toward the colony, stopping at a safe distance defined by `AISmallArmyAppraoch`.
    -   It records a safe fallback point (`army_pos`) based on `AISmallArmyRetreatPoint`.
3.  **Lure Phase (The Pull):**
    -   The script waits until a Hero is available (a small army without a hero will just wait indefinitely, or until the strategy script overrides it).
    -   The main army is ordered to hold its position.
    -   The Hero's abilities are explicitly disabled (`h.ai_specials_enabled = 0`) so they don't stop to cast spells while they are supposed to be running.
    -   The Hero is ordered to attack the nearest neutral guard.
    -   The script monitors the Hero's aggro state. Once a guard attacks the Hero (or the Hero strikes first), the script orders the Hero to immediately run back to the main army's position.
    -   It waits for the Hero to return (`h.DistTo(army_center) < 250`), bringing the hostile guards with them.
4.  **Ambush Phase:**
    -   Hero abilities are re-enabled (`h.ai_specials_enabled = 1`).
    -   The C++ micromanager is enabled (`.StartMicromanager`).
    -   The entire army is ordered to attack the pulled guards.
    -   *Interference Check:* The script checks if another friendly AI player's army has already arrived to take the colony. If so, it orders the small army to retreat so it doesn't get in the way.
    -   Standard casualty evacuation logic runs during the fight.
5.  **Post-Battle Phase:**
    -   The script waits 6 seconds for the hero to pick up any dropped items.
    -   The micromanager is disabled and the script completes.

## Key Variables
-   `time_to_return`: A 15-second timeout. If the Hero takes too long to pull the guards back to the army, the pull is considered a failure and the script restarts.
-   `approach_dist`: The safe distance the army stops at before initiating the pull.

## Modding Guide (How to Manipulate)

**1. Adjusting the Pull Distance:**
-   The AI uses `AISmallArmyAppraoch` to determine where to set up its ambush. If you want the AI to be more cautious, you can increase this constant. Note that if you make the approach distance too large, the neutral guards might "leash" (reset their aggro and run back to the colony) before the Hero reaches the ambush point, causing the pull to fail repeatedly.

**2. Non-Hero Armies:**
-   This script fundamentally relies on having a Hero (`while(1) { h = .GetBestHero; if(h.IsValid) break; Sleep(5000); }`). If `ARMY.STRATEGY.VS` assigns a small army *without* a Hero to capture a colony, that army will march to the approach point and literally stand there forever waiting for a Hero to arrive. If you want small, hero-less armies to be able to take colonies, you would need to modify this script to fallback to using a standard unit as the bait.
