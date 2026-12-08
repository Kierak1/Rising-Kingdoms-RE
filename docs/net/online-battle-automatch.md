# Online Battle automatch — limits, maps, OpenSpy

Status: research only, 2026-12-08. No game or mod changes.

## 1. Flow

`MainMenu → Multiplayer (0x1002) → OnlineBattle (0x1010)` opens the GameSpy
login (`OB_LOGIN.INI`, `0x65F140`). After login the Online Battle lobby is
`OB_LOBBY.INI` (`0x65B520`, vtable `0x7D8BA0`). **Play Game** opens
`OB_AUTOMATCH.INI` — "Start New Online Battle" — implemented by
`CVXUIAutomatch` (`OnCreate 0x656C10`, vtable/data `off_80A0A0`). Its Play Game
button creates `CVXUIAutomatchProgress` (`0x657E90`, OnEvent `0x6580B0`), which
calls the GameSpy session (`dword_913E58`) method `+156` (0x9C) with the
matchmaking request. `+160` (0xA0) cancels it.

Live check (OpenSpy account, 2026-12-08): login succeeds, the lobby lists the
player, and the automatch dialog opens. The GameSpy logo in these screens is
legacy art; the patched build talks to `openspy.net`.

## 2. Game types and 3v3/4v4

`CVXUIAutomatch::OnCreate` fills the game-type combo (`0x1021`) with exactly:

| index | string | locale id |
|---|---|---|
| 0 | 1 vs 1 | `0x2912590` |
| 1 | 2 vs 2 | `0x2928975` |

The map combo (`0x1022`) is filled from `DATA\VXCONST.INI [Automatch]
Maps1vs1` / `Maps2vs2` plus the special `Any map` entry (`0x2938795`).
Live: the dropdown shows `Any map`, `(2) Mirror`, `(2) Tribal Conflict`,
`(2) Volcano`, `(2) Snake River`, `(4) Far Central` for 1v1.

`Tools\MatchmakingMod` is an existing prototype for this screen: it hooks
`0x657004` (immediately after the stock 2v2 block, `0x656F33..0x657003`) and
adds "3 vs 3"/"4 vs 4" combo items. It is a code cave with a MessageBox and
reuses locale id `0x2928975`, so it is not production-ready and is not
integrated into `RK_OpenSpyMod`.

Adding the combo items is not enough. The hard start gate is
`CVXUIMultiplayerLobby_OnStartGame` (`0x659200`):

```c
if (2 * (*(DWORD *)(lobby + 108) != 0) + 2
        != Lobby_BuildGameDescriptionFromPlayers(&desc))
    return session->vtable[+160]();   // cancel matchmaking
```

That expects **2 or 4 players**. A 3v3 (6) or 4v4 (8) game reaches this check
with 6/8 and is cancelled. The `+108` field is the game-type flag (0 = 1v1,
nonzero = 2v2); it has no 3v3/4v4 value.

The game-type index also selects the map list in the automatch OnEvent
(`sub_657720`): index 0 uses the 1v1 list, anything else uses the 2v2 list.
3v3/4v4 would reuse the 2v2 maps until that is changed.

The matchmaking request goes to the GameSpy/OpenSpy service and carries the
game type/map/max-player description. The service must accept and group 6/8;
unmodded clients cannot see or understand new game types. That service-side
behaviour is unverified.

**Verdict:** possible as a real code mod (clean automatch hook + start-gate
patch + map-list selection + max-player/game-description changes), not an INI
edit. High risk until two modded clients are tested through OpenSpy. The
custom-game/Host-in-OpenSpy path is the easier route for 3v3/4v4: it uses the
same engine and map transfer but not the 2/4-player automatch gate.

### 2b. Custom-game path (recommended for 3v3/4v4)

`MPGAMEMENU.INI` is the custom-game host lobby (`sub_666170`, vtable
`0x7D9C90`). Unlike the automatch screen it already has:

- **8 player rows** `P1..P8`, each with player type, name, AI race and a
  **team combo** (`TeamCombo_P1..P8`);
- `MapName` map combo (`0x9010`) and `Start` (`0x9006`);
- per-player `TransferProgress_P2..P8` controls — the map-upload progress.

`sub_6688E0` is this screen's OnEvent. The Start case is control `0x9006`; it
does not contain the `2 * (gameType != 0) + 2 == players` check. That check is
in the separate Online Battle lobby (`CVXUIMultiplayerLobby_OnStartGame`,
`0x659200`), reached only through the automatch queue.

So 3v3/4v4 does not need a new game type in this path: put 6 or 8 players in
the eight slots and set their team combos (3/4 per team), then Start. The host
reaches this lobby through the MP-menu **Host in OpenSpy** button (HostGS,
`0x1001`), which is the QR2 host path. `Tools\MatchmakingMod` (automatch
`0x657004`) is not involved.

The `MapName` combo is the custom-game map selection (not the automatch
`Maps1vs1`/`Maps2vs2` pool), and the built-in upload sends the host's map to
joining clients. The host still needs the map and TCP 40446 reachable; the
clients download it automatically.

**Live verified (2026-12-08):** **Host in OpenSpy** opens this 8-slot lobby
directly (no login prompt), with `(8) Total Chaos` selected. While the lobby was
open, `openspy.net/server-list/riskingdoms` showed:

```
Kierak | 1 / 8 | openstaging | scenarios/(8) total chaos
```

