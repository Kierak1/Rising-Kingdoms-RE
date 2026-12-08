# VS Scripting Kit

A self-contained reference for writing new Rising Kingdoms `.vs` scripts from
the shipped ones. Intended for a sub-agent or mod author who needs to change
AI behaviour without re-deriving the engine.

## Source material

- Scripts: `D:\Dev\RK\TestGame\DATA\**\*.VS` (1106 files; the packed game has
  them in `Packs\data.pak`).
- Engine API notes already in this SDK:
  - `../vs_api_reference.md` (observed usage, global functions, object
    methods/properties, AI constants, env vars)
  - `../vs_oop_api.md` (class/method/property reference)
  - `../script_vm.md` (registration, return type ids, handler shape)
  - `../vs_call_graph.md` (root scripts and sub-scripts)
- Existing topic notes: `../AI_Logic/*.md` (opening script, army strategy,
  base develop/resources/guard/glory, AIH helpers, hero AI).
- Engine loader: `sub_426680` scans `data/ai/` and
  `data/ai/profiles/<profile>/`; `sub_425820` schedules `opening_script.vs`.
- Numeric AI tuning: `DATA\AI\AIBASE.INI` and
  `DATA\AI\PROFILES\<profile>\AiBase.ini` (see `../ai-difficulty.md`).

## Files in this kit

| File | Contents |
|---|---|
| `01_language_and_syntax.md` | File format, types, declarations, operators, control flow, comments, entry conventions, parser limits |
| `02_function_reference.md` | Engine/global/object functions used by the scripts, with signatures where known, usage counts and source locations |
| `03_ai_api_and_constants.md` | AI-only functions and AIBASE constants, difficulty/profile plumbing, buildlists |
| `04_script_inventory_and_roles.md` | All scripts by role/group, entry signatures, call graph, dynamic calls |
| `05_patterns_and_examples.md` | Annotated stock patterns: opening, base, army, helper, hero/skills |
| `06_authoring_new_scripts.md` | Step-by-step authoring/override/registration/testing guide |
| `07_data_formats.md` | AIBASE.INI, `.BL` buildlists, profiles, map/player difficulty fields |
| `08_engine_extension.md` | How native functions are registered and how to add one |
| `09_agent_brief.md` | Copy-paste brief/checklist for a sub-agent writing a new script |
| `data/function_usage.csv` | Per-call-site extraction from all `.vs` files |
| `data/script_inventory.csv` | Per-file inventory: path, lines, entry comment, calls, sub-scripts |

## Status

- Extracted from 1,106 `.vs` files / 41,987 lines under `TestGame\DATA`.
- `data/function_usage.csv`: 1,706 rows (201 globals, 362 methods, 827
  properties, 75 constants, 4 dynamic-script calls across 27,625 sites).
- `data/script_inventory.csv`: 1,106 rows, all paths present on disk.
- Older `../vs_api_reference.md`, `../script_vm.md` and `../AI_Logic/opening_script.md`
  now point at this kit where their claims conflict with the binary/files.

## Ground rules

- Every non-obvious claim needs a source: `file:line`, `RK.exe` VA, or a
  documented engine function.
- Distinguish **verified** (observed in files/IDA/live test) from
  **inferred** (decompiler naming, pattern matching).
- Do not modify game data or binaries from this kit; it is documentation.
- Scripts are flat: the entry point is the file body; the first line is a
  comment such as `//void, int nPlayer, Obj oDummy`. There are no
  user-defined function declarations in the shipped `.vs` files.
- A new script is only usable if something calls it (`AIRunScript`,
  `RunScript`, an AI state, or the profile loader) or if it replaces an
  existing script at the same virtual path.
