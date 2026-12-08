# J3 — Who reads the game sockets, and when

Binary `D:\Dev\RK\ReverseEngineering\ida\recover\RK.exe` (image base 0x400000). All addresses are VAs.
Evidence is IDA Hex-Rays pseudocode + disassembly. Anything not proven is
marked **UNVERIFIED**.

---

## 0. Short answer

* **40447 (`dword_81ECCC`) is read by exactly one function: `sub_6CC8B0` (0x6CC8B0)**,
  reached from its FD_READ handler `sub_6CC770` (0x6CC770), which is `vtable[+4]`
  of the 0xE4-byte "game transport" object (class vtable `off_7DF510`).
* That transport is **created only by `sub_6CCF20(dword_81ECCC)` (0x6CCF20)**,
  which is called from `sub_6708E0(mode==2)` (0x6708E0) and `sub_6709B0` (0x6709B0),
  i.e. from the **"join / start match"** paths (`sub_6712E0` 0x6712E0,
  `sub_6BCD60` 0x6BCD60) — **not from the lobby**.
* The lobby (host/announce/join-list) works entirely on **40445 (`dword_81ECC8`)**:
  `sub_6BD0A0` (0x6BD0A0) reads 351-byte datagrams from `*(this+8) == dword_81ECC8`
  and **explicitly ignores FD_READ for any other socket object** (`if (*(_DWORD*)ev == *(this+8))`).
* FD_READ fires without a read because the reactor (`sub_6BDBF0` 0x6BDBF0) **consumes**
  the event with `WSAEnumNetworkEvents` and then hands it to the socket object's
  owner; if the socket object has no owner (`+0x10 != 1`) the delivery helper
  `sub_6BFA90` (0x6BFA90) returns -1 and the datagram is never read. The event is
  already cleared, so it is lost.

---

## 1. The socket wrapper class (all game sockets go through it)

Every game socket is a 0x3C-byte object:

| off | meaning | set by |
|---|---|---|
| +0x08 | type byte (1 = "connectable", 2 = accepted) | `sub_6BE220` 0x6BE220 |
| +0x0C | **enabled WSAEventSelect mask** | `sub_6BEB80` 0x6BEB80 |
| +0x10 | handler kind (0 = none, 1 = object, 2 = fn ptr) | `sub_6BE220` (0), `sub_6BEBE0` (1), `sub_6BEC00` (2) |
| +0x14 | handler object / fn pointer (the "owner") | `sub_6BEBE0` 0x6BEBE0 |
| +0x18 | handler context | `sub_6BEBE0` |
| +0x1C | reactor registration id | `sub_6BE220` |
| +0x20 | `SOCKET` | `sub_6BE220` (`WSASocketA`) |
| +0x24 | `WSAEVENT` | `sub_6BE220` (`WSACreateEvent`) |
| +0x28 | closing flag | `sub_6BEC20` |

`sub_6BE220` creates the socket, sets `SO_*`, creates the event and registers the
object with the global reactor `dword_913C04`. It sets **+0x10 = 0** and never sets
+0x14 — a fresh socket object has **no owner**.

### The reactor

`dword_913C04` is a fixed-slot event table (class vtable `off_7DEB34`):

| slot | function | role |
|---|---|---|
| +0x00 | `sub_6BD6E0` | dtor |
| +0x08 | `sub_6BF620` 0x6BF620 | `Register(handlerObj, ctx) -> slot` |
| +0x0C | `sub_6BF700` 0x6BF700 | `Unregister(slot)` |
| +0x10 | `sub_6BF720` 0x6BF720 | `Deliver(slot, ev)` → `handler->vtable[+4](ev)` |
| +0x14 | `sub_6BDBF0` 0x6BDBF0 | **the pump** |

`sub_6BDBF0` is the **only** caller of `WSAEnumNetworkEvents` in the binary
(site 0x6BDC8F). Per signalled socket it does:

