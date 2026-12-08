# Game notes

Findings saved from Discord by the RK bot. Newest at the bottom.
Kept here (RK/SDK/docs) since 2026-12-03; the old root copy is now a pointer to this file.

## 2026-12-02
- Main engine loop is at 0x729990 (source: SDK graph). Note: the SDK doc labels 0x729990 the engine bootstrap; the actual blocking loops are entered from it (sub_727B60 / sub_727EB0 / sub_7280A0) and run `while(byte_9141BD == 0)` (RK/SDK/docs/game_initialization.md:4-23).
- Script task scheduler (RK.exe, verified in IDA 2026-12-02):
  - Storage: per-owner scheduler object. Layout: +0x04 current ms, +0x08 event pool, +0x10 bucket array, +0x0C/+0x14 id-slot array + count/capacity (slot holds events), +0x1C bucket count, +0x20 current event, +0x24 sweep cursor, +0x28 cached bucket.
  - Insert = sub_60ACE0: bucket `time % bucketCount`, appended at the tail (insert-before-sentinel). Remove = sub_60AD70. Buckets are 12-byte list headers.
  - Add/upsert: sub_60B5C0(owner, id, absolute_ms) — same id re-schedules, does not duplicate. Delay-from-now: sub_60B660 (time = now + ms). Reschedule: sub_60B590. Set absolute: sub_60B750. Cancel by id: sub_60B690. Park: sub_60B710 (time = -1, unlinked).
  - Pump: sub_60AAD0(target_ms) — advances now one ms at a time, bucket = now % count, runs only events with event->time == now exactly. Per event: owner->vtbl[3], unlink, owner->vtbl[5] dispatcher (AI = sub_424050, default sub_6203B0), return event to pool.
  - Cursor advances to the next node before the callback, but the sweep ends at the bucket sentinel, so events appended during the sweep (e.g. Sleep(0)) are still executed in the same sweep.
  - Drivers: sub_515BE0 / sub_50D370 pump with elapsed game ms each frame. CVXGameScreen_ctor creates three schedulers via sub_60A940(obj, 1000, 32) — bucketCount = 1000 ms, i.e. a 1-second time wheel.
  - Threads: CVXThreadable objects 0x5C bytes (vtable 0x7D3BBC), created by sub_61D6B0, code loaded by sub_61D540/sub_61D760; interpreter is sub_61D950 with a 15000-instruction slice budget.
  - Sleep: registered as "Sleep" in sub_61A220 (handler sub_6161F0, 1 arg). Handler writes the ms value into the interpreter out-slot (dword_903ACC) and yields the slice. sub_6203B0 then: status 1/3 = thread done; out == -1 = park (sub_60B710); else sub_60B660(thread, value).
  - Ordering: earlier wake time first; equal wake time = insertion order. Sleep(0)/zero delay re-queues at the tail of the *current* ms, so all events already queued for that ms run first, but it still resumes inside the same pump call (before now+1 and before the frame ends). Vanilla depends on this: "Sleep(0); // let the init scripts execute" (DRAGONS_REDDRAGON_EXIT_IDLE.VS, HERO_SKILL_ILLUSION.VS, FORESTER_FAIRY_ILLUSION.VS).
  - Hazard: `while(1) Sleep(0);` spins forever inside the pump — the clock never advances, the frame never returns. Sleep(1) is the safe minimum (still same frame).
  - AIRunScript (handler sub_427A10 -> sub_620190 -> sub_620210) creates the thread and adds it at now + 400 ms. Event ids are per-owner constants (AI main script = 0xFB1F1C / 16459932, game screen = 27, test = 0x12345678).
  - Unverified: exact VM IP advance around the Sleep yield; the AI's scheduler pointer at object+0x18 is inferred from sub_620090, not directly observed being assigned.

## 2026-12-03
- Unit attack timing (RK.exe + entity data, verified in IDA 2026-12-03):
  - Entity files live in assets.pak, e.g. `ASSETS\ENTITIES\UNITS\HUMAN_BATTLEANGEL\HUMAN_BATTLEANGEL.ENT.XML` (pak directory parses per RK/Tools/arch/format_pak.md).
  - Anim XML format: `<anim idx name startstate endstate frames duration default_duration action_time step>`. Loader sub_5CD230 stores: name at +0, startstate-1 at +0x10, endstate-1 at +0x14, frames (clamped 128) at +0x18, duration at +0x1C, default_duration at +0x20, action_time at +0x24, step at +0x428, per-frame durations at +0x224 (frame 1 = 0, rest = default_duration). Each anim record is 0x42C bytes, indexed from entity+4*idx+3604.
  - Attack state machine: CVXUnit::Attack = sub_5A2FE0. States 0 = start/windup, 1 = hit, 2 = recovery. Native `Unit::Attack` handler = sub_5A3600, registered via sub_61BE70 (ret 7 bool, 2 args); other wrappers sub_5A36D0 / sub_5A3790 / sub_5A3850.
  - Start swing: sub_520490 selects the attack anim, sets unit+0x68 (a3[26]) = runtime duration, unit+0x5C (a3[23]) = start ms, unit+0x54/+0x58 = target. If the unit is not already in the attack state, it first plays the `toattack` anim and adds that anim's duration to the start time.
  - Hit/end deadlines: sub_5208B0 computes unit+0x6C (a3[27]) = anim_start, and unit+0x70 (a3[28]) = anim_start + action_time * runtimeDuration / recordDuration. Swing end = start + runtimeDuration.
  - Runtime duration = record duration * 100 / attack_speed_factor (inline `imul eax,64h; div [factor]` before sub_520490 in sub_5A2FE0). unit+0x34C = attackspeedfactor, exposed as `.attack_speed_factor` / `Unit::SetAttackSpeedFactor` (handler 0x5A8A10), initialised to 100 in CVXUnit ctor sub_5A0A10. unit+0x348 = speedfactor (movement), serialized as "speedfactor"/"attackspeedfactor" in sub_5A2550.
  - Extra floor: class `attack_duration` (CVXUnitClass_LoadFromXML stores it at class+0x224) gives min interval between attack starts = last_attack + attack_duration*100/factor; clamped up to end of previous swing. Default 0 on Unit, 500/750/1600 on towers (they have no attack anim, so it is their whole rate).
  - So base attack time is the entity attack anim `duration` (not frames x fps); `frames` and per-frame durations only drive sprite playback. `action_time` is the hit moment in ms, scaled with duration. Attack speed scaling = animation x attack_speed_factor, not animation alone.
  - Vanilla factor users: Agility items +10..50% (ITEMEFFECTS.XML id attack_speed), Swordsman Stamina +65 (HUMAN_SWORDSMAN_STAMINA.VS), Sharpshooter splitting arrows penalty, slow/frozen unit effects (UNITEFFECTS.XML onadd/onremove scripts).
  - Battle Angel example: attack anim frames 22, duration 1333, action_time 480; toattack duration 266.
