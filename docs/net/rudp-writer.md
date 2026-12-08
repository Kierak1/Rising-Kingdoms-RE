# NET-01 — RUDP outbound frame writer: `Net_QueuePacket` / `sub_404CA0` (0x404CA0)

Scope: the byte stream produced by `sub_404CA0`. Everything below is derived from the shipped
`RK.exe` (image base 0x400000). Read-only analysis; nothing was renamed or patched.

Related functions touched only for cross-checks: `sub_404A40` (RX frame parser, 0x404A40),
`sub_407370` (RX frame dispatch, 0x407370), `sub_404980` (frame sender, 0x404980).

---

## 0. TL;DR

* `sub_404CA0` is **not** a multi-type packet builder. It emits exactly **one** wire frame
  family: a fixed 6-byte header that starts with the magic byte **0x53**, followed by 0–3
  optional one-byte sections selected by the flag byte at offset 1, followed by a raw payload.
* There is **no sequence number, no acknowledgement number, no ack bitfield and no length
  field** in the frame. The type discriminant is the **flag byte at offset 1** (bits 0x01 /
  0x02 / 0x04 / 0x08), not a type byte.
* All multi-byte fields are **little-endian, host order**. No `htons`/`htonl` is called
  anywhere in the function, and the RX side reads the tick with a plain `mov` at `pkt+2`.
* A payload larger than 413 bytes is split into a chain of frames and every frame is
  registered in a per-peer in-flight slot array keyed by a **local slot index** ("sequence").
  That index is passed to the transport as an argument — it never appears in the frame bytes.
* Two writer defects are verified (section 6): the 0x10 "handshake" flag is written to a
  stack template *after* the template has been copied into the frame, and the fragment-count
  byte at offset 6 is patched with a counter that is never incremented.

---

## 1. Frame skeleton

```
 0      1        2                3   4   5        6 ....
+------+--------+----------------+---+---+---+---- ... ----+
| 0x53 | flags  | tick (u32 LE)  | opt ... | payload ...   |
+------+--------+----------------+---------+---------------+
  1B      1B            4B           0-3B       0..414 B
```

### 1.1 Fixed header (always present, 6 bytes)

| off | size | field | value / meaning | evidence |
|----:|-----:|-------|-----------------|----------|
| 0 | 1 | **magic** | constant `0x53` (`'S'`) | writer `0x404D7E` `mov [Src],53h` → `memcpy(pkt,Src,6)` @ `0x404D8C`; reader `0x404A52` `cmp byte ptr [ecx],53h` / `0x404A55` `jnz` reject |
| 1 | 1 | **flags** | bit field, see §1.2 | writer sets `pkt+1` at `0x404DDE` (|=1), `0x404E31` (|=2), `0x404E7E` (|=4); reader `0x404A57`–`0x404AC9` |
| 2 | 4 | **tick** | u32 little-endian simulation tick (`a3`) | writer `0x404D88` `mov [Src+2],ecx`; reader `0x4073xx` `mov eax,[pkt+2]` (`*(_DWORD *)(*v15 + 2)` in `sub_407370`) |

Header length is accumulated in `pkt+0x1C8` (456) and initialised to 6 at `0x404DA0`
`add dword ptr [esi+1C8h],6`.

### 1.2 Flag byte (offset 1)

The writer ORs bits into `pkt[1]` in this fixed order — the same order the RX parser consumes
the optional sections:

