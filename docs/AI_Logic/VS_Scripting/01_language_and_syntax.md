# VS Language and Syntax

Practical reference for writing new `.vs` scripts from the 1106 shipped ones.

**Status key:** **V** = verified in shipped scripts, `RK.exe`, or decompiled code
(with `file:line` / VA). **I** = inferred from the corpus/engine shape, not
directly proven.

All engine addresses use image base `0x400000`. "decomp" paths are relative to
`D:\Dev\RK\Decompilation\`.

## 1. File format and parser

| Item | Rule | Evidence |
|---|---|---|
| Extension | `.vs`; comparison is case-insensitive | `decomp/work/decomp/funcs/0042/00425FD0_sub_425FD0.c:95-127`; extension string `.vs` at `0x7B9620` |
| Encoding | Bytes read as-is. A UTF-8 BOM (`EF BB BF`) is skipped. Shipped files are pure ASCII | BOM skip `.../0042/00425FD0_sub_425FD0.c:208-209`; corpus scan: 0/1106 files have bytes >127 |
| Line endings | CR, LF, or CRLF; parser stops a line at CR **or** LF | `.../0061/0061E980_sub_61E980.c:40-77`; corpus: 1074 CRLF, 32 LF-only |
| First line | First non-blank line **must** start with `//`; it is the script signature, not decoration | `.../0061/0061E980_sub_61E980.c:26-35`; console error `"Can't parse parameter string."` at `.../0061/00611610_sub_611610.c:19` |
| Bad signature | Script is rejected and queued in an error list; it never reaches the script cache | `.../0042/00425FD0_sub_425FD0.c:217-230, 283, 301-315` |
| Comments | `//` to end of line; `/* ... */` block; no `#` or nested-comment rule in the corpus | `OPENING_SCRIPT.VS:9`; `SUBAI/BUTTERFLY_INIT.VS:8-11`; grep: no `^\s*#` in 1106 files |
| Statements | `;` terminates expressions, declarations, `return`, `break`, `continue`; blocks use `{}` | parser errors `';' expected` `.../0061/00614270_sub_614270.c:162,188,262,334` |
| Whitespace | Free-form tabs/spaces/newlines; indentation is cosmetic | parser tokenizer `.../0061/00611B90_sub_611B90.c:8-15,26-34` |
| Case | Type names are exact/case-sensitive (`Obj`, `Gaika`); keywords are lowercase; script file lookup is case-insensitive (path is uppercased before cache lookup) | type `strncmp` `.../0061/00610ED0_sub_610ED0.c:14-16`; lookup `.../0042/004259A0_sub_4259A0.c:79-93` |
| Entry point | The file body is the entry point. Execution starts at the first statement and ends at EOF or `return`. There are no user-defined functions | 1106/1106 files: no `function`/`def`/`proc` declarations; statement parser has no function-declaration production (`.../0061/00614270_sub_614270.c`) |
| Globals | File-top declarations are script variables, not exported names | `AI/OPENING_SCRIPT.VS:3-7`, `AI/ARMY.STRATEGY.VS:3-24` |

## 2. Signature line (the script ABI)

Grammar accepted by `0x611BF0` (`sub_611BF0`):

```
//<return-type>[ OUT][, <type> [OUT|*] <name>]...
```

- `//` then optional spaces, then a type name (or literal `void`).
- Each parameter is `TYPE name`; the name becomes the variable used by the body
  (this is how `nPlayer`, `oBase`, `base_gaika`, `This` exist without
  declarations).
- The marker comes **after** the type, before the name: `str OUT reason`,
  `int* damage`, `str OUT` on the return type. `OUT` is exactly 3 uppercase
  chars. On a parameter, `OUT` and `*` both set bit `0x100` on the type id
  (output/reference slot); on the return type only `OUT` is parsed.
- Maximum 16 parameters; names are limited to 127 chars; the parse table has
  16 slots.
- A valid first line is required even for argument-less scripts: `// void`.

Evidence: `decomp/work/decomp/funcs/0061/00611BF0_sub_611BF0.c:17-73`
(`void` at 18, `OUT` at 31-34/54-60, `0x100` at 65; per-parameter slots are
132 bytes with the name copied at offset +9,
`.../0061/00611BF0_sub_611BF0.c:41,66`); loader attaches the parsed
header at `.../0042/00425FD0_sub_425FD0.c:217-218,264-271`; 16-arg cap
`.../0061/00612A30_sub_612A30.c:71-96` and `.../0061/0061BB80_sub_61BB80.c:28`.