```
WSAEnumNetworkEvents(obj+0x20, obj+0x24, &netevents);      // 0x6BDC8F  clears the event
if (obj->mask & 0x10 && netevents & FD_CONNECT) post 0xD000004
if (obj->mask & 0x08 && netevents & FD_ACCEPT ) post 0xD000003
if (obj->mask & 0x01 && netevents & FD_READ   ) post 0xD000009   // <-- 218103817
if (obj->mask & 0x02 && netevents & FD_WRITE  ) post 0xD00000A
if (obj->mask & 0x20 && netevents & FD_CLOSE  ) post 0xD000005
```

Posting = `sub_6BF720` → `registeredHandler->vtable[+4](ev)`. For a socket object
that handler is itself, `vtable[+4] = sub_6BE600` (0x6BE600):

```
mov eax,[ecx] ; jmp [eax+0x38]        ; -> sub_6BFA90 (0x6BFA90)
```

`sub_6BFA90` (0x6BFA90, disassembled):

```
movzx eax, byte [ecx+0x10]      ; handler kind
dec eax / jz  -> kind==1
   cmp [ecx+0x14], ecx  / jnz -> jmp [[ecx+0x14]+4]   ; owner->vtable[+4](ev)
   else ret -1
kind==2 -> call [ecx+0x14]
kind==0 -> ret -1               ; <-- event silently dropped
```

So the decisive flag for "is there a reader" is `socketObj+0x10 == 1` and
`socketObj+0x14 != 0`.

---

## 2. Every socket receive-API call site

`WSARecv` is not imported/used. `recv` is used only on **connected TCP** sockets
(a different subsystem from the UDP game transport).

### 2.1 `recvfrom`

| call site | function | socket read | object |
|---|---|---|---|
| 0x6BE9FC | `sub_6BE910` (0x6BE910) | `*(this+0x20)` | **generic**: any wrapper object; the only UDP reader used by the game transport |
| 0x6BEA2D | `sub_6BE910` | `*(this+0x20)` | retry after WSAECONNRESET |
| 0x6F782D | `sub_6F77F0` (0x6F77F0) | global `s` (0x8EFAEC) | 64-byte LAN probe/ping socket |
| 0x70DD74 | `sub_70DD20` (0x70DD20) | `dword_80DE38` (0x80DE38) | 32-byte LAN announce listener (`sub_70D650` binds it) |
| 0x70E590 | `sub_70E550` (0x70E550) `Net_RecvLoop` | `a1[0]` (`*a1`) | 255-byte, dispatches `sub_70F290` |
| 0x7102F1 | `sub_7102B0` (0x7102B0) | `a1[8]` | 2047-byte, peer table on `this` |
| 0x712661 | `sub_712620` (0x712620) | `*(this+0x4AC)` | 1499-byte, creates peers on unknown source |

### 2.2 `WSARecvFrom`

| 0x6BE990 | `sub_6BE910` (0x6BE910) | `*(this+0x20)` | overlapped branch, taken when `*(this+0x0C) & 0x40` |

### 2.3 `recv` (TCP only)

| 0x70041F | `sub_700380` | `*(this+0)` |
| 0x712531 | `sub_712500` | `*(this+0x4AC)` |
| 0x714943 | `sub_7148F0` | arg `s` |
| 0x71EFA4 | `sub_71EEC0` | global `fd` (0x914190) |
| 0x71F889 | `sub_71F7F0` | global `fd` |
| 0x71FA6A | `sub_71FA50` | global `fd` |
| 0x721363 | `sub_721320` | `*(this+0x44)` |

None of the seven TCP readers touches the 40445/40447 UDP sockets.

**Conclusion:** the only entry point through which 40445 or 40447 can be read is
`sub_6BE910`, reached either from `Net_RecvDatagram` (0x405260) or from
`sub_6CC8B0` (0x6CC8B0).

---

## 3. The two sockets

Created once in `sub_4057E0` (0x4057E0), called from `sub_7245B0`:

```
dword_81ECC8 = <wrapper>;  bind(INADDR_ANY, hostshort)       // 0x40587E..0x4058B7
dword_81ECCC = <wrapper>;  bind(INADDR_ANY, dword_80D9D8)    // 0x405993..0x4059D2
```

Both are statically-initialised constants (no writer xrefs exist):

