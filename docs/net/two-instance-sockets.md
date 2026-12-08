# INST-02 — Socket / port layer: what stops two copies on one machine

Binary `RK.exe` 4,351,928 bytes, image base `0x400000`. All addresses are `file-relative` virtual
addresses in the IDA database `D:\Dev\RK\ReverseEngineering\ida\legacy\bin\RK.exe.i64`. Read-only analysis; nothing in the
database was renamed or patched for this report.

Evidence conventions: `VERIFIED` = read out of the disassembly at the cited address.
`UNVERIFIED` = inferred, not fully traced, or not confirmed at runtime.

---

## 0. Answer in one paragraph

A running copy owns **one** gameplay UDP socket, bound at process start to `0.0.0.0:40445`, and
**one** auxiliary socket on `0.0.0.0:40447`. Both are bound once, in `Net_StartupPortCheck`
(0x4057E0), and are **never closed for the lifetime of the process** — they are the real game
sockets, not probes. Neither socket sets `SO_REUSEADDR`. A second copy's startup bind therefore
fails, `byte_80E5E6` is cleared, and the LAN button shows the "Couldn't open port 40445 or 40447"
modal. The `+100` retry **is real**, but it only exists in `Net_BindSocket` (0x70E370), which is used
solely for the GameSpy `40446` socket — never for 40445/40447. There is **no own-IP filter** anywhere
in the receive paths, so the old theory about `dword_8F0EA0` is wrong: the copies are stopped by the
port bind, not by packet filtering.

---

## 1. Socket inventory

Every `WSASocketA`/`socket` call site reachable at runtime, cross-checked against the `bind` call
sites (0x6BE638, 0x70D700, 0x70E448, 0x715031) and the import thunk table at 0x7AA4xx.

| # | owner | object | bind address | port | socket opts | created at | lifetime |
|---|---|---|---|---|---|---|---|
| 1 | GT2 game / RUDP transport | `dword_81ECC8` (GameSpy socket object, vtable `off_7DEC00`) | `0.0.0.0` | **40445** (`hostshort`, 0x80D9D4) | `SO_BROADCAST` (0x6BE369), `SO_KEEPALIVE` (0x6BE37D); **no SO_REUSEADDR** | `Net_StartupPortCheck` 0x4057E0, bind call **0x40589E** | process; closed in `sub_7246A0` |
| 2 | GT2 master/lobby channel | `dword_81ECCC` | `0.0.0.0` | **40447** (`dword_80D9D8`, 0x80D9D8) | same | `Net_StartupPortCheck`, bind call **0x4059A3** | process; closed in `sub_7246A0` |
| 3 | GameSpy `ServerBrowser` (QR2) | SB object `+0` (280 bytes, `sub_70E090`) | `0.0.0.0` (`inet_ntoa(0)`) | **40446 + 0..99** | same two opts, **no SO_REUSEADDR** | `sub_70E4C0` → `Net_BindSocket` 0x70E370; SB paths 0x70BD30 / 0x70BE70 | lobby session |
| 4 | GT2 "session" socket (JOIN channel) | connexion object `+0x2C` / `+0x30` | `0.0.0.0` | **40446 + 0..99** | same | `sub_709AB0` @ 0x709B28 (default port `0x9DFE` = 40446, 0x709B0C) | lobby session |
| 5 | QR2 SDK helper | `dword_80DE38` | per-arg | — | **`SO_REUSEADDR` (optname 4) at 0x70D6EC** | `sub_70D650` — **dead**: only caller `sub_70D860` passes port `0` and `dword_8F0E7C = (a1 != 0) == 0` short-circuits the call | never |
| 6 | GameSpy Presence (GP) | `v2[124]` | ephemeral | connect `gpcm.gamespy.com:29900` (0x74CC) | — | `sub_714F90` | only if GP/chat is used |

