# AI difficulty (SP Custom Game)

How the stock game selects an AI difficulty, why only `Easy/Normal/Hard`
exist, and what an extra difficulty must update. Verified on RK.exe 1.20
(IDA database `ReverseEngineering\ida\recover\RK.exe.i64`) and live-tested on
`TestGame`; the implementation is `Tools\RK_VeryHardAI`.

## Two different "difficulties"

Do not confuse these:

| UI | What it changes | Storage |
|---|---|---|
| `Independent Colony Strength` slider | map difficulty / independent colony army value | `VXCONST.INI [GamePlay] Diffs`, `Diff1..3`, `DiffExpl1..3`; `mapdifficulty` in `player.ini` |
| AI slot **Player name** list (`Default(easy/normal/hard)`) | per-AI behaviour (`AIBASE.INI` constants) | player difficulty index in the setup screen / match player data |

The AI slot list is the subject here. The `Diffs=3` slider is handled by
`sub_666A90` / `sub_66BB90` and is a separate value chain.

## Setup screen

`Singleplayer -> Custom Game` opens the setup screen `sub_666170` (vtable
`0x7D9C90`, `menuini/MPGameMenu.ini`). Its OnCreate is `sub_666A90`.

1. `sub_666A90` scans `data/ai/profiles/` (`sub_426540`), skips names starting
   with `_` and `default`, and reads each profile's
   `AiBase.ini [General] DisplayName`.
2. For each profile it writes **three** 128-byte display strings into
   `screen+0x160` (offsets 352+): `DisplayName(easy)`,
   `DisplayName(normal)`, `DisplayName(hard)`. The three suffixes use locale
   ids `2613528`, `2628209`, `2635328`; the demo build omits hard.
   The total count is stored at `screen+0x15C` (`this+87` dwords).
3. `sub_667EA0` fills each AI player's **Player name** combo:
   `sub_667D50(screen, combo->[0x68])` inserts two rows (easy/normal) and a
   third (hard) unless `IsThisADemoVersion` is set. Each inserted item gets
   the profile index as its data (`a4`), so a profile with N rows has
   `3*N` items in sequence.
4. The combo is **rebuilt several times** during screen initialisation:
   `sub_666A90` calls `sub_667EA0` directly, and `sub_66B250` also ends with
   `sub_667EA0`. A one-shot insert is therefore lost; insert after every
   rebuild.

### Selection mapping

The combo change event is handled in `sub_6688E0`:

```c
player   = (event.id >> 12) - 1;       // P1 event 0x1002, P2 0x2002, ...
selected = event.itemIndex;            // 0-based combo row
screen->difficulty[player] = selected % 3;          // screen+168+player
screen->profile[player]    = itemData[selected].+12; // screen+176+player
```

The `% 3` is a plain `mov ecx,3; div ecx` at `0x006695E0` (imm8 at
`0x006695E1`). Three profiles in the same group therefore map to
`(0,1,2)`. A fourth row per profile requires:

- inserting the row in every rebuild, and
- changing the divisor to 4 (i.e. item 3 becomes difficulty 3), or mapping
  `itemIndex % 4` another way.

### Start path

At match start `sub_50C640` calls:

- `sub_426680` = `CGlobalAIData::Init`: scans `data/ai/` and
  `data/ai/profiles/<profile>/`, creates the global AIBASE config in
  `dword_8F35E4`, and loads `data/ai/AiBase.ini`.
- `sub_426D20(name, difficulty)` for each AI player. It creates
  `CVXPlayerAI` via `sub_424160`; difficulty is stored at `AI+0x174`
  (`+372`), the profile name is the std::string at `AI+0x158` (`+344`), and
  the profile config pointer is `AI+0x150` (`+336`).

`sub_424160` loads `data/ai/profiles/<name>/AiBase.ini` through
`VFS_OpenFile` (`0x6A7500`). If the file is missing or the load fails, the
profile config is freed and `AI+0x150` becomes 0; the AI then falls back to
the global AIBASE.

The AI player name used here is the profile directory name, e.g. `GENERAL`
(visible in the `AI+0x158` string in a crash dump), not the localized
`Default` display text.

## AIBASE lookup

`sub_424810` returns an `AIBASE.INI` integer for an AI:

```c
int CVXPlayerAI::GetAIConst(const char* key) {
  const char* names[3] = {"Easy","Normal","Hard"};
  int v = 0;
  if (profile == NULL || (GetInt(profile, names[AI->difficulty], key) &&
                          GetInt(profile, "General", key)))
    if (GetInt(globalAIBASE, names[AI->difficulty], key))
      GetInt(globalAIBASE, "General", key);
  return v;
}
```

Actual cascade (first found wins, each call overwrites `v`):

1. profile `[Easy|Normal|Hard]`
2. profile `[General]`
3. global `[Easy|Normal|Hard]`
4. global `[General]`

`ConfigIni_GetInt` uses a register convention:
`eax`=section, `ecx`=config, `edx`=key, `esi`=out; it returns **non-null
when the key is missing** (a found key returns null and writes the value to
`*esi`). A caller detouring it must preserve this convention.