* `hostshort`   @ 0x80D9D4 = **0x9DFD = 40445**
* `dword_80D9D8` @ 0x80D9D8 = **0x9DFF = 40447**

Observed masks corroborate the mapping:

| socket | observed mask | only code that sets it |
|---|---|---|
| 40445 = `dword_81ECC8` | 0x01 | `NetConn_Construct` 0x40425B → `sub_6BEB80(.., 129)`, `sub_670810` 0x670896 → `sub_6BEB80(.., 1)` |
| 40445 = `dword_81ECC8` | 0x23 | `sub_6BCBF0` 0x6BCCB8 → `sub_6BEB80(.., 35)` |
| 40447 = `dword_81ECCC` | 0x3B | `sub_6CBBE0` 0x6CBD76 → `sub_6BEB80(.., 59)` (only site), and `sub_6CBFA0` 0x6CBFA0 hardcodes 59 |

`sub_6BEB80` (0x6BEB80) masks the requested value to
`FD_READ|FD_WRITE|FD_CLOSE|FD_CONNECT|FD_ACCEPT`, so `59 = 0x3B` enables FD_READ —
which is exactly why Winsock signals the event.

---

## 4. Who reads 40447, and when the condition first becomes true

### The reader

```
sub_6CC770 (0x6CC770)                       ; vtable[+4] of the 0xE4 transport
    if (ev->code == 0xD000009)              ; FD_READ, 0x6CC777
        do { esi = this[+0xAC] ? this[+0xAC] : this;  // 0x6CC790
             al = sub_6CC8B0(); } while (al);
    else this->vtable[+0x38](ev);

sub_6CC8B0 (0x6CC8B0)
    v2 = (this[+0xAC] ? *(this[+0xAC]+0x34) : *(this+0x34));   // 0x6CC8EC
    v2->vtable[+0x1C](v2, buf, 396, &len, &from, 0);           // 0x6CC8F6
        -> sub_6BE910 -> recvfrom / WSARecvFrom on *(v2+0x20)
```

`this+0x34` is field `obj+52` — for the 40447 transport that is `dword_81ECCC`
(set in `sub_6CBBE0`, see below). Buffer is 396 bytes.

### The creation condition

```
sub_6CCF20(dword_81ECCC)  (0x6CCF20)
    -> sub_6CBBE0(obj, dword_81ECCC, a3=0, a4=1)   (0x6CBBE0)
         sub_6BE220(2, obj, 2, 0)                  ; own (vestigial) socket
         obj[+0xAC] = 0
         obj[+0x34] = dword_81ECCC
         (*dword_81ECCC->vtable[+0x34])(dword_81ECCC, obj, 0)  ; 0x6CBD6? attach obj as owner
         (**dword_81ECCC->vtable[+0x2C])(dword_81ECCC, 59)     ; 0x6CBD76 WSAEventSelect 0x3B
```

Callers of `sub_6CCF20`:

* `sub_6708E0` (0x6708E0) when its argument is **2** — `vtable[+0x18]` of the game
  object (class vtable `off_7DA5E8`), i.e. "get the game transport".
* `sub_6709B0` (0x6709B0) — called from `sub_6712E0` (0x6712E0), the
  "connect to game / network problem" routine (`sub_6712E0` callers:
  `sub_66FC60` 0x66FC60, `App_RunFrontEnd` 0x7280A0).

`sub_6BCD60` (0x6BCD60, `vtable[+0x10]` of the same game object — the *join* verb)
also calls `(*a1->vtable[+0x18])(a1, 2)` at 0x6BCDB0 and caches it in `a1+0x24`.

### When it first becomes true

**Not during the lobby.** First true when the game object enters its
join/start-match flow:

1. `sub_6708E0(2)` or `sub_6712E0` → `sub_6CCF20` builds the transport; or
2. `sub_6BCD60` (join) → `vtable[+0x18](.., 2)`.

The host/listen verb `sub_6BCBF0` (0x6BCBF0, `vtable[+0x08]`) does **not** create a
transport; it only creates/uses `a1+0x20` (the 351-byte LAN announce socket) and
sets mask 0x23.

This is the important asymmetry: **40447 has a reader only after a match/join
transport exists; the lobby never installs one.**

