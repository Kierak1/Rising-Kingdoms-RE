# Private server: architecture and v1 contract

Status: v1 design + global registry, 2026-11-02. Client mod and server manager are built against this file.

## 1. What the engine can and cannot do

`RK.exe` has **no dedicated-server mode**. A match is a player-hosted lockstep session:

* the host player's game listens on UDP **40447** (join/handshake) and **40445** (RUDP lockstep);
* a client always dials `<host-ip>:40447`, regardless of any port advertised in the server list
  (`SDK/docs/net/gt2-lobby-protocol.md` §1);
* after the handshake the game uses `<host-ip>:40445` for the match;
* gameplay is deterministic lockstep: every peer runs the same simulation. Gameplay mods
  must be installed on **every** client, not only on the host.

Consequences for this project:

1. A "server" is a normal game instance running as the host, plus a lobby registry.
2. One public IP can host **one** match at a time. Ports are fixed; there is no per-lobby port.
   Multiple simultaneous lobbies need multiple public IPs or a socket-virtualisation layer
   (not in v1).
3. The server app can run that host instance itself (**dedicated** lobbies) and can also list
   player-hosted lobbies (**registry** lobbies). Both are supported.
4. A player-hosted lobby also needs 40447/40445 reachable from the clients (port forward).

## 2. Components

| component | path | role |
|---|---|---|
| server manager | `Tools/RK_ServerManager` (Rust) | HTTP API + admin page, lobby registry, dedicated host launch/stop, plugin (mod DLL) selection |
| client mod | `Tools/RK_ServerMod` (C++ DLL) | adds a **Servers** button to the Multiplayer screen, lists lobbies, direct-joins the selected host |
| loader | `Tools/RK_InstanceLoader` | loads `rk_server_client.dll` through `rk_instance.ini` |

The game remains unmodified; both components use the same hooks as the existing rig tools.

## 3. Lobby wire format (v1)

`GET /api/lobbies` returns `text/plain`, one record per line, fields separated by `|`:

```
v1|<id>|<name>|<host>|<port>|<map>|<players>|<max>|<state>|<mods>|<mode>|<joinable>
```

* `id` — server-assigned, printable, no `|`.
* `host` — address a client dials. IPv4 literal or DNS name (the client resolves it).
* `port` — informational only; the game always dials 40447.
* `mods` — comma-separated display names, empty if none. Must match on every client.
* `state` — `open` | `starting` | `running` | `closed`.
* `mode` — `dedicated` | `external` | `registered`.
* `joinable` — `1` the server's UDP 40447 probe received a valid GT2 type-3 ACK, `0` no ACK,
  `-` not probed yet (or an old 11-field server). The client treats `-` as unknown and `0`
  as a hard block (NAT message box).

The server strips `|`, CR and LF from every field. Unknown lines are ignored by the client.