| bit | name | extra bytes | wire value written | writer | reader |
|----:|------|------------:|--------------------|--------|--------|
| 0x01 | CONTROL / fragmented | 1 (at `pkt+6`) | always **0x00** in this build (see §6.2) | `0x404DDE`, byte written by the `memcpy` @ `0x404DEF` and patched at `0x4050B6` | `0x404A5F`–`0x404A77` → stores `pkt+6` into `pkt+0x1A8` |
| 0x02 | NACK | 1 | caller's byte (`a4+12`) | `0x404E31`, value from `0x404E35..0x404E3C` | `0x404A7C`–`0x404A8B` → `pkt+0x1B0` |
| 0x04 | ANSWER | 1 | caller's byte (`a4+16`) | `0x404E7E`, value from `0x404E82..0x404E89` | `0x404A93`–`0x404AA2` → `pkt+0x1B4` |
| 0x08 | CONTINUATION | 1 (fragment index, at `pkt+6`) | 1,2,3,… | `0x40504A` (`53h`), `0x40504F` (`08h`), byte @ `0x405081..0x40508A` | `0x404AAA`–`0x404AB9` → `pkt+0x1AC` |
| 0x10 | HANDSHAKE / urgent | 0 | **never emitted** (dead store, see §6.1) | `0x404DB4` `or [esp+250h+var_233],10h` | `0x404AC9`–`0x404ACF` `test [ecx+1],10h` → sets `pkt+0x1C0 = 1` |

Reader side rejects anything else: `0x404A5A` `test dl,0E0h` / `0x404A5D` `jnz` → only the
low five bits are legal.

### 1.3 Optional sections, in strict order

Physical order in the frame (each present only if its flag bit is set):

```
+6            control (1B, value 0x00)            bit 0x01
+7  or +6     NACK     (1B, player index)          bit 0x02
+8  or +7     ANSWER   (1B, player index)          bit 0x04
+9  or +6     CONTINUATION index (1B)              bit 0x08
...           payload                              always last
```

The write cursor `edi` in `sub_404CA0` walks exactly that order: `0x404DAF` `lea edi,[esi+6]`,
`0x404E06` `inc edi` (control), `0x404E53` `inc edi` (NACK), `0x404EA0` `inc edi` (ANSWER);
continuations start at `0x405072` `lea edi,[esi+6]` then `0x40509E` `inc edi`.

### 1.4 Payload

The payload is an opaque caller-supplied blob; `sub_404CA0` only `memcpy`s it and stores
`data ptr` / `data len` in the packet object. Nothing is added, escaped or byte-swapped.
Before copying it dumps the payload as hex through `sub_404810` (`0x404EE8`), which emits
`{xx xx …}` plus `Original size: %u` (`0x404810`).

### 1.5 Size limit and fragmentation

| item | value | evidence |
|------|-------|----------|
| max frame bytes | **420 (0x1A4)** | `0x404F66` `mov eax,1A4h` / `0x404F6B` `sub eax,esi` |
| fragment decision | `dataLen + headerLen >= 420` → CONTROL header + fragmentation | `0x404DD2`–`0x404DDA` (`cmp eax,1A4h` / `jb`) |
| max payload, single frame | **413** bytes (6+413 = 419) | same check |
| max payload, first fragment | **413** with control, **412** with NACK/ANSWER too | `420 - pkt+0x1C8` |
| max payload, continuation | **413** bytes (7-byte header) | `420 - 7` |

Fragmentation guard in the loop: `0x404F6B`–`0x404F76`
`eax = 420 - pktLen; esi = dataLen - offset; if (esi >= eax) esi = eax;`.

Continuation frames get magic `0x53`, flags `0x08`, the **same tick**, a 1-byte fragment
index (1, 2, 3 …) and the next slice of payload (`0x40503B`–`0x4050A6`).
The first fragment carries the CONTROL byte instead (`0x404DDC`–`0x404E25`).

---

## 2. Frame kinds emitted (by flag combination)

`sub_404CA0` itself has no type switch. The combinations actually produced by its four
callers:

| kind | flags | layout | produced by |
|------|-------|--------|-------------|
| **DATA** (lockstep command blob) | `0x00` | `53 00 <tick> <payload>` | `sub_407500` @ `0x407B3E` |
| **DATA, fragmented** | `0x01` first, `0x08` rest | `53 01 <tick> 00 <payload>` / `53 08 <tick> <idx> <payload>` | same, when `len+6 >= 420` |
| **NACK** | `0x02` | `53 02 <tick> <playerIdx>` (no payload — `a4+24 == 0` → early return at `0x404EC9`) | `sub_407130` @ `0x40721F` |
| **ANSWER / resend** | `0x04` | `53 04 <tick> <playerIdx> <payload>` | `sub_407D70` @ `0x407FBB` |
| **HANDSHAKE** | intended `0x10`, actual `0x00` | `53 00 <tick> 00×7` | `sub_406F30` @ `0x406F7F` |

