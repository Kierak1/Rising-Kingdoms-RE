# NET-05 — Lockstep Command Stream and Command Execution

Binary: `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe`, image base `0x400000`. All addresses are RVAs.
All findings below were read from Hex-Rays output plus raw disassembly; nothing was renamed or patched.

---

## 0. Executive summary (and a correction to the older note)

The older note in `docs/network_architecture.md` §3 is **partly wrong** and needs amending:

| Old claim | What the binary actually does |
|---|---|
| `dword_8F3704` is a virtual stream named `"data/commands"` | `dword_8F3704` is `CCmdRegistry`, a **command-class factory + serialiser registry**. `sub_4DAEC0("data/commands")` allocates it and then calls its vtable slot `+36`, which **scans a directory** `data/commands` for `*_templates.xml` and registers 19 command classes (`sub_4DB9A0`). It is not a byte stream. |
| Commands are "serialized into `dword_8F3704`" | Commands are held in **16 per-player queues inside `CVXCmdPump` (`*(CVXGame+40)`)**. `dword_8F3704` is only *asked* to encode/decode one record into or out of a `CVXArchive`. |
| — | The actual byte stream is a `CVXArchive` (`vtable 0x7D24C8`) wrapped around a `CVXBuffer` (`vtable 0x7DCA38`) over the RUDP payload. |

So there are three distinct objects in the "command stream":

```
CVXGame (dword_8F3730)
  +0x028  CVXCmdPump*        <- the queues (16 in, 16 out)
  +0x200  cmdidseed (u32)    <- command/action ordinal counter
  +0x44C  current tick
  +0x494  RNG object         <- "syncseed" source (vt 0x7DDD74, 16807)

dword_8F3704 = CCmdRegistry   <- class table + per-record codec (vtable 0x7C4254)

CVXArchive (stack object)     <- byte codec, vtable 0x7D24C8
  +0x08  CVXBuffer*           <- byte buffer, vtable 0x7DCA38
  +0x10  m_loading (u32)      <- !=0 read, ==0 write
```

---

## 1. The command-stream object: `CCmdRegistry`

### 1.1 Creation

`sub_4DAEC0` (`0x4DAEC0`) — *only* writer of `dword_8F3704` in the whole image:

```c
v1 = operator new(0x8C);                       // object size = 0x8C
v2 = sub_4DAFA0(v1, 1);                        // ctor
v3 = (int *)(v2 + *(_DWORD *)(*(_DWORD *)v2 + 4));   // v2 + 0x80  (vbtable[1])
dword_8F3704 = (int)v3;
return (*(int (__stdcall **)(int))(v4 + 36))(a1);    // vtable+36(a1) with a1 = "data/commands"
```

Evidence for the sizes: `*(_DWORD *)v2` is the **vbtable** at `0x7C423C` whose entries are `{0, 0x80, 0x88}`.
`sub_4DAFA0` stores, in order:
`*(this+0x80) = &off_7C4254`, `*(this+0x88) = &off_7C4248`,
`*(this+0x7C) = vbtable[1] - 128` (the `this` adjustment word read by the thunks, e.g. `sub_4DAF40`).

So `dword_8F3704` points at the **virtual-base sub-object at complete-object + 0x80**, and `*(dword_8F3704)` = `0x7C4254`.

### 1.2 Class facts

| Property | Value | Evidence |
|---|---|---|
| complete size | `0x8C` (140 bytes) | `operator new(0x8C)` at `0x4DAEC8` |
| ctor | `0x4DAFA0` | called only from `0x4DAEC0` after the alloc |
| dtor | `0x4DB2A0` | restores `off_7C4254`/`off_7C4248`, frees 7 containers; sole caller is the deleting dtor used by `sub_5081D0` |
| interface pointer in use | complete + `0x80` | `vbtable[1] = 0x80` at `0x7C4240` |
| vtable (used) | `0x7C4254` | ctor store `0x4DAFF9`; `sub_407500` reads `*(dword_8F3704)` |
| secondary iface | complete + `0x88`, vtable `0x7C4248` (3 slots: `0x4E89B0`, `0x4E89C0`, `0x4E89D0`) | ctor store `0x4DB005` |
| thunk idiom | `this - *(this-1)` recovers complete object | `sub_4E8950`, `sub_4E8960`, `sub_4E8940`, `sub_4E88E0`, `sub_4E88F0` |

### 1.3 Vtable `0x7C4254` (`CCmdRegistry`)

Slot names marked *(verified)* have both a call site and body evidence. The table entry length is
ambiguous past `+56` because the next vtable in `.rdata` starts at `0x7C42A8` and entries
`0x4D6F20`/`0x4D6F50` are also `CVXCmdUIMultiple` methods — treat `+60..+80` as shared-base
helpers, not registry-specific.