`registered` is a player-hosted game that published itself (§6.2). Its `id` and `token`
come from `POST /api/instances`; the client never sends `host`. The server uses the TCP
peer address of the registration request, or `PublicHost` when that peer is loopback.
`players` starts at 1 (the host's own row) and is replaced by each heartbeat.

`/api/lobbies` mutations need `?token=<admin_token>`. The `/api/instances` endpoints are
a separate token scope:

| method | path | meaning |
|---|---|---|
| GET | `/api/health` | `ok` |
| GET | `/api/mods` | `id|name|path` per line; DLL plugins the server can load into a dedicated host |
| POST | `/api/lobbies` | register an external lobby: `name, host, port, map, max, mods` |
| POST | `/api/lobbies/dedicated` | create + start a dedicated host: `name, map, max, bots, mods` |
| POST | `/api/lobbies/<id>/start` | start a stopped dedicated lobby |
| POST | `/api/lobbies/<id>/stop` | stop the dedicated host, keep the record |
| POST | `/api/lobbies/<id>/heartbeat` | external lobby update: `players, map, state` |
| GET | `/api/lobbies/<id>/status` | hex of the host's 351-byte native announce (self-hosted master); 404 until captured |
| DELETE | `/api/lobbies/<id>` | remove the lobby (stops a dedicated host) |
| POST | `/api/instances` | public self-registration: `name, port, map, max, mods`; body `id\|token` |
| POST | `/api/instances/<id>/heartbeat` | `token, players, map, state, name`; refreshes the 35 s timer |
| POST | `/api/instances/<id>/status` | `token, hex`; exactly 351 bytes = 702 hex chars |
| POST | `/api/instances/<id>/unregister` | `token`; removes the row immediately |
| GET | `/api/presence` | all online mod users: `v1\|P<n>\|name\|host\|lobby\|state\|mods` |
| POST | `/api/presence` | public presence registration: `name, mods, state, lobby`; body `P<n>\|token` |
| POST | `/api/presence/<id>/heartbeat` | `token, name, mods, state, lobby`; 35 s timer |
| POST | `/api/presence/<id>/unregister` | `token`; removes the presence row |

Presence states are `menu` | `hosting` | `joining` | `playing`. Presence and instance rows
use separate ids (`P<n>` vs `L<n>`) and separate tokens.

The server probes every lobby's `<host>:<port>` with the 16-byte GT2 type-1 SYN (1 s timeout)
on a 10 s cycle and stores the result in `joinable`. The ACK that proves reachability is a
16-byte type-3 frame whose **ackid is the probe seq**, whose **seq is the host's own counter
(1 on the first ACK)**, and whose checksum is `8*(ackid ^ (host_seq<<10)) ^ 0x73616DF4`
(see `gt2-lobby-protocol.md` §4).

Only `registered` rows accept the instance endpoints; dedicated and external rows return
400. The admin token is not accepted there. The instance token (32 hex chars, returned
once at registration) authorizes only that row: no lobby create/delete, no
`/api/lobbies/<id>/start|stop`. `DELETE /api/lobbies/<id>` with the admin token removes
any row, including a registered one.

A `registered` row with no heartbeat or status upload for more than 35 s is dropped. The
server sweeps every 5 s, so removal lands 35-40 s after the last contact. Dedicated and
external rows never expire.

Responses are `ok` or `err=<text>`; lobby creation returns the new id as the body,
instance registration returns `id|token`. Requests use query parameters, not JSON, so the
C++ client needs no JSON parser.

## 4. Client mod behaviour

1. `VFS_OpenFile` (`0x6A7500`) is hooked. A request for `mpmenu.ini` (also `mpmenunogs.ini`)
   is redirected to the mod's own copy, which replaces the dead GameSpy logo section
   (`[Gamespy]`, id `0x100F`) with a **Servers** button.
   Verified live: the game requests the alias **`menuini/mpmenu.ini`** each time the MP screen
   opens (not at startup); the absolute override path is accepted by the original
   `VFS_OpenFile`. Plain `Text = Servers` renders correctly.
2. The MP screen handler `sub_66FC60` (`0x66FC60`) is hooked. Event
   `nEventType == 0x12345604` with control id `0x100F` opens the lobby browser instead of the
   original GameSpy path. Verified live with both a real mouse click and `WM_APP+100`; both
   carry the same event type/id and reach `0x66FC60`. The original GameSpy branch is in the
   **main-menu** handler `0x6631A0` and is not reached from the MP screen.
3. The browser is a plain Win32 modal window owned by the mod (list box + Refresh/Join/Cancel).
   It fetches `/api/lobbies` and shows name, map, players, state, required mods and
   `not reachable` when `joinable=0`.
4. Join first looks for the lobby host in the game's **native LAN/VPN server list**. If the
   host is there (its 351-byte announce reached the client), the mod selects that row with a
   real mouse click and clicks the native **Join** button. This is required: `sub_670CF0`
   alone skips the GameSpy target setup, so the 40447 join listener never starts and the host
   sees only the 40445 announce.
   If the row is missing, the mod injects the host's 351-byte announce (fetched with
   `GET /api/lobbies/<id>/status`) into its own 40445 socket and rewrites the source to the
   lobby host; the game then adds the native row itself. This is the self-hosted master path
   described in §6.1; it needs no GameSpy service and no VPN. The direct
   `sub_670CF0(inet_addr(host))` call remains as a last fallback and does not set the GameSpy
   target, so it is not relied on.
   If the lobby row says `joinable=0`, the mod refuses the join and shows a modal
   **`Lobby not reachable`** box with `NAT not detected: forward UDP 40445/40447`; the browser
   stays open. `RK_SERVER_IGNORE_NAT=1` is a rig-only test escape (`server_join_test -Relay`).
   The custom browser still lists the server API's lobbies and shows the required mods.
5. Every mod user registers `/api/presence` at game start (unless `RK_SERVER_DEDICATED=1`),
   heartbeats every 10 s, and updates `state`/`lobby` on Host LAN (`hosting`) and browser Join
   (`joining`). Host LAN also captures the last 351-byte type-9 browse request; after the host
   lobby is armed the mod replays it to its own 40445 alias (`RK_INSTANCE=2` -> 127.0.0.2,
   otherwise 127.0.0.1) so a solitary host emits and uploads its 351 row without a LAN browser.
