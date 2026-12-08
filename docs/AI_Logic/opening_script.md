# AI Logic: opening_script.vs

## Overview

`opening_script.vs` is the per-AI-player entry script. It runs once for each AI
player at match setup, seeds the colony-special environment values, and starts
the long-lived scripts for every base the AI owns.

Signature: `//void, int nPlayer, Obj oDummy` (`OPENING_SCRIPT.VS:1`).

## Flow

1. Clear the colony-special target coordinates to `-1`
   (`OPENING_SCRIPT.VS:12-17`).
2. For every base gaika of the player (`:20-28`):
   - start `base.resources.vs`, `base.glory.vs` and `base.guard.vs`
     (`AIRunScript`, `:24-26`);
   - sleep `AIGetConst(nPlayer, "OpenScriptDelay")` (`:28`).
3. Race-specific opening push:
   - Human: search nearby independent colonies, pick a target class, start a
     blocking-army buildlist and wait for it (`:31-75`).
   - Darkling: same pattern with darkling buildlists (`:76-128`).
   - Forester: same pattern with forester buildlists (`:129-182`).
4. Start `base.develop.vs` for the base so the developer script owns the
   townhall queue (`:183`).

The full annotated version is in
[`VS_Scripting/05_patterns_and_examples.md`](VS_Scripting/05_patterns_and_examples.md)
§1.

## Modding

- This is the right place for a one-shot per-AI bootstrap (initial resources,
  flags, spawned units).
- Do not put a permanent loop here; the base scripts own the long-lived loops.
- Difficulty is read with `AIGetConst(nPlayer, "Key")`; the AIBASE cascade and
  the fourth difficulty are in [`../ai-difficulty.md`](../ai-difficulty.md).
- A profile override of this file belongs at
  `DATA\AI\PROFILES\<profile>\OPENING_SCRIPT.VS`.
