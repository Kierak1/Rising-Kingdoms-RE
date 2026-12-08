# AI Logic: base.resources.vs

## Overview
`base.resources.vs` handles the AI's macro-economy. It manages the construction of resource-gathering structures (Gold Mines and Magic Wells), the production of workers, and the assignment of idle workers to gathering nodes. Most importantly, it governs the AI's "expansion" behavior—when local resources are saturated, this script sends a worker out into the fog of war to secure a new gold deposit and build a Trade Post.

## Logic Flow
1.  **Initialization:** Determines the AI's race and checks if this instance of the script is running on the main Townhall or an expansion Trade Post. It loads the corresponding `.bl` lists for mines, wells, and worker production.
2.  **Resource Auditing:** It queries the environment for nearby gold and gem deposits, and validates that they are physically reachable using `GetPathLen()`. This prevents the AI from freezing if a gold deposit is walled off by terrain.
3.  **Main Loop:** Runs infinitely, processing every 3.4 seconds, provided the base is not currently under attack.
4.  **Structure Construction:** 
    -   Uses timers to build sequential Gold Mines based on how many gold deposits were detected in the region.
    -   Builds Magic Wells on Gem Deposits, skipping construction if the AI already has a massive stockpile of gems (`DontRebuildWellAfterSoMuchGems`).
5.  **Worker Management:** 
    -   Calculates the required number of workers (`nMustHave`) by multiplying the number of mines/wells by their respective worker capacities.
    -   Requests workers up to a cap of 15 per base.
    -   Loops over all idle workers and commands them to `gather_gold` or `gather_gems` at the nearest valid structure.
6.  **Independent Colony Scripts:** If the AI has captured neutral settlements, it spawns `base.guard.vs` and neutral-specific skill scripts to ensure those colonies are defended and utilized.
7.  **Expansion (Trade Posts):**
    -   If the current base has maxed out its local gold deposits (and it has enough living workers), it selects a new gold deposit in a neighboring Gaika.
    -   It detaches a worker from standard micro (`AISetNoAIFlag`) and issues a move command to the new region.
    -   Once the worker arrives, they construct a Trade Post (using the `colony.bl` script).
    -   When the Trade Post finishes, new instances of `base.resources.vs` and `base.guard.vs` are spawned recursively onto the Trade Post, making it an autonomous mini-base.

## Key Variables
-   `nGoldDepositsCount`, `nGemDepositsCount`: The number of reachable resource nodes in the local Gaika.
-   `nMustHave`: The calculated optimal number of workers for the current local economy.
-   `expand_gaika`: The target region selected for building a new Trade Post.
-   `oWorkerSendToExpand`: The specific worker unit traveling to build the Trade Post.

## Modding Guide (How to Manipulate)

**1. Stopping AI Expansion:**
-   If you want a "turtle" AI that never leaves its home base, you can delete or comment out the `// expand logic` block entirely, or set `AIGetConst(nPlayer, "ExpandFirstTime")` to an impossibly high number in the AI constants file.

**2. Increasing Worker Caps:**
-   The AI is hardcoded to never build more than 15 workers per base: `if (nMustHave > 15) nMustHave = 15;`. If you've modified the game to allow more workers per mine, or simply want a massive swarm of workers, increase this limit and expand the `aWorkersBuildlists` array initialization to include `.17workers.bl`, etc.

**3. Adjusting Expansion Thresholds:**
-   The AI currently waits until all local gold deposits have a mine on them, *and* it has at least 4 workers per mine, before it considers expanding: `if(olWorkers.count >=  qGoldMines.count * 4)`. You can lower this threshold to make the AI expand much earlier in the game.
