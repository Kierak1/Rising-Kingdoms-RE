# Rising Kingdoms — Reverse-Engineered Documentation

Technical documentation reconstructed from static and dynamic analysis of
**Rising Kingdoms 1.20** (2005, Haemimont Games): the engine, archive and data
formats, the lockstep multiplayer stack, the VS scripting language and AI, UI
rendering, and gameplay systems.

This is independent research. It is not affiliated with or endorsed by the
game's rights holders, and it contains no game assets or binaries.

Addresses in the reports refer to `RK.exe` at image base `0x400000`, matching
the IDA database used during the work.

## Where to start

| If you want to… | Read |
|---|---|
| Understand the engine and boot | [`docs/game_initialization.md`](docs/game_initialization.md), [`docs/arch_exe.md`](docs/arch_exe.md), [`docs/vfs_internals.md`](docs/vfs_internals.md) |
| Work with the game archives | [`docs/format_pak.md`](docs/format_pak.md), [`docs/pak_loading_pipeline.md`](docs/pak_loading_pipeline.md), [`docs/explanation.md`](docs/explanation.md) |
| Understand multiplayer / lockstep | [`docs/network.md`](docs/network.md), [`docs/net/README.md`](docs/net/README.md) |
| Write VS scripts or AI | [`docs/AI_Logic/VS_Scripting/README.md`](docs/AI_Logic/VS_Scripting/README.md), [`docs/AI_Logic/README.md`](docs/AI_Logic/README.md) |
| Call the engine from a mod | [`docs/vs_oop_api.md`](docs/vs_oop_api.md), [`docs/vs_api_reference.md`](docs/vs_api_reference.md), [`functions.md`](functions.md), [`vtables.md`](vtables.md) |
| Look up classes or call flow | [`docs/Class_Hierarchy.md`](docs/Class_Hierarchy.md), [`docs/vs_call_graph.md`](docs/vs_call_graph.md), [`docs/script_tree_map.md`](docs/script_tree_map.md) |

## Repository layout

- `functions.md` — named engine/archive functions and the mod-loader API.
- `vtables.md` — recovered virtual tables.
- `docs/` — subsystem reports: engine, formats, networking, UI, projection,
  saves, resources, AI and gameplay systems.
- `docs/net/` — the multiplayer stack, tick clock, R-UDP framing, join and
  match-start paths, determinism and desync analysis.
- `docs/AI_Logic/` — shipped AI scripts and behaviour notes, plus the
  `VS_Scripting/` authoring kit.
- `docs/archive/` — superseded notes kept for history.