---

## 5. Why FD_READ fires and nothing is read

Chain, all verified except where marked:

1. `sub_4057E0` binds `dword_81ECCC` to 40447 at startup — the socket exists and
   receives LAN datagrams from the whole match, lobby included.
2. Somebody applies `WSAEventSelect(.., 0x3B)` to it, so Winsock latches FD_READ
   on the socket's `WSAEVENT`.
3. `sub_6BDBF0` (the reactor pump) calls `WSAWaitForMultipleEvents` →
   `WSAEnumNetworkEvents(40447, evt, &ne)` — **this clears the event**. 65+
   calls means the pump is running and consuming the readiness each time.
4. Emulation of the FD_READ branch: `(obj+0x0C & 1) && (ne & FD_READ)` →
   `sub_6BF720(reactor, slot, ev)` with `ev->code = 0xD000009` and
   `ev->sender = socketObj`.
5. `sub_6BF720` → `socketObj->vtable[+4]` = `sub_6BE600` → `jmp [eax+0x38]` →
   **`sub_6BFA90`**.
6. `sub_6BFA90` forwards to `*(socketObj+0x14)->vtable[+4]` **only if
   `*(socketObj+0x10) == 1`**. Otherwise it returns -1 and the datagram is
   dropped.

So the "FD_READ but no read" state is: **the reactor sees and clears the event,
and the delivery helper has no owner to forward it to.** There is no second,
select-based reader anywhere: `sub_6BE910` is the only UDP read primitive and it
is only ever reached through an owner callback.

### Two owner states that both drop the event

* `socketObj+0x10 == 0` (never attached — the state `sub_6BE220` leaves).
* owner attached but not the transport: the lobby handler `sub_6BD0A0`
  (0x6BD0A0) begins with

  ```
  if (*(_DWORD*)ev == *(this+0x8))          // sender == dword_81ECC8 (40445)
  {   if (this[+0x14] == 1 && code == 0xD000009) { read 351 bytes ... }
      else if (code == 0xD00000A) { sendto ... } }
  else if (this[+0x14] == 3) { switch(code) { ... no 0xD000009 case ... } }
  ```

  i.e. it reads **only** its own socket and has no FD_READ case at all in the
  "joining" state.

### Caveat / open point

`sub_6CBBE0` sets the 0x3B mask and attaches the transport in the *same* branch,
so a strict reading of the code says "0x3B present ⇒ owner is the transport ⇒
`sub_6CC8B0` runs ⇒ recvfrom appears". The runtime shows 0x3B **and** zero recv
calls, so one of the following is true and must be confirmed at runtime:

* **(a)** the owner attach was overwritten/cleared after `sub_6CBBE0`
  (`sub_6BEBE0(v, 0, 0)` is reachable from the transport dtor
  `sub_6CC1D0` 0x6CC1D0, which leaves `+0x10 == 1` and `+0x14 == 0`);
* **(b)** the 0x3B belongs to the transport's **own** socket (`obj+0x20`, set by
  `sub_6CBFA0` which hardcodes 59) while `dword_81ECCC` itself keeps mask 0;
  i.e. two different sockets are involved and only one shows port 40447;
* **(c)** the transport object was created and then torn down
  (`sub_6CC1D0`), leaving the socket registered and event-selected but read-less.

**UNVERIFIED.** Settle it with three breakpoints in the live process:

| address | read | expected |
|---|---|---|
| 0x6CC770 | `[ecx]` vtable, `[esp+4]` ev | hit at all? |
| 0x6CC8B0 | `[esi+0x34]` | should be `dword_81ECCC` |
| 0x6BFA90 | `byte [ecx+0x10]`, `dword [ecx+0x14]` | `1` / non-null when 40447 fires |

If `0x6BFA90` sees `[ecx+0x10] == 0` for the 40447 wrapper, cause (a)/(c) is
confirmed and the fix is "attach the transport (or a dedicated 40447 reader)
before the lobby, not only at match start".

---

## 6. Is the join *supposed* to arrive on 40447?

**No — during the lobby, 40447 is not the join port.**

