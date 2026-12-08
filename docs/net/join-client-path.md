# J1 — Client-side join attempt and its failure path

Binary: `D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe` (image base `0x400000`, x86 MSVC ~2003).
All addresses are VAs. Claims are backed by decompiled/disassembled evidence; anything I could not
close is marked **UNVERIFIED**.

> The headless IDA worker dropped its connection mid-session (timeout, database unchanged). I reopened
> `RK.exe.i64` read-only (`recovery: none`); no renames, no saves, no patches were made.

---

## 1. TL;DR

The client is **not** waiting for a NAK or a GameSpy `\validate\`/`\join\` QR2 reply. It is in the
**join state (state 3) of the GameSpy-3D style reliable-over-UDP "gate" class** and is waiting for a
**unicast datagram on its own socket bound to `0.0.0.0:40447`, sent from the exact peer address it sent
the join request to**. That datagram must carry an application message whose **first dword is `9`** and
whose **word at +4 is the port the client should connect to**. No reply ⇒ gate dead-peer timeout after
**10 000 ms** ⇒ the app retries the join up to **10** times (re-browsing only if the server list came
back empty; each browse window is **2 500 ms**) ⇒ then the firewall box at `0x7DA790` is shown because
no call returned an error (`v7 == 0`).

Source-address validation **is** performed (16-byte `memcmp` of the sender sockaddr against the stored
peer address), but **not** by the OS: the join socket is never `connect()`ed. A reply from `127.0.0.1`
to a request sent to `255.255.255.255` is **dropped**.

---

## 2. The error box — xref, condition, counters

`0x7DA790` has exactly one code xref:

```
0x671093  push offset a29463204Cannot   ; "[[29463204]]Cannot join game due to local or remote firewall..."
```

It lives in `sub_670CF0` (`0x670CF0`), the *whole* "join server by IP" routine: browse → version check
→ join → retry loop → message box. The box is created at `0x67109B`–`0x6710D0`
(`Locale_TranslateString` + `sub_6DAA60(..., "menuini/okmsgbox.ini", ..., 4098, ...)`).

The branch that selects it:

```
0x671076  cmp  edi, ebx          ; edi = v7 = return value of the last Browse/Join call
0x671078  jnz  loc_671206        ; v7 != 0  -> "Network error - join/browse (%s1)"
0x67107E  ...                    ; v7 == 0  -> firewall string 0x7DA790
```

`0x671206`–`0x671211` picks `"[[]]Network error - join (%s1)[[]]"` (0x7DA768) or
`"[[]]Network error - browse (%s1)[[]]"` depending on `v32`.

So **the firewall string means "ran out of attempts without any socket error"** — a silent timeout, not
a refusal. There is no NAK anywhere on this path.

### Counters / loop exit

```
0x670D9B  mov  ebp, 0Ah      ; 10  -> v3  (browse budget, var_8EC)
0x670DAA  mov  [..var_8EC], ebp
0x670DA5  mov  [..var_8ED], 1 ; v32 = 1 ("do the first browse immediately")
0x670DAE  mov  [..var_8E4], ebp ; 10 -> v35 (join budget)
...
0x670F33  cmp  ebp, ebx      ; v3 == 0 ?
0x670F35  jz   0x670F3D
0x670F37  cmp  [..var_8E4], ebx ; v35 == 0 ?
0x670F3B  jnz  0x670F47      ; both non-zero -> continue
0x670F3D  cmp  [..var_8ED], bl  ; v32 == 0 ?
0x670F41  jz   0x671065      ; exit -> message box
```

Exit condition: `v32 == 0 && (v3 == 0 || v35 == 0)`.
`v3` is decremented only in the browse branch (`0x6710F8`), `v35` only after a Join call returns
successfully-issued (`0x671030`).

There is **no `GetTickCount` comparison in `sub_670CF0` itself**. All timing lives in the gate class
(§6). The app-level "counts" are these two 10s.

---

## 3. Call chain (backwards from the box)

```
LAN list "Join" button
  sub_66FC60 -> sub_66FF90 (0x66FF90)        ; reads selected entry: ip = [entry+0x0C]
     0x670025  call sub_670CF0(ip)           ; <-- single xref inside sub_66FF90
