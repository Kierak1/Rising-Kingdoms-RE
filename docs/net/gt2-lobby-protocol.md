# GT2 / GameSpy lobby wire protocol - the LAN join datagrams

Scope: what the joining instance actually puts on the wire when the player clicks **Join**, what the
host is expected to answer, and where a source address is checked. All addresses are `RK.exe`
VA (image base `0x400000`), reverse-engineered read-only from `D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe.i64`.

**Headline:** the two datagrams are **not** `0xFE 0xFD` GameSpy/QR2 packets and **not** `0x53` RUDP
frames. They are the **session-stream** protocol of the class at vtable `off_7DF510`, which owns the
UDP socket bound to **40447**. Every datagram is a **16-byte header + payload**; the whole "25 vs 16"
question is *9 bytes of payload vs none*.

---

## 1. Where the join dials

| address | role |
|---|---|
| `0x66FF90` | Join button. Takes the selected server-list entry, `sub_670CF0(entry_ip)` at `0x6700xx`. The entry's **port is not used for the connect** - it is only recorded for the master (`0x66FF90`, `(*(*dword_913E58+64))(ip, port)`). |
| `0x670CF0` | Join state machine ("wait" loop). Formats `byte_A74ED0 = "a.b.c.d"` and calls the connection object's slot +8 (`0x671054`, `0x6710E7`): `push 0x9C4 (2500 ms)`, `push offset byte_A74ED0`, `call [edx+8]`. |
| `0x670810` | Builds the join connection object; `a2[8] = dword_81ECC8` = the **40445** CSocket. |
| `0x6BCBF0` | Slot +8 = "connect". Port defaults from `hostshort` = **40445** (`0x6BCC63`). Builds a **351-byte type-9 packet** (`0x6BCC84 mov dword ptr [eax],9`) and sends 351 bytes (`0x6BCCD7`). This is the *lobby-announce* packet - it is **not** one of the 25/16 frames. |
| `0x6BCD60` | Slot +0x10. Creates a listener on **40447**: `vtable+0x18(2)` → `0x6708E0(a1==2)` → `0x6CCF20(dword_81ECCC)` (`dword_80D9D8 = 0x9DFF`). |
| `0x6CCF20` → `0x6CBBE0` | Constructs the class at vtable `off_7DF510` around the 40447 socket handle. |

`dword_81ECC8` = 40445 socket (`hostshort` 0x80D9D4 = 0x9DFD), `dword_81ECCC` = 40447 socket
(`dword_80D9D8` = 0x9DFF). Both are raw `CSocket` objects (`off_7DEC00`) created in `0x4057E0`.

So the client always dials **<server-ip>:40447**, hardcoded, regardless of the port the server
advertised in its QR2 status.

---

## 2. The 16-byte header (VERIFIED)

Builder: **`0x6CC5C0`** (slot +0x18 of `off_7DF510`). Disassembly `0x6CC5C0`-`0x6CC6F9`:

```
006CC5E2  cmp  esi, 17Ch            ; payload length arg, max 380
006CC5FC  mov  eax, [ebp+arg_8]     ; &bytesSent
006CC60B  mov  edi, [ebx+40h] ; inc edi ; mov [ebx+40h], edi   ; ++seq
006CC616  mov  [esp+..+var_18C], 2  ; type = 2
006CC61E  mov  [esp+..+var_188], eax; seq
006CC622  call dword ptr [edx+5Ch]  ; GetTickCount()
006CC62B..006CC64C  memcpy(var_180, buf, len)
006CC64E  mov  ecx, dword_80DA4C    ; = 16
006CC654  lea  esi, [ecx+edx]       ; datagram length = 16 + payload
```

Field layout, little-endian:

| off | size | field | notes |
|---|---|---|---|
| 0x00 | u32 | **payload_len** | bytes after the header. 0 for the handshake frame, 9 for the join frame. |
| 0x04 | u32 | **type** | `1` = first/handshake, `2` = data, `3` = ACK (see §4). |
| 0x08 | u32 | **seq** | per-object counter at `obj+0x40`, incremented *before* use, so first send is `1`. |
| 0x0C | u32 | **checksum** | see below. |
| 0x10 | n | payload | |

**First-packet promotion** (`0x6CC663`-`0x6CC68E`): if `type == 1` **or** `seq == 1`, then
`type = 1` and `seq = GetTickCount()`. Therefore the *first* datagram a fresh session object emits is
always `type=1, seq=tick`, **length 16, no payload**.

**Checksum** (`0x6CC69E`-`0x6CC6C8`), where `salt = *(u32*)(obj+0x30)`:

```
chk = (((seq << 6) ^ type) << 4 ^ payload_len) << 3 ^ salt ^ 0x73616C74
```

`salt` is initialised to **0** in the constructor (`0x6CBBE0`, `mov dword ptr [a1+48],0`). No other
writer to `obj+0x30` was found in the class - **UNVERIFIED** whether anything changes it later.

---

## 3. The two datagrams you see

### 3.1 `len=25` - join data frame