`WSAStartup` (version 1.1) is called redundantly by every module (`sub_6BE0E0` at 0x6BE0FD from
`Net_InitSubsystems`, plus `0x70E393` inside `Net_BindSocket`). Ref-counting is balanced by
`WSACleanup` in `sub_7246A0`.

Notes

* Sockets 1–2 are created by `sub_6BE220` (0x6BE220) → `WSASocketA(AF_INET, SOCK_DGRAM, IPPROTO_UDP, NULL, 0,
  WSA_FLAG_OVERLAPPED)`; vtable `off_7DEC00` slot `+0x08` = `sub_6BE610` = bind. `VERIFIED`
* The two `setsockopt` calls pass **option length 1** instead of 4 (decompiled as
  `setsockopt(s, SOL_SOCKET, 32, &one, 1)`; the corresponding `push 1` is at 0x6BE36E).
  WinSock is documented to require `sizeof(int)` for these options; whether it rejects the call here
  is `UNVERIFIED`. If `SO_BROADCAST` is rejected, socket 1 cannot broadcast — relevant only to the
  QR2 path.
* Only sockets 3 and 4 are created through `Net_BindSocket`, which is why only they get the retry
  loop and the `127.0.0.1 → 0.0.0.0` rewrite.

---

## 2. `Net_BindSocket` (0x70E370) — both claims verified, with corrections

```
0x70E393  call WSAStartup(0x101, &WSAData)
0x70E39F  socket(2, 2, 17)                 ; AF_INET, SOCK_DGRAM, IPPROTO_UDP
0x70E3A8  cmp esi, -1  / jnz                   ; -1 → return 1
0x70E3BE  lea eax, [ebx+64h]               ; LIMIT = port + 100  (decimal 100)
0x70E3C1  cmp ebx, eax / 0x70E3C8 jge     ; guard for the port+100 overflow case
   loop:
0x70E3D8    call htons(port)               ; fills sockaddr_in.sa_data[0..1]
0x70E3EE    call inet_addr(cp)
0x70E428    push 7F000001h / call htonl
0x70E432    cmp [name.sa_data+2], eax
0x70E438    mov [name.sa_data+2], 0        ; 127.0.0.1 → 0.0.0.0
0x70E448    call bind(sock, &name, 16)
0x70E44E    test eax,eax / 0x70E450 jz done
0x70E456    inc ebx
0x70E457    cmp ebx, eax
0x70E459    jl  loop                       ; retry with port+1
0x70E46F  (fell out) test ebx,ebx
0x70E486    call getsockname(sock, &name, &namelen)
0x70E495    call ntohs                      ; only when the *input* port was 0
0x70E4AD    mov [arg0], esi                 ; *a1 = socket
0x70E4B1    mov [arg2], ebx                 ; *a3 = the port actually bound
```

**Retry count.** `v11 = port + 100`; the loop increments *before* comparing, so the addresses tried
are `port` (once, before the increment path), then `port+1 … port+99`. Total **100 attempts**,
`port` through `port+99`, then `return 2`. `VERIFIED`

**`127.0.0.1` rewrite.** `VERIFIED` at 0x70E428–0x70E438: if `inet_addr()` yields `0x7F000001`,
the address field is overwritten with `0`. Note the check is on the *network-order* value, so a
hostname that resolves to 127.0.0.1 also takes the branch.

**Port write-back.** `*a3 = v3` at **0x70E4B1**. The caller's `int` therefore holds the port that was
actually bound, and both callers do store it:

* `sub_70E4C0` 0x70E4C0 → passes `a3` straight into `SB_ServerBrowserNew` (`sub_70E090`, field
  `+192`/`v16[48]`), which the status formatter emits as **`localport`** (`sub_70F560`, 0x70F560).
* `sub_709AB0` 0x709AB0 → `[esi+2Ch] = socket` (0x709BB3) and `[esi+30h] = port` (0x709BB6), and the
  same value goes into the JOIN string built by `sub_708F00`.

So the retried port **is** remembered and advertised. The loop is genuine and correct. It is simply
never reached for the two ports that matter.

