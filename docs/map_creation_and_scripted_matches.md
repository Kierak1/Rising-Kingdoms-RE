# Creating a Map and a Scripted Match

This is the practical workflow for Rising Kingdoms maps (`.bfhp` scenarios) and
for map-local scripted matches. It is based on the shipped editor resources,
the shipped maps, and the engine functions listed at the end.

## 1. What the game calls a "map"

A playable map is a single HPFS archive named `<name>.BFHP` under `Scenarios/`
(or `Adventures/` for a campaign). `Map_OpenArchive` appends `.BFHP` if the
name has no extension, so a lobby map name of `scenarios/(4) My Map` opens
`Scenarios/(4) My Map.BFHP`.

The archive is not a `.pak`. Do not use `RK_Packer` for it. `Tools/arch/Arch.EXE`
is the HPFS tool: it recognises "Haemimont HPFS File" / `CBFHP` and can unpack
or create these archives. `RK_Packer` is only for `HMMSYS PackFile` `.pak`
archives.

A shipped scenario map contains, at archive root:

| File | Purpose |
|---|---|
| `game.xml` | Scenario metadata: display name, author, description, victory condition, adventure/skirmish flag |
| `map.xml` | Terrain size, fog/exploration flags, default camera start point |
| `player0.xml` ... `player15.xml` | 16 player slots: race, control, AI, difficulty, start position, colour, diplomacy |
| `map.obj.xml` | Placed units, buildings, doodads, named groups, and areas |
| `Terrain.height.grid`, `Terrain.terrain.grid`, `Terrain.pass.grid`, `Terrain.decor.grid`, `Terrain.light.grid`, `Terrain.trans.grid`, `terrain.8bit.terrain.grid`, `terrain.rivers.grid` | Terrain, passability, decoration and lighting grids |
| `env.42` | Environment / lighting table |
| `Sequences/sequences.xml` | Map-local sequence list (optional) |
| `Sequences/seq*.vs` | Map-local scripts referenced by `sequences.xml` (optional) |

Example `map.xml` (from `(2) Crossroads.BFHP`):

```xml
<map name="[[]]Map[[]]" displayname="" descr="" objectives="" voice_desc="" load_screen="">
  <size x="6144" y="6144"/>
  <expl NoFog="0" NoExplore="0"/>
  <start_pt x="0" y="0"/>
</map>
```

Example `game.xml`:

```xml
<game>
  <properties
    adventure="0"
    name="[[gamename]](2) Crossroads[[]]"
    author="Haemimont Games"
    description="..."
    last_edited_map="1"
    start_map="1"
    victory_condition="default_win.vs"
    single_only="0"
    start_player="0"
    user_interface="0"/>
</game>
```

Example player slot:

```xml
<playerdata
  id="0" name="Player 1" race="Random" plr_race="-5"
  control="Both" AI="" difficulty="0"
  startx="511" starty="2600"
  color="16717591" allied="0" bonus="-1"
  relations="000000350000..."/>
```

The editor's "New Scenario" sizes map to these unit dimensions (1024 world
units per tile): 4x4 = 4096, 6x6 = 6144, 8x8 = 8192, 12x12 = 12288,
16x16 = 16384.

## 2. Creating a map with the shipped editor

The game has a built-in map editor. Relevant resources:

- `DATA/INTERFACE/EDITOR/NEWMAP.INI` — New Scenario dialog: map name plus
  4x4 / 6x6 / 8x8 / 12x12 / 16x16.
- `DATA/INTERFACE/EDITOR/CMDBAREDITOR.INI` — editor toolbar: New Scenario,
  Open Scenario, Open Adventure, Save, Save As, Test, Exit.
- `DATA/INTERFACE/EDITOR/INFOBAREDITOR.INI` — area visibility, map tools,
  minimap, adventure/scenario editor, properties.
- `DATA/INTERFACE/EDITOR/ADVSCENARIO.INI` — scenario properties: name, author,
  description, objectives, victory condition, single-player-only, fog and
  exploration.