```
09 00 00 00   payload_len = 9
02 00 00 00   type = 2 (data)
SS SS SS SS   seq (counter)
CC CC CC CC   checksum
PP PP PP PP PP PP PP PP PP   <- 9-byte game payload
```
`0x09` at offset 0 is *the payload length*, not an opcode - which is why the frame looks like
"opcode 9" in a hex dump. It is **not** a `0x53` RUDP frame (§6).

The 9-byte payload is produced by the game layer above the transport, not by `0x6CC5C0`. The
transport only cares about its length. **UNVERIFIED**: the payload's content; the caller that feeds
`sub_6CC5C0` with `len == 9` was not located in the time available. The session-stack callers found
so far pass fixed 380-byte buffers (map transfer, `0x6A87C0`, `0x6A9210`, `0x6A9290`, `0x6A94F0`), so
the 9-byte writer is a separate path.

### 3.2 `len=16` - handshake / retry frame

```
00 00 00 00   payload_len = 0
01 00 00 00   type = 1 (handshake)
TT TT TT TT   seq = GetTickCount()
CC CC CC CC   checksum
```
No payload. This is what `sub_6CC5C0` emits for the **first** send of a freshly constructed session
object (`seq` promoted from 1 to the tick). It is not a retry of the 25-byte frame and the 25-byte
frame is not a retry of it: the 16-byte frame opens a session, the 25-byte frame carries the join
payload on the same session. When the client gives up and re-`connect`s (`0x670CF0` loop), the object
is rebuilt and the next datagram is a `type=1` 16-byte frame again. That is why the two sizes
interleave.

---

## 4. The expected reply

Parser: **`0x6CC8B0`** (invoked from `0x6CC770`, the FD dispatcher of `off_7DF510`).

```
006CC903  push 18Ch                 ; 396 = 16 + 380  (recv buffer)
006CC90D  call dword ptr [eax+1Ch]  ; CSocket::RecvFrom
006CC979  cmp  eax, 4 / cmp ecx, 46575043h   ; 4-byte "CPWF" packet -> event 0xD00000B
006CC9ED  cmp  eax, dword_80DA4C    ; len < 16 -> drop
006CC9FA..006CCA1E  checksum recompute and compare
006CCA2A  call sub_6CBB70           ; look up a session BY SOURCE sockaddr
```

**Expected reply = a type-3 ACK, 16 bytes**, built by **`0x6CCB90`**:

```
AA AA AA AA   ack id = the peer seq being acknowledged (the SYN seq)
03 00 00 00   type = 3
SS SS SS SS   host sequence (1 on the first ACK, then the host's counter)
CC CC CC CC   chk = 8 * (ackid ^ (host_seq << 10)) ^ 0x73616DF4
```

Live capture on a clean dedicated host confirmed this shape (2026-11-02): a SYN with
`seq=0x9D68D2AC` got `AC D2 68 9D | 03 00 00 00 | 01 00 00 00 | 94 D8 27 98`, i.e.
`ackid = 0x9D68D2AC`, `host_seq = 1`, checksum `0x9827D894`. The ACK is **not** a
header echo of the probe seq and `ackid` is **not** zero. An ACK built with the acked
seq in the header's seq field, or with `ackid=0`, is dropped.

The ACK uses a **different mixer** (`<<10`, magic `0x73616DF4`) than data packets
(`<<6 ^ type`, `<<4 ^ len`, `<<3`, magic `0x73616C74`).

The ACK is addressed to `obj+136`, the peer address object; that address is **copied from the
`recvfrom` source** (see §5).

Nothing else is required for the handshake to complete. After the ACK the session is usable and the
game layer sends/receives its own type-2 payloads.

---

## 5. Source-address verdict

Two different rules, and they point in opposite directions:

**(a) The receiver adopts the source address - it does not check it.**
`0x6CCAF4`-`0x6CCB19`: when a `type == 1` packet arrives and no session matches the source,
`0x6CC8B0` copies the whole `recvfrom` sockaddr into `obj+0xB8..+0xC7` and then re-runs
`sub_6CBB70`. There is **no comparison against a configured or queried server address** anywhere in
this path. A host therefore accepts a first contact from *any* source, including `127.0.0.1` /
`127.0.0.2`, and replies to that source.

**(b) The sender validates the reply's source.** `sub_6CBB70` (`0x6CBB70`) walks the global session
list `dword_A6FE60..A6FE64` and matches each object's address wrapper (`obj+136`, method `+28`)
against the packet's **source** sockaddr. A reply whose IP **or port** differs from the address the
session was opened to is dropped at `0x6CCA31`/`0x6CCB57`.

Consequences for the two-instance setup:

* The handshake does **not** assume the server address is the queried one. The *host* does not care
  where the first packet came from.
* The *client* does care: it accepts a reply only from the exact `ip:port` it sent to. If the join
  still dials `255.255.255.255:40447` (the address the `SB_Think` rewrite leaves in the server list),
  then a reply from `127.0.0.1:40447` will be **dropped by the client**, even though the host accepted
  the request and answered it. Whether the address is `255.255.255.255` or the peer alias at the
  moment of the send is decided by the `sendto` hook, not by the game.