Direct-IP / lobby path
  sub_7280A0 (0x7280A0) 0x72813B call sub_670CF0(ip)

sub_670CF0(ip):
  sub_670810(...)  -> browser object, vtable 0x7DA5E8   (0x670810)
     callbacks: 0x670BC0 (sets the 0x903B40..43 flags), 0x670A60 (UI/list updates)
  sprintf(byte_A74ED0, "%d.%d.%d.%d", ...)              (0x670D63..0x670D90)
  loop:
     vtable+8  = 0x6BCBF0  Browse(ip_string, 2500)
     vtable+16 = 0x6BCD60  Join(name)                   (0x671023)
     vtable+4  = 0x6BD0A0  OnEvent(msg)                 (receive side)
     vtable+12 = 0x6BCD00  Cancel
     vtable+20 = 0x6BCF60  Reset/teardown
```

`sub_670810` sets `*obj = &off_7DA5E8` (vtable: `0x6708B0` dtor, `0x6BD0A0` OnEvent, `0x6BCBF0`
Browse, `0x6BCD00` Cancel, `0x6BCD60` Join, `0x6BCF60` Reset, `0x6708E0` CreateGate,
`0x670990` CreateAddress).

---

## 4. The state machine

State field is `this+0x14` (int):

| value | meaning | set at |
|---|---|---|
| 0 | idle | `0x6BCD00`, `0x6BCF60`, join error paths |
| 1 | browsing / querying this one server | `0x6BCCAD` (`mov dword ptr [esi+14h], 1`) |
| 2 | (not used by this class; Reset handles 2 and 3) | — |
| 3 | **joining** | `0x6BCE70` (`mov dword ptr [esi+14h], 3`) |

Events set by the gate callbacks into `sub_670BC0` (`0x670BC0`), and read as globals by the loop:

| global | set by | meaning |
|---|---|---|
| `byte_903B40` | `sub_670BC0` case 1 (`0x670B..`) | browse socket closed / peer gone |
| `byte_903B41` | case 2 | browse list/timeout delivered (also `sub_6BCBC0` timer) |
| `byte_903B42` | case 3 | browse/join **failed or timed out** (incl. join-gate timeout) |
| `byte_903B43` | case 4 | **join succeeded** → client game object created |

The client observed in the field is stuck in **state 3**: the 25-byte join frames and 16-byte heartbeats
on UDP/40447 come from this state. The event that moves it forward is **`0x903B43`**, i.e. callback
case 4 from `sub_6BD0A0`'s `0xD000001` handler (§5).

Loop behaviour in state 3 (`0x670FF6`–`0x671034`):

```
0x670FF6  call [esi+0Ch]        ; Cancel (closes browse gate)
0x670FFA  byte_903B42 = 0
0x671003  [esi+38h] = record->version
0x671023  call [esi+10h]        ; Join(name)   (0x6BCD60)
0x671030  dec [..var_8E4]       ; --v35
```

When the join gate times out it fires callback case 3, setting `0x903B42`; the loop sees it, clears it
and calls `Join` again. This repeats until `v35 == 0`.

---

## 5. What exactly the client is waiting for

### 5.1 Transport layer ("gate", CTCPOverUDPGate)

Class ctor `0x6CBBE0`, vtable `0x7DF510`; the join instance is created by `0x6708E0(type=2)` →
`0x6CCF20` → `0x6CBBE0` and stored at browser+0x24 (36) in `0x6BCD60` (`0x6BCD9F`).

Wire header, **16 bytes** (`dword_80DA4C = 0x10`), verified in the sender `0x6CC5C0`
(`0x6CC616`–`0x6CC6C2`):

```c
struct gate_hdr {          // all little-endian
    uint32_t len;          // payload length
    uint32_t type;         // 1=SYN, 2=DATA, 3=ACK, 4=heartbeat, 5=disconnect
    uint32_t seq;
    uint32_t csum;         // key ^ (8*(len ^ (16*(type ^ (seq<<6))))) ^ 0x73616C74
};                         // key = *(gate+0x30); initialised to 0 at 0x6CBBE0
```

Verification on receive: `0x6CC9ED`–`0x6CCA20` (length ≥ 16, checksum equality).
`type==2` DATA is ACKed by `0x6CCB90` case 2 (`0x6CCE..`, emits type 3 with the same seq).
`type==4` is the heartbeat (no payload).

### 5.2 Application layer

`0x6CC7B0` re-assembles the byte stream and posts gate event **`0xD000001`** (218103809,
`0x6CC885`) per application message, with `msg[2] = type`, `msg[3] = len`.

Client-side dispatch: `sub_6BD0A0`, switch at `0x6BD204` over `msg[1]-0xD000001`
(jump table `jpt_6BD216` at `0x6BD340`).

The **join success** case is index 0 → `0x6BD258`:

```
0x6BD258  mov   eax, [esi+28h]      ; app buffer (+0x28), the 351-byte message buffer
0x6BD25B  cmp   dword ptr [eax], 9  ; first dword must be 9
0x6BD25E  jnz   short loc_6BD2D9    ; otherwise ignore
0x6BD260  mov   cx, [eax+4]         ; word at +4 = the port to connect to
0x6BD266  mov   [esi+30h], cx       ; saved
...
0x6BD2AC  call  sub_6BAD20          ; create the game session with that port
0x6BD2D1  call  [esi+18h]           ; callback(this, 4, session, 0)  -> join succeeded
```

`sub_6BAD20` is the session object (`0x6BAD20`, stores the port at `+0x2E` via `a7`,
`0x6BAD..`), callback case 4 in `0x670BC0` sets `byte_903B43 = 1`, allocates the client game object
(`sub_666170`, `0x666170`) and calls `sub_653720`.

So the expected reply message is the **answer to the request**:

| field | value |
|---|---|
| offset 0 | `uint32_t 9` (message type) |
| offset 4 | `uint16_t <game port>` — the request sends `0xFFFF` here (`0x6BCDFA`), i.e. "assign me a port" |
| offset 6 | `uint16_t name_len` (NUL included) |
| offset 8 | name bytes |

Request builder, `0x6BCDD9`–`0x6BCE2A`:

```
0x6BCDF1  mov  dword ptr [eax], 9
0x6BCDFA  mov  word ptr [eax+4], 0FFFFh
0x6BCE14  mov  [ecx+6], ax        ; strlen(name)+1
0x6BCE20  rep movsb               ; name at +8
```

The request payload for an empty name is therefore `09 00 00 00 FF FF 01 00 00` = 9 bytes, which with
the 16-byte header gives exactly the observed **25-byte** datagram:
`09 00 00 00 | 02 00 00 00 | seq | csum | 09 00 00 00 FF FF 01 00 00`.

The observed **16-byte** datagrams are the heartbeat: `00 00 00 00 | 04 00 00 00 | ..` (see §6).

**UNVERIFIED:** the exact staging that puts the server's payload into the app buffer at `+0x28` before
`0x6BD258` reads it. `0x6BD258` tests `*(app+0x28)` (the same 351-byte buffer the request was built in,
`0x6BCDF1`), and the gate message `0xD000001` carries a payload pointer in `msg[4]`
(`0x6CC866`: `lea eax,[esi+88h]`). The success test itself (dword 9, port at +4) is unambiguous; only
the copy step is not proven. This does not change the required reply format.

---

## 6. Sockets, ports, and the retry/timeout numbers

### Join socket

Created in `sub_6BCD60`:

```
0x6BCD9F  call [eax+18h]             ; vtable+24 -> 0x6708E0(2) -> gate
0x6BCDA4  mov  [esi+24h], eax        ; gate
0x6BCDAC  call [edx+34h]             ; SetHandler(app)
0x6BCE8F  mov  ax, word ptr dword_80D9D8   ; 40447
0x6BCE97  call htons
0x6BCEAF  call [gate+8]              ; bind 0.0.0.0:40447 (socket 0x6BE610 -> bind())
0x6BCE3E  mov  ax, [esi+36h]         ; optional port from a 0xD00000B reply
0x6BCE47  mov  eax, dword_80D9D8     ; else 40447
0x6BCE67  call [addr+4]              ; set port on the server-record address object
0x6BCEDD  call [gate+14h]            ; SetPeer(addr) -> 0x6CC160, sends 0xD000004
```

Globals: `dword_80D9D4 = 40445` (`hostshort`, `0x80D9D4`), `dword_80D9D8 = 40447` (`0x80D9D8`).
The 333-byte server record stores its address object at `+0x149` (`0x6BCE5D`), which is what
`0x6BCD60` uses both as destination and as the peer address held by the gate.

Result: **client source = 0.0.0.0:40447 (i.e. `<client-alias>:40447`), destination =
`<server-record-ip>:40447`**. The client expects the reply on that same socket, from that same
IP:port.

The browse phase is different: `sub_6BCBF0` sends its query to `hostshort` = **40445**
(`0x6BCC58`–`0x6BCC6D`) from an unbound ephemeral gate socket. That is why LAN discovery and the
"server info" step work while the join does not.

### Timers (gate class, `sub_6CC390`)

| what | value | evidence |
|---|---|---|
| scheduler tick | 50 ms | `0x6CC347 add eax, 32h` in `sub_6CC300` |
| DATA retransmit interval | **300 ms** | `0x6CC411 add ecx, 12Ch`, `0x6CC419 jbe` |
| heartbeat (type 4) interval | **545 ms** | `0x6CC534 add ecx, 221h` |
| dead-peer timeout | **10 000 ms** | `0x6CC4C7 add ecx, 2710h` |
| browse collect window | **2 500 ms** | `0x671048/0x6710D3 push 9C4h`, timer `sub_6BCB40`, expiry `sub_6BCBC0` |
| browse attempts | **10** | `0x670D9B`, `0x670F33`, `0x6710F8` |
| join attempts | **10** | `0x670D9B`, `0x671030` |
| retransmits per join attempt | ≈ 33 (10 s / 300 ms) | derived |

On dead-peer timeout `sub_6CC390` posts gate message **`0xD000006`** to the app
(`0x6CC4C7`–`0x6CC4F0`); `sub_6BD0A0` case `0xD000006` (`0x6BD30A`) calls callback(this,3,0,0) and
disconnects; `0x670BC0` case 3 sets `byte_903B42`.

Worst-case time to the firewall box: 10 × 2.5 s (browse) + 10 × 10 s (join) ≈ **125 s**; ~100 s if the
first browse already returns the server.

---

## 7. Source-address validation verdict

Receive path, `sub_6CC8B0`:

```
0x6CC903/0x6CC90D  recvfrom(sock, buf, 0x18C, &fromlen, &from, 0)
0x6CCA0E..0x6CCA20 recompute checksum, compare
0x6CCA26           lea ebx, [esp+..var_1B8]      ; &from (sockaddr)
0x6CCA2A           call sub_6CBB70
0x6CCA31           test eax,eax
0x6CCA33           jz   loc_6CCAF4                ; no gate for this sender
0x6CCA39           cmp  [type], 1
0x6CCA3E           jnz  loc_6CCB59                ; only SYNs get the benefit of the doubt
```

`sub_6CBB70` (`0x6CBB70`) walks the gate list and calls address-object method `+0x1C`
(`0x6BF8C0`), which is:

```c
return memcmp(this+8, a2+8, 0x10) == 0;   // full 16-byte sockaddr: family+port+ip+pad
```

So for a DATA (type 2) frame the sender's **IP and port must exactly equal** the gate's stored peer
address, otherwise the datagram is silently discarded at `0x6CCB65`.

The join socket is **not** `connect()`ed — there is no call to `0x6BE780` (`connect()`) from
`0x6BCD60`/`0x6CC160`; the gate sends with `sendto` and an explicit address (`0x6CC6F0` →
`0x6BE7E0`). Therefore the OS does **not** filter, and the gate-level memcmp is the only check.

**Verdict:** a reply arriving from `127.0.0.1:40447` when the join request was sent to
`255.255.255.255:40447` (or to any other alias/port) will **not** be accepted — it finds no gate and is
dropped. There is no rewrite hook in this path (the mod's `SB_Think` rewrite at `0x7102B0` only covers
the LAN discovery socket, which is a different object). Either:

* the client's join must be aimed at `127.0.0.1:40447` (so the peer address stored in the record is
  `127.0.0.1`), or
* the reply must be sourced from the exact address the client targeted.

What the client targets is the address object in the server record (`record+0x149`), created in the
browse reply handler at `0x6BD154` and filled through the gate's read call at `0x6BD16C`.
**UNVERIFIED:** whether that object is filled from `recvfrom`'s source address or from the queried
address — the relevant decompilation (`0x6CC710`) is a userpurge function the decompiler renders
incompletely. In practice the browse reply arrives from the host's real alias, so the join normally
targets the host's real alias; the `255.255.255.255` failure mode only exists if the record's address
is taken from a payload/broadcast value rather than the datagram source.

---

## 8. Why the join never completes (J1 conclusion)

1. The client successfully browses (`40445`), gets the server record, passes the version check and
   enters state 3.
2. `0x6BCD60` creates a gate, binds it to `0.0.0.0:40447`, sets the peer to
   `<server-record-ip>:40447` and triggers `0xD000004` → the app sends the 9-byte join request
   (`0x6BD21D`), wrapped in the 16-byte gate header (25-byte datagram). It then retransmits it every
   **300 ms** and sends a 16-byte heartbeat every **545 ms**.
3. The host's `40447` socket never reads, so it never sends:
   * a type-3 ACK for the client's DATA frame (seq echoed), and
   * a type-2 DATA frame whose payload starts with `09 00 00 00` and has the game port at `+4`.
4. After **10 s** the client's gate declares the peer dead (`0xD000006`), the app clears the flags and
   calls `Join` again (`--v35`). After the 10th attempt the loop exits with `v7 == 0` and
   `0x671093` shows the firewall string.

**Minimum host behaviour to unblock J1:** read UDP/40447, accept the 25-byte frame from
`<client>:40447` (header `len=9,type=2,seq,csum` + `09 00 00 00 FF FF 01 00 00`), ACK it with a
16-byte type-3 frame, and send back a 16-byte-header type-2 frame to `<client>:40447` containing
`09 00 00 00 <port> <namelen> <name>` — `<port>` being the game/host port the client should use
(normally `40445`).

---

## 9. Evidence index

| address | claim |
|---|---|
| `0x7DA790` | firewall string; single xref `0x671093` in `sub_670CF0` |
| `0x670CF0` | join-by-IP driver: browse/join loop, 10/10 counters, box selection |
| `0x66FF90` | LAN-list join handler; `0x670025 call sub_670CF0` |
| `0x7280A0` | direct-IP/dialog path; `0x72813B call sub_670CF0` |
| `0x7DA5E8` | browser vtable (8 methods) |
| `0x6BCBF0` | Browse (state 1), query to `hostshort`=40445 |
| `0x6BCD60` | Join (state 3), builds 9-message, binds 40447, sets peer |
| `0x6BCF60` | Reset (states 2/3) |
| `0x6BD0A0` | OnEvent; `0xD000001` case at `0x6BD258`; `0xD000004` send at `0x6BD21D` |
| `0x6BD340` | `jpt_6BD216` jump table |
| `0x7DF510` | gate vtable |
| `0x6CBBE0` | gate ctor (key `+0x30` = 0) |
| `0x6CC5C0` | gate Send; 16-byte header + checksum `0x6CC616`–`0x6CC6C2` |
| `0x6CC8B0` | gate receive: checksum, `0x6CCA26` address lookup |
| `0x6CBB70` / `0x6BF8C0` | peer lookup + 16-byte sockaddr `memcmp` |
| `0x6CC390` | retransmit 300 ms / heartbeat 545 ms / timeout 10 000 ms |
| `0x6CC300` | 50 ms scheduler |
| `0x6CC160` | gate SetPeer → posts `0xD000004` (send) |
| `0x6BCB40` / `0x6BCBC0` | 2500 ms browse timer → callback(2) |
| `0x670BC0` | callback → `0x903B40..43` |
| `0x80D9D4` / `0x80D9D8` | 40445 `hostshort` / 40447 join+bind port |
| `0x80DA4C` | gate header size = 16 |

### UNVERIFIED

* App-buffer staging of the reply payload before `0x6BD258` reads `app+0x28` (§5.2).
* Provenance of the server-record address object (recvfrom source vs queried address) (§7).
* `dword_80D9D8` can be changed at runtime (it is a global, not a literal) — I did not find its
  writer; the default in the image is 40447.