So OpenSpy's QR2 host/listing path works for a custom game. **Caveat:** the
advertised Host IP was the Radmin VPN adapter address (26.61.25.118), not the
Wi-Fi/public IP; the server list is therefore reachable only to peers on the
same Radmin network. Public joinability requires the VPN adapters to be
disabled (so the game binds the Wi-Fi/public adapter) plus router forwarding of
40445/40446/40447 TCP+UDP. The remaining unknown is client join/start over the
internet (NAT traversal and the map upload with a client that lacks the map).
That is a clean two-client test and does not require patching the automatch
gate.

The custom-game map combo lists the shipped multiplayer scenarios, including
player-count variants: `(2) ...`, `(3) Darkling Utopia` / `(3) Enchanted Lands`,
`(4) ...`, `(5) Trial of the Gods`, `(6) Dark Quartz` / `(6) Mercenaries`, and
`(8) Dragon Nest` / `(8) Total Chaos`. 3v3 fits the 6-player maps and 4v4 the
8-player maps; every entry is selectable. The host can add AI through the
player-type button and assign Team 1..4 through the per-player team combo.

## 3. Maps

The automatch map pool is a fixed config list, not an enumeration of installed
maps (`DATA\VXCONST.INI:601-613`):

```ini
Maps1vs1 = 5   ; (2) Mirror, (2) Tribal Conflict, (2) Volcano,
               ; (2) Snake River, (4) Far Central
Maps2vs2 = 4   ; (4) Far Central, (4) Abyss Battle,
               ; (4) Blood Clans, (4) Hexagon
```

`Any map` is a preference meaning "no preference in this pool", not "any map
on disk". To allow more maps, add entries to these lists or hook the combo
fill; the map must be a valid multiplayer scenario.

The game has a built-in **host → client map upload**. In the MP game handler
`sub_6688E0` (event `0x1C000001`), the host builds a `<map>.upload` name,
opens the transfer on TCP **40446** (`htons(0x9DFE)`, `sub_6A8E60`), and sends
the compressed map. The client decompresses it; status/errors are handled in
`sub_66CFC0` (client: "The host has closed the map upload connection", "Error
while decompressing tha map data", "partially downloaded map file") and
`sub_66D190` (host). The lobby chat warns to open **40445, 40446 and 40447
(TCP and UDP)**.

Consequences:

- A joining player does **not** need the map preinstalled; the host uploads it.
- The host must have the map, the game copy must be writable, and TCP 40446
  must be reachable (port forward / firewall).
- The transfer is part of the MP game join path (custom and Online Battle
  games use the same MP game screen after a match is formed); it was not
  runtime-tested here with a deliberately missing map.
- Mods/scripts are still a separate requirement; map transfer does not
  distribute gameplay mods.

## 4. OpenSpy

- `https://openspy.net/supported-games` lists **Rising Kingdoms / PC /
  Playable**.
- `https://openspy.net/server-list` lists **QR2 game servers**. Before hosting,
  its data source
  `https://openspy-website.nyc3.digitaloceanspaces.com/servers.json` had 48
  games and no `riskingdoms` entry.
- After **Host in OpenSpy** created the 8-slot lobby, the same data source
  listed `riskingdoms` with 1 server/1 player, and
  `openspy.net/server-list/riskingdoms` showed `Kierak | 1 / 8 | openstaging |
  scenarios/(8) total chaos`. QR2 host registration/listing is therefore
  working.
- The advertised Host IP matched the **Radmin VPN** adapter (26.61.25.118),
  not the Wi-Fi/public IP; the country in the web list is the VPN range's
  geolocation. The listing is discoverable but not reachable from the open
  internet. Radmin/Tailscale peers can use it; public hosting needs the VPN
  adapters disabled and the ports forwarded.
- The Online Battle lobby is a GameSpy **Presence (GP)** room: login and player
  presence work, but it is not a QR2 server, so it cannot appear on the
  server-list site. To appear, host a QR2 game (Custom Game / Host in OpenSpy)
  and keep 40445/40446/40447 reachable.
- The patched hosts cover `gpcm` (login), `gpsp`, `peerchat`, `gamestats`, and
  the `%s.available` / `%s.master` / `%s.ms%d` QR2 names. Login is proven;
  QR2 host registration and the automatch service are not.
- The automatch "Play Game" was opened but not run to completion (one player).
  Whether OpenSpy's matchmaking service groups players for this game remains
  the open end-to-end test.

## 5. Summary

| question | answer |
|---|---|
| 3v3/4v4 in Online Battle? | Code mod possible; 2/4-player start gate is a hard blocker; service grouping unverified; MatchmakingMod is a UI-only prototype. |
| 3v3/4v4 without automatch? | **Yes** — use the Custom Game lobby (`MPGAMEMENU.INI`, 8 slots + team combos, Start `0x9006`) hosted via **Host in OpenSpy**; no 2/4 gate. OpenSpy QR2 listing is the remaining test. |
| Any maps? | Extend `VXCONST.INI` map lists; `Any map` only means no preference within the pool. |
| Do clients need the map? | No — host uploads it over TCP 40446; host needs it and the port must be open. |
| Does OpenSpy work? | Login/lobby work; a **Host in OpenSpy** custom game registers and appears on the QR2 server list (`Kierak 1/8`, 8-player map). The advertised address was the Radmin VPN IP, so public join is unproven; VPN peers only. |