* Unlike the QR2 server browser (`SB_Think`, exact-match at `0x7102F3`), the *port* here is the
  session's destination port, so a mirror that changes only the IP still matches as long as the port
  is preserved.

---

## 6. Not RUDP, not QR2

* First byte `0x09` is a **length**, so the frame is not `0x53` (`'S'`) RUDP. `Net_ParseFrameHeader`
  (`0x404A40`) rejects it (`*this != 83`), and `Net_HandleDatagram` (`0x407370`) never sees it.
* There is no `0xFE 0xFD` framing either. The only `0xFE/0xFD` writer in the image is
  `sub_70FED0` (`SB_SendQuery`, `0x70FF18`/`0x70FF1D`), which puts 8-10 bytes on the wire to 40446.
* The `0x46575043` ("CPWF") 4-byte packet is the only other inbound shape (`0x6CC986`); it is
  handled as event `0xD00000B` and only stores `ntohs(port)`.

---

## 7. Handshake, as implemented

1. **Client → host, `ip:40447`, 16 bytes, `type=1`, `seq=tick`, no payload.**
2. Host `0x6CC8B0`: length ok, checksum ok, no session for that source → `type==1` so it **stores the
   source address** in the session (`obj+0xB8`), raises event `0xD000003` to its owner, re-looks-up
   the session, and calls `0x6CCB90`.
3. **Host → client, 16 bytes, `type=3` ACK** to the stored source address.
4. Client `0x6CC8B0` validates the ACK's checksum, matches the source against `obj+136`, updates the
   sequence window.
5. **Client → host, 25 bytes, `type=2`, `seq=2`, 9-byte payload.** Host ACKs each in-order packet.
6. On success the join state machine (`0x670CF0`) clears `byte_903B40/41/42` and the game proceeds to
   the RUDP session on 40445.

Round trips: **two** (handshake, then the payload exchange), plus ACKs. Everything retries on a
timer; the client rebuilds the object on each `connect` retry, which is where the 16-byte frames
between the 25-byte frames come from.

---

## 8. Why the host "receives but never reads"

`0x6CBFA0` (slot +0x2C) sets `WSAEventSelect(sock, evt, 59)` - mask `0x3B`
(FD_READ|FD_WRITE|FD_OOB|FD_ACCEPT|FD_CONNECT|FD_CLOSE) on the 40447 socket. That matches the
`WSAEventSelect ... mask=0x3B` line in `RK_DeterminismMod.log`. The global pump `0x6BDBF0` maps FD_READ to
event id `0xD000003` (`218103811`) and only **posts it to the owner**. The datagram is drained later,
by `sub_6CC770` → `sub_6CC8B0`, on the owner's turn - not by the pump. So FD_READ firing repeatedly
with zero `recvfrom` means the owner of that session object never got scheduled/never dispatched the
posted event; the socket itself is healthy.

---

## 9. Address appendix

| address | meaning |
|---|---|
| 0x66FF90 | Join button handler (picks the server-list entry) |
| 0x670CF0 | Join state machine, retry loop, 2500 ms connect timeout |
| 0x670810 | join connection object ctor (transport = 40445 socket) |
| 0x6BCBF0 | slot +8 "connect" - 351-byte `type 9` announce, port `hostshort` |
| 0x6BCD60 | slot +0x10 - creates the 40447 listener |
| 0x6CCF20 / 0x6CBBE0 | construct `off_7DF510` session object around a SOCKET |
| 0x6CC5C0 | **send** - builds the 16-byte header + payload |
| 0x6CC770 | FD dispatcher for `off_7DF510` |
| 0x6CC8B0 | **receive + validate + dispatch** |
| 0x6CCB90 | **ACK builder** (type 3) |
| 0x6CBB70 | session lookup by source sockaddr |
| 0x6CBFA0 | `WSAEventSelect(..., 59)` = mask 0x3B |
| 0x6BDBF0 | global WSA event pump, posts `0xD000003` for FD_READ |
| 0x80DA4C | header size = **16** |
| 0x80D9D4 / 0x80D9D8 | 40445 (`hostshort`) / 40447 |
| 0x81ECC8 / 0x81ECCC | CSocket* for 40445 / 40447 |

## 10. Uncertainty

* The mapping "25/16-byte datagrams = `off_7DF510` frames" is inferred from construction: that class
  is the only owner of the 40447 socket (`0x6CCF20(dword_81ECCC)`, `0x6708E0`/`0x6709B0`), its header
  is exactly 16 bytes (`0x80DA4C`), and `16 + 9 = 25`. No live hexdump of the two frames was taken.
  Capture the first 16 bytes of the 25-byte send to confirm `09 00 00 00 02 ...`.
* The 9-byte payload content is **UNVERIFIED** (see 3.1).
* Whether `obj+0x30` (checksum salt) ever becomes non-zero is **UNVERIFIED**; the constructor sets 0.
* The exact retry interval (150-300 ms observed) was not tied to a timer: `0x6BCB40` is called with
  5000 / 0x1388 and with the caller's timeout; the observed cadence is faster than either, so a
  second timer is probably involved.
* Layer above `0x6CC5C0` (which game message asks for a 9-byte payload) was not traced to the
  end.