---

## 3. `Net_StartupPortCheck` (0x4057E0) — what it really does

```
0x405877  mov dx, word ptr hostshort        ; = 0x9DFD = 40445
0x405884  call htons
0x405896  mov [esp+..var_22], ax            ; sockaddr_in at obj+8, family 2, addr 0.0.0.0
0x40589E  call dword ptr [eax+8]            ; vtable+8 = sub_6BE610 = bind()
0x4057E0 ... if that failed → destroy both, return 2
0x40597C  mov dx, word ptr dword_80D9D8     ; = 0x9DFF = 40447
0x4059A3  call dword ptr [eax+8]            ; second bind
0x4059F4  (success) → sub_6BF030(&v9) only  ; destroys the *temporary wrapper*, NOT the sockets
```

**Ports actually tested: 40445 and 40447 only.** `VERIFIED` (`hostshort` = 0x9DFD, `dword_80D9D8`
= 0x9DFF, both read from the image).

**Correction to the earlier note: the sockets are not temporary.** On success nothing is closed —
`dword_81ECC8` and `dword_81ECCC` stay bound for the life of the process and are the objects the
rest of the stack uses (`NetConn_Construct` 0x404150 stores `dword_81ECC8` into the connection at
`+0x12C`; `sub_7246A0` is the only thing that closes them). On failure, `sub_6BE220`+`sub_6BF030`
tear both down and the function returns the error code; `Net_InitSubsystems` (0x7245B0) then does
`mov byte_80E5E6, 0` at **0x72467B**.

**`sub_6BE610` (0x6BE610) is the bind used here, and it has a *different* retry:**

```
while ( bind(sock, &addr, 16) == -1 ) { Sleep(100); a3 -= 100; if (a3 < 0) error; }
```

`Net_StartupPortCheck` passes `a3 = 0`, so that is **one bind attempt plus a 100 ms sleep**, then
failure. There is no port walking here at all. `VERIFIED`

**The startup list does not match what `Net_BindSocket` binds.** 40445/40447 are bound by the
GameSpy-socket class; 40446 is bound by `Net_BindSocket`. The port check does not test 40446, and the
`+100` retry does not cover 40445/40447. The two mechanisms are disjoint — that is the single most
important structural fact in this report.

---

## 4. The gameplay socket — fixed port, no per-session socket

`Net_RecvDatagram` (0x405260) and `Net_SendFrame` (0x404980) are thin wrappers over a transport
object:

* `Net_RecvDatagram`: `(*(**(a1+300) + 0x1C))(*(a1+300), buf, 420, &len, &from, idx)` — vtable slot
  `+0x1C` of `off_7DEC00` = `sub_6BE910` (`recvfrom`). `VERIFIED`
* `Net_SendFrame`: `(*(**(a1+300) + 0x18))(...)` — slot `+0x18` = `sub_6BE7E0` (`sendto`). `VERIFIED`
* `NetConn_Construct` (0x404150) sets `[esi+12Ch] = dword_81ECC8` (**0x404242**). So `a1+300` is
  **socket 1, the startup socket on 40445**. No new socket is created when a game starts. `VERIFIED`

And the peer/join port is the *same global*:

```
NetSession_Construct  0x406632   mov dx, word ptr hostshort   ; 40445
                      0x4066xx   HIWORD(v67) = htons(dx)     ; stamped into the address object
```

So `hostshort` serves double duty: local bind port **and** the port stamped on every player address in
the session's peer table. A joining client therefore also needs its own 40445 — it does not "connect
out" from an ephemeral socket. `VERIFIED`

**Consequence:** shifting one instance's port does not produce a working match. Instance 2 on 40545
would build peer addresses at `host:40545` (its own copy of `hostshort`), where the host is not
listening. The `+100` retry can never substitute for this, because the value it produces is only used
for the QR2/GT2-lobby socket, never for the address the session dials.

