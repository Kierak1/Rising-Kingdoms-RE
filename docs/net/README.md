# Network stack — subsystem reports

Index of the reverse-engineering output for the `RK.exe` multiplayer stack.
The authoritative overview is [`../network.md`](../network.md). Do not read it (or
any report here) start-to-finish to answer a question: query the graph first and open
only the cited section.

```powershell
graphify query "how does the lockstep tick / hash / join work" --graph D:\Dev\RK\ReverseEngineering\graphify-out\graph.json
# MCP: graphify_query_graph(question=..., project_path="D:\Dev\RK\ReverseEngineering")
```

The graph result gives `src=docs/net/<report>.md loc=Lnn`; open that range. Use this
index only to choose a report when the graph has no answer.

All addresses refer to `RK.exe` at image base `0x400000`, and match the IDA database at
`D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe.i64`. The names used in these reports have been applied to that database —
see [`function-names.md`](function-names.md) for the naming convention and the applied rename table.

| report | covers |
|---|---|
| [`rudp-writer.md`](rudp-writer.md) | `Net_BuildFrame` (0x404CA0) — outbound frame layout, flag bits, fragmentation, the two framing defects |
| [`rudp-reader.md`](rudp-reader.md) | `Net_ProcessEvent` (0x407D70) — event dispatch, the two tick-advance triggers, NACK/retransmit, peer eviction |
| [`peer-record.md`](peer-record.md) | the 9-byte per-tick payload (`hash u32, pts u16, flag u8, delay u16, cmds, crc16`) and the writer/reader match |
| [`tick-clock.md`](tick-clock.md) | the sim clock inside `CVXGame`, the duration ramp, the adaptive IIR filter, the "wrong time" guard, `[TICKCHANGE]` decoder |
| [`sync-hash.md`](sync-hash.md) | `GameHashes` at 0xA6F1C0 — what the nine checksums are, who mutates them, which are dead |
| [`command-stream.md`](command-stream.md) | `CCmdRegistry`, `CVXCmdPump`, the command record layout, and how a bad record cascades |
| [`connection-struct.md`](connection-struct.md) | `NetSession` (0x3F4 bytes) — field map, tick barrier state machine, 3-generation ring, peer mask staleness |
| [`match-start.md`](match-start.md) | lobby → first tick, the authority model, seed propagation, the rematch path |
| [`desync-teardown.md`](desync-teardown.md) | the full chain from hash mismatch to the lobby, and the recommended hook point |
| [`desync-logs.md`](desync-logs.md) | every on-disk artefact, the `desync.txt` path construction, the log line decoder, enable-logging recipe |
| [`determinism.md`](determinism.md) | PRNG inventory, every rand draw site, seeding, FP control word, threading, ranked root causes |
| [`tuning-config.md`](tuning-config.md) | `Config.ini` `[NetWork]`/`[Network]` keys, defaults, and the safe deterministic values |
| [`function-names.md`](function-names.md) | naming convention and the 110 applied IDA renames |
| [`join-handshake.md`](join-handshake.md) | **summary** — the 40447 connect protocol, the host accept path, and the root cause of the failed LAN join |
| [`join-client-path.md`](join-client-path.md) | what the joining client waits for, its retry/timeout numbers, and its source-address validation |
| [`join-host-path.md`](join-host-path.md) | where the host accepts a join, the session/callback setup, and the 16-byte ACK it should send |
| [`gt2-lobby-protocol.md`](gt2-lobby-protocol.md) | the 16-byte header, its checksum mixer, the frame types, and the 25-byte join frame |
| [`socket-read-paths.md`](socket-read-paths.md) | every socket receive call site, who reads 40447, and why FD_READ fires without a read |
| [`two-instance-sockets.md`](two-instance-sockets.md) | every socket the game opens, the 40445/40446/40447 bind map, `Net_BindSocket`'s `+100` loop, the own-IP filter verdict (none), the single-instance guards, and why two copies on one machine collide |
| [`join-host-path.md`](join-host-path.md) | the LAN join: which port accepts it (40447), the 16-byte-header frame the client sends, the host's `sub_6712E0` → `sub_6BAA90` accept path, the player-slot insert, the type-3 ACK reply, and the gating flags |

## Evidence conventions

* `VERIFIED` — confirmed from the disassembly/decompiler at the cited address.
* `UNVERIFIED` — inferred or not fully traced. Grep for this word before relying on a claim.
* Anything marked *high confidence* still means "the code says this", not "captured at runtime".
  Nothing in this stack has been confirmed with a live two-peer capture yet.

## Next step

Capture a real desync before writing any fix code — `network.md` §9 step A.