`this` is special: `.field` is shorthand for `this.field`. Scripts either get
`this` from the signature (`//void, Army this`) or declare a typed local and
assign it (`Hero this; this = This.AsHero;`). `.` at the start of an expression
compiles as the implicit `this`.

| Shipped signature | Family | Notes |
|---|---|---|
| `//void, int nPlayer, Obj oDummy` | `opening_script.vs` | once per AI player; `oDummy` is a context/placeholder handle (unused by the shipped body) |
| `//void, int nPlayer, Obj oBase` | `base.*.vs` | launched by `AIRunScript` from opening script |
| `//void, Army this` | `army.strategy.vs`, `army.micromanager.vs`, most `aih_*.vs` | engine/AI launches with the army as receiver |
| `//void, Army this, Gaika base_gaika` | `aih_heal.vs`, etc. | allowed helper signature |
| `// void, Army this, str target_area` | `aih_guard_area*.vs` | allowed helper signature |
| `//void, int nPlayer, Obj This` | hero AI | `This` is an ordinary variable; script makes `Hero this` |
| `//void, Obj this` | object/class scripts | receiver is the object |
| `//bool, Obj this, point ptTarget, Obj objTarget, str OUT reason` | command verifiers | return bool, one out string |

The three AI-helper signatures are hard-coded at
`decomp/work/decomp/funcs/0042/00426680_sub_426680.c:34-36`:
`void, Army this`; `void, Army this, Gaika gaika`; `void, Army this, str area`.
`Army::CallAIHelper` verifies the target script against them before running
(`.../0042/0042B430_sub_42B430.c:59-67`).

## 3. Types

Type table from the VM registration `0x61A220` and object module `0x593FB0`.
The widely copied claim that id 20 is `ObjList` is wrong; 20 is `Obj`, 23 is
`ObjList` (`decomp/work/decomp/funcs/0059/00593FB0_sub_593FB0.c:25-33,106-124`).

| Type | ID | Size (bytes) | Notes |
|---|---:|---:|---|
| `void` | 0 | 0 | no value |
| `int` | 1 | 4 | 32-bit signed; all arithmetic is integer |
| `float` | 3 | 8 | stored as double; rare (4 declarations in corpus) |
| `point` | 6 | 8 | `.x`, `.y`; `Point(x,y)`, point arithmetic |
| `bool` | 7 | 1 | `true` / `false` |
| `rect` | 8 | 16 | `.left/.top/.right/.bottom/.width/.height`; `GetMapRect()` |
| `pstr` | 10 | 256 | fixed buffer string |
| `str` | 11 | 8 | heap string; `"..."`; `+` concatenates |
| `IntArray` | 12 | 8 | indexed `a[i]` |
| `StrArray` | 13 | 8 | indexed `a[i]`; used for build lists/skill names |
| `StrMap` | 14 | 8 | string map |
| `Obj` | 20 | 8 | base handle; `invalid_obj` |
| `Unit` | 21 | 8 | `Obj` subtype |
| `Building` | 22 | 8 | `Obj` subtype |
| `ObjList` | 23 | 16 | `.count`, `[i]`, filters |
| `Hero` | 24 | 8 | `Obj` subtype |
| `Item` | 30 | 8 | |
| `Query` | 32 | 12 | `.count`, `.IsEmpty`, `.GetObjList()` |
| `PlaceFeedback` | 33 | 8 | |
| `NamedObj` | 34 | 12 | |
| `Flying` | 46 | 8 | |
| `ParticleSystem` | 47 | 8 | |
| `Army` | 48 | 8 | AI army object |
| `Gaika` | 49 | 8 | map region/territory object |

Evidence: base scalar/array table `decomp/work/decomp/funcs/0061/0061A220_sub_61A220.c:8-70`;
object types `.../0059/00593FB0_sub_593FB0.c:25-124`; `Gaika`/`Army`
`.../0042/00428510_sub_428510.c:3-4`; stack sizes same registrations.

`Player` is not a VM handle type: player ids are plain `int` (`nPlayer`,
`player`, `.player`). See the player-index note in section 10.

Object rules:

- Handles are typed but related: `Obj` is the base; `.AsUnit`, `.AsHero`,
  `.AsBuilding`, `.AsFlying`, `.AsParticleSystem` convert. A failed conversion
  yields an invalid handle.