Secondary detail: peer ports *are* refreshed from inbound datagrams — `Net_RecvDatagram` calls the
peer's virtual `+4` with `ntohs(frame->port)` (0x405360 / 0x405369) and `Net_ResolvePeerByAddress`
(0x404B90) scores a port match at 2000 vs 1000 for an IP-only match. So a peer that sends first can teach the
other side its real port; but the first packet still has to be addressed correctly, which needs the
right port in the peer table at session construction. `VERIFIED` for the mechanism, `UNVERIFIED` for
whether the lobby ever learns a non-40445 port.

---

## 5. Verified bind table

### 5.1 Clean start (single instance)

| port | result | object |
|---|---|---|
| 40445 | bound, `0.0.0.0` | `dword_81ECC8` |
| 40447 | bound, `0.0.0.0` | `dword_81ECCC` |
| 40446 | bound later, on demand, `0.0.0.0` | SB / GT2 session |

### 5.2 Second instance, instance 1 idle at the menu

| port | result | object | why |
|---|---|---|---|
| 40445 | **FAIL** | — | no `SO_REUSEADDR`; instance 1 holds the wildcard |
| 40447 | **FAIL** | — | same |
| 40446 | bound at **40447 → FAIL**, **40448 → OK** | SB / GT2 | `+100` loop works, but it is the only thing that walks |

Instance 2 ends up with `byte_80E5E6 = 0` at 0x72467B, and `UI_HandleLANMenu` (0x6631A0) takes the
branch at 0x663421 (`cmp byte_80E5E6, 0` / `jne 0x6634A4`) to the modal at 0x6634A4 —
`"Couldn't open port 40445 or 40447, probably in use by another application."` `VERIFIED`

Even if the modal is bypassed, instance 2 has **no game socket**: both binds failed, so `dword_81ECC8`
was destroyed and set to 0 on the failure path. It cannot send or receive a frame.

### 5.3 Discovery port is a third hard-coded 40446

The LAN entry point pushes `0x9DFE` (40446) as an address at **0x667486** (vtable call `[edx+0x50]`)
and again inside `sub_6688E0` at **0x669B4F** (sockaddr built with `htons(0x9DFE)` for the object
created by `sub_6A8E60`). The SB listen port is the same constant (0x70BD84, 0x70BF1A). `VERIFIED`
(the immediates); the exact GT2/QR2 API behind `[edx+0x50]` is `UNVERIFIED`.

So a host whose QR2 socket walked to 40448 **cannot be discovered**: clients query 40446, and the
advertised `localport` (40448) is only readable by someone who already found the socket. That is the
"retried port that is not advertised" failure mode, in the one place it actually bites.

---

## 6. Own-IP filter — **verdict: it does not exist**

`dword_8F0EA0` (array) / `dword_913F78` (count) have exactly five code references in the whole image:

| address | function | role |
|---|---|---|
| 0x70E220 | `sub_70E090` SB_New | reset count while filling |
| 0x70E263 | `sub_70E090` | `dword_8F0EA0[v22++] = *v23` (fill from `gethostbyname`) |
| 0x70E289 | `sub_70E090` | store the count |
| 0x70F573 | `sub_70F560` | read, to emit `localip0..N` |
| 0x70F676 | `sub_70F560` | loop bound |

Every one of them is *formatting/initialisation*. No receive path reads the array:

* `Net_PacketHandler` (0x70F290) dispatches on `payload[0]` (`;`, `\`, `0xFE 0xFD`, …) and never
  looks at `from->sin_addr`. `VERIFIED`
* `Net_RecvLoop` (0x70E550) does `recvfrom` → `sub_70F290` with no test at all. `VERIFIED`
* `sub_6BE910` (the GT2 `recvfrom` wrapper) has no address test. `VERIFIED`
* `Net_ResolvePeerByAddress` (0x404B90) matches on `IP == peer->ip` and a port compare — it is a
  lookup, not a loopback filter. A non-matching source yields `-1` and the packet is dropped, but a
  peer on 127.0.0.1 matches like any other peer. `VERIFIED`

**Nothing in the receive path filters self-originated packets.** The blocker is the bind, not a filter.
The "Local IP Caching" theory in `format_gamespy.md` is refuted.

---

## 7. Single-instance guards

Both hooks in `Tools/MultiInstanceMod/mod.cpp` target real code. Only the **mutex** is a gate; the
`FindWindowA` hook lands in a branch that the mutex hook already makes unreachable.

| guard | address | evidence |
|---|---|---|
| Mutex `"Rising Kingdoms"` | **0x7299C0 / call 0x7299C9** | `mov off_80DA40, offset Name` (Name = 0x7E41EC `"Rising Kingdoms"`); `CreateMutexA(NULL, FALSE, "Rising Kingdoms")`; `0x7299D4 call GetLastError`; `0x7299DA cmp eax, 0B7h` (183 = `ERROR_ALREADY_EXISTS`); `0x7299E0 jnz ok` |
| Window class `"TermClass"` | **0x7299E2 / call 0x7299E7** | reached only inside the already-running branch: `FindWindowA("TermClass", NULL)` (ClassName = 0x7DF494); `ShowWindow(hwnd, 9)`; `SetFocus`; **`0x729A04 call _exit`** |

`VERIFIED`. Reading:

* The **mutex is the gate**. The mod's `CreateMutexA` hook (unique name per process) makes
  `GetLastError()` something other than 183, so the guard never fires — the `FindWindowA` hook is
  therefore belt-and-braces, not the fix.
* `FindWindowA("TermClass")` is a *courtesy*: restore and focus the copy that is already running, then
  quit. It is not an independent check and nothing else in the image calls `FindWindowA`.

Negative results (checked, not present as guards):

* `CreateEventA` — one call site, 0x6A41A0, DirectShow/DirectSound COM init.
* `CreateFileMappingA` — 0x6018D0 (asset file mapping) and 0x72F1F7 (DirectShow filter file).
* No `OpenMutexA`, no `GlobalAddAtomA`, no `LockFile`, no `SetPropA` import at all.
* Registry: `sub_729200` only *writes* `InstallPath` and `Version` under
  `SOFTWARE\Haemimont Games\Rising Kingdoms[ demo]`. Not a guard.
* `"HMVM Mutex"` (0x7DF4A0) is dead .rdata adjacent to `ClassName`; its only reference is the
  initialiser of `off_80DA40` (0x80DA40), which `App_Run` immediately overwrites.

De-facto second guard: the 40445/40447 bind (§5.2). That is the one that actually enforces "one copy".

---

## 8. Minimal change for instance 2

### 8.a Pure memory patch — **not possible**, and the popular one is a dead end

| address | value | effect |
|---|---|---|
| 0x0080E5E6 | `1` | re-opens the LAN menu (it is already `1` in the image; the engine clears it at 0x72467B). Cosmetic only: instance 2 still has no game socket. |
| 0x0080D9D4 (`hostshort`) | 40545 | moves instance 2's bind — **breaks the match**, §4 |
| 0x0080D9D8 | 40547 | same |
| 0x70BD84 / 0x70BF1A / 0x667486 / 0x669B4F | 40546 | keeps the QR2/GT2 constants consistent — still does not help |

Port shifting **cannot** work: the port to dial the host is the same global that instance 2 uses for
its own socket (`0x406632`), so instance 2 would dial `host:40545`. There is no address/port pair a
launcher can patch into instance 2 that makes both instances reachable, because the game has exactly
one address per peer and no way to configure it.

### 8.b Hook — the smallest change that can actually work

The instances must differ in **address, not port**. Keep 40445/40446/40447 identical on both sides
and give each copy its own loopback alias:

```
instance 1 → 127.0.0.1     instance 2 → 127.0.0.2
```

1. **`bind` hook** (IAT slot `ws2_32!bind` at **0x7AA460**, thunk 0x70E448/0x40589E/0x4059A3 all
   funnel through it). In the wrapper: if `sa_family == AF_INET` and `addr == 0.0.0.0` and
   `port ∈ {40445, 40446, 40447 (+retry range)}`, replace `addr` with the instance's alias.
   Both copies must bind a *specific* address — leaving instance 1 on `0.0.0.0` makes instance 2's
   specific bind fail with `WSAEADDRINUSE`, and turning on `SO_REUSEADDR` instead makes Windows
   deliver unicast to only the last binder, which is worse. `VERIFIED` blocker semantics (no
   `SO_REUSEADDR` on either socket, §1); the "last binder wins" delivery rule is OS behaviour and
   `UNVERIFIED` here.
2. **`sendto` hook** (IAT slot at **0x7AA458**). Duplicate the LAN query: when the destination is
   `255.255.255.255:40446`, also send the same buffer to the *other* instance's alias on 40446.
   A `255.255.255.255` broadcast does not loop back to a socket bound to `127.0.0.x`, so without
   this the two copies never discover each other. This is the only part of the old
   `format_gamespy.md` "Proposed Fix" that survives scrutiny.
3. No `gethostname`/`gethostbyname` hook is required: `localipN` is informational; the QR2 client
   keys servers off the reply packet's **source address**, which will already be the alias. Marked
   `UNVERIFIED` — the client-side QR2 parse was not traced to the point of proving it ignores
   `localipN`.

What must differ between instance 1 and instance 2: **exactly one value, the bind alias**
(`127.0.0.1` vs `127.0.0.2`), plus the mirrored `sendto` target. Ports must stay identical.

### 8.c Config — none

No `Config.ini` key controls a port. Searched: no port-named string literal in the image; the
`ConfigIni_GetInt` calls in `NetSession_Construct` (0x4063DE–0x40652F) read only tick tuning
(`a1+1000`, `a1+1004`, `dword_8F35B8`, `dword_8091B4…8091D0`, and two flags), plus
`ConfigIni_GetString("Editor","LastMap")` elsewhere. `SDK/docs/net/tuning-config.md` is the full list.
`VERIFIED` by string scan: the only `port`-ish literals in the image are the QR2 protocol keys
`localport` (0x7E2150) and `publicport`.

---

## 9. Corrections to earlier notes

| earlier claim | status |
|---|---|
| `Net_BindSocket` retries `+100` | **true** — 100 attempts, `port..port+99` (0x70E3BE, 0x70E456) |
| `Net_BindSocket` converts `127.0.0.1` to `0.0.0.0` | **true** — 0x70E428–0x70E438 |
| retried port is remembered but not advertised | **false** — written back at 0x70E4B1, becomes `localport` |
| `Net_StartupPortCheck` binds *temporary* sockets and closes them | **false** — they stay bound for the whole process and *are* the game sockets |
| it tests 40445 and 40447 | **true** — 0x405877 / 0x40597C |
| "the `+100` retry is a fallback for the LAN menu" | **false** — the retry belongs to 40446 only; the 40445 bind gets a single attempt |
| GameSpy discards packets from the machine's own IPs | **false** — `dword_8F0EA0` is write-only on the receive side |
| `network.md` §1 says the RUDP layer runs over `UDP :40447` | **wrong** — it runs over `dword_81ECC8` = **:40445** (0x404242); 40447 is the GT2 master channel |

---

## 10. Open / unverified

* What exactly rides on 40447 (registered for GT2 packet type 8 at `sub_6BAA90`); the data path is
  not needed for a LAN match but the socket must still bind, so the startup check fails without it.
* Whether the lobby ever conveys a non-40445 peer port (matters only for §4's footnote).
* Windows unicast delivery when two sockets are bound to the same port with `SO_REUSEADDR` — not
  exercised by the game (nothing sets it on sockets 1–3) and not tested here.
* The GT2/QR2 API behind `[edx+0x50]` at 0x667486 (sets the LAN address object to port 40446).