### The hard 3 limit

`names` is a 3-entry stack array. With `AI->difficulty == 3`,
`names[3]` reads the saved `ebp` (a stack address) as the section name. The
lookup then fails or dereferences an invalid config, and the game can AV.
This is the root cause of the Very Hard start crash in
`TestGame\Logs\07-14-17` etc. (fault at `ConfigIni_GetString`
`0x6ADF86`).

Early in match load the const lookup can also run with an **empty key** and
`AI+0x150`/`dword_8F35E4` not yet valid. Any replacement lookup must:

- skip an empty key,
- validate the config object (readable, inner object's vtable in the
  `RK.exe` `.rdata` range) before calling `ConfigIni_GetInt`,
- fall back to built-in values rather than dereferencing a stale pointer.

## Adding a fourth difficulty (implemented)

`Tools\RK_VeryHardAI` uses:

| Address | Change |
|---|---|
| `0x00667D50` | detour after each AI-name combo fill; insert `Very Hard` after every hard row, update `screen+0x15C` to `4*profiles` |
| `0x006695E1` | imm8 `3` -> `4` for the selection modulo |
| `0x004BEE0A` | imm8 `2` -> `3` for script `SetDifficulty` clamp |
| `0x00424810` | detour: for difficulty 3 return the built-in Very Hard table, else read stock `[Hard]`/`[General]` values from the shipped AIBASE file |
| `0x006A7500` | `VFS_OpenFile` detour: serve `data/ai/profiles/GENERAL/AiBase.ini` from `Mods\rk_veryhard\profiles\GENERAL\AiBase.ini` |

The mod ships a profile `[Brutal]` file (stock `AIBASE.INI` plus the section
below). The hook mirrors the `[Brutal]` values in a built-in table and reads
stock `[Hard]`/`[General]` values directly from this file for all other keys.
It never touches the game's not-yet-initialized profile/global config.

```ini
[Brutal]
SecondGoldMineTime = 120000
SecondMagicWellTime = 400000
ExpandFirstTime = 600000
RevealerTime = 270000
HeroSleepAftetSkillUse = 1000
MicroResponseTime = 200
OldUnitHPResetPeriod = 600
Level1Support = 20
Level2Support = 20
Level3Support = 30
Level4Support = 30
Level5Support = 30
```

The file uses CRLF like the stock `AIBASE.INI`; the INI parser rejects the
LF-only variant (the profile config stays null). The profile name is
`GENERAL`, so a spare `data/ai/profiles/GENERAL/AiBase.ini` is the file the
AI ctor will load for the base profile.

`Tools\RK_AdaptiveAI` uses the same fourth row but does not inject this file
into the VFS. Its `sub_424810` detour reads `[Brutal]`/`[Hard]`/`[General]`
directly and ramps the timing keys to an overdrive target over
`RampMinutes`, using the in-game clock at `dword_8F3730+1100` (the value read
by VS `GetTime`, `sub_4BE910`). Keeping the file out of the game VFS avoids
shadowing the stock `[Easy]`/`[Normal]` profile cascade for difficulties
0–2.

## Multiple bots with different difficulties

The difficulty is per player, not global:

- the setup screen stores it at `screen+168+player` (`sub_6688E0`);
- `sub_50C640` passes each player's `difficulty-1` to `sub_426D20`;
- each `CVXPlayerAI` keeps its own index at `AI+0x174`;
- the AIBASE hook checks `AI+0x174` per object, so only the Very Hard bot
  takes the Very Hard table; Easy/Normal/Hard bots keep the stock lookup.

Live check with `(4) Abyss Battle`: P2 `Very Hard`, P3 `Default(easy)`,
P4 `Default(hard)`. The match loaded and stayed in-game; the VFS log showed
the profile override once per AI construction, and no crash.
Screenshots: `Tools\RK_VeryHardAI\docs\multiple_bots.png` (mixed list) and
`multiple_bots_ingame.png`.

The only cross-peer concern is multiplayer: a remote client without the mod
does not know index 3, so mixed Very Hard slots need the mod on every peer.

## Verified evidence

- Dropdown: `Tools\RK_VeryHardAI\docs\veryhard_list.png`,
  `veryhard_selected.png`.
- In-game after Start: `docs\veryhard_ingame.png` (match running, no crash).
- Log: `TestGame\Mods\RK_VeryHardAI.log` shows the byte patches, the two
  `VFS_OpenFile` overrides, and `aibase diff3` with the guarded lookup.
- Crash dumps: `TestGame\Logs\07-14-17`, `07-19-41`, `07-23-18`,
  `07-36-09` (`ss-minidump.dmp`); the first three fail inside
  `ConfigIni_GetString`, the last before the empty-key guard.

## Limits / unverified

- Multiplayer: difficulty 3 is not part of the stock protocol/peer logic;
  every peer needs the mod for a Very Hard AI slot to survive a join.
- The Very Hard table values are a design choice (Hard + one step); AI script
  balance has not been tuned further.
- Keys outside the built-in Very Hard table use the stock Hard/General values
  read from the shipped AIBASE file; this matches the stock cascade, not a new
  AI VM.