- Member access: `obj.member` and `obj.member(args)`. Zero-argument calls may
  omit `()`: `gaika.GetCentralObj` and `gaika.GetCentralObj()` both compile.
  Same for getters: `.IsValid`, `.count`, `.pos`, `.class`, `GetTime`.
- Properties are assignable when the engine registers a setter, e.g.
  `.glory_production = ...` (`SUBAI/BASETOWNHALL_BEHAVIOR_GOLD_GLORY.VS:14`) and
  `owner.building_upgrade = Place(...)` (`SUBAI/BUILDINGUPGRADEPROGRESS_IDLE.VS:26`).
- Invalid/default handle: `invalid_obj` is a zero-argument function returning
  the canonical invalid object handle (`decomp/work/decomp/funcs/0062/0062DBC0_sub_62DBC0.c:6`). A fresh
  `Obj` variable is invalid; check with `.IsValid` before use
  (`OPENING_SCRIPT.VS:47`, `ARMY.STRATEGY.VS:94`). Dereferencing an invalid
  handle is not guarded by the VM. **I**

## 4. Declarations and scope

| Form | Example | Notes |
|---|---|---|
| Multiple declarators | `int i, tries;` | `OPENING_SCRIPT.VS:3` |
| Typed object | `Gaika gaika, gaikaTarget;` | `OPENING_SCRIPT.VS:4` |
| Constant initializer | `bool bDropDead = false;` | `SUBAI/BUILDINGUPGRADEPROGRESS_IDLE.VS:4`; `int nRadius = 20;` `SUBAI/FORESTER_SPIRIT_LAND.VS:4` |
| Block-local | `int old_health_perc, next_time_health_check;` inside `{ }` | `AIH_HEAL.VS:24` |
| Shadowing | inner `Gaika target_gaika, gaika;` shadows outer `gaika` | `AIH_HEAL.VS:9` vs `:21`; duplicate check is per scope (`.../0061/00612DA0_sub_612DA0.c:53-57`) |
| Arrays | `strIndepRaces[0] = "Dragons";` | `BASE.RESOURCES.VS:36-40`; `StrArray` declared at `:15-17` |
| No functions/structs | none in 1106 files; reuse is via separate `.vs` files | corpus grep |

Declaration parser details: identifier required, 127-char name limit, duplicate
in the same scope is a compile error (`Variable already declared`), initializer
must be a constant expression, then `,` or `;`
(`decomp/work/decomp/funcs/0061/00612DA0_sub_612DA0.c:28-115`).

Variables are per running script instance. Two armies both run
`army.strategy.vs` with their own `gaika`/`target_gaika`; helper scripts
reinitialize their globals at the top on every call. Do not rely on values
persisting between two runs of the same file. **I** (required by the shipped
multi-instance usage).

## 5. Operators and expressions

Registered operator set (`decomp/work/decomp/funcs/0061/0061A220_sub_61A220.c:94-155`):

| Category | Operators | Notes |
|---|---|---|
| Assignment | `=` | also property/index assignment |
| Compound | `+=`, `-=` | only these two; no `*=`, `/=`, `++`, `--` |
| Arithmetic (int) | `+ - * / %`, unary `-` | integer division; `%` remainder |
| Arithmetic (float) | `+ - * /`, unary `-`, `sqrt(...)` | double |
| Arithmetic (point) | `+ - * /`, `Dist(...)` | vector math |
| Comparison | `== != < > <= >=` | int, float, point, bool; `==`/`!=` also compare strings |
| Boolean | `&& || !` | **eager, no short-circuit**: both sides are evaluated before the operator |
| Bitwise | `& | ^` | `&` used for flag tests (`UNIT_STUN.VS:9`) |
| String | `+` concatenation, `==`, `!=`, `StrCmp`, `StrCat` | `AIDEBUG_BEHAVIOUR.VS:40-44` |
| Index | `a[i]` | `ObjList`, `StrArray`, `IntArray` |
| Member | `obj.name`, `.name` | `.name` = `this.name` |

`&&` and `||` are registered native functions taking two already-computed
values (`decomp/work/decomp/funcs/0061/00616AA0_sub_616AA0.c:1-24`,
`.../0061/00616B00_sub_616B00.c:1-24`). They do **not** short-circuit. Do not write
`if (obj.IsValid && obj.pos.x > 0)` expecting the second test to be skipped;
nest the `if`s instead.