* All lobby traffic runs on **40445**: `sub_670810` (0x670810) builds the lobby
  object, stores `dword_81ECC8` at `obj+0x20`, attaches itself as owner
  (`0x6708B7`) and sets mask 1 (`0x670896`). `sub_6BD0A0` then reads 351-byte
  datagrams from `dword_81ECC8` and sends 351-byte announces on FD_WRITE.
* 40447 is bound at startup but has **no WSAEventSelect and no owner** until the
  match transport is created. During the lobby it is effectively a *reserved*
  port, not a listener.
* 40447 is the port the **game transport** uses (`sub_6BCD60` binds the transport
  to `dword_80D9D8` at 0x6BCE47/0x6BCE91 via `vtable[+0x08]`, which forwards to
  the wrapped socket through `sub_6CC0A0` 0x6CC0A0).

Consequence: if the joiner is sending its join request to **40447**, the host
will not answer it in the lobby — that port is only serviced after a match
transport exists. If the joiner is sending to 40445, `sub_6BD0A0` handles it.

**This is the actionable finding for the fix.**

---

## 7. Where the "connection object" is created

Three layers, three objects:

| object | size | ctor | created by | reads |
|---|---|---|---|---|
| `NetConn` | 0x160 | `NetConn_Construct` 0x404150 | `NetSession_Construct` 0x406530 (`NetConn_Construct(v38,&v73,1)`) | `dword_81ECC8` (40445) via `a1[75]` = `+0x12C`, `Net_RecvDatagram` |
| game/lobby object | ~0x228+ | `sub_670810` 0x670810 | game object factory (`sub_6712E0`/`sub_66FC60`) | `dword_81ECC8` (40445) via `sub_6BD0A0` |
| game transport | 0xE4 | `sub_6CBBE0` 0x6CBBE0 | `sub_6CCF20` 0x6CCF20 ← `sub_6708E0(2)` / `sub_6709B0` | `dword_81ECCC` (40447) via `sub_6CC8B0` |

`NetConn_Construct` (0x404150) at 0x404239–0x40425B:

```
a1[75] = dword_81ECC8;                       // +0x12C, the socket Net_RecvDatagram uses
(*dword_81ECC8->vtable[+0x34])(dword_81ECC8, a1, 0);   // attach NetConn as owner
(*a1[75]->vtable[+0x2C])(a1[75], 129);                 // WSAEventSelect mask 1
```

and `Net_RecvDatagram` (0x405260) reads `*(a1+0x12C)`'s `vtable[+0x1C]` =
`sub_6BE910`. `Net_RecvDatagram` has exactly one caller: `sub_405200` (0x405200),
itself called only from `sub_405380` (0x405380), the `NetConn` event handler
(vtable `off_7B7DFC`, entry +4) when `ev->code == 0xD000009`.

---

## 8. Summary of what to change (not applied — read-only task)

1. 40447 must have a reader **before** the lobby, or the joiner must be told to
   use 40445. Currently `sub_6CCF20`/`sub_6CC8B0` — the only 40447 reader — is
   armed exclusively by the match/join path.
2. Alternatively make `sub_6BD0A0` handle FD_READ for `dword_81ECCC` as well; it
   currently early-outs on `*(_DWORD*)ev != *(this+0x8)`.

---

## 9. Verified vs unverified

**Verified (address + decompile/disasm):** socket object layout and all field
offsets; `sub_6BDBF0` as sole `WSAEnumNetworkEvents` caller; the FD_* → 0xD0000xx
mapping; `sub_6BE600` → `sub_6BFA90` → owner dispatch; `sub_6BFA90`'s
`+0x10 == 1` gate; the complete `recv`/`recvfrom`/`WSARecvFrom` site list; socket
port constants 40445/40447; `sub_6CC8B0` as the only 40447 reader; `sub_6CCF20`
as its only creator; `sub_6BD0A0` reading only `dword_81ECC8`.

**Unverified:** which of (a)/(b)/(c) in §5 produces the observed 0x3B-plus-no-read
state; the exact reactor slot capacity behaviour when full
(`sub_6BF620` returns -1); whether the observed process is the host or the
joining client.