- Unverified: what the engine does if an anim omits `duration` (all shipped attack anims set it); first-frame `default_duration` semantics beyond being the per-frame fallback.
- Sprite/texture size limits (RK.exe + assets.pak, verified in IDA 2026-12-03):
  - No GPU path: RK.exe has no DirectDraw/D3D usage, sprites are palettized RLE3 blitted in software, so there is no texture-size or power-of-two rule.
  - RLE3 frame header has uint32 width/height; metadata switches row offsets to 32-bit for big frames. Shipped 1500x1042 `FORESTER_TOWNHALL\150A.RLE.MMP` has payload_size 283186, so large frames are addressed.
  - Grid slicing in sub_6AF790: frame_w = bitmap_w / columns, frame_h = bitmap_h / rows (integer), stored as 16-bit words. columns/rows must be non-zero; exact multiples avoid cutting the last cell.
  - Hard limits are structural, not dimensional: 48 image slots per entity (idx 1..48, sub_5CDD80), 32 anim ids (sub_5CD230), frames per anim clamped to 128, 32 replace-layers per anim, 256-colour palette per image.
  - RLE draw runs are 7-bit (max 127 px) but chain, so no width limit from that.
  - Measured across 2916 .rle.mmp in assets.pak: largest frames 1500x1042, 1200x835, 1024x226, 1000x1000, 700x700 (cathedral shadow, 39 frames); 2089 files have a frame >100 px in at least one dimension, 1796 exceed 100 in both. 100x100 cells are routine.
- Unverified: exact condition choosing 16-bit vs 32-bit row-offset tables when hand-packing an .mmp.
- Map creation / scripted match (RK.exe + shipped maps, verified in IDA 2026-12-03):
  - `.bfhp` map archives are HPFS, not `.pak`. Root layout in shipped maps: `game.xml`, `map.xml`, `player0.xml`..`player15.xml`, `map.obj.xml`, `Terrain.*.grid` (`height/terrain/pass/decor/light/trans`, `terrain.8bit.terrain.grid`, `terrain.rivers.grid`), `env.42`, optional `Sequences/sequences.xml` + `Sequences/seq*.vs`.
  - `map.xml` has `<size x y>`, `<expl NoFog NoExplore>`, `<start_pt x y>`; `game.xml` has `<properties adventure name author description last_edited_map start_map victory_condition single_only start_player user_interface>`; `playerN.xml` is `<playerdata id name race plr_race control AI difficulty startx starty color allied bonus relations>`. Map sizes are 1024 units per tile (4x4=4096 ... 16x16=16384).
  - `Sequences/sequences.xml`: `<sequence name wizard script autorunallowed>`; optional `<prerequisite sequencename>`. Parser 0x4A75A0. The sequence object ctor 0x467940 defaults autorun to 1; the parser clears it only when `autorunallowed` is present and != "yes". Sequence manager loads the local file at map load (0x485940 -> 0x4A7A80), auto-runs waiting sequences after world/AI init (0x50C640 -> 0x59A450).
  - Sequence natives: RunSequence 0x59B470, _SequencesStatus 0x59B320, IsRunning 0x59B540, IsWaiting 0x59B740, IsFinished 0x59B940. RunSequence takes one string and starts the named local sequence.
  - Victory condition: `game.xml` property is a key in `DATA/VXCONST.INI [VictoryCondition]`; the script itself is loaded from `data/GameScripts/` and compiled as `void, int player` (0x5236D0). `DEFAULT_WIN.VS` calls `EndGame(player, true)`; `true` = lose.
  - Editor: `NEWMAP.INI` sizes, `CMDBAREDITOR.INI` (New Scenario/Open Scenario/Open Adventure/Save/Save As/Test), `ADVSCENARIO.INI`, `ADVPLAYER.INI`, `ADVSEQUENCE.INI`, `ADVAREA.INI`. Editor mode is `byte_9141D0 = 1`; `vxSettings.ini [Editor] LastMap` is the map it opens. `Tools/arch/Arch.EXE` recognises HPFS/`CBFHP`; `RK_Packer` is `.pak` only.
  - Guide: `RK/SDK/docs/map_creation_and_scripted_matches.md`.
  - Unverified: full editor click-through and Arch.EXE repack flow; whether a hand-edited `.bfhp` needs a checksum update.
