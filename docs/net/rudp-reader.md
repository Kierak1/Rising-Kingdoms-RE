# NET-02 — Inbound RUDP event dispatcher (`sub_407D70`)

Reverse-engineering note for Rising Kingdoms `RK.exe` (image base 0x400000).
IDA Pro 9.4, read-only. Every claim below carries the address it was read from.

Scope: `sub_407D70` (0x407D70–0x4081C1, 1106 bytes) and the receive path that feeds it.

---

## 0. Summary of the correction to the old note

| old claim (`docs/network_architecture.md`) | verified result |
|---|---|
| type 0 = reliable DATA | **true**, the only type that carries a game frame |
| type 2 = NACK | **true**, but it is a *retransmit-request served from the local frame cache* |
| type 3 = connection/handshake | **false** — type 3 is a **network-terminate** event (sets the global abort flag `byte_8F35C9`), and it is **unreachable in this build**: the marker bit 0x10 is written to a dead stack copy (0x404DB4, §1.2) |
| type 4 = ACK | **false** — there is **no ACK on the wire at all**. Type 4 is a *locally generated per-update pump* (only caller: 0x53997B in the game update loop) |
| type 5 = desync/network-split | **half true** — type 5 is a **local timeout event** (timer callback `sub_4081D0`), never a wire packet. It is the *peer-eviction* path, not the desync reporter |

Consequences: reliability is purely **negative-acknowledgement** based. Nothing acknowledges a
frame; a receiver that lacks a frame asks for it, and a sender that gets no progress for 30 s
drops the laggard and continues.

---

## 1. Wire format and how a "type" is produced

`sub_407D70` never sees a wire byte. Two layers sit in front of it:

* `sub_405260` @0x405260 — `recvfrom` into a freshly allocated *slot* object, peer lookup, mask
  filter, then `sub_404A40` to parse.
* `sub_404A40` @0x404A40 — the **packet parser** (mirror of the builder `sub_404CA0`).
* `sub_407370` @0x407370 — per-slot validation and **type selection**, then the call into `sub_407D70`.

### 1.1 Packet header (verified in both `sub_404A40` and `sub_404CA0`)

```
off  size  field
 0    1    0x53 'S'            (0x404A52 rejects anything else)
 1    1    flags              (0x404A5A: bits 5..7 must be clear, 0x404A57)
 2    4    frame number       (raw little-endian DWORD, NOT htons'd)
 6    ..   optional header byte(s), in this order:
             bit 0x01 -> 1 byte  "more fragments follow"   -> slot+0x1A8
             bit 0x02 -> 1 byte  NACK   (requested peer)    -> slot+0x1B0 (0x404A79)
             bit 0x04 -> 1 byte  ANSWER (author of frame)   -> slot+0x1B4 (0x404A95)
             bit 0x08 -> 1 byte  fragment index             -> slot+0x1AC (0x404AB2)
   ...      payload                                            -> slot+0x1B8 / len slot+0x1BC
```

`bit 0x10` is not a header byte: `sub_404A40` only latches `byte[slot+0x1C0] = 1` (0x404ACF).
That latched byte is the sole input to the **type-3** dispatch.

Builder side for comparison: `sub_404CA0` sets `byte1 |= 0x01` (0x404DDE), `|= 0x02` (0x404E31),
`|= 0x04` (0x404E7E) — all through `[eax+1]` where `eax = *(DWORD*)param` is the packet.

### 1.2 The control marker (0x10) is never transmitted

`sub_404CA0` writes the 6-byte header into the packet with `memcpy(packet, Src, 6)` at **0x404D8C**,
and only **afterwards** sets the control marker on the *stack copy*:

```
0x404D7E  mov [esp+25Ch+Src],    53h        ; Src[0] = 'S'
0x404D83  mov [esp+25Ch+var_233], 0         ; Src[1] = 0
0x404D88  mov [esp+25Ch+var_232], ecx       ; Src[2..5] = frame
0x404D8C  call memcpy                       ; memcpy(packet, Src, 6)   <-- header already sent
0x404DB4  or  [esp+250h+var_233], 10h       ; Src[1] |= 0x10           <-- stack only, too late
```

Compare the three live flag writes (`or byte ptr [eax+1], 1/2/4` at 0x404DDE / 0x404E31 / 0x404E7E),
which write through the packet pointer. `var_233` is `Src+1`, i.e. `ebp-0x233`, not the heap packet.

**Consequence:** no packet produced by `RK.exe` ever carries bit 0x10, so `slot+0x1C0` is never set
by a peer and **the type-3 arm is dead code** unless a foreign (or older-build) peer sends that bit.
`sub_406F30` (the "control broadcast") is only called from that arm, so it is equally unreachable.
In practice the only writer that raises `byte_8F35C9` is the desync reporter (§9); the two other
writes (0x508540, 0x50CE08) are zero-initialisation from object constructors (`bl == 0`).

### 1.3 Type selection in `sub_407370`