The NACK / ANSWER player index values are **1-byte player indices 0..7** (`a5 < 8` guard on
the RX side, `0x407E…` in `sub_407D70`).

### 2.1 Relationship to the "packet type" values 0/2/3/4/5

Those values are **not** on the wire. They are the `a3` argument of the receive-side
dispatcher `Network_ProcessPacket` (`0x407D70`), synthesised by the RX frame dispatcher
`sub_407370` from the flag byte:

| `a3` | RX source | meaning |
|-----:|-----------|---------|
| 0 | `0x4074DE` fall-through when no NACK/ANSWER pointer | DATA payload |
| 2 | `0x4074C5` when `pkt+0x1B0` (NACK) != 0 | NACK received |
| 3 | `0x4073F0` when `pkt+0x1C0` (handshake) != 0 | handshake |
| 4 | **not produced by the frame path** — only called from `0x53997B` (UI/session layer) | local ACK event |
| 5 | **not produced by the frame path** — `0x4081D0` matches a GUID `0x1922ADD6` / value 2 | split-network |

So `network_architecture.md`'s "Type 4: ACK" is a local dispatch value, not a frame type; the
frame-level equivalent is the ANSWER byte (flag 0x04) that carries a resend.

---

## 3. Fields that are *absent* from the frame

| asked-for field | present? | where it actually lives |
|-----------------|----------|-------------------------|
| sequence number | **no** | local in-flight slot index returned by `sub_404930`: stored as the send-list key (`0x404FC6`) and passed as the 6th argument of the transport send `vtable+24` (`0x404A09`–`0x404A14` in `sub_404980`) |
| ack number | **no** | — |
| ack bitfield | **no** | the 8-bit *recipient* mask `pkt+0x1C4` is local only (`0x404D02`) |
| payload length | **no** | derived by the receiver from the UDP datagram length (`pkt+0x1C8` on TX, `pkt+0x1C8` from the transport on RX) |
| channel | **no** | — |
| tick | **yes**, u32 at offset 2 | — |
| flags | **yes**, byte at offset 1 | — |

Reliability is **negative-acknowledgement only**: a receiver that is missing a peer's tick
sends a NACK frame; the sender answers with an ANSWER frame carrying the stored payload
(`sub_407D70` type 2 → `0x407FBB`). There is no positive ACK frame.

---

## 4. Endianness

**Little-endian / host order on the wire.** Evidence:

1. The tick is written by a raw `memcpy` of a dword (`0x404D88` `mov [Src+2],ecx` +
   `0x404D8C` `call _memcpy`, length 6) and read back by a raw dword load
   (`sub_407370`: `result = *(_DWORD *)(*v15 + 2)`).
2. No `htons`/`htonl`/`ntohs`/`ntohl` call exists anywhere in `0x404CA0..0x405132`
   (full linear disassembly checked). The `hton*`/`ntoh*` imports are used only in the
   address/port layer (`sub_4012A0`, `sub_4035A0`, `sub_404600`) and in the transport
   metadata read at `0x405260` (`ntohs(*(WORD *)(pkt+470))`), never on frame bytes.
3. Consequence: the frame is **not** endian-portable. tick 100 travels as `64 00 00 00`.

---

## 5. The packet object (`0x1EC` = 492 bytes)

Allocated by `operator new(0x1EC)` (`0x404CD5`, `0x404FF2`, and in `sub_405260`) and
initialised by `sub_404100`. The first `0x1A4` (420) bytes are the wire buffer; the rest is
metadata. The RX parser refills the same offsets, which is why the mapping is trustworthy.