No ternary `?:` in the corpus; all 24 `?` hits are inside comments. **I** that
`?:` is unsupported. Precedence is C-like; use parentheses when mixing `&&` and
`||` for readability.

Values and conversions: `Int(x)` truncates; `Str2Int(s)`; `StrLen`, `StrMid`,
`FindChrPos`, `GetChr`, `StrStr`. String literals use double quotes and support
`\n` (`CMDS/BUILDING_UPGRADE_VERIFY.VS:11`).

## 6. Control flow

| Construct | Syntax | Evidence |
|---|---|---|
| `if` / `else` | `if (cond) { ... } else if (cond) { ... } else { ... }` | `ARMY.STRATEGY.VS:63-83` |
| Single-statement bodies | `if (x) return;` / `if (x) continue;` | `OPENING_SCRIPT.VS:36-37` |
| `then` keyword | `if (cond) then stmt;` is accepted | parser check `.../0061/00614270_sub_614270.c:103-112` |
| `while` | `while (cond) { ... }`; body may also be `do stmt;` | `.../0061/00614270_sub_614270.c:407-417` |
| `for` | `for (init; cond; post) { ... }`; all three clauses required | `.../0061/00614270_sub_614270.c:145-197` |
| `break` / `continue` | only inside a loop; `;` required | `.../0061/00614270_sub_614270.c:253-262` |
| `return` | `return;` in void, `return true;` / `return false;` in bool scripts | `AIH_HEAL.VS:44,100`; `CMDS/VERIFIER_HERO_LEARN_SKILL.VS:10-17` |
| Blocks | `{ ... }` create a new variable scope | `AIH_HEAL.VS:19-68` |
| Nested loops | hard limit: 8 levels (`Too much nested loops`) | `.../0061/00614270_sub_614270.c:150,374` |
| `switch` / `goto` / `do..while` | not in corpus and no statement production | corpus grep; parser `.../0061/00614270_sub_614270.c` |

Shipped idiom: an infinite loop must contain a `Sleep(...)` or another call
that yields; otherwise the script scheduler never regains control.
`aih_micro.vs` is the minimal example: `while (!.IsEmpty && .next_action ==
AIActionNone) { Sleep(1000); }` (`AI/AIH_MICRO.VS:6-8`).

## 7. Function calls

- Positional only; no named arguments. Maximum 16 arguments.
- Nested calls are fine: `GetCost(cmdparam, SkillLevel)`,
  `ObjsInCircle(pt, r, "Class", true).GetObjList().FilterClosest(pos, 1)`.
- Global call: `GetGaika(...)`, `ObjsInCircle(...)`, `AIGetConst(...)`.
- Method call: `gaika.GetCentralObj()`, `army.GetUnits`, `.MoveTo(pt, 300)`.
- Method names are registered as `Class::Method` (`Obj::Damage`,
  `Army::CallAIHelper`) and the compiler passes the receiver as argument 1.
  Method registrations count the receiver: `Army::IsValid` is ret 7, argc 1
  (`decomp/work/decomp/funcs/0042/0042E4A0_sub_42E4A0.c:16`).
- Overloads are selected by argument count/type. Examples: `rand(max)` and
  `rand(min,max)` (`.../004C/004C2570_sub_4C2570.c:26-27`); `WRand` with 2..7 args
  (`...:28-33`); `Obj::Heal` with 1 or 2 payload args
  (`.../0059/00593FB0_sub_593FB0.c:261-262`).
- Dynamic script execution:
  - `AIRunScript("base.resources.vs", oBase)` starts a new script instance and
    returns immediately (non-blocking); argc 2, ret void
    (`.../0042/00428510_sub_428510.c:14`; handler starts via `sub_620190` and returns
    0 at `.../0042/00427A10_sub_427A10.c:74-80`).
  - `.ExecuteScript(source)` compiles and runs an **inline script string**, not
    a filename, with the fixed signature `void, Obj this`
    (`.../0059/00591EC0_sub_591EC0.c:31-41`). Used with XML command params:
    `script = GetFromStrToEOL(cmdparam, "ExecuteScript"); .ExecuteScript(script);`
    (`CMDS/DEVELOP_SKILL.VS:45-52`).
  - `.CallAIHelper("aih_heal.vs", gaika_base, sleep_time)` starts a helper
    script on the army (`ARMY.STRATEGY.VS:639`).
  - `Run("data/subai/" + choice)` runs a path-addressed script; no
    `RunScript` name exists in the shipped corpus.
  - `AIStopScript` and `KillScript` terminate instances
    (`.../0042/00428510_sub_428510.c:15`; `.../0061/0061A220_sub_61A220.c:95`).