```
seq = *(DWORD*)(slot->data + 2)                      0x4073CB
accept  seq == session+0x78  (120, frame just executed)
     || seq == session+0x54  ( 84, frame being assembled)
     || seq == session+0x54+1                            0x4073CE..0x4073DF
otherwise DROP (0x4074F3) — no log, no state change

if (slot+0x1C0)                        -> type 3, args all 0xFFFFFFFF          0x4073E7
elif (slot+0x1B0 = NACK byte)          -> type 2, arg5 = peer, arg6 = *nack     0x40748D
else                                   -> insert payload, then type 0           0x4074B2
        if (slot+0x1B4 = ANSWER byte) arg5 = *answer, else arg5 = peer index
        sub_405EF0(entry[arg5][seq%3], &slot->0x1A4)                            0x4074D7
        type 0, arg6 = 0xFFFFFFFF                                               0x4074EE
```

So the ANSWER byte is the **author index of a relayed frame**: `sub_407D70` files a relayed
retransmission under the original author, not under the relay peer's IP.

---

## 2. Call signature

```
int sub_407D70(session@ecx, edi_unused, type, argSeq, argPeer, argExtra)   retn 10h
```

| arg | meaning |
|---|---|
| `type` | 0/2/3/4/5 (see table) |
| `argSeq` | frame number |
| `argPeer` | peer index 0..7 (or the ANSWER byte, or `-1`) |
| `argExtra` | type 2: the NACK byte (author index); otherwise `-1` |

Guard at 0x407D76: `if (*(BYTE*)(session+0x3E4)) return 0;` — session+996 is the *session
closed* flag. It is zeroed by the session initialiser `sub_406230` (0x406B0F); the setter is
outside the network block (**UNVERIFIED**).

---

## 3. Complete dispatch table

| type | name | reached from | handler actions | calls | state touched |
|---|---|---|---|---|---|
| **0** | DATA (frame delivered) | `sub_407370` 0x4074EE | log `"%10d - DATA RECVD. - tick %d - %d.%d.%d.%d\n"` with `ntohl(peer[argPeer].ip)`; then **tick trigger A** | `sub_405B10` 0x407DEB, `sub_405A90` 0x407DF8, `sub_407500` 0x407E10 | reads session+0x54, session+0x20, conn+264 |
| **1** | — | never produced | falls through the `if` chain to the common `ret 0` at 0x4081B6 | — | — |
| **2** | NACK (retransmit request) | `sub_407370` 0x4074A4 | stale check; resolve author; log both endpoints; look up the frame cache; **resend cached frame with the original seq** | `sub_405B10` ×4, `sub_405B50` ×2, `sub_404CA0` 0x407FBB | reads session+0x54/0x78/0x4C, cache entry+16/+20 |
| **3** | NETWORK TERMINATE (**dead in this build**, see §1.2) | `sub_407370` 0x4073FB | echo a control packet to every active peer, raise the global abort flag | `sub_406F30` 0x4081AA | writes `byte_8F35C9` 0x4081AF |
| **4** | local frame pump ("ACK" slot) | `sub_5396B0` 0x53997B only | if no frame in flight: bootstrap (frame 0) or test completeness; on gaps send NACK requests and arm the eviction timer; on completeness **tick trigger B** | `sub_407130` 0x40804D, `sub_406D00` 0x408086, `sub_407500` 0x40803E | session+0x64, +0x3A0, +0x39C, +0x20 |
| **5** | SPLIT TIMEOUT | `sub_4081D0` 0x4081F7 (timer callback) | flush net IO; if the deadline expired → **evict unresponsive peers** and re-dispatch type 0; else re-NACK and re-arm the timer | `sub_4061D0` 0x4080A7, `sub_4040C0`/`sub_404060`/`sub_404090`, `sub_4084C0` 0x408189, `sub_407130` 0x408115, `sub_406D20` 0x408129, `sub_406D00` 0x408132 | reads/writes +0x3A0, +0x39C, +0x54 |
| ≥6 | — | none | common `ret 0` | — | — |

Only **0 and 2** ever come off the wire in practice (3 requires the never-sent bit 0x10, §1.2).
**4 and 5 are local events** injected into the same switch so that the lockstep state machine has
one entry point.

`sub_407D70` call sites (complete, from xrefs): 0x4073FB (t3), 0x4074A4 (t2), 0x4074EE (t0),
0x4081F7 (t5, timer), 0x40862E (t0, re-dispatch after eviction), 0x53997B (t4, game update).

---

## 4. The two `sub_407500` call sites — the heartbeat

`sub_407500` = `Net_AdvanceTick` (already named that in `network_architecture.md`). It is the
only place the simulation frame counter advances: `*(session+0x54) = old + 1` (0x407Bxx, the
`*(a1+84) = v73+1` store), and it is also the only place the desync hash is compared (see §9).

Both call sites are guarded by the **same predicate**, evaluated two different ways:

> *"every active peer already has a complete frame payload for `session+0x54`"*