6. Leaving the hosted lobby calls `/api/instances/<id>/unregister`: the MP custom-game handler
   `sub_6688E0` Cancel `0x9007` (and MP `0x1005`) posts the unregister on a worker thread.
   The 35 s expiry remains the fallback for a hard exit.
7. Configuration: `rk_server_client.ini` next to the DLL, which doubles as the
   ModLoader entry; the legacy `rk_server.ini` is read when it is absent (also
   `RK_SERVER_URL` env override):
   `ServerUrl=http://127.0.0.1:8090`, `TimeoutMs=1500`.
8. Log: `RK_ServerMod.log` next to the DLL.

## 5. Dedicated host sequence (v1)

The server manager uses the same verified menu recipe as the multi-instance manager:

```
RK.exe (cwd = instance dir, d3d8 loader + rk_instance.ini)
  ESC                         skip splash
  WM_APP+100 0x1002           Multiplayer
  WM_APP+100 0x100F           Custom Game / profile dialog
  VK_RETURN                   select profile
  WM_APP+100 0x1003           Host in LAN
  WM_APP+100 0x9006           Start (admin action, after clients join)
```

`player.ini` is written before launch (`mapname`, `mapsize`, `maxplayers`, `control`).
The instance must be a writable copy of the game, like `instances/P1`. It may load
`RK_DeterminismMod` (`rk_determinism.dll`); the mod is desync-only and does not
bind, alias or hook sockets. The retired loopback rig used `RK_INSTANCE`/
`RK_LOOPBACK`, which the current mod no longer reads.

The `WM_APP+100` control-invoke handler is **not** part of the game; it was provided by the
retired loopback mod. A clean dedicated host loads `rk_server_client.dll`
as well: the same DLL carries the client browser and the window-subclass driver that dispatches
`WM_APP+100`/`+101`. The server manager adds that DLL to `rk_instance.ini` automatically, then
the selected gameplay plugin DLLs.

All launch/automation tests must run the game **windowed at 1024x768**:
`config.ini` `[system] Fullscreen=0`, `WindowX=1024`, `WindowY=768`. Fullscreen and resized
desktops render the menus with a different scale than the logical hit-test coordinates, and the
menu can morph; the rig sets these values before every launch. Leave at least 5 s after ESC
before invoking the first menu control, otherwise the "SwordOpen" transition can crash at
`0x6540FC`.

## 6. Security and exposure

* The HTTP API is plain HTTP. Put it behind a TLS reverse proxy if it is exposed to the
  internet; `Tools/RK_ServerManager/DEPLOY.md` has the Caddy/nginx contract and acceptance
  checks.
* `RequireHttps=1` makes `GET /` (admin page), `GET /api/mods` and every admin-token mutation
  require `X-Forwarded-Proto: https`. Bind the app to `127.0.0.1:8090` behind the proxy; the
  app logs a warning if `RequireHttps` is enabled on a non-loopback bind because the header is
  trusted.
* Public without TLS: `GET /api/health`, `/api/lobbies`, `/api/lobbies/<id>/status`,
  `/api/presence`, the `/api/instances` self-service calls and the `/api/presence` calls.
* `admin_token` is generated on first run and required for every `/api/lobbies` mutation.
  `/api/instances` is public registration; the per-instance token returned there guards that
  instance's writes (§3, §6.2). Presence has the same token model.
* The server app binds `0.0.0.0:8090` by default; restrict with `Bind=` if the admin page must
  stay local.
* The game ports 40445/40447 UDP must be reachable by clients; forward them to the host machine.
* The mod client speaks HTTP only; do not point `ServerUrl` at `https://` until the DLL has a
  TLS client. The admin side is TLS-only with `RequireHttps=1`; the public API stays on 8090.

## 6.1 Self-hosted master / relay (no GameSpy, no VPN)

The host's native server-list row is the **351-byte lobby announce** on 40445. The relay
makes that row available to a client over the internet:

1. The host agent (`rk_server_client.dll`, loaded in the dedicated host) hooks
   `sendto`/`WSASendTo`/`send`/`WSASend` and captures the announce whose payload contains
   `scenarios/` (the map status). It writes `RK_ServerMod_status.bin` next to its DLL.
   `RK_SERVER_CAPTURE=1` forces capture on every server-managed host.
2. The server manager polls that file (500 ms) for each running dedicated lobby and serves
   it as `GET /api/lobbies/<id>/status` (702 hex chars = 351 bytes).
3. The client fetches the blob with the lobby list, then sends it to its own
   `127.0.0.1:40445` from a temporary UDP socket. `recvfrom`/`WSARecvFrom` hooks rewrite the
   loopback source to `<lobby host>:40445`; the game's own `sub_6BD0A0` reader adds the
   native row. Join then selects that row and clicks the native Join.