- `DATA/INTERFACE/EDITOR/ADVPLAYER.INI` — player slot: race, control, AI,
  starting point.
- `DATA/INTERFACE/EDITOR/ADVSEQUENCE.INI` — sequence editor: name,
  prerequisite sequences, autorun allowed, source, compile.
- `DATA/INTERFACE/EDITOR/ADVAREA.INI` — area properties (circular/rectangular,
  destination map/area, impassable).

Workflow:

1. Start `RK.exe`, choose **Editor** on the main menu. Editor mode is entered
   with `byte_9141D0 = 1`; the menu handler reads `[Editor] LastMap` from
   `vxSettings.ini` (default in this install: `adventures/Darkling Campaign`).
2. In the editor toolbar choose **New Scenario**. Give it a name and pick a
   size. Blank templates for the same sizes ship under `Packs/scn/`
   (`4x4.BFHP` ... `16x16.BFHP`).
3. Paint height/terrain and place decoration with the map tools. Open the
   scenario palette and place units, buildings, doodads, and named groups.
4. Open the player dialog and set each slot's race, control (Human/Computer),
   AI, difficulty, and starting point.
5. Open the scenario/adventure editor and fill in the scenario properties.
   Set the victory condition (for a normal skirmish keep `default_win.vs`).
6. Use **Save** / **Save As** to write the `.BFHP` into `Scenarios/`. For a
   multiplayer map, follow the shipped naming convention, e.g.
   `(4) My Map.BFHP`; the lobby scans `Scenarios/`.
7. Use **Test this map** to launch it immediately. If the map fails to load,
   check the map XML, player slots, and any sequence compile errors first.

For a one-off scripted match, **Scenario** is the right type
(`adventure="0"` in `game.xml`). **Open Adventure** and `adventure="1"` are for
multi-map campaigns.

## 3. Making the match scripted

There are two layers. Use both for a proper mission.

### 3.1 Victory condition

`game.xml`'s `victory_condition` is a key under `[VictoryCondition]` in
`DATA/VXCONST.INI`. The shipped entry is:

```ini
[VictoryCondition]
default_win.vs = Destroy enemy Town Hall.
```

The actual script is loaded from `DATA/GameScripts/`. It is compiled with the
signature `void, int player` and is run once per player. The shipped
`DEFAULT_WIN.VS` is the minimal example:

```c
//void, int player
Sleep(rand(3000));

while(1)
{
    if (ClassPlayerObjs("BaseTownhall", player, false).IsEmpty)
        break;
    Sleep(3000);
}
EndGame(player, true); // true = lose
```

For a custom win/lose rule, add a `.vs` under `DATA/GameScripts/`, add a
description line under `[VictoryCondition]`, then set the scenario property to
that filename. Both the script and the `vxConst.ini` entry must be installed on
every client in multiplayer.

### 3.2 Map-local sequences

This is the map's own scripting layer, stored inside the `.bfhp`:

```xml
<sequences>
  <sequence
    name="Intro"
    wizard=""
    script="CurrentMap/sequences/seq0.vs"
    autorunallowed="yes"/>
  <sequence
    name="Wave2"
    wizard=""
    script="CurrentMap/sequences/seq1.vs"
    autorunallowed="no"/>
</sequences>
```

Rules, from the parser at `0x4A75A0` and the sequence object constructor at
`0x467940`:

- `name` is the sequence name used by `RunSequence`.
- `script` is a path relative to the mounted map, normally
  `CurrentMap/sequences/seqN.vs`.
- `wizard` is optional; blank in shipped maps.
- `autorunallowed` defaults to **yes**. The constructor initialises the flag to
  1; the parser sets it to false only when the attribute is present and is not
  `"yes"`. So a sequence with no `autorunallowed` attribute starts automatically
  after the map loads. Add `autorunallowed="no"` for sequences that should wait
  for `RunSequence`.
- Optional `<prerequisite sequencename="OtherSequence"/>` children are parsed;
  the editor exposes this as "Prerequisite sequences".