* via `sub_405A90` (0x405A90) for site A — returns 1 when `*(session+80)==0`, or when no active
  peer is found whose cache entry `[peer][seq%3]+20` is NULL (0x405ABC);
* inline for site B — the loop at 0x408010..0x40803B breaks as soon as an active peer with an
  empty entry is found, and falls through to the call only when all 8 iterations pass.

### Site A — 0x407E10 (inside type 0, DATA)

```
0x407DF0  ebx = *(session+0x54)              ; frame being assembled
0x407DF8  sub_405A90(seq=ebx, session)
0x407DFD  if (!al) return 0
0x407E05  if (*(DWORD*)(session+0x20) != 1) return 0     ; frame must be IN FLIGHT
0x407E10  sub_407500(session)
```

**Fires when:** the last missing peer payload for the current frame arrives *while the frame is
in flight* (`session+0x20 == 1`, set by the type-4 pump at 0x408090). It is the "data completed
the frame" path — the tick advances from inside the packet that completed it.

### Site B — 0x40803E (inside type 4, the pump)

```
0x407FD3  if (*(DWORD*)(session+0x20) != 0) return 0      ; NOT in flight
0x407FDE  if (*(DWORD*)(session+0x54) == 0) -> 0x407E0F   ; bootstrap: first frame ever
0x407FF7  *(session+0x64) = clock()
0x408010  for (i = 0; i < 8; i++)
             if active(i) && entry[i][0x54%3]+20 == 0 -> 0x40804D  (start/NACK)
0x40803E  sub_407500(session)
```

