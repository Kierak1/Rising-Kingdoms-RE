# NET-08 — Per-peer sync record vs. tick payload header

**Question.** Is the peer sync record 7 bytes (`{u32 hash; u16 x; u8 flags}`, stride 7, stack
array of 8) or is the packet header 9 bytes (`u32 hash | u16 tick | u8 flag | u16 delay`)?

**Verdict.** Both numbers are real, but they measure different objects.

| object | size | lives on the wire? |
|---|---|---|
| **Packet header written by `sub_406D60`** | **9 bytes** | **yes** — `u32 hash, u16 pts, u8 flag, u16 delay` |
| **Per-peer summary entry in `sub_407500`** | **7 bytes** | no — a stack array of 8 (`u32 hash, u16 pts, u8 flag`) |

The wire carries **one 9-byte header per packet**, and a packet is authored by exactly one
peer (its own tick contribution, broadcast to everyone). The 8 × 7 array is the *receiver's*
condensation of those headers: bytes 0..6 are kept per peer, bytes 7..8 (the delay) are
consumed immediately and fed into the adaptive timing, never stored in the entry. There is
no per-peer 9-byte record anywhere, and no 7-byte record on the wire.

Corollary: **the second u16 is not a tick.** The tick number never appears in the payload at
all — it travels only in the RUDP frame header (`u32` at frame offset +2). The payload's
second u16 is `pts`, the sender's measured step time (ms). See §7.

---

## 1. Writer — `sub_406D60` (0x406D60, 451 B, `__thiscall`)

Called from exactly one site, `0x407AD4`, inside `sub_407500`, *after* `a1+84` has already
been incremented at `0x407A59`. So the packet it builds is the **next** tick's packet.

Decompiled (trimmed; comments are mine, addresses are the call sites):

```c
int __thiscall sub_406D60(int this)                       // 0x406D60
{
  v2 = *(_DWORD *)(this + 84);                            // tick N+1
  v3 = 32 * (*(_DWORD *)(this + 76) + 8 * (v2 % 3));      // local player ring slot
  result = *(_DWORD *)(v3 + this + 176);                  // slot->data, "already built"?
  v5 = v3 + this + 156;                                   // slot base
  if ( result == 0 )
  {
    v6  = *(_DWORD *)(this + 88);                         // local hash
    v7  = *(_BYTE  *)(this + 104) != 0;                   // flag byte
    v18 = *(_WORD  *)(this + 92);                         // pts, truncated to 16 bits
    ...
    v17 = v6;                                             // delay stays 0 unless tick >= 10
    pExceptionObject = 0;
    if ( v2 >= dword_8091AC /*10*/ && (+136 - +132) > (+144 + +148) )
      pExceptionObject = min((+136 - +132) - (+144 + +148), 0xFFFF);
    v13 = operator new(0x20);                             // CVXBuffer vt=0x7DCA38
    v13[5] = Src; v13[6] = 20478; v13[7] = 0;             // data, cap, pos
    sub_6055A0(v21, 1);                                   // CVXArchive writer, vt=0x7D2530
    v21[2] = v14;                                         // sink
    (*(v21[0] + 0x44))(v21, &v17, 0);                     // 0x406E73  u32 hash
    (*(v21[0] + 0x3C))(v21, &v18, 0);                     // 0x406E84  u16 pts
    (*(v21[0] + 0x38))(v21, &v19, 0);                     // 0x406E95  u8  flag
    sub_605940(&pExceptionObject, 0);                     // 0x406EA2  u16 delay  (push 2 @0x60594E)
    sub_4E9790(*(_DWORD *)(this + 40));                   // 0x406EAF  command bytes
    v15 = (*(v14->vt + 0x24))(v14);                       // 0x406EB8  tell()
    sub_605850(v21);
    *(_WORD *)&Src[v15] = sub_405EB0();                   // 0x406ECC / store @0x406ED1  checksum
    v15 += 2;
    v16 = operator new(v15); memcpy(v16, Src, v15);
    *(_DWORD *)(v5 + 20) = v16;                           // 0x406EF4  slot->data
    *(_DWORD *)(v5 + 16) = v15;                           // 0x406EF7  slot->size
  }
  return result;
}
```

Byte-by-byte, from the archive cursor:

| off | size | field | source | proof |
|---|---|---|---|---|
| 0 | 4 | `syncHash` | `a1+88` | `(vt+0x44)` @0x406E73, `sub_6058F0` pushes 4 |
| 4 | 2 | `pts` | `a1+92`, low 16 bits | `(vt+0x3C)` @0x406E84, `sub_605940` pushes 2 |
| 6 | 1 | `flag` | `(a1+104 != 0)` | `(vt+0x38)` @0x406E95, `sub_605990` pushes 1 |
| 7 | 2 | `delay` | saturating counter diff | `sub_605940` @0x406EA2, `push 2` @0x60594E |
| 9 | n | command records | `sub_4E9790` | registry `+52`, no count, no length |
| 9+n | 2 | `checksum` | `sub_405EB0` over `[0 .. 9+n)` | tell() @0x406EB8, store @0x406ED1 |

`sub_605940` is **not** a 4-byte write. Its body is
`(**(this+2)+20)(this[2], buf, 2, &done)` (`0x60594E: push 2`), and it throws unless the
completion count is 2 (`0x60596B: cmp [ebp-4], 2`). The matching reader `sub_606810` does
`push 2` at `0x60682A` and `cmp ...,2` at `0x60684C`.

The checksum covers the **whole payload including the 9-byte header**, not just commands:
`0x406EC6: mov eax, esi` (`esi` = tell()) `0x406EC8: lea edx, [Src]` → `sub_405EB0(len, Src)`.

---

## 2. Reader — the parse block in `sub_407500` (0x4075E0–0x407826)

Stack frame: entry array base = `ebp-0x44` (`&v84`), 8 × 7 = 56 bytes, zeroed at
`0x407590–0x40759E` (dword `[eax-6]`, word `[eax-2]`, byte `[eax]`, `eax += 7`).
The working pointer `v7`/`edi` is **entry+6**, so the three reads use `edi-6`, `edi-2`, `edi`.

```c
  // 0x4075A0: cmp [ebp+78h], ebx   -> skip everything if previous tick == 0
  while ( slotIndex*32 < 0x100 )                          // 8 players
  {
    if ( mask & bit )                                     // 0x4075E4
    {
      slot = a1 + 156 + 32*(player + 8*(tick % 3));       // 0x40760D lea esi,[ecx+ebp+9Ch]
      if ( *(DWORD*)(slot + 0x14) != 0 )                  // 0x407604  slot->data
      {
        if ( *(DWORD*)(slot + 0x10) >= 7 )                // 0x40761E  slot->size
        {
          ip = ntohl(*(DWORD*)(playerArray + 32*player + 20));
          src = new CVXBuffer{ vt=0x7DCA38, data=slot->data, size=slot->size }; // 0x40764F
          sub_6064C0(v77);                                // 0x407691  reader archive vt=0x7D24C8
          (*(v77[0] + 0x44))(v77, edi - 6, 0);            // 0x4076C6  u32  -> entry+0  (hash)
          (*(v77[0] + 0x3C))(v77, edi - 2, 0);            // 0x4076D7  u16  -> entry+4  (pts)
          (*(v77[0] + 0x38))(v77, edi,     0);            // 0x4076E5  u8   -> entry+6  (flag)
          *(BYTE *)(slot + 0x18) = *edi;                  // 0x4076F0  slot->flag = entry+6
          sub_606810(&delay16, 0);                        // 0x4076F8  u16 delay (push 2)
          t = slot->stamp - delay16;                      // 0x407702 / 0x407713  unsigned min
          if ( t < v72 ) v72 = t;
          while ( tell(src) < slot->size - 2 )            // 0x407766 / 0x40776D
          {
            v75 = 0;
            if ( (*(dword_8F3704 + 0x34))(dword_8F3704, v77, &v75) != 0 )  // 0x40779A
              Log("BAD COMMAND READ FROM STREAM ...");
            else
              sub_4E9560(v75);                            // 0x4077CF  enqueue/execute
          }
          ...
        }
        else
          sub_405A50(slot);                               // 0x407624  discard slot
      }
    }
    slotIndex++; entry += 7; mask <<= 1;                  // 0x40782E / 0x407832
  }
```

Note the loop bound is `slot->size - 2`, i.e. the trailing u16 is deliberately skipped here.
It is **not** unverified overall — the RUDP reassembler verifies it (§6).

Desync compare later in the same function:

```c
  if ( oldTick >= 2 )                                     // 0x407C5E / 0x407C65
    for ( p = 0; p < 8; p++ )
      if ( (mask & (1<<p)) && *(int*)(base + 7*p) != *(int*)(a1 + 124) )
      {                                                   // 0x407C8B / 0x407C8E
        sub_408270(oldTick, *(int*)(a1+124), *(int*)(base + 7*p));  // 0x407D53 / 0x407D60
        break;
      }
```

`a1+124` is the local hash of the tick just completed: `qmemcpy(a1+120, a1+84, 0x24)` at
`0x407A40–0x407A45` snapshots `{tick, hash, pts, …}` before `a1+84`, `a1+88` and `a1+92` are
overwritten (`0x407A59`, `0x407A50`, `0x407A5F`). The peer's entry is its hash for the same
tick, so the compare is tick-aligned.

---

## 3. Byte-by-byte match

```
wire packet (one per sender per tick, broadcast to every peer)

off  size  writer site            reader site            reader destination
 0    4    (vt+0x44) 0x406E73     (vt+0x44) 0x4076C6     entry+0  (stack[7*p+0])
 4    2    (vt+0x3C) 0x406E84     (vt+0x3C) 0x4076D7     entry+4  (stack[7*p+4])
 6    1    (vt+0x38) 0x406E95     (vt+0x38) 0x4076E5     entry+6  (stack[7*p+6])
 7    2    sub_605940 0x406EA2    sub_606810 0x4076F8    local `delay16` only
 9    n    sub_4E9790 0x406EAF    vt+0x34 loop 0x40779A   commands
9+n   2    sub_405EB0 0x406ECC    (skipped; checked in sub_405FC0)
```

The writer and reader call the **same three vtable slots in the same order with the same
widths**, which is the strongest possible confirmation of the layout.

The delay's 2 bytes are therefore **per packet**, not per peer record. Structurally they are
part of the packet header (each packet comes from one peer, so in practice one delay per
peer per tick), but they are *not* part of the 7-byte sync entry and are never compared.
They are subtracted from `slot+0x1C` (the arrival timestamp written by `sub_407370`) at
`0x407702–0x407717` to estimate when the peer actually sent, and the minimum over all peers
becomes the next tick's suggested duration.

---

## 4. Vtable slot resolution

Both archives are the same class family, constructed by two different ctors. The writer
object's vtable is installed by `sub_6055A0` (`0x6055A0`), the reader's by `sub_6064C0`
(`0x6064C0`).

### Writer — `off_7D2530` (installed by `sub_6055A0`, store at `0x6055F7`)

| slot | target | width | proof |
|---|---|---|---|
| +0x34 (52) | `sub_605990` | 1 B | body `push 1` @0x60599E |
| +0x38 (56) | `sub_605990` | 1 B | same function |
| +0x3C (60) | `sub_605940` | **2 B** | body `push 2` @0x60594E, `cmp 2` @0x60596B |
| +0x40 (64) | `sub_6058F0` | 4 B | body `push 4` @0x6058FE (write raw) |
| +0x44 (68) | `sub_6058F0` | **4 B** | used for the hash @0x406E73 |
| +0x48/+0x4C | `sub_6058F0` | 4 B | — |

### Reader — `off_7D24C8` (installed by `sub_6064C0`, store at `0x60650E`)

| slot | target | width | proof |
|---|---|---|---|
| +0x34 (52) | `sub_606880` | 1 B | body `push 1` @0x60689A, stores `BYTE` |
| +0x38 (56) | `sub_606880` | **1 B** | used for the flag @0x4076E5 |
| +0x3C (60) | `sub_606810` | **2 B** | body `push 2` @0x60682A, stores `WORD` @0x606874 |
| +0x40 (64) | `sub_6067A0` | 4 B (float) | `push 4` @0x6067BC, `fld`/`fstp` @0x6067FD |
| +0x44 (68) | `sub_606730` | **4 B** | `push 4` @0x60674C, stores dword @0x606795 |
| +0x48/+0x4C | `sub_606730` | 4 B | — |

No byte swapping anywhere in these primitives: `sub_6058F0` copies 4 raw bytes from the
caller's variable, `sub_606730` copies 4 raw bytes back. Hash and pts are therefore
**little-endian on the wire**. (IPv4 addresses inside the player array are stored
network-order and passed through `ntohl` at `0x407639`, `0x407DAB`, `0x407E86`, `0x407EA0` —
a different field, not part of this payload.)