4. The client's relay hooks are always active; `rk_determinism.dll` no longer
   hooks sockets, so there is no second MinHook chain.

Verified: host status captured (P2 agent log `[status] captured 351-byte lobby announce`),
server status endpoint `702 hex chars` after the client starts, client
`[status] inject L1: 351/351`, `[status] injected announce source -> 0200007F:40445`, and
the native list shows `dsda 1/2 [LAN]`.

## 6.2 Global registry (player-hosted instances)

Any player-hosted game can publish itself to one central server manager. The registry
does not launch or control these instances; it lists them beside the dedicated rows.

1. The player hosts normally (**Host in LAN**, control `0x1003`). The mod posts
   `POST <ServerUrl>/api/instances?name=&port=40447&map=&max=&mods=`; no token is
   required. `name`/`map`/`max` come from the profile's `player.ini`
   (`name`, `mapname`, `maxplayers`), `mods` from the `[loader] Mods=` DLLs.
2. The server creates a `mode=registered` row. `host` is the TCP peer address of the
   request; if that peer is loopback and `PublicHost` is set, `PublicHost` is used
   instead (same-machine test). The response is `id|token`; the token is used for that
   row's heartbeat, status and unregister calls.
3. Every 10 s the mod posts `players, map, state, name` to
   `/api/instances/<id>/heartbeat?token=...`; once the host announce exists it also
   posts the 351-byte blob as `hex` to `/api/instances/<id>/status?token=...`. Each
   call refreshes `last_seen`. A solitary host no longer waits for a LAN browser: after
   Host LAN the mod replays the last captured 351-byte type-9 browse request to its own
   40445 alias, the game emits its 351 row, and the next heartbeat uploads it. If no
   request was captured, the old LAN-browser path still applies.
4. The row is public in `GET /api/lobbies` and shows the player's name in the admin
   page and in every client's **Servers** list. Join uses the §6.1 path: the client
   fetches `GET /api/lobbies/<id>/status` (public), injects the announce and clicks the
   native Join. The client also fetches the `joinable` field and refuses a `0` row with the
   NAT message box.
5. Leaving the hosted lobby (custom-game Cancel `0x9007`, MP Cancel `0x1005`) posts
   `/api/instances/<id>/unregister` on a worker thread; the row disappears immediately.
   No heartbeat or status for 35 s still expires it as the hard-exit fallback.
6. Every mod user (host or client) also registers `/api/presence` at game start and
   heartbeats name/state/lobby; `RK_SERVER_DEDICATED=1` hosts skip both. This is the
   "all players online" list, separate from the hosted lobbies.

Dedicated hosts are launched by `rk_server`, which sets `RK_SERVER_DEDICATED=1`; that flag
suppresses self-registration, so a dedicated host never also appears as `registered`.
`RK_SERVER_CAPTURE=1` is separate and only forces the socket capture hooks on the loopback
rig.
`/api/instances` and `/api/presence` are deliberately open (players do not hold the admin
token), so the registry should be exposed as a public HTTP service; the per-row token
prevents one player from editing or deleting another player's row.

## 7. v1 limits (explicit)

* One dedicated lobby per public IP.
* Player-hosted games self-register (`registered` rows, §6.2); external rows can still
  be added by hand. Registration, presence, the 40447 probe and unregister are tested.
  The dedicated-host native join completes on the loopback rig (client in the Custom
  Game lobby; `Tools/NetDebug/server_join_test/20261102-190613/04_after_join.png`);
  a remote native Join over the internet is the remaining live test. Deployment
  checklists: `Tools/RK_ServerManager/VPS_HOST.md` (public VPS) and `HOME_HOST.md`
  (home port forwarding with a client-IP firewall allowlist); preflight
  `Tools/NetDebug/server_wan_test.ps1`.
* `joinable` proves only that UDP 40447 answered the GT2 SYN. It does not prove the
  host has a free player slot or that the client's mods match.
* The client mod speaks HTTP only; its public/instance calls cannot use a TLS-only
  endpoint until a TLS client is added.
* No automatic match start; the admin presses **Start** after clients are in the lobby.
* Required gameplay mods are displayed but not downloaded or verified.
* The client browser is a Win32 overlay, not a game-styled dialog.
* The status relay relies on the host agent's 351-byte map status. The server manager
  polls the file; the endpoint is 404 until the host has produced one. A solitary host
  now self-triggers it after Host LAN; if no browse request was captured, the old
  LAN-browser trigger applies.
* The two-instance loopback rig is retired; `rk_determinism.dll` is desync-only
  and does not hook sockets.