**Fires when:** the per-update pump runs with no frame in flight and finds the data already
complete (typical case: the peer payloads for the *next* frame arrived early). The
`session+0x54 == 0` shortcut (0x407FE6 → 0x407E0F, sharing site A's call instruction) is the
**bootstrap**: the very first tick is advanced with no data at all, triggered by the game-start
call at 0x53997B.

### The separating condition

| | site A (0x407E10) | site B (0x40803E) |
|---|---|---|
| event | DATA packet | local pump (type 4) |
| `session+0x20` required | **== 1** (frame in flight) | **== 0** (no frame in flight) |
| completeness predicate | `sub_405A90` | inline loop, same test |
| side effects before the call | none | `session+0x64 = clock()` |
| bootstrap (frame 0) | no | yes (0x407FE6) |

`session+0x20` is therefore the **"waiting for frame data" flag**: the pump sets it when it starts
a frame (0x408090) and `Net_AdvanceTick` clears it on every successful advance (0x407D33, `ebx`
is 0 there). While it is set, further type-4 pumps are ignored (0x407FD8) and only a DATA arrival
(A) or a type-5 timeout (5) can move the state machine.

Note the pump only *starts* a frame when something is missing: the failing loop branch calls
`sub_407130` (0x40804D) which sends NACK requests, sets `session+0x3A0 = session+0x64`
(0x40805F), `session+0x39C = 0` (0x408065), arms the type-5 timer (0x408086) and then sets
`session+0x20 = 1` (0x408090). If nothing is missing it skips all of that and advances instead.

---

## 5. NACK handling (type 2) — retransmit from the frame cache

### 5.1 The cache

Session offset **0x9C (156)**, three frame buckets × eight peers × 32 bytes:

```
entry = session + 0x9C + 32 * (author + 8 * (frame % 3))
```

Entry layout (proven by `sub_407500` 0x407604 / 0x407B1E–0x407B24, `sub_405EF0` 0x405F60–0x405FBD,
`sub_4084C0` 0x408540–0x40855D):

| off | field |
|---|---|
| +0x00 | unused / zero |
| +0x04 | fragment vector begin (records of 424 bytes) |
| +0x08 | fragment vector end |
| +0x0C | fragment vector capacity |
| +0x10 | assembled frame length (incl. 2-byte checksum) |
| +0x14 | assembled frame buffer pointer ← **the retransmit source** |
| +0x18 | per-frame peer status byte (bit 0 used by `sub_405BA0`) |
| +0x1C | last update timestamp (ms) |

The key is the **author** peer, not the destination: every client keeps every peer's frame, so
any client can answer a NACK for anybody's frame (relay mesh).

### 5.2 Handler walk-through

```
0x407E2C  if (argSeq != session+0x54 && argSeq != session+0x78) return 0   ; stale NACK
0x407E3E  if (argExtra == -1) argExtra = *(DWORD*)(session+0x4C)           ; default = own slot
0x407E4C  if ((int)argExtra < 0 || argExtra >= 8) return 0
0x407E5D  if ((int)argPeer  < 0 || argPeer  >= 8) return 0
0x407E72  fromIp   = ntohl(conn->peer[argPeer ].ip)      ; who asked
0x407E94  aboutIp  = ntohl(conn->peer[argExtra].ip)      ; whose frame
0x407EFB  log "%10d - NACK RECVD. - tick %d - FROM a.b.c.d (peer) - REGARDING a.b.c.d (peer)"
0x407F07  bucket = argSeq % 3
0x407F12  entry  = session + 0x9C + 32*(argExtra + 8*bucket)
0x407F18  if (*(DWORD*)(entry+0x14) == 0) return 0        ; nothing cached -> silently drop
0x407F46  log "%10d - DATA SENDRP - tick %d - " + ip + " - REGARDING - " + ip
0x407F89  param[0x14] = *(entry+0x14)   ; payload pointer  = assembled frame
0x407F90  param[0x18] = *(entry+0x10)   ; payload length
0x407F9D  param[0x10] = &authorByte    ; ANSWER header byte = argExtra
0x407FA3  mask = 1 << argPeer           ; unicast to the requester only
0x407FBB  sub_404CA0(conn, mask, argSeq, param)
```

**Retransmit answer:**

* buffer consulted: the *frame cache* bucket `[author][frame%3]`, assembled frame at `entry+0x14`,
  length at `entry+0x10` (§5.1) — not a byte/segment log.
* rebuild: no reassembly. The whole cached frame payload is re-sent verbatim through
  `sub_404CA0`, which prepends a fresh `0x53` header and appends the ANSWER byte = author index.
* **sequence number is preserved**: `sub_404CA0`'s `a3` argument is `argSeq`, the NACK's frame
  number (0x407FB8), not `session+0x54`. A retransmission is byte-identical in payload and
  identical in frame number to the original.
* the resent packet is flagged **0x04 (ANSWER)**, not 0x02, so the receiver files it under the
  original author (§1.3) instead of treating it as another NACK request. This is what prevents a
  NACK / retransmit ping-pong.
* if the requester asks for a frame that is not `session+0x54` or `session+0x78` the request is
  dropped at 0x407E34 — only the current and the just-executed frame are answerable (their
  buckets are still alive; `Net_AdvanceTick` frees the executed bucket at 0x407CA8..0x407CF4).

### 5.3 Who sends NACKs

`sub_407130` (0x407130) = NACK *request* sender. For each active peer `i` whose cache entry
`[i][frame%3]+0x14` is still NULL it builds a header-only packet (param payload len = 0) with the
NACK byte = `i` (0x4071C9: `v11[3] = &peerIndex` → param+0x0C → bit 0x02) and unicasts it to
`1 << i`. When called with `a3 != 0` (retry count ≥ 3, 0x408108) it sends **one broadcast** to the
whole mask instead, so any peer holding the frame can answer — a deliberate "flood the request"
escalation. `sub_406F90` is called immediately before each send and logs `"NACK SEND"` and
throttles the "Waiting for player %s1 (%d2)" message.

---

## 6. "Attempt to split the network"

String `"------ Attempt to split the network ------"` @0x7B8018, referenced at 0x408171.

### 6.1 Trigger

Type 5 only (0x40809E). Produced solely by the timer callback `sub_4081D0` (0x4081D0, registered by
`sub_408200` as timer class 2 with magic 0x1922ADD6). Deadline:

```
0x4080B4  now = clock()
0x4080BD  limit = (session+0x54 <= 5) ? dword_8091C8 : dword_8091CC
          0x8091C8 = 90000 ms  (first five frames: 90 s)
          0x8091CC = 30000 ms  (steady state: 30 s)
0x4080D4  if (now - *(session+0x3A0) < limit)  -> retry branch
```

`session+0x3A0` = time the current frame was started (written at 0x40805F, only by the type-4
pump). So the condition is: **30 s (90 s early game) have elapsed since we began waiting for the
current frame's data and the frame has still not completed.**

### 6.2 What it does

```
0x4080A7  sub_4061D0()                       ; flush pending net IO / callback queue
0x408155  (only if *(BYTE*)(sub_4040C0()+0x40A3)) print "\r\n " + "------ Attempt to split ..."
0x408189  sub_4084C0(session, session+0x54)
```

`sub_4084C0` (0x4084C0) — the actual split:

```
for each active peer i:
    entry = session + 0x9C + 32*(i + 8*(frame%3))
    if (*(DWORD*)(entry+0x14) == 0) {       ; this peer never delivered the frame
        free(*(entry+0x04)); free(*(entry+0x14)); zero the entry   0x4084E9..0x40855D
        conn->mask &= ~(1 << i)             ; <<< PEER REMOVED FROM THE SESSION  0x40857A
        if (player i is a live player in the game object dword_8F3730) droppedMask |= 1 << i
    }
if (droppedMask) post event &off_7B7F08 with [3] = droppedMask   ; "player dropped" notice
sub_407D70(session, 8/*dead edi*/, 0, frame, -1, -1)               ; synthetic DATA re-dispatch
byte_8F35C8 = 1                                                    ; 0x408635
```

**Meaning:** a "split" is **eviction of the laggards**. The session does **not** terminate and
the caller does **not** tear anything down: it deletes the peers that failed to deliver the
current frame, posts a player-dropped UI/network event with their bitmask, and immediately
re-enters the dispatcher with a synthetic type-0 so the tick can advance with the survivors.
If every peer is evicted the mask becomes 0 and `sub_405A90` returns 1, so the game runs on
alone. `byte_8F35C8` is set but has **no reader in the binary** (only write at 0x408635) —
likely vestigial.

The *only* thing resembling a teardown is `byte_8F35C9` (§7.3 type 3), which the split path does
**not** set.

### 6.3 Retry branch (not yet timed out)

```
0x4080D8  delay = (session+0x6C + session+0x70) * dword_809168[retry] / 100   ; 50 %, min 100 ms
0x408115  sub_407130(retry >= 3)      ; NACK requests, broadcast from the 3rd retry
0x408129  sub_406D20()                ; cancel every pending split timer
0x408132  sub_406D00(delay)           ; arm a new split timer (sub_408200)
0x408137  ++session+0x39C             ; retry counter, also indexes dword_809168
```

`dword_809168` = {50,50,100,100,100,100,100,50}, `dword_8091D0` = 100 ms floor.

---

## 7. Ordering, duplicates, stale frames

There is **no global reorder buffer** and **no in-place insert into a sorted stream**. The
mechanism is three independent filters:

1. **Frame-level (stale/future) — `sub_407370` 0x4073CE..0x4073E1.**
   Accept exactly `session+0x78`, `session+0x54`, `session+0x54+1`. Anything else is discarded
   silently (0x4074F3). Older frames are already freed; frames 2+ ahead cannot be pre-buffered.
2. **Frame-level (duplicate) — `sub_405EF0` 0x405EF0.**
   `if (entry+0x14 != 0) return false;` — once the cache entry holds an assembled frame, further
   fragments for it are ignored. A whole duplicate frame is a no-op.
3. **Fragment-level (out-of-order) — `sub_405EF0` 0x405Fxx.**
   Each packet carries a fragment index (header bit 0x08). Fragments are memcpy'd into a
   `424`-byte record slot at `vec + 424*index` (payload 420 bytes + dword length at +420), growing
   the vector through `sub_4088C0`/`sub_408920` when the index is beyond the end. Arrival order is
   irrelevant; a repeated index simply overwrites the same slot with identical bytes.
   `sub_405FC0` (301 bytes after the last fragment) concatenates the records in index order,
   computes a **CRC-16 over `len-2` bytes** (table `dword_820CD0`, MSVC crc32 folded to 16 bits,
   0x406081–0x40609D) and compares it with the last two bytes; on mismatch the whole entry is
   freed and reset (0x4060A0), on success `entry+0x10/+0x14` become the assembled frame.

Additionally `sub_405260` 0x40532B discards any datagram whose source peer is not in
`conn+0x108` *before* parsing, so packets from non-players never reach the dispatcher.

`sub_405EF0`'s two byte indices come from header bits 0x01 (`slot+0x1A8`) and 0x08
(`slot+0x1AC`); the first is only used to grow the vector to at least 2 records, the second is the
fragment index.

---

## 8. Session / peer state read or written by the dispatcher

Session base = `dword_8F35CC` (set at 0x539433 / 0x53944F, used by the timer callback at 0x4081E5).

| offset | type | meaning | evidence |
|---|---|---|---|
| +0x20 (32) | dword | "frame in flight / waiting for data" flag | 0x407E05, 0x407FD8, 0x408090, 0x407D33 |
| +0x4C (76) | dword | local player index (default NACK author) | 0x407E43, init `= -1` in `sub_406230` |
| +0x50 (80) | ptr | connection table (`conn`); 0 → no peers | 0x407D9C, 0x405A95 |
| +0x54 (84) | dword | frame number being assembled / next to send | 0x407DF0, 0x40801B, sub_407500 |
| +0x64 (100) | dword | clock at frame start | 0x407FF7, 0x40805F |
| +0x6C (108) | dword | measured tick duration (ms) | 0x40806F, sub_407500 |
| +0x70 (112) | dword | suggested tick delay (ms) | 0x408070 |
| +0x78 (120) | dword | frame just executed (also the second accepted seq) | 0x407E31, 0x4073CE |
| +0x7C (124) | dword | **local simulation hash** of the executed frame | 0x407D5A, 0x407C8B |
| +0x9C (156) | array | frame cache: 3 × 8 × 32 bytes = 768 B, ends at +0x39C, §5.1 | 0x407604, 0x405ABC, 0x4084C0 |
| +0x39C (924) | dword | split retry counter (indexes `dword_809168`) | read 0x4080DE, inc 0x408137, reset 0x408065 |
| +0x3A0 (928) | dword | clock when the current frame started (eviction deadline base) | 0x4080CE, 0x40805F |
| +0x3E4 (996) | byte | session closed → dispatcher returns immediately | 0x407D76 |

Connection table (`*(session+0x50)`), 32-byte peer records at `conn + 16 + 32*i`:

| offset | type | meaning | evidence |
|---|---|---|---|
| conn+0x108 (264) | byte | **active player bitmask (8 players)** | 0x407FFD, 0x4081A2, 0x40857A |
| conn+8+32*i | — | per-peer record (8 × 32 B); holds as `sockaddr_in` at +8 | 0x404980 (`v9 = conn+8`, step 32) |
| peer[i]+0x0A | u16 | UDP port, **host order** | 0x404BBF (`sub_404B90` reads `conn+0x12`) |
| peer[i]+0x0C | u32 | IPv4 address, **network order** (`ntohl` on use) | 0x404BB7, 0x407DA2 (`conn+32*i+20` = base+12) |
| conn+0x148 (328) | ptr | receive-slot array; `conn+0x14C` = end | 0x40533E, 0x4072AB |

Slot object (`sub_404100`, 0x1EC bytes):

| offset | meaning | evidence |
|---|---|---|
| +0x1A4 | self pointer / "constructed" marker | 0x404A4C, 0x407378 |
| +0x1A8 | "more fragments follow" byte | 0x404A5F, 0x405F70 |
| +0x1AC | fragment index byte | 0x404AB2, 0x405F7x |
| +0x1B0 | NACK byte pointer | 0x404A79, 0x40748D |
| +0x1B4 | ANSWER byte pointer | 0x404A95, 0x407409/0x4074B2 |
| +0x1B8 | payload pointer | 0x404F8A, 0x405Fxx |
| +0x1BC | payload length | 0x404F90, 0x405Fxx |
| +0x1C0 | control/terminate marker → **type 3** | 0x404ACF, 0x4073E7 |
| +0x1C4 | peer mask of this packet | 0x405317 |
| +0x1C8 | total packet length | 0x404A41, 0x4073xx |

---

## 9. Which path can report a desync

**No received packet can report a desync directly.** `sub_408270`
(`LogDesync_WriteNetworkDesync`) has exactly one caller: 0x407D60 inside `sub_407500`.

The sequence (0x407C55..0x407D65):

```
if (frame >= 2) {
    for (i = 0; i < 8; i++) {
        if (!(conn->mask & (1 << i))) continue;
        if (*(session+0x7C) != record[i].hash) {          ; our hash vs the peer's embedded hash
            sub_408270(frame, *(session+0x7C), record[i].hash);
            return 0;                                     ; tick advance ABORTED
        }
    }
}
```

`record[i].hash` is parsed out of the **first four bytes of that peer's frame payload** during the
command replay at the top of `Net_AdvanceTick` (the 7-byte per-peer record read with the stream
vtable at 0x4078xx: `+68`→dword, `+60`→word, `+56`→byte). The local hash is the XOR of the nine
globals `dword_A6F1C8..dword_A6F1E8` (0x4079Cx), stored at `session+0x58` → copied to `+0x7C`.

`sub_408270` writes `logs/desync.txt` (`"[DESYNC]\nTick=0x%08x\nHash=0x%08x\nComparedTo=0x%08x\n"`),
shows `"Desync detected."` / `"The game instances have become inconsistent."`, calls
`sub_6CB650(0)` and sets `byte_8F35C9 = 1` at **0x40846C**.

Type 3 also sets `byte_8F35C9` (0x4081AF) but does **not** call `sub_408270` and writes no desync
log — it is a "the network is over" abort, not a mismatch report. And per §1.2 no `RK.exe` peer can
ever produce the bit that triggers it.

---

## 10. Receive path (ASCII)

```
 UDP socket  (ws2_32, raw, <=255 B datagrams)
      |
      v
 sub_405260 @0x405260          alloc 0x1EC slot, memset 0xA5
   socket vtbl+0x1C -> recvfrom(420, &len, &sockaddr)         0x4052B4
   sub_404B90(conn,&sockaddr)  -> peer index by IP/port        0x4052E5
   if (!(conn->mask & 1<<peer)) free & drop                    0x40532B
   sub_404A40(slot)            parse 0x53 / flags / header     0x405335
   conn->slots[idx] = slot                                    0x40533E
      |
      v  (per network update)
 sub_5396B0 @0x5396B0          game update loop
   sub_407240(session)                                         0x539730
     sub_405140(conn) -> list of non-null slots                0x40727A
     for each slot i:
       if (!slot) skip
       sub_407370(session, slot)                               0x4072DA
         seq filter  {120, 84, 85}                             0x4073CE
         +-----------+------------------------+-----------------+
         | bit 0x10  | NACK byte              | else            |
         v           v                        v                 v
      type 3      type 2                   type 0           drop 0x4074F3
         |           |                        |
         |           |                        +-> sub_405EF0: index-insert fragment
         |           |                            sub_405FC0: concat + CRC16
         |           |
         +-----------+----------------------> sub_407D70  (the dispatcher)
      free slot                                                   0x407335
   ...
   sub_407D70(session, edi, 4, -1, -1, -1)  "pump"             0x53997B   (only on game start
                                                                          and per update)
      |
      v
 +------------------------------------ sub_407D70 ------------------------------------+
 | 0x407D76  if (session+0x3E4) return 0                                              |
 |                                                                                    |
 | type 0 -> log "DATA RECVD"                                                         |
 |           if (sub_405A90() && session+0x20==1)  -> sub_407500   <== TICK TRIGGER A  |
 |                                                                                    |
 | type 2 -> seq in {84,120}? author<8? cache[author][seq%3].buf?                     |
 |           -> sub_404CA0(mask 1<<requester, SAME seq, ANSWER=author, cached frame)  |
 |                                                                                    |
 | type 4 -> session+0x20 != 0 ? return                                               |
 |           session+0x54 == 0 ? -> sub_407500                                        |
 |           all peers have entry+0x14 != 0 -> sub_407500           <== TICK TRIGGER B |
 |           else  -> sub_407130(NACK missing) ; arm timer ; session+0x20 = 1         |
 |                                                                                    |
 | type 5 -> timeout? -> sub_4084C0 evict laggards + player-dropped event             |
 |                         + synthetic type 0 -> back into sub_407D70                |
 |           else     -> re-NACK, re-arm timer, ++session+0x39C                       |
 |                                                                                    |
 | type 3 -> sub_406F30(control packet, whole mask) ; byte_8F35C9 = 1                 |
 +------------------------------------------------------------------------------------+
                                   |
                                   v
                          sub_407500  Net_AdvanceTick
                            replay commands from cache[peer][frame%3]
                            compare session+0x7C vs each peer's embedded hash
                              mismatch -> sub_408270 -> desync.txt + byte_8F35C9
                            session+0x54++ ; send own frame ; free bucket
```

---

## 11. Trimmed pseudocode (address-anchored)

```c
int sub_407D70(session, type, argSeq, argPeer, argExtra)
{
  if (session->closed_3E4) return 0;                                    // 0x407D76

  if (type == 0) {                                                      // 0x407D8D
      log_data_recvd(ntohl(conn->peer[argPeer].ip), clock());           // 0x407DEB
      if (sub_405A90(session->frame_54, session) != 0                // 0x407DF8
          && session->inflight_20 == 1)                             // 0x407E05
          return sub_407500(session);                                   // 0x407E10  A
      return 0;
  }

  if (type == 2) {                                                      // 0x407E1F
      if (argSeq != session->frame_54 && argSeq != session->prev_78)     // 0x407E2C
          return 0;
      if (argExtra == -1) argExtra = session->local_peer_4C;             // 0x407E43
      if ((int)argExtra < 0 || argExtra >= 8 || (int)argPeer < 0 || argPeer >= 8)
          return 0;                                                      // 0x407E4C
      log_nack(ip(argPeer), ip(argExtra));                               // 0x407EFB
      entry = &session->cache_9C[argExtra + 8 * (argSeq % 3)];           // 0x407F12
      if (!entry->frame_14) return 0;                                    // 0x407F18
      log_data_sendrp();                                                 // 0x407F46
      P.ptr_14 = entry->frame_14;  P.len_18 = entry->len_10;             // 0x407F89
      P.answer_10 = &(u8){argExtra};                                     // 0x407F9D
      return sub_404CA0(conn, 1 << argPeer, argSeq, &P);                 // 0x407FBB
  }

  if (type == 4) {                                                       // 0x407FCA
      if (session->inflight_20) return 0;                                // 0x407FD8
      if (session->frame_54 == 0) return sub_407500(session);            // 0x407FE6 -> A
      session->time_64 = clock();                                        // 0x407FF7
      for (i = 0; i < 8; i++)                                            // 0x408010
          if ((conn->mask_108 & 1 << i) && !session->cache_9C[i + 8*(session->frame_54 % 3)].frame_14)
              goto start_frame;
      return sub_407500(session);                                        // 0x40803E  B
   start_frame:
      v = sub_407130(0);                                                 // 0x40804D
      session->t_3A0 = session->time_64;                                 // 0x40805F
      session->retry_39C = 0;                                            // 0x408065
      sub_406D00((session->d_6C + session->s_70) * dword_809168 / 100);  // 0x408086
      session->inflight_20 = 1;                                          // 0x408090
      return v;
  }

  if (type == 5) {                                                       // 0x40809E
      sub_4061D0();                                                      // 0x4080A7
      limit = (session->frame_54 <= 5) ? 90000 : 30000;                  // 0x4080BD
      if (clock() - session->t_3A0 >= limit) {                           // 0x4080D4
          print("------ Attempt to split the network ------");           // 0x408171
          sub_4084C0(session, session->frame_54);                        // 0x408189
          return 0;
      }
      r = sub_407130(session->retry_39C >= 3);                           // 0x408115
      sub_406D20();                                                      // 0x408129
      sub_406D00(delay_for(session->retry_39C));                         // 0x408132
      session->retry_39C++;                                              // 0x408137
      return r;
  }

  if (type == 3) {                                                       // 0x40819A
      sub_406F30(conn->mask_108, session);                               // 0x4081AA
      byte_8F35C9 = 1;                                                   // 0x4081AF
  }
  return 0;                                                              // 0x4081B6
}
```

---

## 12. Uncertainties / UNVERIFIED

* `session+0x3E4` "closed" flag: read at 0x407D76, zeroed by the session initialiser
  (0x406B0F). The writer that sets it to 1 lives outside 0x401000–0x40A000 (**UNVERIFIED**).
* `sub_4061D0` (called at 0x4080A7): iterates `dword_9147A8` (32-byte elements) and calls
  vtable+0x18 on `dword_8F35C0`. Described here as "flush pending net IO"; the exact queue
  semantics are **UNVERIFIED** (it is also called from the session initialiser 0x406A69).
* `sub_4084C0` re-dispatches type 0 as `sub_407D70(session, 8, 0, frame, -1, -1)`: the loop
  counter 8 lands in the *dead* `edi` argument, so `argPeer` is `-1`. The log line at 0x407D9C then
  reads `conn + 32*(DWORD)-1 + 20` = `conn - 12`, a 4-byte out-of-bounds read. Benign (log only)
  but real.
* `byte_8F35C8` (set at 0x408635) has no reader in this binary.

---

## Function rename proposals

Naming style follows `docs/network_architecture.md` (`Net_*`, `Network_*`, `LogDesync_*`).

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| 0x407D70 | `Net_ProcessEvent` | six call sites, each passing a constant event type (0x4073FB, 0x4074A4, 0x4074EE, 0x4081F7, 0x40862E, 0x53997B) | single switch on that type at 0x407D8D / 0x407E1F / 0x407FCA / 0x40809E / 0x40819A, early-out on `session+0x3E4` (0x407D76) | high |
| 0x407370 | `Net_HandleDatagram` | called once per received slot from the receive pump (0x4072DA in `sub_407240`) | parses `slot+0x1A4` data, filters the frame number (0x4073CE) and selects wire types 0/2/3 | high |
| 0x404A40 | `Net_ParsePacketHeader` | rejects `byte0 != 0x53` (0x404A52) and `byte1 & 0xE0` (0x404A5A) | fills the header field pointers slot+0x1A8/0x1AC/0x1B0/0x1B4/0x1B8 from flag bits 0x01/0x08/0x02/0x04 | high |
| 0x405A90 | `Net_IsFrameComplete` | walks all 8 peers testing cache entry `+0x14 != 0` on the current bucket (0x405ABC) | both `Net_AdvanceTick` call sites use it as their gate (0x407DF8, and inline equivalent 0x408010) | high |
| 0x407130 | `Net_RequestMissingFrame` | builds header-only packets with the NACK byte = peer index (param+0x0C, 0x4071C9) and no payload | the helper it calls (`sub_406F90`) logs `"NACK SEND"` and updates per-peer NACK timestamps (session+0x3A4 / +0x3C4) | high |
| 0x4084C0 | `Net_EvictUnresponsivePeers` | clears `conn+0x108` bits for every peer whose cache entry `+0x14` is NULL (0x40857A) | posts event `&off_7B7F08` carrying the dropped-peer mask and re-dispatches type 0 (0x40862E) | high |
| 0x4081D0 | `Net_OnSplitTimeout` | timer callback registered by `sub_408200` and matched by name in the cancel loop (0x407D05) | invokes `sub_407D70` with type 5 (0x4081F7) after validating timer magic 0x1922ADD6 / class 2 | high |
| 0x406F30 | `Net_SendControlBroadcast` (unreachable, see §1.2) | sends a 7-byte zero payload with param+0x1C = 1, i.e. the 0x10 control marker path of `sub_404CA0`, to the whole active mask | called only from the type-3 handler (0x4081AA), whose peer reaction is the network-abort flag | medium |
| 0x405EF0 | `Net_InsertFrameFragment` | memcpy into a 424-byte record (420 payload + dword length at record+0x1A4) at `vec + 424*fragmentIndex` | refuses to run once the entry already holds an assembled frame (`entry+0x14 != 0`) | high |
| 0x405FC0 | `Net_AssembleFrame` | concatenates the 424-byte records and verifies a 16-bit CRC (table `dword_820CD0`) over `len-2` vs the last two bytes | publishes the result as `entry+0x10` length / `entry+0x14` buffer, freeing everything on mismatch | high |
| 0x404B90 | `Net_ResolvePeerByAddress` | matches `sockaddr` IP against `conn+32*i+20` and scores 2000 for a port match vs 1000 for IP only (0x404BCB) | returns 0..7 into the 32-byte peer array or -1, and callers index `conn->mask` with it (0x40530E) | high |
| 0x405260 | `Net_RecvDatagram` | calls socket vtbl+0x1C with a 420-byte buffer and a length output (0x4052xx) | resolves the peer, applies the `conn+0x108` mask filter, parses with `sub_404A40` and stores the slot at `conn+0x148[idx]` | high |
| 0x407240 | `Net_DrainReceiveQueue` | iterates `conn+0x148` slots, calls `sub_407370` per slot, then frees the slot (0x407335) | called once per network update from the game update loop (0x53970A) right before the type-4 pump | high |