| off | slot | target | name | evidence |
|---|---|---|---|---|
| +0 | 0 | `0x4E88C0` | scalar deleting destructor | called as `(**vt)(obj, 1)` in `sub_5081D0` `0x508203` |
| +4 | 1 | `0x4E88D0` → `0x4DF1F0` | `IndexOf(const char*) `, −1 if absent | linear `sub_41A1E0` string compare over a `vector<char*>`; callers do `idx = f(name)` then `GetAt(idx)`, e.g. `sub_5133E0` `0x51343F/0x51344E` |
| +8 | 2 | `0x4E88E0` | `GetClassAt(int idx)` (bounds-checked) | compares `a2` with vector count at `complete-0x50`, returns `[complete-0x20][idx]` |
| +12 | 3 | `0x4E88F0` | `GetClassByName(const char*)` → 0 if −1 | composes `IndexOf` then `GetClassAt`; UI passes `char*` names (`0x589D60`, `0x58A4A0`) |
| +16 | 4 | `0x4E8900` → `0x4DF8A0` | `ResolveTarget(classId, player, pt, obj, out)` | body returns `{found, handle, 0, obj}`; used by `sub_4E0FA0` `0x4E10CF` |
| +20 | 5 | `0x4E8910` → `0x4DFE00` | `RegisterUiBinding(int, name, int, u8)` | appends `a4` to a container chosen by `(a2,a3)` |
| +24 | 6 | `0x4E8920` → `0x4DC320` | `Find/AttachCommandForObjects(...)` (7 args) | called from `0x5B5FC0`, `0x632090` |
| +28 | 7 | `0x4E8930` → `0x4DC610` | `FindBestCommand(objList, player, …)` → cmd + cost/rollover text | iterates object command lists, keeps the smallest key at `cmd+116`; builds `"[[1535775]]This command is not available[[]]"` |
| +32 | 8 | `0x4E8940` | `ForEachClass(callback)` | loops the vector, stops when the callback returns 0 |
| +36 | 9 | `0x4E8950` → `0x4DB9A0` | **`RegisterCommands(const char* dir)`** | 19 × `sub_4DC090(name, factory, flag)`; builds `"<dir>/_templates.xml"`; logs `"FAIL to register CMDs"` |
| +40 | 10 | `0x4E8960` → `0x4DF3D0` | `ResolveCommandLists(player)` (validate) | logs `"CCmdRegistry::Resolve::Invalid BYTE in TUCmdListInfo"` |
| +44 | 11 | `0x4E8970` → `0x4DF360` | **`CreateCommand(u16 cmdid)`** | sorted-map lookup on the u16, calls the factory, stores id at `cmd+8` |
| +48 | 12 | `0x4E8980` → `0x4DC2B0` | `AssignCommandId(cmd)` | `v3 = (*cmd->vt[0])()` (class name) → map lookup → `*(cmd+8) = id` |
| +52 | 13 | `0x4E8990` → `0x4E0030` | **`SerializeCommand(CVXArchive&, Cmd**)`** | read path `0x407792`; write path `0x4E8B22`,`0x4E97E5`; returns `"Unknown error"` (`off_80A850`) on failure |
| +56 | 14 | `0x4E89A0` → `0x4DAF40` | `IsCommandAllowed(u16 cmdid)` → u8 | map lookup on `cmd+8`; used as the execute/skip gate in `0x4E8F6C`, `0x4E90C5`, `0x4E91A8` |
| +60 | 15 | `0x4D6ED0` | `Class::GetName()` stub | returns `off_8093B8` (`"CVXCmdUIMultiple"`) |
| +64 | 16 | `0x4D6EE0` | `IsKindOf(const char*)` for that class | compares against `CVXCmdUIMultiple`, `CVXCmdUI`, `CVXCmdImmediate` |
| +68 | 17 | `0x4BBF40` | deleting destructor (shared) | `sub_4BBF60(); if (a2&1) free(this)` |
| +72 | 18 | `0x4E1590` | `CVXCmdBase::SetArchive` (shared) | stores archive at `cmd+4`, then calls registry `+48` |
| +76/+80 | 19/20 | `0x4D6F20`, `0x4D6F50` | `CVXCmdUIMultiple` Execute/Serialize | identical bodies in vtable `0x7C42A8+76/+80` |

---

## 2. Record codec: `CVXArchive`

Created by `sub_6064C0` (`0x6064C0`, vtable `off_7D24C8`), destroyed by `sub_606580` (`0x606580`).
**Direction flag is `archive+0x10`** — `a2[4] != 0` means *loading* (see `sub_4E15B0`).

| slot | target | width | used for |
|---|---|---|---|
| +24 | `0x605C80` | 2 B | array element (`"h"` in `CVXCmdSelAdd`/`SelRemove`) |
| +28 | `0x606CC0` | 16 B | fixed struct |
| +32 | `0x606C60` | 8 B | `"location"` (point: 2 × i32) |
| +36 | `0x606BF0` | N B | raw block |
| +40 | `0x606A20` | u32 len + bytes | `"message"` (std::string) |
| +44/+48 | `0x6068F0` | u32 len + bytes | `char*` field |
| +52/+56 | `0x606880` | **1 B** | `"playerid"`, `"modifiers"`, `"number"`, `"count"` |
| +60/+64 | `0x606810` | **2 B** | `"handle"`, `"UIIdx"`, `"num_handles"`, `"playersmask"`, `"relations"` |
| +68/+72/+76 | `0x606730` | **4 B** | `"x"`, `"y"`, `"speed"`, `"cmdid"`, `"operation"`, … |
| +80 | `0x606700` | 4 B + bool | `"add_check"`, `"allied"`, `"resign"`, `"altf4"` |