| off | type | meaning | writer site | reader site |
|----:|------|---------|-------------|-------------|
| 0x000 | u8[420] | wire frame buffer | — | — |
| 0x1A4 | pkt* | self pointer | `0x404D98` | `0x404A4C` |
| 0x1A8 | u8* | CONTROL byte | `0x404DF4` | `0x404A71` |
| 0x1AC | u8* | CONTINUATION index byte | `0x405098` | `0x404AB9` |
| 0x1B0 | u8* | NACK byte | `0x404E41` | `0x404A8B` |
| 0x1B4 | u8* | ANSWER byte | `0x404E8E` | `0x404AA2` |
| 0x1B8 | u8* | payload start | `0x404F8A` | `0x404ADF` |
| 0x1BC | u32 | payload length | `0x404F90` | `0x404AE5` |
| 0x1C0 | u8 | handshake marker (RX only) | — | `0x404ACF` |
| 0x1C4 | u8 | player bitmask for this frame (8 bits) | `0x404D02`, `0x40501B` | `0x4049C9` |
| 0x1C8 | u32 | current frame length | `0x404DA0` | `0x404A41` |
| 0x1CC | obj | embedded 32-byte init'd helper (`sub_6BEEA0`) | `0x404100` | — |

**Ordering on the wire:** fragments are not sent as they are built. Each frame is pushed onto
a circular list via `sub_444C10` (`0x404FC6`, node = `{next, prev, seq}`) and the list is
walked head→tail at `0x4050BC`–`0x4050D6`, calling `sub_404980(a1, seq)`. So frames leave in
ascending fragment order, and the loop stops at the first send error (`0x4050D0` `jnz`).

---

## 6. Two writer defects verified in this build

### 6.1 Flag 0x10 is a dead store (handshake never reaches the wire)

```
404D76  push    6
404D78  lea     edx,[esp+254h+Src]      ; src = stack template
404D7C  push    edx
404D7D  push    esi                     ; dst = packet
404D7E  mov     [esp+25Ch+Src],53h      ; template[0] = 0x53
404D83  mov     [esp+25Ch+var_233],0    ; template[1] = 0x00
404D88  mov     [esp+25Ch+var_232],ecx  ; template[2..5] = tick
404D8C  call    _memcpy                 ; <-- frame is already built here
...
404DA7  mov     al,[ebx+1Ch]            ; a4+28 handshake flag
404DAA  add     esp,0Ch
404DAD  test    al,al
404DB2  jz      short loc_404DB9
404DB4  or      [esp+250h+var_233],10h  ; template[1] |= 0x10  -- TOO LATE
```

`var_233` resolves to the same stack byte the `memcpy` read one instruction earlier as
`Src+1` (frame offset 1). The OR happens after the copy and the template is never reused, so
**bit 0x10 can never appear in a transmitted frame**. The RX parser still accepts it
(`0x404AC9`), i.e. the TX/RX sides are asymmetric.

Practical effect: the "handshake" frame built by `sub_406F30` is indistinguishable on the
wire from an ordinary DATA frame with a 7-byte all-zero payload.

### 6.2 The CONTROL byte is always 0x00

The fragment counter used for the control byte is a stack dword at `ebp-0x220`:

* `0x404EF8` `mov [esp+250h+var_220],eax` with `eax = 0` (`0x404EF6` `xor eax,eax`)
* `0x4050B2` `mov cl, byte ptr [esp+250h+var_220]` → `0x4050B6` `mov [eax],cl`

There is no third reference to that slot in the whole function, i.e. the counter is never
incremented. A whole-function scan for `var_220` returns exactly those two instructions.

Secondary oddity: the control section is materialised as a **6-byte** template
(`0x404DEA` `mov [esp+25Ch+var_240],1` then `memcpy(...,6)` at `0x404DEF`) containing
`01 00 00 00 <seq:u16>`, but the write cursor only advances **1** byte (`0x404E06`
`inc edi`) and the RX parser only consumes **1** byte (`0x404A77` `mov eax,7`). Bytes 1..5 of
the template are immediately overwritten by the NACK/ANSWER bytes and the payload, or fall
outside the transmitted length. Net observable layout: one zero byte at offset 6.