## 8. Events and timing

| API | Meaning | Evidence |
|---|---|---|
| `Sleep(ms)` | Yield this script instance; resume after `ms` milliseconds. Does not block the game | handler pushes the delay into the scheduler and returns 1 (yield) `.../0061/006161F0_sub_6161F0.c:1-16`; observed 1..100000 ms |
| `Sleep(0)` | Yield one scheduler pass; used to let newly spawned objects' init scripts run first | `SUBAI/DRAGONS_REDDRAGON_EXIT_IDLE.VS:29` comment, also `:57` |
| `GetTime()` / `GetTime` | Milliseconds since map/script time origin; used for deadlines | `GetTime() + 10000 + rand(10000); //10-20 sec` `SUBAI/BASEINDEPENDENTHOUSE_IDLE.VS:18`; `ARMY.STRATEGY.VS:113` |
| Busy waits | not used; every wait loop contains `Sleep` | `OPENING_SCRIPT.VS:73-74`, `AIH_HEAL.VS:41-99` |

Patterns:

```vs
// periodic tick
while (1) {
    Sleep(AIGetConst(nPlayer, "StrategyResponseTime"));
    if (!.IsValid) return;
    // work
}
```

```vs
// bounded wait
while (AIIsBuildlistRunning(buildlist, oBase))
    Sleep(3000);
```

`Sleep` is the general-purpose scheduling primitive (blocking helpers such as
`WaitForResources` and `CallAIHelper` also yield internally). A loop that polls
a condition without `Sleep` will spin inside one scheduler slice. **V** from the
shipped style and the yield return code.

## 9. Entry points, naming and loading

| Script | Signature | Started by |
|---|---|---|
| `opening_script.vs` | `void, int nPlayer, Obj oDummy` | AI player init `0x426D20` -> `0x425820` (line 23) |
| `base.resources.vs`, `base.glory.vs`, `base.develop.vs`, `base.guard.vs` | `void, int nPlayer, Obj oBase/oColony` | `AIRunScript` from `OPENING_SCRIPT.VS:24-26,183` |
| `army.strategy.vs` | `void, Army this` | engine per army, `0x429D10` (lines 24-31) |
| `army.micromanager.vs` | `void, Army this` | engine per army, `0x429C50` (lines 22-30) |
| `aih_*.vs` | one of the 3 helper signatures | `.CallAIHelper` from `ARMY.STRATEGY.VS:604-686` |
| hero AI (`hero.*.vs`) | `void, int nPlayer, Obj This` | `0x425820` (lines 36-58) -> `0x4255D0` per hero; see `AI_Logic/hero_ai_and_new_objects.md:9-17` |
| race skills (`*.skills.vs`) | `void, int nPlayer, Obj oColony` | `AIRunScript(strIndepRaces[r] + ".skills.vs", o)` in `BASE.RESOURCES.VS:375` |
| `pathfinderinit.vs` | `void` | `0x411BD0` compiles with explicit signature `"void"` |
| XML command scripts (`CMDS/*.vs`) | varies (`bool, Obj this, ...`, `str OUT, ...`) | `.sc.xml` command/behavior bindings; see `script_tree_map.md` |

Loading rules (**V**):

1. Startup scans `data/ai/profiles/<profile>/` then `data/ai/` and compiles
   every `.vs` found (`decomp/work/decomp/funcs/0042/00426680_sub_426680.c:65-95`).
2. Runtime lookup by bare name tries
   `data/ai/profiles/<profile>/<name>` first, then `data/ai/<name>`
   (`.../0042/004259A0_sub_4259A0.c:49-111`). Profile copies therefore override the
   global file of the same name.
3. The path is uppercased before the cache lookup, so script names are
   case-insensitive (`.../0042/004259A0_sub_4259A0.c:79-93,120-137`).
4. Files are read through the engine VFS, so loose files and `data.pak` are
   transparent; the mod loader can serve loose overrides
   (`SDK/docs/pak_loading_pipeline.md:4`, `SDK/docs/vfs_internals.md:41`).
