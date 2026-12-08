# LAN join handshake — protocol, host path, and the one missing link

Consolidated findings on why two instances on one PC cannot complete a LAN join.
Companion reports: `join-client-path.md`, `join-host-path.md`, `gt2-lobby-protocol.md`,
`socket-read-paths.md`. This file is the summary and the runtime evidence.

---

## 1. The protocol on 40447

Not GT2, not QR2, not the RUDP frame format. These are session-stream frames belonging to the
class with vtable `off_7DF510`, built by `sub_6CCF20` → `sub_6CBBE0`. Header builder `sub_6CC5C0`,
header size constant `dword_80DA4C` = 16.

Common 16-byte header:

| off | field |
|---|---|
| 0x00 | u32 payload length |
| 0x04 | u32 type — 1 handshake/SYN, 2 data, 3 ACK, 4 ping, 5 disconnect |
| 0x08 | u32 sequence (counter at `obj+0x40`, first send = 1) |
| 0x0C | u32 checksum — `(((seq<<6) ^ type) << 4 ^ len) << 3 ^ salt ^ 0x73616C74` |
| 0x10 | payload |

Two frame sizes are observed leaving the joiner, and they are **not** retries of each other:

* **16 bytes** — header only, `len=0`, `type=1`. The SYN that opens a session
  (`0x6CC663` promotes `seq==1`).
* **25 bytes** — header + 9-byte payload, `len=9`, `type=2`. The join data, payload
  `09 00 00 00 FF FF <namelen> <name>`; the `0xFFFF` is a placeholder for the game port the host
  assigns.

**Reply the client needs:** a **type-3 ACK**, 16 bytes, built with the *other* mixer —
`8*(ackid ^ (host_seq<<10)) ^ 0x73616DF4`, where `ackid` echoes the SYN seq and
`host_seq` is the host's own counter (1 on the first ACK). Live proof: SYN
`seq=0x9D68D2AC` -> `AC D2 68 9D 03 00 00 00 01 00 00 00 94 D8 27 98`; checksum
`0x9827D894` mixes the SYN seq with host seq 1. The earlier note that `ackid` is 0 and
the header seq echoes the SYN was wrong. An ACK produced with the data formula is
dropped. After that the host must send a type-2 DATA reply whose payload starts with
dword `9` and carries the assigned game port at `+4` (parsed at `0x6BD258`,
`cmp dword ptr [eax], 9`).

**Timings** — retransmit 300 ms (`0x6CC411`), heartbeat 545 ms (`0x6CC534`), dead-peer 10 000 ms
(`0x6CC4C7` → `0xD000006`), browse window 2 500 ms, 10 browse and 10 join attempts before the
"wall restrictions" box (`0x671076`).

**Source-address validation:**

* The **host does not validate** — `0x6CCAF4..0x6CCB19` copies the `recvfrom` source into the session
  (`obj+0xB8`) for any `type=1` frame and ACKs it.
* The **client does validate** — `sub_6CBB70` (0x6CBB70) compares the reply's sockaddr against
  `obj+136` and drops non-matches at `0x6CCA31`.

That second point is why the mod redirects connect traffic to `127.0.0.1` instead of letting it go to
`255.255.255.255`: a reply from `127.0.0.1` to a SYN sent to `255.255.255.255` would be discarded.

---

## 2. Where the host is supposed to accept

Chain: LAN lobby handler `sub_66FC60` → host path `sub_6712E0` → `sub_6709B0` → `sub_6BAA90` creates
the session (host flag `+40=1`, accepting `+41=1`, closed `+44=0`) and registers callbacks on **40445**
(id 1) and on the **40447** wrapper (id 2).

Receive path, once a reader exists:

```
sub_6CC8B0   recvfrom <=396 B, length+checksum check, sender sockaddr copied to conn+184..196
  -> sub_6CBB70(id) -> sub_6CCB90
       case type 1 (CONNECT): stores the peer id, re-tags the frame as DATA seq 1
  -> sub_6BC2D0 case 0x0D000001 allocates a player slot via sub_6BBAD0 (27-byte player array at session+8)
```