Widths are pinned: `+0x38 = u8`, `+0x3C = u16`, `+0x40 = f32`, `+0x44 = u32`. Nothing in
this header is a varint or a 64-bit value.

---

## 5. Why 9 and 7 both "work"

* `sub_406D60` always runs on the **local** player's slot
  (`32*(a1+76 + 8*(tick%3))`) and `sub_407500` broadcasts the result once with the present
  mask (`sub_404CA0(playerArray, mask, tick, &{ptr,size})` at `0x407B3E`). One payload, many
  recipients, authored by one player.
* On reception, `sub_407370` stores that payload under the **sender's** player index and the
  frame's tick: `slot = a1 + 156 + 32*(peer + 8*(frame%3))` at `0x4074C4–0x4074D7`, then
  `sub_405EF0(slot, fragment)` copies the 420-byte fragment body into `slot+4`.
* Therefore each slot the parser walks holds the packet authored by the player that owns that
  index (for the local index it holds the packet this machine built at the end of the
  previous advance), and the parser extracts the same 7 leading bytes from each.
* The 8 × 7 array is a **transposed gather**: `array[peer] = first 7 bytes of that peer's
  header`. That is why the compare can use a flat stride of 7 and still index by player, and
  why `entry+0` is the hash.
* The delay is not part of the gather because it is timing metadata for that one arrival,
  consumed on the spot into `v72` (`0x407702`).

The 32-byte slot (`a1+156`, 24 of them: 8 players × 3 ring positions):

| slot off | conn off | field |
|---|---|---|
| +0x00 | +156 | unused by this path |
| +0x04 | +160 | fragment array (0x1A8-byte records, length at record+0x1A4) |
| +0x08 | +164 | fragment array end |
| +0x0C | +168 | fragment array capacity |
| +0x10 | +172 | **payload length** — gate at `0x40761E` |
| +0x14 | +176 | **payload pointer** — presence test at `0x407604` |
| +0x18 | +180 | last received flag byte (`0x4076F0`) |
| +0x1C | +184 | arrival timestamp (`sub_407370`) |

So: **Claim B is correct on the wire and correct about the field order; Claim A is correct
about the array, the stride, the widths and the compare, but its "7-byte record" is a
receiver-side projection, not the transmitted record.** Neither claim's arithmetic is wrong;
they describe different layers.

One label correction: Claim B's `u16 tick` at offset 4 is **not a tick**. It is `pts`
(`a1+92`), the sender's measured step duration, and the reader uses it as such (§7).

---

## 6. The `>= 7` gate, short payloads, and the desync consequence

**What the length measures.** `0x40761E: cmp dword ptr [esi+10h], 7` where `esi` is the
32-byte slot at `a1+156`, so it tests `slot+0x10` (= `a1+172`). That field is written in two
places with the same meaning:

* transmit side: `0x406EF7: mov [ebp+10h], esi` — the total length produced by
  `sub_406D60` = 9 + commandBytes + 2;
* receive side: `sub_405FC0` sums the fragment lengths into `slot+0x10` (`0x406010–0x40601E`)
  and publishes the concatenated buffer at `slot+0x14` (`0x406031`), i.e. the whole game
  payload with the 6-byte RUDP frame header excluded.

So the gate measures the **entire payload** (header + commands + checksum) as it was built by
`sub_406D60`, not "remaining bytes" and not a per-peer section. Legitimate data packets are
≥ 11 bytes, so a normal peer always passes.

**What happens if it is shorter.** `0x407624: call sub_405A50` with `ESI` = the slot.
`sub_405A50` frees `slot+4` (fragment array) and `slot+20` (payload), and zeroes
`slot+4/+8/+12/+16/+20`, `slot+24` (byte) and `slot+28` (dword). The 7-byte stack entry for
that peer is left exactly as zero-initialised at `0x407590`.

**Does the zero hash reach the compare?** Yes. The compare loop at `0x407C80–0x407C9D` walks
the *present* bitmask (`*(playerArray+264)`), not the "delivered" mask, and it only skips a
peer whose entry equals `a1+124`. A cleared entry is `0`, so unless the local hash happens to
be `0`, `sub_408270(tick, localHash, 0)` fires and writes:

```
[DESYNC]
Tick=0x%08x
Hash=0x%08x
ComparedTo=0x%08x
```

