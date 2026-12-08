# AI Logic: AIH_HEAL.VS

## Overview
`AIH_HEAL.VS` is an Army Helper script responsible for restoring an army's health. Because the three races in Rising Kingdoms (Darklings, Humans, Foresters) have fundamentally different mechanics for healing units, this script is split into three completely isolated logic branches based on the class of the Townhall in the base. 

## Logic Flow (By Race)

### 1. Darklings (`Darkling_Townhall`)
-   **Native Mechanics:** Biological Darkling units regenerate health naturally over time. They do not require a structure to heal themselves. However, if they capture neutral units (like Dragons or Trolls), those units *do not* regenerate natively and require the "Temple of Nightfall".
-   **Logic:**
    -   The script separates the army into Darkling and non-Darkling units.
    -   If there are non-Darklings, it searches the base for a Temple of Nightfall.
    -   If it's a mixed army, it splits the wounded non-Darklings into their own sub-army and orders them to move to the Temple.
    -   For the native Darklings, the script simply moves them to a safe allied region and waits for them to regenerate natively.
    -   It actively monitors the army's health percentage. If health stops regenerating (e.g., they are under attack or poisoned), it aborts the script.

### 2. Humans (`Human_Townhall`)
-   **Native Mechanics:** Humans rely exclusively on a specific unit—the Monk—to actively cast healing spells on wounded units.
-   **Logic:**
    -   The script filters the army for Monks (`Human_Monk`).
    -   If the army has 1 or 0 Monks, it refuses to wait. It marches back to the base and sets `StrategyRequestMonks` to 1, telling `base.develop.vs` to immediately train more Monks.
    -   Once the army has > 1 Monk, it forces the Monks into "heal mode" (`AISetMode(u, u.mb_heal)`).
    -   It actively micro-manages idle Monks, forcing them to move toward the most wounded units in the army to trigger their spellcasting logic.

### 3. Foresters (`Forester_Townhall`)
-   **Native Mechanics:** Foresters heal by spending gold at a Magic House to spawn a static, AoE "Healing Area" on the ground.
-   **Logic:**
    -   The army marches back to the base.
    -   It searches for an existing `Forester_Healing_Area`.
    -   If one doesn't exist, it finds a completed `Forester_MagicHouse`.
    -   It attempts to reserve gold using `WaitForResources(..., AIPriorityHeal, ...)`.
    -   Once funded, it commands the house to spawn a Healing Area nearby (`cast_create_heal_area`).
    -   Because the Healing Area is small, the script commands the army to continuously shuffle around the center of the area (`rand(5)` directional points) every 5 seconds to ensure all units get a turn standing in the aura.

## Key Variables
-   `base_gaika`: The region where the army intends to heal.
-   `non_darklings`: A filtered subset of captured neutral units that require specialized healing.
-   `idle_monks`: Human healers that need to be actively microed.
-   `area`: The Forester AoE healing circle object.

## Modding Guide (How to Manipulate)

**1. Changing Human Healers:**
-   If you create a new Human healer unit (e.g., `Human_Cleric`), you must find-and-replace `Human_Monk` with `Human_Cleric` throughout this script. If you want the AI to use *both*, you must update the filter strings to `"Human_Monk,Human_Cleric"`.

**2. Tweaking Forester Healing:**
-   The Forester army randomly shuffles 200 units in each cardinal direction to fit into the Healing Area. If you mod the Healing Area to be massive, you can remove this shuffling logic entirely, as the army will just heal where it stands.