5. Build lists (`.bl`) are separate data, not VS: the build-list root is
   `data/ai/Build lists/` (`.../0042/00426680_sub_426680.c:131`), and names such as
   `"human.train.open.bl"` are passed to `AIStartBuildlist`
   (`OPENING_SCRIPT.VS:50,72`). `.BL` files are not parsed by this language.
6. Numeric AI tuning is `DATA/AI/AIBASE.INI` plus
   `DATA/AI/PROFILES/<profile>/AiBase.ini` (`.../0042/00426680_sub_426680.c:139`),
   read with `AIGetConst(player, "Name")`; see `SDK/docs/ai-difficulty.md`.

## 10. Gotchas

- **First line is ABI.** A stray `// comment` as the first line, a typo in a
  type name, or `/* */` before the signature makes the script fail to load.
  Type names are case-sensitive; keywords are lowercase.
- **No boolean objects.** `if (obj)` is not idiomatic and not used; test
  `.IsValid`, `.IsEmpty`, `.count`, or `.IsAlive`.
- **Undeclared names fail compilation.** Every identifier must be a signature
  parameter, a declared variable, an engine constant, or a registered function;
  there are no implicit globals. **I**
- **Invalid handles.** Initialize/assign `invalid_obj` rather than trusting a
  stale handle; always check `.IsValid` before `.pos`, `.GetUnits`, etc.
- **Player indices.** 0-based; `PlayerIndexNeutral = 15`,
  `PlayerIndexRescue = 16` (registered at `decomp/work/decomp/funcs/0059/00593FB0_sub_593FB0.asm:338-345`).
  AI scripts receive the player as `nPlayer` or use `.player`.
- **Sleep is mandatory in loops.** `Sleep(0)` when you only need to yield a
  frame; a real delay otherwise. Long `Sleep` values (100000 ms) are legal and
  used by shipped scripts.
- **Per-instance globals.** Two armies running the same file do not share
  variables; reinitialize at the top of helper scripts. **I**
- **`AIRunScript` is asynchronous.** It returns before the child finishes;
  synchronize with `AIIsBuildlistRunning`, env flags, or explicit sleep loops,
  not by assuming the child ran.
- **`ExecuteScript` takes source, not a filename.** Passing `"foo.vs"` compiles
  the literal text and fails. Use `AIRunScript` for files.
- **`+=`/`-=` only.** No `++`, `--`, `*=`, `/=`, or ternary. Use `i = i + 1`
  or `i += 1`.
- **`&&`/`||` do not short-circuit.** Both operands are evaluated, so
  `if (o.IsValid && o.pos.x ...)` still dereferences an invalid `o`. Check
  validity in a nested `if`.
- **Integer division.** `a / b` truncates; use `* 100 / total` ordering to keep
  precision (as shipped scripts do).
- **No functions.** Reuse means a new `.vs` file plus `AIRunScript`,
  `CallAIHelper`, or `ExecuteScript`; there is no call/return stack for user
  code.
- **AI constants are per profile/difficulty.** `AIGetConst` reads AIBASE.INI;
  values differ by profile and difficulty tier, so do not hardcode them in a
  script that is meant to work across difficulties. See `SDK/docs/ai-difficulty.md`.
- **RNG/determinism.** `rand()`/`WRand()` are engine functions; seeded
  determinism and multiplayer/replay safety are not documented. **I** Keep
  gameplay-affecting randomness on the authoritative side if you sync a mod.
- **Stale note:** `AI_Logic/opening_script.md:11-12` says opening_script does
  nothing; the shipped `OPENING_SCRIPT.VS` is 186 lines and runs the base
  scripts. Trust the file, not that note.

## 11. Minimal new script

```vs
//void, int nPlayer, Obj oBase

Gaika gaika;
ObjList barracks;
str buildlist;

buildlist = "human.train.open.bl";
gaika = GetGaika(oBase.pos);
barracks = gaika.GetBuildings(nPlayer).FilterClass("Human_Barracks");
if (barracks.count > 0)
    barracks[0].Heal(100);

AIStartBuildlist(buildlist, oBase, AIPriorityBlockingArmy);
while (AIIsBuildlistRunning(buildlist, oBase))
    Sleep(3000);
```

Load it from an existing entry point with
`AIRunScript("my.script.vs", oBase);`, place it in `DATA/AI/` (or a profile
directory), and keep the first line exactly matching the arguments the caller
passes.