The engine loads the map's sequences after map load (`sub_485940` calls
`sub_4A7A80`), and after the world/AI is ready it starts all auto-run sequences
(`sub_50C640` calls `sub_59A450`). The shipped campaign scripts call sequences
by name, e.g. `RunSequence("AttackWave");`, and `RunSequence` is registered as
a script native at `0x59B470`.

Native sequence functions:

| Function | Purpose |
|---|---|
| `RunSequence("Name")` | Start a local sequence by name |
| `IsRunning("Name")` | True while it runs |
| `IsWaiting("Name")` | True before it starts / while blocked |
| `IsFinished("Name")` | True after completion |
| `_SequencesStatus()` | Print all sequence states to the console/log (debug) |

Map-local scripts are ordinary `.vs` scripts. Shipped examples use:

```c
Sleep(5000);

while (1)
{
    Sleep(1000);
    if (Group("Attackers").count == 0)
    {
        SpawnGroup("Wave2");
        Group("Wave2").ExecCmd(attack, AreaCenter("A_PlayerBase"), false);
        break;
    }
}
```

That script assumes the editor contains named groups `Attackers` and `Wave2`,
and a named area `A_PlayerBase`. Named groups/areas are what make a map
scriptable: place the objects in the editor, name the group/area, and refer to
the name from the sequence script. Useful script calls seen in shipped
campaign scripts:

- `Group("Name").count`
- `Group("Name").ExecCmd(attack, AreaCenter("AreaName"), false)`
- `SpawnGroup("Name")`
- `ClassPlayerAreaObjs(...)` / `ClassPlayerObjs(...)`
- `RunConv("Conversation", "Speaker")`
- `Sleep(ms)`
- `EndGame(player, true)` in a victory-condition script

A typical trigger loop is: auto-run a small watcher sequence, wait until a
group is dead or a player enters an area, then `RunSequence("NextWave")` and/or
`EndGame`.

## 4. Packaging, testing, multiplayer

- Save the map as `Scenarios/<name>.BFHP`. The engine resolves the lobby name
  without the extension.
- Test with the editor's **Test** button before hosting.
- If you edit the archive by hand, use `Tools/arch/Arch.EXE` to unpack/repack
  the `.bfhp`. Keep the root layout shown above. `Sequences/` is the archive
  directory; scripts still refer to it as `CurrentMap/sequences/...`.
- For LAN/Internet, every player needs the same `.bfhp` and the same
  `DATA/GameScripts/` and `DATA/CLASSES/` files. The simulation is lockstep;
  a script that behaves differently per client will desync.
- For a skirmish map, `single_only="0"` and `adventure="0"`. For a campaign
  mission, `adventure="1"` and `single_only="1"` are the usual values.

## 5. What is verified and what is not

Verified against the shipped files and `RK.exe` (IDA, 2026-12-03):

- Actual `.bfhp` root layout and the `game.xml`, `map.xml`, `playerN.xml`,
  `map.obj.xml`, `Terrain.*.grid`, `env.42` contents.
- `sequences.xml` schema and the `autorunallowed` default (constructor
  `0x467940`, parser `0x4A75A0`).
- Sequence load/auto-run call sites (`0x485940`, `0x4A7A80`, `0x50C640`,
  `0x59A450`) and the sequence natives (`0x59B470`, `0x59B320`, `0x59B540`,
  `0x59B740`, `0x59B940`).
- Victory condition path: `[VictoryCondition]` in `VXCONST.INI`, script in
  `data/GameScripts/`, signature `void, int player`.

Not exercised end-to-end here:

- The exact click path and labels inside the editor UI. Labels above come from
  the shipped `*.INI` resources; the editor's toolbar and dialogs are present,
  but the full click-through was not re-run while writing this.
- `Arch.EXE`'s exact repack UI flow. It is the HPFS tool and recognises the
  format; treat it as the extract/repack tool, and keep a copy of an untouched
  map as a fallback.
- Whether a hand-edited `.bfhp` needs any archive checksum update. The engine
  loads shipped maps with no visible per-map checksum field in `map.xml`; do
  not assume a checksum is absent without testing.