All primitives throw `CVXPersistException` on short read **or** short write (`if (v5 != N) _CxxThrowException(...&_TI1_AVCVXPersistException__)`, e.g. `0x606744`, `0x6067D3`).

The byte source is `archive+8`; its `vt+12` is `read(buf,len,&got)` / `write(buf,len,&done)` and its
`vt+20` is a 2-byte writer (used by `sub_605940`).

---

## 3. Command record layout

### 3.1 Framing written by the registry

`sub_4E0030` (`0x4E0030`) is the whole record codec:

```c
// storing (archive->m_loading == 0):  path at 0x4E0044
id = cmd->id;                                    // cmd+8, u16
archive->vt[+60](&id);                           // 2 bytes  -> command id
cmd->vt[+20](archive);                           // CVXCmdBase::Serialize + class fields

// loading:                             path at 0x4E006F
archive->vt[+60](&id);                           // 2 bytes  <- command id
cmd = registry->vt[+44]((u16)id);                // CreateCommand(id)
if (!cmd) return "Unknown error";                // <-- record body NOT consumed
cmd->vt[+20](archive);                           // read fields
*a3 = cmd;  return 0;
```

### 3.2 Common prefix (every record)

| offset | type | field | producer/consumer |
|---|---|---|---|
| +0 | `u16` | command id (registry-assigned) | `sub_4E0030` |
| +2 | `u8` | player id, 0..15 | `CVXCmdBase::Serialize` `0x4E15B0`: `if ((char)pid >= 16) owner = 0; else owner = CVXGame + 1216 + 1532*pid;` written from `*(owner+8)` |

Then class fields, back to back. **There is no per-record length prefix and no type tag other than the u16 id.**

### 3.3 Per-class payload (in write order)

`CVXCmdBase::Serialize` = `0x4E15B0`; `CVXCmdDefault::Serialize` = `0x4E16B0` (entered via thunk `0x4E1BD0`).

| class | vtbl | size | fields after `playerid` | record bytes |
|---|---|---|---|---|
| `CVXCmdDefault` (0x4E16B0) | `0x7C4420` | 0x18 | `u8 modifiers`, `i32 x`, `i32 y`, `u16 handle` | 2+1+1+4+4+2 = **14** |
| `CVXCmdUI` (0x4E19E0) | `0x7C42E4` | 0x20 | Default + `u16 UIIdx` + `u32 add_check` | **20** |
| `CVXCmdCancelCmd` (0x4D6320) | `0x7C4390` | 0x14 | `u16 target`, `u32 cmdid` | 9 |
| `CVXCmdSetSpeed` (0x4D6430) | `0x7C2498` | 0x10 | `i32 speed` | 7 |
| `CVXCmdSelFilter` | `0x7C432C` | 0x0C | *(base only)* | 3 |
| `CVXCmdSelAdd` (0x4D6630) | `0x7C3EB0` | 0x20 | `u8 replace_selection`, `u8 add_check`, `u16 num_handles`, `u16 h[N]` | 7 + 2N |
| `CVXCmdSelRemove` (0x4D67D0) | `0x7C435C` | 0x1C | `u16 num_handles`, `u16 h[N]` | 5 + 2N |
| `CVXCmdSelShortcut` (0x4D6930) | `0x7C43F0` | 0x10 | `u8 number`, `u32 add` | 8 |
| `CVXCmdSelSetNum` (0x4D6A20) | `0x7C43A8` | 0x10 | `u8 number` | 4 |
| `CVXCmdItemManage` (0x4D6CD0) | `0x7C4378` | 0x20 | `u16 hGiver`, `u16 hItem`, `u16 hTaker`, `u32 param1`, `u32 param2`, `u32 operation` | 19 |
| `CVXCmdToggleFog` | `0x7C4344` | 0x0C | *(base only)* | 3 |
| `CVXCmdMessage` (0x4D6EA0) | `0x7C4314` | 0x28 | `str message` (u32 len + bytes) | 3+4+len |
| `CVXCmdUIMultiple` (0x4D6F50) | `0x7C4290` | 0x24 | UI fields + `u8 count` — **the N sub-commands are NOT serialised** | 21 |
| `CVXChatMessage` (0x4D7290) | `0x7C3E80` | 0x34 | `str message`, `i32 x`, `i32 y`, `u16 playersmask` | 3+4+len+8+2 |
| `CVXDiplomacyChange` (0x4D73C0) | `0x7C43C0` | 0x1C | `u32 player1`, `u32 player2`, `u32 relations`, `u32 allied`+bool | 19 |
| `CVXPlayerWantsToQuit` (0x4D7570) | `0x7C3EC8` | 0x18 | `u32 player`, `u32 player_to_quit`, `u32 resign`, `u32 altf4` | 19 |
| `CVXCmdPlayerSurrender` | `0x7C4408` | 0x0C | *(base only)* | 3 |
| `CVXNetworkSplit` (0x4D7710) | `0x7B7F08` | 0x10 | `u32 forget_mask` | 7 |
| `CVXCmdModalCommand` (0x4D7990) | `0x7C43D8` | 0x10 | `u32 modal_button` | 7 |

