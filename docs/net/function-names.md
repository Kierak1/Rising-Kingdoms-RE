# Network subsystem — applied function names

Applied rename pass over `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe` (4351928 bytes, image base `0x400000`, IDA 9.4,
database `95ecbdbc8274`). Source material: the twelve NET reports in `docs/net/`
(`rudp-writer`, `rudp-reader`, `tick-clock`, `sync-hash`, `command-stream`, `desync-teardown`,
`tuning-config`, `peer-record`, `connection-struct`, `desync-logs`, `determinism`, `match-start`).

**110 functions renamed.** Every one is a genuine function start, had no prior name
(`sub_XXXXXX`, `nullsub_N`, `unknown_libname_N`), and is backed by at least two independent
pieces of evidence in its source report. Functions whose proposal was `low` confidence, rested on
a single evidence line, or whose owner class could not be named honestly were left alone —
see [Skipped](#skipped-and-why). Data and globals were not touched (separate pass).

## Naming convention

| prefix | use |
|---|---|
| `Net_*` | RUDP frame layer: build / parse / send / receive, fragments, NACKs, peer addresses |
| `NetSession_*`, `NetConn_*`, `NetQueue_*`, `NetPeerSlot_*` | objects of the transport/session layer and their lifetime functions |
| `NetLog_*`, `NetConsole_*` | transport file log and the on-screen network console |
| `Net_AdvanceSimulationTick` | the lockstep tick transition (the only tick driver) |
| `LogDesync_*` | desync report writers |
| `GameHashes_*` | the `GameHashes` BSS singleton (`0xA6F1C0`) and its codecs |
| `CVX*` | engine classes: `CVXGame`, `CVXGameScreen`, `CVXGameMultiplayer`, `CVXSlot`, `CRandom`, `CPathFinder`, `CVXUnitClass`, `CVXCmdPump`, `CCmdRegistry`, `CVXCmdBase/Default`, `CVXArchive`, `CVXUIMultiplayerLobby` |
| `App_*` | application / screen-run-loop layer (`App_Run`, `App_RunCurrentScreen`, screen create/close) |
| `UI_*` | user-interface helpers (`UI_MessageBox`) |
| `Locale_*`, `Prof_*` | localisation and profiler support |
| `Lobby_*`, `ConfigIni_*`, `DebugLog_*`, `LogTag_*`, `Script_*` | the remaining small support subsystems |

Class methods use `Class_VerbNoun` (`CVXCmdPump_ExecuteTick`); constructors and destructors use
`_ctor` / `_dtor` (`NetSession_Construct` / `NetSession_Destruct` for the two
function-shaped ones). Comments record the address-anchored one-liner plus the source report.

Function comments are `"<what it does> [<report> <section>]"` and stay under 140 characters.

---

## Transport / RUDP

| address | old name | new name | source report(s) |
|---|---|---|---|
| `0x404CA0` | `sub_404CA0` | `Net_BuildFrame` | rudp-writer §11 |
| `0x404A40` | `sub_404A40` | `Net_ParseFrameHeader` | rudp-writer §11, rudp-reader §11 |
| `0x404980` | `sub_404980` | `Net_SendFrame` | rudp-writer §11 |
| `0x404100` | `sub_404100` | `Net_Packet_Init` | rudp-writer §11 |
| `0x404930` | `sub_404930` | `Net_AllocPacketSlot` | rudp-writer §11 |
| `0x404810` | `sub_404810` | `Net_LogPayloadHexDump` | rudp-writer §11 |
| `0x405260` | `sub_405260` | `Net_RecvDatagram` | rudp-writer §11, rudp-reader §11 |
| `0x407240` | `sub_407240` | `Net_DrainReceiveQueue` | rudp-reader §11 |
| `0x404B90` | `sub_404B90` | `Net_ResolvePeerByAddress` | rudp-reader §11 |
| `0x407370` | `sub_407370` | `Net_HandleDatagram` | rudp-reader §11, tick-clock §11 |
| `0x407D70` | `sub_407D70` | `Net_ProcessEvent` | rudp-reader §11, tick-clock §11 |
| `0x405A90` | `sub_405A90` | `Net_IsTickDataComplete` | rudp-reader §11, tick-clock §11 |
| `0x405EF0` | `sub_405EF0` | `Net_InsertFrameFragment` | rudp-reader §11, peer-record §11 |
| `0x405FC0` | `sub_405FC0` | `Net_AssembleFrame` | rudp-reader §11, peer-record §11 |
| `0x405A50` | `sub_405A50` | `Net_DiscardSlot` | peer-record §11 |
| `0x405EB0` | `sub_405EB0` | `Net_Crc16` | peer-record §11 |
| `0x407130` | `sub_407130` | `Net_NackMissingPeers` | tick-clock §11, rudp-reader §11 |
| `0x406F90` | `sub_406F90` | `Net_SendNackForPeer` | tick-clock §11 |
| `0x406F30` | `sub_406F30` | `Net_SendControlBroadcast` | rudp-reader §11, peer-record §11 |
| `0x4084C0` | `sub_4084C0` | `Net_EvictUnresponsivePeers` | rudp-reader §11, connection-struct §9 |
| `0x4081D0` | `sub_4081D0` | `Net_OnSplitTimeout` | rudp-reader §11, tick-clock §11 |
| `0x408650` | `sub_408650` | `Net_ReportDroppedPlayers` | connection-struct §9 |
| `0x405BA0` | `sub_405BA0` | `Net_BroadcastPauseToggle` | tick-clock §11 |
| `0x406230` | `sub_406230` | `NetSession_Construct` | match-start §11, tuning-config §11, connection-struct §9 |
| `0x406BA0` | `sub_406BA0` | `NetSession_Destruct` | connection-struct §9, desync-logs §11 |
| `0x404150` | `sub_404150` | `NetConn_Construct` | desync-logs §11 |
| `0x404600` | `sub_404600` | `NetConn_OpenPacketLog` | desync-logs §11, tuning-config §11 |
| `0x406D00` | `sub_406D00` | `NetConn_ArmSplitTimer` | connection-struct §9 |
| `0x406D20` | `sub_406D20` | `NetConn_CancelSplitTimer` | connection-struct §9 |
| `0x408200` | `sub_408200` | `NetQueue_PostTimedMessage` | connection-struct §9 |
| `0x406D60` | `sub_406D60` | `Net_BuildTickPayload` | peer-record §11, command-stream §11, tick-clock §11 |
| `0x405B10` | `sub_405B10` | `NetLog_Printf` | desync-logs §11 |
| `0x405B50` | `sub_405B50` | `NetLog_PrintIP` | desync-logs §11 |
| `0x4040C0` | `sub_4040C0` | `NetConsole_Get` | desync-logs §11 |
| `0x404090` | `sub_404090` | `NetConsole_Printf` | desync-teardown §11 |

`NetConsole_Printf` is the repaint variant. `sub_404060` is the no-repaint sibling; no report
proposes a name for it, so it was left as `sub_404060`.

## Lockstep / desync

| address | old name | new name | source report(s) |
|---|---|---|---|
| `0x407500` | `sub_407500` | `Net_AdvanceSimulationTick` | tick-clock §11, rudp-reader §4 |
| `0x408270` | `sub_408270` | `LogDesync_WriteNetworkDesync` | desync-teardown §11, desync-logs §11, sync-hash §11, determinism §11 |

## Hash / determinism

| address | old name | new name | source report(s) |
|---|---|---|---|
| `0x511960` | `sub_511960` | `GameHashes_DumpToStream` | sync-hash §11, desync-logs §11 |
| `0x511870` | `sub_511870` | `GameHashes_Persist` | sync-hash §11 |
| `0x410630` | `sub_410630` | `CPathFinder_QueryHashed` | sync-hash §11 |
| `0x5201D0` | `sub_5201D0` | `CVXSlot_UpdatePositionHashed` | sync-hash §11 |
| `0x520400` | `sub_520400` | `CVXSlot_FinalisePositionHashed` | sync-hash §11 |
| `0x6AE5F0` | `sub_6AE5F0` | `CRandom_Range` | determinism §11, sync-hash §11 |
| `0x6AE5D0` | `sub_6AE5D0` | `CRandom_SetSeed` | determinism §11, sync-hash §11 |
| `0x6AE5B0` | `sub_6AE5B0` | `CRandom_SeedFromTime` | determinism §11, sync-hash §11 |
| `0x601960` | `sub_601960` | `CRandom_GetSeed` | determinism §11 |
| `0x6AE540` | `sub_6AE540` | `CRandom_SetSeedSrand` | determinism §11 |
| `0x6AE560` | `sub_6AE560` | `CRandom_RangeSrand` | determinism §11 |

## Command stream

| address | old name | new name | source report(s) |
|---|---|---|---|
| `0x4DAEC0` | `sub_4DAEC0` | `CreateCmdRegistry` | command-stream §11 |
| `0x4DAFA0` | `sub_4DAFA0` | `CCmdRegistry_ctor` | command-stream §11 |
| `0x4DB2A0` | `sub_4DB2A0` | `CCmdRegistry_dtor` | command-stream §11 |
| `0x4DB9A0` | `sub_4DB9A0` | `CCmdRegistry_RegisterCommands` | command-stream §11 |
| `0x4DC090` | `sub_4DC090` | `CCmdRegistry_RegisterCommandClass` | command-stream §11 |
| `0x4E0030` | `sub_4E0030` | `CCmdRegistry_SerializeCommand` | command-stream §11 |
| `0x4DF360` | `sub_4DF360` | `CCmdRegistry_CreateCommand` | command-stream §11 |
| `0x4DAF40` | `sub_4DAF40` | `CCmdRegistry_IsCommandAllowed` | command-stream §11 |
| `0x4DC2B0` | `sub_4DC2B0` | `CCmdRegistry_AssignCommandId` | command-stream §11 |
| `0x4DF1F0` | `sub_4DF1F0` | `CCmdRegistry_IndexOfClass` | command-stream §11 |
| `0x4E15B0` | `sub_4E15B0` | `CVXCmdBase_Serialize` | command-stream §11 |
| `0x4E16B0` | `sub_4E16B0` | `CVXCmdDefault_Serialize` | command-stream §11 |
| `0x4E9560` | `sub_4E9560` | `CVXCmdPump_AddReceivedCommand` | command-stream §11, sync-hash §11 |
| `0x4E95C0` | `sub_4E95C0` | `CVXCmdPump_AddLocalCommand` | command-stream §11 |
| `0x4E9480` | `sub_4E9480` | `CVXCmdPump_ExecuteCommand` | command-stream §11 |
| `0x4E9000` | `sub_4E9000` | `CVXCmdPump_ExecuteTick` | sync-hash §11, command-stream §11 |
| `0x4E8E90` | `sub_4E8E90` | `CVXCmdPump_ReplayRecordedTick` | sync-hash §11, command-stream §11 |
| `0x4E9610` | `sub_4E9610` | `CVXCmdPump_DispatchQueues` | sync-hash §11, command-stream §11 |
| `0x4E89E0` | `sub_4E89E0` | `CVXCmdPump_Serialize` | command-stream §11 |
| `0x4E9790` | `sub_4E9790` | `CVXCmdPump_SerializeLocalPlayerQueue` | command-stream §11 |
| `0x4E9800` | `sub_4E9800` | `CVXCmdPump_WriteState` | desync-logs §11 |
| `0x6058F0` | `sub_6058F0` | `CVXArchive_WriteU32` | peer-record §11 |
| `0x605990` | `sub_605990` | `CVXArchive_WriteU8` | peer-record §11 |
| `0x605940` | `sub_605940` | `CVXArchive_WriteU16` | peer-record §11 |
| `0x606730` | `sub_606730` | `CVXArchive_ReadU32` | peer-record §11 |
| `0x606880` | `sub_606880` | `CVXArchive_ReadU8` | peer-record §11 |
| `0x606810` | `sub_606810` | `CVXArchive_ReadU16` | peer-record §11 |

## Engine / match start

| address | old name | new name | source report(s) |
|---|---|---|---|
| `0x50A610` | `sub_50A610` | `CVXGame_WriteStateDump` | desync-logs §11, sync-hash §11, tick-clock §11, determinism §11 |
| `0x50A000` | `sub_50A000` | `CVXGame_LoadMapAndResetMatch` | match-start §11, sync-hash §11 |
| `0x50A6F0` | `sub_50A6F0` | `CVXGame_SerializeState` | match-start §11, determinism §11 |
| `0x50CD70` | `sub_50CD70` | `CVXGameScreen_StartMatch` | desync-teardown §11, match-start §11, determinism §11 |
| `0x5082B0` | `sub_5082B0` | `CVXGameScreen_ctor` | desync-teardown §11, match-start §11, determinism §11 |
| `0x5088D0` | `sub_5088D0` | `CVXGame_IsPaused` | tick-clock §11 |
| `0x508870` | `sub_508870` | `CVXGame_SetPaused` | tick-clock §11 |
| `0x50B810` | `sub_50B810` | `CVXGame_CheckMatchOver` | tick-clock §11 |
| `0x515DD0` | `sub_515DD0` | `CVXGameClock_ResyncOnResume` | tick-clock §11 |
| `0x56D3F0` | `sub_56D3F0` | `CVXUnitClass_LoadFromXML` | match-start §11 |
| `0x539240` | `sub_539240` | `CVXGameMultiplayer_ctor` | desync-teardown §11 |
| `0x539380` | `sub_539380` | `CVXGameMultiplayer_StartGame` | desync-teardown §11, determinism §11, match-start §11 |
| `0x5396B0` | `sub_5396B0` | `CVXGameMultiplayer_Update` | desync-teardown §11 |
| `0x539D20` | `sub_539D20` | `CVXGameMultiplayer_Shutdown` | desync-teardown §11 |
| `0x6586E0` | `sub_6586E0` | `Lobby_BuildGameDescriptionFromPlayers` | determinism §11, match-start §11 |
| `0x66A870` | `sub_66A870` | `Lobby_BuildGameDescriptionFromInfo` | determinism §11, match-start §11 |
| `0x659200` | `sub_659200` | `CVXUIMultiplayerLobby_OnStartGame` | match-start §11 |
| `0x626590` | `sub_626590` | `Script_Desync` | desync-logs §11 |
| `0x50F0F0` | `sub_50F0F0` | `CVXGame_DumpAllObjects` | desync-logs §11 |

## UI / app

| address | old name | new name | source report(s) |
|---|---|---|---|
| `0x60C2C0` | `sub_60C2C0` | `Locale_TranslateString` | desync-teardown §11 |
| `0x6CB650` | `sub_6CB650` | `UI_MessageBox` | desync-teardown §11 |
| `0x726EC0` | `sub_726EC0` | `App_CloseCurrentScreen` | desync-teardown §11 |
| `0x726F20` | `sub_726F20` | `App_CreateScreenFromSettings` | desync-teardown §11 |
| `0x7281C0` | `sub_7281C0` | `App_RunCurrentScreen` | desync-teardown §11 |
| `0x729990` | `sub_729990` | `App_Run` | desync-teardown §11 |
| `0x727A70` | `sub_727A70` | `App_CreateMenuFrame` | desync-teardown §11 |
| `0x727B60` | `sub_727B60` | `App_RunFrontEnd` | desync-teardown §11 |
| `0x726DA0` | `sub_726DA0` | `App_ResetView` | desync-teardown §11 |
| `0x64A700` | `sub_64A700` | `Prof_Scope` | desync-teardown §11 |

## Support

| address | old name | new name | source report(s) |
|---|---|---|---|
| `0x729E70` | `sub_729E70` | `LogTag_Append` | desync-logs §11 |
| `0x6AD8A0` | `sub_6AD8A0` | `ConfigIni_Load` | tuning-config §11 |
| `0x6ADFE0` | `sub_6ADFE0` | `ConfigIni_GetInt` | tuning-config §11 |
| `0x6ADF80` | `sub_6ADF80` | `ConfigIni_GetString` | tuning-config §11 |
| `0x6017D0` | `sub_6017D0` | `DebugLog_RingAppend` | desync-logs §11 |
| `0x6017F0` | `sub_6017F0` | `DebugLog_RingDump` | desync-logs §11 |

---

## Conflicts resolved

Where two or more reports proposed different names for the same address, the chosen name is the
one that matched the strongest body evidence; the rejected alternatives stay valid search terms.

| address | chosen | rejected alternative(s) | why |
|---|---|---|---|
| `0x404CA0` | `Net_BuildFrame` | `Net_QueuePacket` (legacy doc name) | builds the header and every optional section; the send is `Net_SendFrame` |
| `0x404A40` | `Net_ParseFrameHeader` | `Net_ParsePacketHeader` | pairs with `Net_BuildFrame` |
| `0x405260` | `Net_RecvDatagram` | `Net_RecvFrame` | it reads a UDP datagram and parses it; it never sees a whole frame |
| `0x407370` | `Net_HandleDatagram` | `Net_OnPacketReceived` | it filters the frame number and *selects* the wire type, not just "receives" |
| `0x405A90` | `Net_IsTickDataComplete` | `Net_IsFrameComplete`, `Net_AllRemoteDataPresent` | the predicate is per-tick, over the active mask |
| `0x407130` | `Net_NackMissingPeers` | `Net_RequestMissingFrame`, `Net_SendNackRound` | states the purpose and the peer set |
| `0x4084C0` | `Net_EvictUnresponsivePeers` | `Net_EvictSilentPeers` | eviction is driven by the timeout, not by silence per se |
| `0x4081D0` | `Net_OnSplitTimeout` | `Net_OnPeerTimeoutTimer`, `Net_TimerCallback_SplitNetwork` | matches the type-5 "split" event it injects |
| `0x405EF0` | `Net_InsertFrameFragment` | `NetPeerSlot_AppendFragment` | names the object being appended (the frame fragment) |
| `0x405FC0` | `Net_AssembleFrame` | `NetPeerSlot_AssemblePayload` | it publishes a whole frame payload |
| `0x405A50` | `Net_DiscardSlot` | `NetPeerSlot_Reset` | the only caller discards an unusable short record |
| `0x406F30` | `Net_SendControlBroadcast` | `Net_SendControlProbe` | the recipient mask is the whole active set |
| `0x406230` | `NetSession_Construct` | `NetConnection_ctor`, `NetTransport_Construct`, `Network_TransportCtor` | one object (`dword_8F35CC`), one name; "session" is what the reports call it when explaining its role |
| `0x406BA0` | `NetSession_Destruct` | `NetConnection_destructor`, `NetTransport_Destruct` | partner of the above |
| `0x406D60` | `Net_BuildTickPayload` | `Net_BuildLocalTickPacket`, `NetConn_SendLocalTickRecord` | the payload is broadcast once, not built per local peer |
| `0x404600` | `NetConn_OpenPacketLog` | `Network_PacketLogCtor` | it is an open, not an object constructor |
| `0x50A610` | `CVXGame_WriteStateDump` | `Game_WriteStateDump`, `CGame_WriteStateHeader`, `Sim_DumpGameTime`, `CVXGame_SaveGameTimeAndSeeds` | it emits `[GAMETIME]`+`[CMDPUMP]`+`[SEEDS]`+`[HASHES]`+ring+objects, i.e. a dump |
| `0x511960` | `GameHashes_DumpToStream` | `Game_WriteHashBlock` | the `GameHashes` singleton is the receiver |
| `0x50A000` | `CVXGame_LoadMapAndResetMatch` | `CGame_ResetMatchState` | the map load is half of what it does |
| `0x50A6F0` | `CVXGame_SerializeState` | `CVXGame_SaveLoadPersist` | standard codec naming |
| `0x50CD70` | `CVXGameScreen_StartMatch` | `CGame_LoadState`, `CVXGame_ApplyGameDescription` | reached from the game vtable `+0x70` at match start, two reports agree |
| `0x5082B0` | `CVXGameScreen_ctor` | `CVXGame_Construct`, `CVXGameScreen_Construct` | base-class ctor, pair with `CVXGameMultiplayer_ctor` |
| `0x5088D0`, `0x508870`, `0x50B810` | `CVXGame_IsPaused`, `CVXGame_SetPaused`, `CVXGame_CheckMatchOver` | `Sim_*` | the receiver is `CVXGame`; `Sim_` is not a project prefix |
| `0x539380` | `CVXGameMultiplayer_StartGame` | `CVXGameMP_StartMatch`, `CVXGameMultiplayer_CreateNetSession` | siblings are `_Update` / `_Shutdown` on the same vtable |
| `0x6586E0`, `0x66A870` | `Lobby_BuildGameDescriptionFromPlayers`, `Lobby_BuildGameDescriptionFromInfo` | `MP_Lobby_BuildLanGameSettings`, `MP_Lobby_BuildJoinedGameSettings` | both produce the same `TVXGameSettings` block; symmetric names |
| `0x4E9000` | `CVXCmdPump_ExecuteTick` | `CVXCmdPump_TickMultiplayer` | describes the operation, not the caller's mode |
| `0x4E9610` | `CVXCmdPump_DispatchQueues` | `CVXCmdPump_FlushAllQueues` | it rebuilds the queues, it does not destroy them |
| `0x4E9560` | `CVXCmdPump_AddReceivedCommand` | `CVXCmdPump_EnqueueCommand` | pairs with `AddLocalCommand` |
| `0x4E8E90` | `CVXCmdPump_ReplayRecordedTick` | `CVXCmdPump_TickBatch` | states the source (a stored tick batch) |
| `0x6AE5B0`, `0x6AE5D0`, `0x6AE5F0`, `0x601960`, `0x6AE540`, `0x6AE560` | `CRandom_*` | `Rand_*` | `CRandom` is the class named by the vtable/RTTI evidence |

## Skipped, and why

| address | proposal | reason |
|---|---|---|
| `0x6AE520` | `CVXRandom_Destructor` | not a function start in the IDB (`loc_6AE520`); medium confidence |
| `0x403F50` | `NetConsole_ctor` | reports disagree on identity: desync-teardown says the 0x40A8 console ctor, determinism says a general `new`-wrapper that owns the `rand()`-backed RNG vtable. Left unnamed until one is proven |
| `0x5AB2E0` | `Unit_ScatterToRandomTile` / `Map_PlaceScatteredObject` | two reports, two different prefixes, owner class unverified. The highest-value remaining rename; needs a class-identity pass first |
| `0x4DF8A0` | `CCmdRegistry_ResolveTarget` | medium; 1243-byte body, argument semantics only partly resolved |
| `0x567150` | `CVXAction_ctor` | medium; class identity from vtable pair only, outside the net layer |
| `0x405A30` | `NetPeerSlot_ctor` | medium; trivial zero-initialiser |
| `0x40A900` | `NetPeerSlot_dtor` | medium; trivial `free`-and-null |
| `0x6AD3C0` | `ConfigIni_Ctor` | medium; trivial container constructor |
| `0x601710` | `DebugLog_RingInit` | trivial capacity/head initialiser, no ambiguity to disambiguate |
| `0x6A7920` | `VXFile_MakeDirectory` | medium; generic file I/O, outside the network subsystem |
| `0x444C10` | `AllocCommandNode12` | medium; generic 12-byte allocator, owner container unknown |

Also deliberately **not** renamed: `sub_404060` (console print without repaint — no proposal in
any report table), and all data/global symbols (`dword_8F35CC` NetSession, `dword_8F3704`
CCmdRegistry, `dword_8F3730` CVXGame, `byte_8F35C9` abort flag, `dword_A6F1C0` GameHashes, …).
Those belong to a separate globals pass.

## Cross-reference notes for future work

* `Net_QueuePacket` in `network_architecture.md` and the older NET notes is `Net_BuildFrame`
  (`0x404CA0`). `Network_ProcessPacket` is `Net_ProcessEvent` (`0x407D70`).
* `sub_406D60` is `Net_BuildTickPayload`; earlier notes also call the same function
  `Net_BuildLocalTickPacket` and `NetConn_SendLocalTickRecord`.
* `Sim_DumpGameTime` / `CGame_WriteStateHeader` / `Game_WriteStateDump` all point at
  `CVXGame_WriteStateDump` (`0x50A610`).
* `CGame_LoadState` / `CVXGame_ApplyGameDescription` point at `CVXGameScreen_StartMatch`
  (`0x50CD70`).
* `byte_8F35C9` (abort/desync flag) and `byte_8F35C8` (write-only split flag) are still unnamed
  globals; the latter has no reader in the binary.