with `ComparedTo=0`. So a CRC-valid but < 7-byte payload produces a **guaranteed false desync
report keyed to the peer that sent it** — the peer is blamed with hash 0.

The normal malformed-packet route is different and does not reach here: `sub_405FC0`
(`0x4060A9: cmp dx, [eax+ebp-2]`) verifies the trailing u16 against a CRC over `len-2` bytes
and, on mismatch, frees and zeroes the slot (`0x4060C0–0x4060E0`). A cleared slot makes
`sub_405A90` (`0x405A90`, checks `slot+0x14 != 0` for every present peer) return 0, so
`Network_ProcessPacket` refuses to call `sub_407500` at all (`0x407DF8–0x407E10`) and the
tick waits — the "Waiting for player %s1 (%d2)" path in `sub_406F90`. The `< 7` branch is
therefore only reachable by a CRC-valid payload that is genuinely too short (buggy or
hostile sender), and its outcome is the bogus desync above.

---

## 7. `pts` and `delay` are different fields

`a1+92` (`pts`):

* initialised to 1000 in the connection ctor (`0x4062A1`);
* recomputed every advance as `v72 - *(a1+96) + 1` and stored at `0x407A5F`, where `v72`
  started as `a1+96` (tick start, `0x4075A3`) and was min-reduced over peers to
  `slot+0x1C - delay` at `0x407702`; i.e. **elapsed time from tick start to the last required
  arrival** — the measured step duration in milliseconds;
* written to the wire truncated to 16 bits (`0x406DB7: mov ax, [esi+5Ch]`, stored to the
  local at `0x406DC3`, serialised at `0x406E84`);
* printed by the engine's own log as `pts. %d`, next to `sug.` (suggested) and `del.`
  (delay): `0x407AB1`.

The reader stores it verbatim at `entry+4` (`0x4076D7`) and reads it back as a `u16` at
stride 7 from `base+4` (`0x4078E2: lea esi, [esp+var_40]`, `0x4078F1: mov ax, [esi]`), taking
min/max over the present peers (`0x4078F9–0x407906`). Those feed the new duration at
`0x407916–0x407959`, clamped to `[a1+1000/*100*/, a1+1004/*2000*/]`.

**Yes: the "pts" the adaptive timing uses is exactly the second u16 of the header** (bytes
4..5), and it is a per-sender step-time measurement, not a tick counter and not a lead/lag
counter.

`delay` is the *other* u16 (bytes 7..8): the saturating `(+136 - +132) - (+144 + +148)` value
written via `sub_605940`, consumed only as an arrival-time correction. It never enters the
7-byte array.

---

## 8. What a peer sends when it has no commands

* The build is unconditional. In `sub_407500`, after the timing bookkeeping, `sub_406D60` is
  called whenever `*(playerArray+264) != 0` (`0x407ACE–0x407AD4`); the only early-out in
  `sub_406D60` is "this slot already holds a payload".
* `sub_4E9790` appends **zero** bytes when the local command queue is empty.
* So a quiet tick sends the 9-byte header plus the 2-byte checksum: an **11-byte hash
  record** (`hash, pts, flag, delay, crc16`), never "nothing", never a bare 7-byte stub.
* If the present mask is zero, nothing is sent at all (`0x407AD0: jz 0x407B4B`).
* Separately, the type-3 control path (`sub_407D70` → `sub_406F30`, `0x406F30`) emits a
  **7-byte all-zero body** with the control marker set (`a4+28 = 1`). That frame is never
  handed to `sub_405EF0`, so it is never reassembled, never CRC-checked and never parsed as a
  sync record. It is a keepalive/control marker, not an empty sync record.

---

## 9. Corrections to existing notes

| doc | claim | correction |
|---|---|---|
| `command-stream.md` §4 | "The trailing checksum is never verified" | `sub_407500` does not verify it, but `sub_405FC0` does (`0x4060A9`), before the payload is published |
| `command-stream.md` §4 | `+4 u16 tick` | it is `pts` (measured step time), not the tick; the tick is only in the RUDP frame header |
| `command-stream.md` §4 | reader sites `0x4076E5/+68, 0x4076DB/+60, 0x4076E1/+56` | actual: `0x4076C6/+0x44`, `0x4076D7/+0x3C`, `0x4076E5/+0x38` |
| `tick-clock.md` §6 | "`extra` (u32) via `sub_605940`" | `sub_605940` writes **2** bytes (`push 2` @0x60594E, `cmp 2` @0x60596B); the reader's `sub_606810` reads 2 |
| `tick-clock.md` §6 | "CRC over the command bytes only" | CRC covers the whole payload `[0, len-2)`, header included (`0x406EC6`: len = tell(), src = Src) |