**`sub_6CCF20` → `sub_6CBBE0` is the only code in the binary that installs a reader on the raw 40447
socket.** It is reached from the *join* path (`sub_6BCD60`) — not from the *listen* verb `sub_6BCBF0`,
which only announces on 40445 and creates nothing on `dword_81ECCC`.

---

## 3. Root cause: the host is deaf on 40447

Runtime instrumentation (the former loopback `Tools/RK_DeterminismMod`) in the live host while a joiner was transmitting:

```
P2  sendto connect:40447 len=16 -> 127.0.0.1:40447   (SYN)
P2  sendto connect:40447 len=25 -> 127.0.0.1:40447   (join data)
P1  WSAEnumNetworkEvents port 40447 events=0x1       FD_READ, repeated
P1  WSARecvFrom / WSARecv / recv on 40447:           0 calls
```

The event pump `sub_6BDBF0` is the binary's only `WSAEnumNetworkEvents` caller. It maps FD_READ to app
event `0xD000009` and dispatches `sub_6BF720` → socket `vtable[+4]` = `sub_6BE600` → `sub_6BFA90`,
which forwards to `*(sockObj+0x14)->vtable[+4]` **only when `*(sockObj+0x10)==1`**.
`sub_6CC770` (the transport's `vtable[+4]`) then loops `sub_6CC8B0()` while the code is `0xD000009`.

Live memory read from the running host, mid-lobby (via `Tools/NetDebug/probe_session.ps1` style reads):

```
dword_81ECCC (40447 socket object) = 0x1228818
  +0x10 owner gate           = 1          <- passes
  +0x14 owner object         = 0x2D312140
  owner vtable               = 0x7DF510   <- the transport vtable
  owner vtable[+4]           = 0x6CC770   <- the FD_READ handler
  SOCKET handle              = 0x40C
```

So every link **downstream of the pump is correctly wired**, and still nothing is read. The remaining
gate is the pump's own per-connection interest byte, `*(BYTE*)(v8 + 12) & 1`, where
`v8 = *(DWORD*)(*(this+2) + 12*idx + 4)`. That is the last open question.

---

## 4. Fix attempts so far

The former loopback `Tools/RK_DeterminismMod` armed the transport on the host the first time it saw a 40445 announce
broadcast:

```c
if (*(unsigned int *)((char *)sock + 0x10) == 0) {          // idempotency guard
    void *t = ((void *(__cdecl *)(void *))0x6CCF20)(sock);  // dword_81ECCC
}
```

Result: `armed 40447 transport: obj=2D3122A8 sock=01228818`, and the owner gate went to 1 — **but reads
still never happen**, and the owner ended up being a different transport instance (`0x2D312140`) than
the one the mod built (`0x2D3122A8`), so the game either created its own or replaced ours.

Conclusion: building the transport is necessary but not sufficient. The missing piece is the pump's
interest bit, not the transport object.

---

## 5. What is already fixed and verified

| fault | status | evidence |
|---|---|---|
| Both instances claimed alias 1 and bound `127.0.0.1` | **fixed** | `instance id 1 from RK_INSTANCE` / `id 2`; binds to `.1` and `.2` both `ret=0` |
| Connect traffic aimed at `255.255.255.255` | **fixed** | `sendto connect:40447 -> 127.0.0.1:40447` |
| Join frames never reach the host | **fixed** | host reports FD_READ on 40447 |
| Host never drains 40447 | **open** | 0 read calls despite FD_READ |

Discovery, lobby listing and the join *request* all work. The failure is entirely on the host's
readiness to consume the request.

---

## 6. Operational notes

* `logs\transport.log` is held exclusively by the game; read it only after exit.
* `config.ini` is re-packed on exit; keep `Fullscreen = 1` and `WindowX/Y = 1024/768` or the game
  presents the 1024x768 canvas at the wrong scale, which also breaks mouse hit-testing.
* Aliases must be set explicitly via `RK_INSTANCE=1|2`; the mutex race is unreliable.
* The LAN mod currently carries nine debug hooks (bind/sendto/recvfrom/WSASendTo/WSARecvFrom/recv/
  WSARecv/WSAEventSelect/WSAEnumNetworkEvents). Diagnostic scaffolding — trim before shipping.