Class registration table (`sub_4DB9A0`), with the "network-allowed" flag (`sub_4DC090` 4th arg):

```
CVXCmdUI(1) CVXCmdDefault(1) CVXCmdCancelCmd(1) CVXCmdSetSpeed(0) CVXCmdSelFilter(1)
CVXCmdSelAdd(1) CVXCmdSelRemove(1) CVXCmdSelShortcut(1) CVXCmdSelSetNum(1)
CVXCmdItemManage(1) CVXCmdToggleFog(0) CVXCmdMessage(1) CVXCmdUIMultiple(1)
CVXChatMessage(1) CVXDiplomacyChange(1) CVXPlayerWantsToQuit(1)
CVXCmdPlayerSurrender(1) CVXNetworkSplit(1) CVXCmdModalCommand(1)
```

---

## 4. Payload framing (RUDP DATA body)

Writer: **`sub_406D60`** (`0x406D60`, only caller is `sub_407500` at `0x407AD4`).
It wraps a 20480-byte stack buffer `Src` in a `CVXBuffer{vt=0x7DCA38, data=Src, cap=20478}` and an
archive (ctor `sub_6055A0`), then writes:

```
+0   u32  hash          (net-session +0x58, XOR of dword_A6F1C8..dword_A6F1E8)  archive vt+68
+4   u16  tick          (net-session +0x5C)                                   archive vt+60
+6   u8   flag          (net-session +0x68, "streaming/paused")               archive vt+56
+7   u16  delay         (clamped to 0xFFFF, sub_605940)                        2-byte writer
+9   ...  command records, concatenated, no count, no length                   sub_4E9790
+n-2 u16  checksum      (sub_405EB0 over the buffer)                          0x406EB5
```

(`this` in `sub_406D60` is the network-session object that `Net_AdvanceSimulationTick` receives,
not `CVXGame`; its per-player RX records live at `+0x9C`, stride 0x20.)

`sub_4E9790` (`0x4E9790`) emits **only the local player's outbound queue**:
`idx = (*(CVXGame+0x4BC) - (CVXGame+0x4C0)) / 0x5FC` (the local player index, 1532-byte records at
`CVXGame+0x4C0`, ctor `'eh vector vbase constructor iterator'(game+0x4C0, 0x5FC, 16, …)` in `sub_5082B0`),
then walks `pump + 0xF8 + 12*idx` and calls registry `+52` per element. No count is written.

Reader (`sub_407500`, `0x407680..0x4077EB`):

```c
// 9-byte header
(*(v77->vt+68))(v77, &hdr.u32);     // 0x4076E5
(*(v77->vt+60))(v77, &hdr.u16);     // 0x4076DB
(*(v77->vt+56))(v77, &hdr.u8);      // 0x4076E1
sub_606810(...&delay16);            // 0x4076F8
// command loop
do {
    v75 = 0;
    if ((*(v16 + 52))(dword_8F3704, v77, &v75) != 0)     // 0x40779A
        Log("%10d - BAD COMMAND READ FROM STREAM - tick %d - %d.%d.%d.%d\n", ...);
    else
        sub_4E9560(v75);                                  // 0x4077CF
} while (buffer->vt[+36]() < payloadLen - 2);             // remaining < len-2
```

The trailing checksum is **never verified** — the loop simply stops 2 bytes early.

---

## 5. Producer and consumer call paths

### 5.1 Producer (local order → wire)

```
UI / AI / hotkey
  └─ CCmdRegistry::+24 / command object created
       └─ CVXCmdPump::AddLocalCommand  sub_4E95C0(a1=pump, a2=cmd)     0x4E95C0
            key   = cmd->owner->playerid  (cmd+4 -> +8)
            list  = pump + 0xF8 + 12*pid                                 <- OUTBOUND bank
            insert = sub_444C10(sorted insert) + sub_697A80(count++)
```

21 call sites for `sub_4E95C0` (UI: `0x5B8860`, `0x5B9950`, `0x5BA080`; object AI: `0x67BBF0`,
`0x681E10`, `0x68E210`; …). This is the only writer of the outbound bank.

### 5.2 Tick order — **the command list is sent before the tick is executed**

`sub_407500` (`Net_AdvanceSimulationTick`), verified in disassembly `0x407AA0..0x407B6E`:

| step | address | action |
|---|---|---|
| 1 | `0x4075xx..0x40779D` | drain each peer payload: `registry+52` → `sub_4E9560` (enqueue into the **inbound** bank) |
| 2 | `0x407ACE` | `if (game->isMultiplayer)` |
| 3 | `0x407AD4` | `sub_406D60(this)` — **build** payload (hash/tick/flag/delay + local queue + checksum) |
| 4 | `0x407B3E` | `sub_404CA0(...)` — RUDP queue & send |
| 5 | `0x407B5E` / `0x407B69` | **execute**: `sub_4E9000(pump)` (MP) or `sub_4E9610(pump)` (SP) |
| 6 | `0x407D60` | compare peer hashes vs local, `sub_408270` on mismatch (end of function) |

