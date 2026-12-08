# J2 — the host-side LAN join path (who accepts a peer into the lobby)

Binary `RK.exe`, image base `0x400000`. Read-only analysis of
`D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64`; nothing was renamed, patched or saved.

`VERIFIED` = read out of the disassembly/decompiler at the cited address.
`UNVERIFIED` = inferred, or traced through a layer that the decompiler models badly.

---

## 0. Answer in one paragraph

A LAN join is a **UDP request to the host's port 40447** (`dword_80D9D8`), not to the QR2/query
port 40445. The joining client is the LAN lobby screen (`CVXUIMultiplayerLobby`), whose join
action `sub_670CF0` builds the request and hands it to a GameSpy-style connection object; that
object prepends a **16-byte header** (`dword_80DA4C` = 16) and sends it to the address the LAN
browser recorded, port 40447. The host accepts it only if **it has created the LAN game itself**
(`sub_6712E0`, the lobby "Host" button), because that is the only path that installs a callback
object on the 40447 socket. On receipt the host stores the peer's **source address from
`recvfrom`**, allocates a player slot in its session object (`sub_6BAA90`), and replies with a
**16-byte header-only ACK, header type 3**, to that same source address.

Captured client traffic — 25-byte and 16-byte datagrams to 40447 — is exactly this protocol:
**25 = 16-byte header + 9-byte payload** (the player-name block), **16 = header-only**
(type-4 ping, and the host's type-3 ACK). The client is sending the right message to the right
port; the host is simply not reading the socket.

---

## 1. Accept path, host side

```
sub_66FC60   (CVXUIMultiplayerLobby button handler; control ids 4097 = host, 4099 = host w/o GP,
              4098 = join, 4100 = refresh, 4101 = back)          0x66FC60
  └─ sub_6712E0(0,0,1)        "create/host LAN game"                0x6712E0
       └─ sub_6709B0(...)     builds the session + 40447 channel    0x6709B0
            ├─ sub_6CCF20(dword_81ECCC)   wrapper for the 40447 socket   0x6CCF20
            │    └─ sub_6CBBE0(...)       attaches itself as the socket's
            │                             callback and sets mode 0x3B    0x6CBBE0
            └─ sub_6BAA90(...)     the session object (0x54 bytes)    0x6BAA90
                 ├─ +40 = 1  (I am the host)
                 ├─ +41 = 1  (accepting)
                 ├─ +44 = 0  (not closed)
                 ├─ SetCallback(dword_81ECC8, session, id=1)  + SetMode(59)   ; 40445
                 └─ SetCallback(wrapper,      session, id=2)                  ; 40447
```

Receive side, once the callback is installed:

```
recvfrom on dword_81ECCC (40447)
  └─ sub_6CC8B0   recv up to 396 B, validate length + checksum, copy sockaddr -> conn+184..196
       └─ sub_6CBB70(id)     find the connection
            └─ sub_6CCB90    header-type switch
                 ├─ case 1  (CONNECT)  : conn+60 = msg[2] (peer id); re-tag as DATA seq 1
                 │                        -> the peer is now a member of the session
                 │                        -> sends a 16-byte type-3 ACK back to the source
                 └─ case 2  (DATA)     : sequence/ack bookkeeping, payload reassembly
  └─ session notification: wrapper -> (*(*session+4))(session, msg) = sub_6BC2D0   0x6BC2D0
       └─ case 0x0D000001: sub_6BBAD0() finds a free player slot, copies the peer address
          from msg[2] into the 27-byte player record at session+8 (+7 = IP, +11 = port,
          +13 = name length, +15 = name)                                    0x6BBAD0
```

UI refresh when the roster changes: the browse/session callback `sub_670A60` case **12** calls
`sub_66A2B0` (`0x66A2B0`), which calls `Lobby_BuildGameDescriptionFromInfo` (`0x66A870`); that
rebuilds the eight 192-byte player entries of the multiplayer screen object (`sub_666170`,
0x8218 bytes, registered at `dword_8E52D0` from `0x6662E6`) and logs
`"Added player: %d.%d.%d.%d"` (`0x66AB7A`). `Lobby_BuildGameDescriptionFromPlayers` (`0x6586E0`)
is the other direction — it packs the roster at match start (`CVXUIMultiplayerLobby_OnStartGame`
`0x659200`, call at `0x659207`).

Note: `CVXGameMultiplayer` (`0x539240`) is **not** the LAN lobby. It is the in-map multiplayer
screen and pumps the RUDP session (`Net_ProcessEvent`, `Net_DrainReceiveQueue`) — the 40445 path.

---

## 2. Port, and when the host listens

| action | function | port | evidence |
|---|---|---|---|
| browse / server info | `sub_6BCBF0` | **40445** (`hostshort`, 0x80D9D4) | `if (!*(u16*)(a1+0x34)) port = *(u32*)&hostshort` |
| join / connect | `sub_6BCD60` | **40447** (`dword_80D9D8`, 0x80D9D8) | `0x6BCE3C..0x6BCE47`, `0x6BCE91` |
| socket creation | `Net_StartupPortCheck` 0x4057E0 | 40445 → `dword_81ECC8` (0x40587E), 40447 → `dword_81ECCC` (0x4059A3) | |

Both sockets are UDP (`sub_6BE220` with type=1 → `WSASocketA(AF_INET, SOCK_DGRAM, IPPROTO_UDP)`,
verified at `0x6BE340`) and are never rebound; the join port is a **fixed constant, not a retry**.

**When is the host listening?** The 40447 socket exists for the whole process, but it has **no
reader until a session object is attached to it**. That happens in `sub_6CBBE0` (called only from
`sub_6CCF20`) — i.e. from `sub_6712E0` (host) or `sub_6708E0(2)` (join). Consequences:

* Lobby, hosting a LAN game → listening on 40447 (`VERIFIED` by the call chain above).
* Lobby, not hosting → 40447 has no callback: the event loop still returns `FD_READ` for it and
  drops the event, so a joiner sees retries and never gets an answer. This is the state that
  produces the observed "FD_READ repeated, zero `recvfrom`" signature (`UNVERIFIED` at runtime,
  but it is the only path that installs the callback).
* In the map, the session object still exists, so 40447 keeps its reader; the join port is not
  gated on being in the lobby, only on the session having been created.

---

## 3. The message

The join send is `sub_6BCD60` → wrapper vtable slot 5 = `sub_6CC160` (`0x6CC160`) → the queued
sender `sub_6CC390` (`0x6CC390`). All sends in this layer are **16-byte header + payload**:

```
+0   u32  payloadLen          ; also the "length" used by the sender
+4   u32  type                ; 1 = CONNECT (first packet of a connection)
                              ; 2 = DATA, 3 = ACK, 4 = PING, 5 = DISCONNECT
+8   u32  seq                 ; DATA sequence; for CONNECT it is stamped with the tick counter
+12  u32  checksum            ; key ^ (8*(len ^ (16*(type ^ (seq<<6))))) ^ 0x73616C74
+16  ...  payload
```

* `dword_80DA4C` = `0x10` (`0x80DA4C`) is the header size; `sub_6CC5C0` computes
  `total = dword_80DA4C + len` (`0x6CC5C0`) and `sub_6CC390` uses `rec[0] + 16`.
* Type is forced to **1** for the first packet of a fresh connection
  (`sub_6CC5C0`: `if (!conn->established && !conn->child && seq == 1) { type = 1; seq = tick; }`).
* ACK (type 3) uses seed `0x73616DF4`, PING (type 4) uses `0x73616E74`; both are header-only,
  i.e. 16 bytes on the wire (`sub_6CCB90` case 2, `sub_6CC390` idle branch at +545 ms).
* The receive validator `sub_6CC8B0` rejects anything shorter than 16 bytes or with a bad
  checksum, then falls through to `sub_6CCB90`.

**Correlating with the observed traffic.** 25 bytes = 16 + 9 payload; 16 bytes = header-only
(ping or ACK). So the joiner *is* emitting a valid CONNECT frame to the correct port; nothing
about the packet is wrong.

Payload content built by the join (`0x6BCDF1..0x6BCE2A`):

```
pkt[0]      = 9            ; message kind ("join/connect info")
pkt[4..5]   = 0xFFFF       ; wildcard slot
pkt[6..7]   = strlen(name)+1
pkt[8..]    = player name, NUL terminated   (buffer is 16 bytes -> names are truncated)
```

The 9-byte payload in the capture is consistent with a NUL-terminated player name of 8
characters; the exact split between the 4-byte prefix and the name as it reaches the socket is
`UNVERIFIED` because `sub_6CC160` copies the fixed 16-byte block into `conn+144..156` while the
sender takes its length from the queued record.

---

## 4. How the host learns the client address

From the **datagram source**, not from GameSpy, not from the lobby record.
`sub_6CC8B0` passes a stack `sockaddr_in` to `recvfrom` and copies the result into the connection
object at `+184..+196`; every reply is then sent to the address object at `conn+136`
(`sub_6CCB90`, `sub_6CC390`). The client's reply socket is whichever socket sent the CONNECT —
in practice its own 40447 or an ephemeral socket, both of which it is polling.

---

## 5. Gating flags

| flag | object | meaning | set at |
|---|---|---|---|
| `+40` | session `sub_6BAA90` | 1 = host (may allocate slots), 0 = client | `0x6BAA90` (`*(a5+40)=1`) |
| `+41` | session | 1 = accepting connections; 0 refuses a CONNECT | `0x6BAA90` (`*(a5+41)=1`), tested in `sub_6BC2D0` case `0x0D000003` |
| `+42` | session | 0 = normal | `0x6BAA90` |
| `+44` | session | non-zero = closed; `sub_6BC2D0` returns immediately | `0x6BAA90` (`*(a5+44)=0`) |
| `+208` | connection | "established" — suppresses the CONNECT type and the retry pump | `sub_6CC0C0` (`0x6CC0C0`) |
| `+209` | connection | "closing" | `sub_6CC1D0` |
| `a1+4488` | LAN lobby screen | client-side "join in progress" (blocks a second click) | `sub_66FF90` |

There is **no "waiting for players" gate and no in-game gate** on accepting a join: the only
requirements are a live session object (`+44 == 0`) with the host flag set, and an installed
socket callback.

`sub_6BAA90` calls `SetMode(wrapper, 8)` on 40447, which looks like "FD_ACCEPT only". It is a
red herring: the wrapper's `SetMode` (`sub_6CBFA0`, `0x6CBFA0`) ignores its argument and always
programs `WSAEventSelect(sock, event, 59)` (FD_READ|FD_WRITE|FD_ACCEPT|FD_CONNECT|FD_CLOSE).
`VERIFIED`.

---

## 6. Conclusion

* **The host accepts a LAN join on UDP port 40447** (`dword_80D9D8`), from the socket
  `dword_81ECCC` bound in `Net_StartupPortCheck`. 40445 (`dword_81ECC8`) is the QR2 query port
  that feeds the server list *and* the RUDP gameplay transport — it never carries the join.
* It accepts **only while a LAN session created by `sub_6712E0` ("Host") is alive** — that is the
  only thing that installs a reader on 40447. With no session, FD_READ fires and nobody calls
  `recvfrom`, which is the observed failure.
* The message it expects is the **16-byte header + payload** frame with **header type 1
  (CONNECT)**; the payload is the `9 / 0xFFFF / namelen / name` block. A 25-byte datagram to 40447
  is a valid join request — the joiner is not sending the wrong thing.
* It replies with a **16-byte, header-only ACK of type 3**, checksum seed `0x73616DF4`, sent to
  the datagram's source address. If that ACK never comes back, the lobby reports
  *"Cannot join game due to local or remote firewall restrictions…"* (`sub_670CF0`, 0x6710xx).

### Where to look next (runtime check)

1. On the host, read `*(u32*)(dword_81ECCC + 0x14)` — the callback object of the 40447 socket.
   Non-null means the session was created; null means the host never ran `sub_6712E0`.
2. Break on `sub_6CC8B0` (`0x6CC8B0`) and `sub_6BEB80` (`0x6BEB80`): the second shows the
   `WSAEventSelect` mask actually applied to 40447.
3. If the callback is set but `sub_6CC8B0` never runs, the break is in the event-manager dispatch
   `(*(*dword_913C04 + 16))(mgr, index, &msg)` inside `sub_6BDBF0` (`0x6BDBF0`), not in the join
   protocol.