---

## 7. Callers of `sub_404CA0`

`idautils.XrefsTo(0x404CA0)` = 4 call sites, all `call` (type 17).

```
frm=406F7F  sub_406F30
frm=40721F  sub_407130
frm=407B3E  sub_407500
frm=407FBB  sub_407D70
```

### 7.1 The 4th argument struct (`a4`, 32 bytes)

| off | type | in/out | meaning |
|----:|------|--------|---------|
| +0 | pkt* | out | first frame built (written at `0x404D9E`) |
| +4 | u8* | out | points at the CONTROL byte so it can be patched (`0x404DFA`); only set when fragmented, callers zero it |
| +8 | – | – | never touched by `sub_404CA0` |
| +12 | u8* | in/out | in: pointer to NACK value byte; out: overwritten with the NACK byte's address **in the frame** (`0x404E47`) |
| +16 | u8* | in/out | in: pointer to ANSWER value byte; out: address in the frame (`0x404E94`) |
| +20 | void* | in | payload pointer |
| +24 | u32 | in | payload length; `0` ⇒ header-only frame, early return at `0x404EC9` |
| +28 | u8 | in | handshake flag → (intended) flag 0x10, see §6.1 |

Note the in/out aliasing on +12/+16: after the call the caller can no longer read its own
value through that field — it now holds a frame address.

### 7.2 Call table

| caller | addr | a1 ctx | a2 mask | a3 tick | a4 contents | flags emitted |
|--------|------|--------|---------|---------|-------------|---------------|
| `sub_406F30` | 0x406F7F | `*(edx+0x50)` | `cl` (caller-supplied, = all present players when called from `0x407D70`) | `*(edx+0x54)` | `+20 = &7-byte zero buffer` (`ebp-0x28`), `+24 = 7`, `+28 = 1`, rest 0 (a4 = `&v8`, i.e. struct base + 8) | intended 0x10, actual 0x00 |
| `sub_407130` | 0x40721F | `*(a1+0x50)` | all present (`v8` = `*(BYTE*)(*(a1+80)+264)`) when `a3!=0`, else `1<<v6` | `*a2` (tick ptr) | `+12 = &v10` (NACK byte = loop player index `v6`), `+24 = 0` | 0x02 |
| `sub_407500` | 0x407B3E | `v35 = *(a1+80)` | `*(BYTE*)(v35+264)` (all present) | `v36 = *(a1+84)` (new tick) | `+20 = *(a1+0xB0+32*(p+8*(tick%3)))`, `+24 = *(a1+0xAC+...)`, rest 0 | 0x00 / 0x01 |
| `sub_407D70` | 0x407FBB | `*(a1+80)` | `1 << a5` (the single peer that NACKed) | `ArgList` (tick from the NACK) | `+16 = &a3` (ANSWER byte = `a6`, the requesting player), `+20 = [rec+20]`, `+24 = [rec+16]`, rest 0 | 0x04 |

Per-tick payload record used by `sub_407500` (and by the NACK-reply in `sub_407D70` at
`a1+156`):

```
struct TickRecord {            // stride 32, indexed by (player + 8*(tick % 3))
    u8  pad[16];               // a1 + 256*(tick%3) + 32*player + 0
    u32 len;                   // +0x10  (record-relative)  -> session +0xAC
    void *data;                // +0x14                     -> session +0xB0
};
```
`sub_407500` loads `len = *(v38+a1+172)`, `ptr = *(v38+a1+176)` with
`v38 = 32*(localPlayer + 8*(tick % 3))` — `0x407B1E`/`0x407B24`. `sub_407130` skips a player
whose `+0xB0` (pointer) is zero (`0x4071xx`, `*(_DWORD *)(...+176) == 0`).