So tick *T*'s command list is transmitted **before** tick *T* is stepped locally. Any code that
mutates a command object between step 3 and step 5 produces a divergence between "what I sent" and
"what I executed".

### 5.3 Consumer (wire → simulation)

```
sub_4E9560  (0x4E9560)   CVXCmdPump::AddReceivedCommand
    if (cmd->IsKindOf("CVXCmdImmediate")) sub_4E9480(pump, cmd);   // function entry
    list = pump + 0x08 + 12*(cmd->owner->playerid);                // INBOUND bank
    sub_444C10(sorted insert); sub_697A80(count++)

sub_4E9000  (0x4E9000)   CVXCmdPump::Tick  (multiplayer)
    for 16 players:
      while (queue non-empty):
        cmd = pop;  imm = cmd->IsKindOf("CVXCmdImmediate")
        if (registry+56(cmd) != 0) {                              // IsCommandAllowed
            if (!imm) dword_A6F1DC = pid ^ (cmdid<<8) ^ ROL1(dword_A6F1DC);  // 0x4E91CA
        } else if (imm) {
            goto destroy;                                         // dropped, no log
        }
        sub_4E9480(pump, cmd);                                    // execute
    destroy: if (freeFlag) cmd->vt[+8](cmd,1);
    build 9-seed packet, sub_563440(...)                           // sync report

sub_4E9480  (0x4E9480)   CVXCmdPump::ExecuteCommand
    Log("CVXCmdPump::Tick() --- Cmd: %s, player: %d\n", name, pid)
    cmd->vt[+4]();                                                 // virtual Execute
    (*a1)++;                                                       // executed counter
```

`sub_4E9610` (`0x4E9610`) is the same flush without the hash fold and without the sync packet — used in
single-player and to drain leftover queues at the end of a match.

`sub_4E8E90` (`0x4E8E90`) is the third variant: it takes a 252-byte "tick batch" record
(`v3[6] + 252*v3[3]`), **gates on `*(batch+0xF4) == CVXGame+0x44C` (current tick)**, and then runs the
same 16-queue loop. If the gate fails it calls game `vt+72(0)` and `vt+88()` — i.e. it advances the tick
*without* executing anything (silent stall, no log).

### 5.4 Dispatch: no opcode table, no switch

`sub_4E9560` is **not** the dispatcher — it is the enqueue. The real dispatch is
`cmd->vt[+4]()` inside `sub_4E9480`. The command class was already chosen by
`CCmdRegistry::+44` (sorted-map lookup on the u16 id → factory call). There is **no jump table and no
opcode switch** anywhere in the command path; the u16 id is resolved through a `std::map`-style
tree (`sub_4DF360`) whose node key is the class id and whose payload is the factory pointer.

---

## 6. Bad-record handling

Three distinct failure modes, three different behaviours. This is the desync engine.

### A. Unknown command id → log and *continue mid-record* (silent desync)

`0x4E009C`: `return off_80A850;` where `off_80A850 → "Unknown error"`.
`0x40779D`: the caller only tests `!= 0` and logs

```
"%10d - BAD COMMAND READ FROM STREAM - tick %d - %d.%d.%d.%d\n"   (0x4077B8)
```

It logs the *time, tick and IP* — **the error string is discarded**, and the record body was never
consumed. The archive's read cursor is left 2 bytes into the failed record, so every following record
in that payload is parsed from the wrong offset. No resync, no seek, no drop of the payload, no flag set.
The tick then executes whatever was inserted before the failure and continues.

### B. Truncated / corrupt field → C++ exception escapes `sub_407500`

Every archive primitive throws `CVXPersistException` on a short read (`0x606744`, `0x6067D3`,
`0x606840`, `0x6069A0`, …). `sub_407500`'s exception table is
`stru_7F9CB4` (`magic 0x19930520, maxState 1, nTryBlocks 0, pESTypeList = -1`) — **unwind only, no
catch handler**. The exception therefore leaves `Net_AdvanceSimulationTick`; whatever catches it
(the RUDP handler or the top-level filter) is outside this path — *UNVERIFIED* whether the result is a
disconnect or a crash, but it is definitively **not** handled locally.

### C. Corrupt `playerid` byte → NULL dereference

`0x4E15B0`: `if ((char)pid >= 16) owner = 0;`
`0x4E9560`: `*(_DWORD *)(v2[1] + 8)` — `v2[1]` is `cmd+4`, i.e. the owner pointer. `0 → *(0+8)` → AV.

### D. No integrity check on the payload

`sub_405EB0()` writes a 16-bit trailer; `sub_407500` never reads or validates it. Bit-rot, a truncated
RUDP reassembly, or a hostile peer is never detected.

---

## 7. Init, teardown, `[SEEDS]`