---

## 10. Open / unverified items

* The physical meaning of the counters at `a1+132/+136/+144/+148` (source of `delay`) is
  **UNVERIFIED** beyond "monotonic counters; their difference saturates into the u16 delay".
* The flag byte `a1+104` is only known to be "nonzero ⇒ 1" on the wire; the lockstep layer
  reads bit 0 of the *received* value into `slot+0x18` (`0x4076F0`) and uses it for the
  `v69` mask (`0x407A05`). Its game-level meaning (setter `sub_539CA0/CB0/CC0` writes
  `session+1008/+1009`) is **UNVERIFIED**.
* `slot+0x1C` is written in `sub_407370` as a max of an arrival estimate; the exact clock
  domain is **UNVERIFIED**, but its use as `stamp - delay` is unambiguous.
* The CRC polynomial cannot be read statically (table `dword_820CD0` is 0xFFFFFFFF in the
  image and is filled at runtime).

---

## Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---|---|---|---|---|
| 0x406D60 | `Net_BuildTickPayload` | only caller is `Net_AdvanceSimulationTick` at 0x407AD4, immediately before the broadcast | serialises `{hash u32, pts u16, flag u8, delay u16, commands, crc16}` into the local player's ring slot and stores ptr/len at slot+0x14/+0x10 (0x406EF4/0x406EF7) | high |
| 0x405EF0 | `Net_InsertFrameFragment` | memcpy of up to 420 B into `slot+4 + 424*fragmentIndex`, length at record+0x1A4 | refuses to run once `slot+0x14` (assembled payload) is non-zero | high |
| 0x405FC0 | `Net_AssembleFrame` | concatenates the 424-byte records and publishes `slot+0x10` length / `slot+0x14` buffer | verifies a 16-bit CRC over `len-2` against the last two bytes (0x4060A9, table `dword_820CD0`) | high |
| 0x405A50 | `Net_DiscardSlot` | frees `slot+4` and `slot+20`, zeroes length/flag/timestamp | sole caller is the `< 7` branch of `Net_AdvanceSimulationTick` (0x407624) | high |
| 0x406F30 | `Net_SendControlProbe` | builds a 7-byte all-zero body and sets the control marker (`a4+28 = 1`) | called only from the type-3 branch of `Network_ProcessPacket` (0x4081AA) | medium |
| 0x6058F0 | `CVXArchive_WriteU32` | body issues a 4-byte write through the buffer vtable (`push 4`) | installed at writer vtable +0x44/+0x48/+0x4C, used for the hash at 0x406E73 | high |
| 0x605990 | `CVXArchive_WriteU8` | body issues a 1-byte write (`push 1` @0x60599E) | installed at writer vtable +0x38, used for the flag at 0x406E95 | high |
| 0x605940 | `CVXArchive_WriteU16` | body issues a 2-byte write (`push 2` @0x60594E) and enforces count 2 | installed at writer vtable +0x3C, used for `pts` (0x406E84) and `delay` (0x406EA2) | high |
| 0x606730 | `CVXArchive_ReadU32` | body reads 4 bytes (`push 4` @0x60674C) and stores a dword | installed at reader vtable +0x44, used for the hash at 0x4076C6 | high |
| 0x606880 | `CVXArchive_ReadU8` | body reads 1 byte (`push 1` @0x60689A) and stores a byte | installed at reader vtable +0x38, used for the flag at 0x4076E5 | high |
| 0x606810 | `CVXArchive_ReadU16` | body reads 2 bytes (`push 2` @0x60682A) and stores a word | installed at reader vtable +0x3C; also called directly for `delay` at 0x4076F8 | high |
| 0x405EB0 | `Net_Crc16` | appends a 2-byte trailer to the payload (0x406ECC) | identical computation is inlined in `sub_405FC0` (0x406081–0x4060A9) against the same table | high |

Note: `0x406D60` was proposed as `Net_BuildLocalTickPacket` in `tick-clock.md` (Function
rename proposals table). Same function, same evidence; `Net_BuildTickPayload` is used here
because it matches the existing `command-stream.md` proposal and the payload is broadcast,
not built per local peer.
