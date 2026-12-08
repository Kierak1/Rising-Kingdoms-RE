# Host 40447 accept/drain fix (2026-11-02)

> **Historical (2026-12-08):** `src/lanloopback.cpp` and the relay were removed
> from `RK_DeterminismMod`; the mod is now desync-only.

Status: **fixed and live-verified**. Two instances completed ~101 s / 497–498
lockstep ticks with `DATA RECVD` every tick and no NACK after tick 1.

## Why the host appeared to "never read" 40447

The GT2 pump's read return was inverted in the mod's host timer, not in the engine.

| address | role |
|---|---|
| `0x6CCF20` | host transport setup → `0x6CBBE0` creates the 0xE4 transport, sets `transport+0x34 = dword_81ECCC`, attaches the socket owner, mask 59 |
| `0x6BAA90` | called from the match/join ctor `0x6709B0`; registers the session as the transport event sink and attaches 40445 (mask 8 + listen) |
| `0x6CBB70` | per-datagram connection object, reached from `0x6CC8B0`'s type-1 branch (`0xD000003`) |
| `0x6CBFA0`, `0x6CBBE0` | write the socket wrapper's WSAEventSelect mask at `+0x0C`; the pump's interest byte `*(BYTE*)(v8+12)&1` is that mask |
| `0x6BE910` | returns a `0x6BA460()` error object on any `recvfrom` failure, including `WSAEWOULDBLOCK` |
| `0x6CC8B0` | returns **1 when idle**, 0 only on a hard socket error — the old `pump read -> 0` loop was inverted |

## Why the host exited

The host crash minidump (`instances\P1\logs\13-49-54\ss-minidump.dmp`) shows
`EIP=0x6CC8F6` (`mov eax,[ecx]`, `ECX=0`), `ESI=0x02948818` = the 40447 wrapper
(vtable `0x7DEC00`), whose `+0x14` owner had been reset to itself. The stack is
`rk_determinism+0x28dd` (`PumpHostTransport`, WM_TIMER) → `sub_6CC8B0`. `v2 = *(a1+0x34)`
(or `*(*(a1+0xAC)+0x34)`) was NULL, so `call [v2_vtable+0x1C]` at `0x6CC8F6`
dereferenced zero. The mod's blind 30 ms timer killed the host.

## Mod changes (`Tools/RK_DeterminismMod/src/lanloopback.cpp`)

1. `PumpHostTransport`: validates the owner vtable `0x7DF510`, wrapper vtable
   `0x7DEC00` and non-null `+0x34`; calls the reader only when `FIONREAD > 0`.
   No blind/self calls.
2. `Hooked_WSARecvFrom`: applies the same peer-source spoof as `recvfrom`.
   **This was the match fix** — RUDP reads via `WSARecvFrom`, so frames from
   `127.0.0.x` matched no peer and the session NACKed forever.
3. `Hooked_WSASendTo`: records the last destination and redirects 40447 sends to
   the peer alias.
4. Logging throttled (the client had written a 731 MB log and starved itself);
   40447 frames now log type/seq.

## Live proof

Pids 6916/9772, both `Responding=True` at +20 s and +100 s; P1 alive, no new crash
directory.

```
P1 transport: DATA RECVD tick 1 ... AdvanceTick tick 497 ... DATA RECVD tick 497
P2 transport: AdvanceTick tick 498 ... DATA RECVD tick 497
```

Screenshots: `D:\Dev\RK\ReverseEngineering\evidence\shots\final_manager.png`, `final_p1.png`, `final_p2.png`.

## Remaining risks

- No separate regression for the rare asynchronous/overlapped `WSARecvFrom`
  completion path; the source rewrite only handles synchronous completions.
- The 40445 session (`mask 8`) behaviour is untouched.
- The 30 ms timer remains as a pre-arm drain.
- The IDB comments were added at `0x6CC8B0/0x6CC8F6/0x6CBB70/0x6CBFA0/0x6BE910/0x6BAA90`.