| address | role | evidence |
|---|---|---|
| `sub_508100` (0x508100) | subsystem init: `sub_6089A0`, `sub_507F60`, creates `dword_86C708` (0x10, `sub_571B60`), `dword_903AD8` (0x18, `sub_620940`), `dword_86C4D4` (0x44, `sub_51AAF0`), then `sub_4DAEC0("data/commands")` | last call is the registry creation |
| `sub_5081D0` (0x5081D0) | teardown: destroys `dword_86C4D4`, then `dword_8F3704` via `(**vt)(obj,1)` and zeroes it; frees `dword_903AD8`, `dword_86C708`; `sub_5CD1A0`, `dword_903AB4`, `sub_61B560` | `0x508203` |
| `sub_5082B0` (0x5082B0) | **`CVXGame` constructor** (not the stream): 16 × 0x5FC player records at +0x4C0, 16 × 0x5FC at +0xA0C0; two RNGs at +0x494/+0x49C with `16807`/`0x7FFFFFFF`; sets `byte_8F35C9 = 0` (`0x508540`) | `'eh vector vbase constructor iterator'(a1+1216, 0x5FC, 16, …)`; `*(a1+1172) = &off_7DDD74` |
| `sub_50CD70` (0x50CD70) | **match start / reset**: `byte_8F35C9 = 0` (`0x50CE08`), seeds the RNGs from the settings, initialises minimap, "Waiting for other players" | the only other reset of the abort flag |
| `sub_50A610` (0x50A610) | **save-state writer** (not network): writes `[GAMETIME]` then `[SEEDS]` | output string at `0x7C6864` |

```
[SEEDS]
cmdidseed = %08x      ->  *(CVXGame + 0x200)
syncseed  = %08x      ->  (*(*(CVXGame + 0x494) + 16))(CVXGame + 0x494)   // RNG state
```

`[GAMETIME]` = `gamespeed` (`+0x438`), `gametime` (`+0x44C`), `gametimetickstart` (`+0x450`),
`gametimetickend` (`+0x454`), `paused` (`+0x434`).

### Desync / abort flag `byte_8F35C9`

| site | value |
|---|---|
| `0x508540` (`sub_5082B0` ctor) | `0` |
| `0x50CE08` (`sub_50CD70` match start) | `0` |
| `0x40846C` (`sub_408270`) | **`1`** — after writing `logs/…/desync.txt` and showing `"The game instances have become inconsistent."` |
| `0x4081AF` (`sub_407D70` packet handler, after `sub_406F30`) | **`1`** |
| `0x728E6B` (`sub_7281C0` main loop) | read: `cmp byte_8F35C9, bl` → jump to the abort path at `0x72916A` |

`sub_408270` writes:

```
[DESYNC]
Tick=0x%08x
Hash=0x%08x
ComparedTo=0x%08x
```
to `logs/<profile>/desync.txt` (`0x7B8005` = `"%08x\n/desync.txt"`), plus a full state dump via
`(*(CVXGame->vt+144))(game, file)`.

---

## 8. `cmdidseed` vs `syncseed`

**`syncseed` is the one that matters for the hash.**

* `syncseed` = the Park–Miller RNG state (`CVXGame+0x494`, vtable `0x7DDD74`, multiplier 16807,
  modulus `0x7FFFFFFF`). Printed for diagnosis only.
* The **actual per-tick hash** is `dword_A6F1C8 ^ dword_A6F1CC ^ … ^ dword_A6F1E8` (9 words),
  computed at `0x407860..0x40789D` and stored in the network-session object at `+0x58`
  (the `a1` of `sub_407500`); `+0x7C` holds the previous tick's value that is compared against peers.
  Each accumulator is a rolling `x ^ ((2*acc)|(acc>>31))` fold (`sub_5201D0`, `sub_520400`) over
  simulation state, and **every executed command folds into accumulator #5**:

  ```c
  dword_A6F1DC = cmd->owner->playerid ^ (cmd->cmdid << 8) ^ ROL1(dword_A6F1DC);   // 0x4E91CA
  ```

  So two peers that execute a different *set or order* of commands diverge in `A6F1DC` immediately,
  and the 9-word XOR differs on the very next tick.
* `cmdidseed` (`CVXGame+0x200`) is a monotonic **ordinal counter**. It is bumped in `sub_567150`
  (`0x567150`: `v9 = *(CVXGame+512); *(CVXGame+512) = v9+1;` then `action+16 = v9`) for each action
  object created while `*(*(obj+60)+1586) == 1`, and read back in `sub_57D250` to clamp progress.
  It does **not** feed the hash, the command id (`cmd+8`, assigned by `CCmdRegistry::AssignCommandId`
  from a name→id map), or the RNG. *Marked UNVERIFIED: no other reader of `+0x200` was found in the
  functions that reference `dword_8F3730`.*

---

## 9. Ranked failure modes (real match → desync)