### 7.3 Argument semantics, pinned

* `a1` — network context object: `+0x108` (264) = present-player bitmask (u8),
  `+0x134/0x138/0x13C` (308/312/316) = `std::vector<NetPacket*>` in-flight table,
  `+0x154` (340) = logger object, `+0x12C` (300) = transport object.
* `a2` — requested recipient mask; ANDed with the present mask: `0x404CC4`–`0x404CD3`
  (`and bl,al` with `al = [ebp+108h]`). Mask 0 ⇒ frame built but never sent (`sub_404980`
  returns immediately at `0x4049C9`).
* `a3` — simulation tick, written verbatim at frame offset 2.
* `a4` — the 32-byte descriptor of §7.1. Return value: 0 on success, otherwise the first
  non-zero error from `sub_404980` (`0x4050CE`).

---

## 8. Trimmed pseudocode of `sub_404CA0`

```c
int __stdcall sub_404CA0(int ctx, char reqMask, int tick, FrameDesc *d)
{
    BYTE mask = *(BYTE*)(ctx + 264) & reqMask;          // 0x404CD3
    NetPacket *p = Net_Packet_Init(operator new(0x1EC)); // 0x404CD5..0x404CF6
    p->mask = mask;                                      // p+0x1C4
    int slot = Net_AllocPacketSlot(ctx);                 // 0x404D08
    *(DWORD*)(*(DWORD*)(ctx + 312) + 4*slot) = p;        // in-flight table
    LOG("\nData tagged %u masked: %02x\n", tick, mask);  // 0x404D24..0x404D6C

    /* ---- fixed header ---- */
    BYTE hdr[6] = { 0x53, 0x00, 0,0,0,0 };
    *(DWORD*)(hdr + 2) = tick;                           // LITTLE ENDIAN
    memcpy(p, hdr, 6);                                   // 0x404D8C
    p->self = p;  *d->out = p;  p->len = 6;

    BYTE *w = (BYTE*)p + 6;

    /* ---- intended 0x10, actually dead (see 6.1) ---- */
    if (d->handshake) hdr[1] |= 0x10;                    // 0x404DB4  <-- after the memcpy

    /* ---- CONTROL header when the frame would overflow ---- */
    int need = 6 + (d->nack ? 1:0) + (d->answer ? 1:0);
    if ((unsigned)(d->dataLen + need) >= 420) {          // 0x404DD5
        ((BYTE*)*d->out)[1] |= 0x01;                     // 0x404DDE
        memcpy(w, &(struct { u32 one = 1; u16 seq; }){...}, 6); // 0x404DEF
        p->ctrl = w;  d->ctrlSlot = w;  w += 1;  p->len++;
        LOG("CONTROL HEADER\n");
    }
    /* ---- optional one-byte sections ---- */
    if (d->nack)   { ((BYTE*)*d->out)[1] |= 0x02; *w = *d->nack;   p->nackPtr = w;   d->nack = w;   w++; p->len++; LOG("NACK HEADER\n"); }
    if (d->answer) { ((BYTE*)*d->out)[1] |= 0x04; *w = *d->answer; p->answerPtr = w; d->answer = w; w++; p->len++; LOG("ANSWER HEADER\n"); }

    if (d->dataLen == 0 || d->data == NULL)              // 0x404EC2
        return Net_SendFrame(ctx, slot);                 // 0x40510C

    /* ---- payload, fragmented ---- */
    HEXDUMP(ctx, d->data, d->dataLen);                   // sub_404810
    list head L;  int off = 0, idx = 0, count = 0;       // count never increments
    while (1) {
        LOG("DATA PACKET %u\n", idx);
        size_t n = min(d->dataLen - off, 420 - p->len);
        memcpy(w, d->data + off, n);
        p->dataPtr = w; p->dataLen = n; p->len += n;
        off += n;
        list_push_back(L, slot);                         // key = slot index, sorted by insertion
        if (off >= d->dataLen) break;

        p = Net_Packet_Init(new(0x1EC));
        p->mask = mask;
        slot = Net_AllocPacketSlot(ctx);
        *(DWORD*)(*(DWORD*)(ctx + 312) + 4*slot) = p;
        BYTE h2[6] = { 0x53, 0x08, 0,0,0,0 };            // continuation
        *(DWORD*)(h2 + 2) = tick;
        memcpy(p, h2, 6);
        idx += 1;
        *(BYTE*)(p + 6) = idx;                           // fragment index
        p->ctrl = (BYTE*)p + 6;                          // NOTE: same slot as ctrl ptr
        w = (BYTE*)p + 7;  p->len = 7;
    }
    if (d->ctrlSlot) *d->ctrlSlot = count;               // always 0x00   (0x4050B6)

    for (node = L.head; node != L)                       // in insertion order
        if (int e = Net_SendFrame(ctx, node->seq)) return e;
    return 0;
}
```

### 8.1 Annotated assembly of the header construction

```asm
404D6F  mov     ecx,[esp+250h+arg_8]   ; tick
404D76  push    6
404D78  lea     edx,[esp+254h+Src]
404D7C  push    edx
404D7D  push    esi                    ; dst = new packet
404D7E  mov     [esp+25Ch+Src],53h     ; 'S'
404D83  mov     [esp+25Ch+var_233],0   ; flags = 0
404D88  mov     [esp+25Ch+var_232],ecx ; tick -> Src+2
404D8C  call    _memcpy                ; frame = 53 00 <tick:4>
404D98  mov     [esi+1A4h],esi         ; self
404D9E  mov     [ebx],esi              ; a4->pkt
404DA0  add     dword ptr [esi+1C8h],6
404DAF  lea     edi,[esi+6]            ; write cursor
```

---

## 9. Worked byte examples

### 9.1 DATA frame, tick = 100, sequence = 42, one 8-byte command

```
wire bytes (14 total):
53 00 64 00 00 00  A1 A2 A3 A4 A5 A6 A7 A8
^  ^  ^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^^^^^^
|  |  tick = 100   payload (8 bytes, opaque, from the TickRecord)
|  flags = 0x00
magic
```

| offset | bytes | field |
|-------:|-------|-------|
| 0 | `53` | magic |
| 1 | `00` | flags (no optional sections; 8+6 = 14 < 420) |
| 2–5 | `64 00 00 00` | tick 100, little-endian |
| 6–13 | `A1…A8` | command payload |

**The sequence number 42 does not appear anywhere in these bytes.** It is the local
in-flight slot index: it keys the entries in `ctx+308` (`0x404D17`) and in the send list, and
is passed to the transport send callback as its 6th argument (`0x404A09`–`0x404A14`).

### 9.2 Same tick, payload 500 bytes (fragmented)

```
frame 1:  53 01 64 00 00 00 00  <413 bytes>          (len 420)
frame 2:  53 08 64 00 00 00 01  < 87 bytes>          (len  94)
```
Frame 1 offset 6 = CONTROL byte = `00` (§6.2). Frame 2 offset 6 = fragment index `01`.

### 9.3 NACK frame, tick 100, missing player 3 (`sub_407130`)

```
53 02 64 00 00 00 03                  (7 bytes, no payload)
```

### 9.4 ANSWER frame, tick 100, resend to player 3 (`sub_407D70`)

```
53 04 64 00 00 00 03 <payload…>
```

### 9.5 Handshake (`sub_406F30`) — as actually emitted

```
53 00 64 00 00 00 00 00 00 00 00 00 00     (13 bytes: 7 zero bytes of payload)
```
The intended `53 10 …` never occurs (§6.1).

---

## 10. Verification status