| # | Failure | Mechanism (verified) | Why it desyncs | Detectable? |
|---|---|---|---|---|
| **1** | **Unknown command id in a payload** | `0x4E009C` returns `"Unknown error"` *after* consuming the 2-byte id; `0x40779D` only logs `"BAD COMMAND READ FROM STREAM"` and continues | every later record in that payload is decoded at the wrong offset → peers execute different command sets → `A6F1DC` diverges | **No.** No flag, no resync, no payload drop, no counter |
| **2** | **Truncated / oversize record** | archive primitives `_CxxThrowException(&_TI1_AVCVXPersistException__)`; `stru_7F9CB4` has `nTryBlocks = 0` | exception unwinds out of `Net_AdvanceSimulationTick`; the tick is half-applied (commands before the throw already enqueued and later executed) | Depends on the outer handler (UNVERIFIED) |
| **3** | **Corrupt / spoofed `playerid` byte** | `0x4E15B0` maps `pid >= 16` to `owner = NULL`; `0x4E9560` dereferences `cmd+4` | NULL AV kills the client mid-tick (game over for the match, not a silent desync) | Crash only |
| **4** | **Payload corruption is never detected** | 16-bit trailer written (`0x406EB5`) but never checked; read loop stops at `len-2` | RUDP delivers "reliable" data, but a reassembly bug or a modified peer is accepted verbatim | **No** |
| **5** | **Command order instability** | `sub_444C10` sorted insert into per-player queues, keyed by the command's ordering field | if two peers insert "simultaneous" commands in different relative order, execution order differs → `A6F1DC` diverges | Only via the hash, one tick later |
| **6** | **Tick-batch gate miss** (`sub_4E8E90`) | `if (*(batch+0xF4) != CVXGame+0x44C) { game->vt+72(0); game->vt+88(); }` | the tick advances with **zero** commands executed — a whole tick of orders silently dropped | **No log at all** |
| **7** | **`CVXCmdUIMultiple` serialises only `count`** | `0x4D6F50`: base UI fields + `u8 count`; the N sub-commands are rebuilt from local UI state (`0x4D6F20` loops `*(this+32)` times over local objects) | the sender's and receiver's local selection/pump state must match exactly, or N orders differ | Only via the hash |
| **8** | **Send-before-execute window** | `0x407AD4` sends, `0x407B5E` executes | any mutation of a queued command between serialise and execute is invisible to peers | Only via the hash |
| **9** | **Save/replay path ignores parse errors** | `sub_4E89E0` calls `registry+52` without checking the return (both loops, `0x4E8B22`, `0x4E8Cxx`) | a corrupt save silently drops commands; replay diverges from the live match | **No** |
| **10** | **Disallowed commands bypass the hash** | `sub_4E9000` `0x4E91A8`: if `registry+56(cmd)==0` and not immediate, the command is still passed to `sub_4E9480` **without** the `A6F1DC` fold; in `sub_4E8E90` (`0x4E8FB2`) the same case logs `"Skipped command %s"` and still calls Execute | the per-class allow-flag comes from `data/commands/*.xml` (`sub_4DC090` 4th arg, 0 for `CVXCmdSetSpeed` and `CVXCmdToggleFog`). Two installs with different data files, or a mod that adds a class, fold different command sets into `A6F1DC` → guaranteed mismatch on the first occurrence | Only via the hash |

Additional note for modders: `byte_8F35C9` only becomes 1 in `sub_408270` (hash mismatch actually
detected) and `sub_407D70` (fatal packet-layer error). A mis-parsed command stream never reaches the
desync detector *as a parse error* — it reaches it only after the hash already diverged, one or more
ticks later, by which time `desync.txt` cannot say which record was bad.

---

## 10. Open / unverified items

1. Whether the local player's own commands are executed from the outbound bank or after a socket
   loopback into the inbound bank. `sub_4E95C0` writes only `pump+0xF8+12*pid`; `sub_4E9000` reads only
   `pump+0x08+12*pid`. The bridge was not located. *UNVERIFIED.*
2. The exact sorting key used by `sub_444C10` (its first two args are a list sentinel and the new node;
   the comparison function was not decompiled). *UNVERIFIED.*
3. Whether the C++ exception from a truncated record is caught by the RUDP handler `sub_407D70` or by
   the top-level filter. `sub_407D70`'s scope table was not decoded. *UNVERIFIED.*
4. Slot boundaries of vtable `0x7C4254` past `+56` (shared with the following class vtable in `.rdata`).
5. `sub_4DFE00` (`+20`) and `sub_4DC320` (`+24`) argument semantics — signatures only.

---

## Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| `0x4DAEC0` | `CreateCmdRegistry` | sole writer of `dword_8F3704` (`0x4DAF1C`); allocates `0x8C` then calls ctor | calls registry slot `+36` with the literal `"data/commands"` | high |
| `0x4DAFA0` | `CCmdRegistry::CCmdRegistry` | only caller is `0x4DAEC0` right after `new(0x8C)` | installs vbtable `0x7C423C` and vtables `0x7C4254`/`0x7C4248`, exactly the pair `dword_8F3704` dispatches through | high |
| `0x4DB2A0` | `CCmdRegistry::~CCmdRegistry` | restores the same two vtables the ctor installed | frees every container the ctor created (7 `j__free` + `sub_4E4E00/4E4E80/4E4FC0` walks) | high |
| `0x4DB9A0` | `CCmdRegistry::RegisterCommands` | 19 × `sub_4DC090(name, factory, flag)` using the `CVXCmd*`/`CVX*` name strings at `0x809390..0x8093E0` | builds `"<dir>/_templates.xml"` and logs `"FAIL to register CMDs"` / `"Can't parse script description in RegisterCmds."` | high |
| `0x4DC090` | `CCmdRegistry::RegisterCommandClass` | called with (name, factory, allow-flag) from `RegisterCommands` | inserts the id into three maps (`a2[21]`, `a2[15]`, `a2[18]`) keyed by the same value | high |
| `0x4E0030` | `CCmdRegistry::SerializeCommand` | invoked through `dword_8F3704` `+52` by the network reader (`0x407792`) and the save writer (`0x4E8B22`, `0x4E97E5`) | writes `cmd->id` then delegates to `cmd->vt[+20](archive)`; returns `"Unknown error"` (`off_80A850`) when the id is unknown | high |
| `0x4E15B0` | `CVXCmdBase::Serialize` | first call of every `CVXCmd*::Serialize`; field is literally `"playerid"` | converts pid → `CVXGame+1216+1532*pid`, i.e. the per-player record used by every other command path | high |
| `0x4E16B0` | `CVXCmdDefault::Serialize` | vtable `0x7C4420` slot 5 = `0x4E1BD0` → thunk to this function | writes `modifiers`/`x`/`y`/`handle`, matching `CVXCmdDefault`'s Execute which consumes exactly those fields via `sub_4E0FA0` | high |
| `0x4E9560` | `CVXCmdPump::AddReceivedCommand` | single caller `0x4077CF`, immediately after a successful `registry+52` read | indexes `pump + 8 + 12*(cmd->owner->playerid)` and executes `CVXCmdImmediate` inline first | high |
| `0x4E95C0` | `CVXCmdPump::AddLocalCommand` | 21 call sites from UI/AI order code | indexes the `pump + 0xF8 + 12*pid` bank, which is the bank `sub_4E9790` serialises to the wire | high |
| `0x4E9480` | `CVXCmdPump::ExecuteCommand` | log string `"CVXCmdPump::Tick() --- Cmd: %s, player: %d\n"` at `0x4E9480` | tail-calls `cmd->vt[+4]()` and bumps the executed counter | high |
| `0x4E9000` | `CVXCmdPump::TickMultiplayer` | called from `AdvanceTick` `0x407B5E` on the multiplayer branch and from `0x50FE90` | folds `pid ^ (cmdid<<8) ^ ROL1(acc)` into `dword_A6F1DC` and emits the 9-seed sync packet via `sub_563440` | high |
| `0x4E8E90` | `CVXCmdPump::TickBatch` | called from `0x515CFE`; runs the same 16-queue loop as `0x4E9000` | gates on `*(batch+0xF4) == CVXGame+0x44C` (tick number), and does no hash fold | medium |
| `0x4E9610` | `CVXCmdPump::FlushAllQueues` | iterates 16 × 3-dword queues from `pump+0xFC` and destroys every node | selected by `AdvanceTick` when the game reports single-player; performs no hashing | high |
| `0x4E89E0` | `CVXCmdPump::Serialize` | 16-iteration loop over 12-byte groups; writes `u32 "size"` then one `registry+52` per record | both directions implemented (`a1[4]` load/store), called from `sub_4E96F0` for save/replay | high |
| `0x4E9790` | `CVXCmdPump::SerializeLocalPlayerQueue` | only caller is the tick-payload builder `0x406D60` at `0x406EAF` | serialises exactly one queue at `pump+0xF8+12*localPlayerIdx` and writes no count | high |
| `0x406D60` | `Net_BuildTickPayload` | only caller is `AdvanceTick` `0x407AD4`, immediately before `Net_QueuePacket` | writes hash/tick/flag/delay into a 20478-byte `CVXBuffer`, appends the `sub_405EB0` checksum, stores ptr/len at `record+0x10/+0x14` | high |
| `0x4DF360` | `CCmdRegistry::CreateCommand` | reached via registry `+44` right after `SerializeCommand` reads the 16-bit id | sorted-map lookup on that id, calls the factory, then stores the id into `cmd+8` | high |
| `0x4DAF40` | `CCmdRegistry::IsCommandAllowed` | reached via registry `+56` at `0x4E8F6C`, `0x4E90C5`, `0x4E91A8` as the execute/skip gate | map lookup keyed by `cmd+8` returning the per-class byte set by `RegisterCommandClass` | high |
| `0x4DC2B0` | `CCmdRegistry::AssignCommandId` | reached via registry `+48` from `CVXCmdBase::SetArchive` | derives the key from `cmd->vt[0]()` (class-name string) and writes the result to `cmd+8` | high |
| `0x4DF8A0` | `CCmdRegistry::ResolveTarget` | reached via registry `+16` from the `CVXCmdDefault` executor `0x4E10CF` | returns `{found, handle, 0, obj}` after matching target class + position | medium |
| `0x4DF1F0` | `CCmdRegistry::IndexOfClass` | reached via registry `+4`; returns `-1` on miss | linear `sub_41A1E0` string comparison over a `vector<char*>` | high |
| `0x567150` | `CVXAction::CVXAction` | installs `off_7CA3C0`/`off_7CA3B8`, the action-object vtable pair | consumes `CVXGame+0x200` as a monotonic ordinal and stamps it into `this+16` | medium |