| claim | status |
|-------|--------|
| 6-byte header `53 / flags / tick:u32` | **verified** — writer `0x404D7E..0x404D8C`, reader `0x404A41..0x404A77`, tick compare in `sub_407370` |
| flag bit assignments 0x01/0x02/0x04/0x08/0x10 | **verified** — writer OR sites + reader bit tests at `0x404A5F..0x404ACF` |
| section order and one-byte widths | **verified** — writer cursor increments + reader cursor `v3` |
| little-endian tick | **verified** — memcpy out / dword load in, no swap call in range |
| 420-byte frame cap | **verified** — `0x404DD5` / `0x404F66` |
| seq/ack/ack-mask/length are not in the frame | **verified by absence** — no other bytes are written between cursor updates |
| 0x10 dead store | **verified** — store follows the `memcpy` (`0x404D8C` < `0x404DB4`), same stack byte |
| control byte always 0x00 | **verified** — only two references to the counter slot (`0x404EF8`, `0x4050B2`) |
| fragment index starts at 1 | **verified** — `0x405067..0x405071` (`inc eax` on a 0-initialised slot) |
| exact semantics of the transport's `seq` argument | **UNVERIFIED** — the transport object is a runtime global (`dword_81ECC8` is `0xFFFFFFFF` statically), so its vtable cannot be resolved offline |
| whether the transport prepends/strips bytes | **UNVERIFIED**, but strongly contradicted: `sub_405260` passes the received buffer straight to `sub_404A40`, which requires `0x53` at offset 0 |
| payload inner structure (command stream) | **out of scope / UNVERIFIED** — opaque to the writer (`memcpy` only) |
| purpose of the never-incremented control counter | **UNVERIFIED** — plausibly a fragment total, but no consumer reads the byte |

---

## 11. Function rename proposals

| address | proposed name | evidence 1 | evidence 2 | confidence |
|---------|---------------|------------|------------|------------|
| 0x404CA0 | `Net_BuildFrame` (refines the existing `Net_QueuePacket`) | Writes the `0x53` frame header and every optional section itself (`0x404D7E`, `0x404DDE`, `0x404E31`, `0x404E7E`, `0x40504A`) | Emits `"DATA PACKET %u\n"` / `"CONTROL HEADER\n"` / `"NACK HEADER\n"` / `"ANSWER HEADER\n"` and splits payloads at 420 bytes | high |
| 0x404A40 | `Net_ParseFrameHeader` | Validates magic `0x53` and mask `0xE0` and walks the optional sections (`0x404A52`–`0x404AC9`) | Fills `pkt+0x1A4/0x1A8/0x1AC/0x1B0/0x1B4/0x1B8/0x1BC` — the exact fields `Net_BuildFrame` writes | high |
| 0x404980 | `Net_SendFrame` | Loops the 8 player bits of `pkt+0x1C4` and calls transport `vtable+24` with `(pkt, pkt+0x1C8, &unk_8F35A8, ctx+8+bit*32, seq)` | On send failure it re-marks the bit: `or [esi+1C4h], bl` (`0x404A1C`) | high |
| 0x404100 | `Net_Packet_Init` | Called immediately after every `operator new(0x1EC)` packet allocation (`0x404CEF`, `0x405005`; also `sub_405260`) | Clears `+0x1A4 .. +0x1C8` header metadata and runs `sub_6BEEA0(pkt+0x1CC)` | high |
| 0x404930 | `Net_AllocPacketSlot` | Scans the vector at `ctx+308` for the first null slot and returns its index (`0x404958`–`0x40496C`) | Grows that vector by 10 when full (`0x40496E` `lea ecx,[esi+0Ah]` → `sub_4054A0`) | medium |
| 0x404810 | `Net_LogPayloadHexDump` | Emits `"{xx xx …}"` (max 2000 bytes, `"..."` suffix) via the logger at `+0x154` | Emits `"Original size: %u\n"` and is called only with the payload from `Net_BuildFrame` (`0x404EE8`) | high |
| 0x405260 | `Net_RecvFrame` | Calls transport `vtable+28` into a fresh 0x1EC packet, fills the buffer with `0xA5`, then `Net_ParseFrameHeader` | Rejects the frame when the player bit is not present and stores it into `*(ctx+328)+4*idx` | high |
