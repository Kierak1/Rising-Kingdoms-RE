# GameSpy Network Format (Rising Kingdoms)

The game relies heavily on GameSpy SDK modules for its multiplayer, primarily ServerBrowsing (SB) and QR2 (Query & Reporting 2).

## Packet Formats

### QR2 Queries (Server Side)
The server listens for queries starting with `\` (0x5C).
- `\basic\` - Basic query. The server responds with basic game info.
- `\info\` - Full info query.
- `\status\` - Status query. 

When the server handles these packets (`Net_HandleQueryPacket` at `0x70F130`), it parses the keys and generates a response.

### QR2 Responses (Server -> Client)
The server constructs a `\key\value\` string containing its current state (`Net_FormatServerStatus` at `0x70F560`).
Keys include:
- `hostname`: The name of the server.
- `localip0`, `localip1`, ...: The internal local IPs of the hosting machine, retrieved via `gethostname` and cached in `dword_8F0EA0`.
- `localport`: The port the server is listening on.
- `natneg`: NAT negotiation flags.

### ServerBrowser Queries (Client Side)
When a client searches for LAN servers, it calls `SB_SendQuery` (`0x70FED0`).
- It iterates over an array initialized with `-1` (`255.255.255.255`).
- It sends a packet containing `\status\` to `255.255.255.255:40446`.
- For internet browsing, it sends `0xFE 0xFD 0x00 ...` (the GameSpy master server protocol) to query the master server list.

## Internal Data Structures

### `ServerBrowser`
Allocated by `SB_ServerBrowserNew` (`0x70E090`).
- **Size**: 280 bytes (`0x118`).
- **Fields**:
  - `+0x00` / `[0]`: State or Context
  - `+0x04` / `[1]`: Game Name (e.g., "Rising Kingdoms")
  - `+0x44` / `[17]`: Secret Key
  - `+0x88` / `[34]`: Callback 1 (`sub_70B960`)
  - `+0x8C` / `[35]`: Callback 2 (`sub_70BA30`)
  - `+0x90` / `[36]`: Callback 3 (`sub_70BA60`)
  - `+0x94` / `[37]`: Callback 4 (`sub_70BB90`)
  - `+0x98` / `[38]`: Callback 5 (`sub_70BC80`)
  - `+0xC8` / `[50]`: Main Callback (`sub_70B810`)
  - `+0xE0` / `[56]` to `+0x104` / `[65]`: IP Array (initialized to `255.255.255.255` for broadcasts)

### Global Network Variables
- `dword_8F0EA0`: Array of up to 5 `DWORD`s storing the machine's local IP addresses (`in_addr`).
- `dword_913F78`: Number of local IPs stored in `dword_8F0EA0`.
- `byte_80E5E6` (`0x0080E5E6`): Port error UI block flag (`1` = normal/ports OK, `0` = port check failed / UI blocked).

## Startup Port Verification & Bypass Logic (`Net_StartupPortCheck`)

### Startup Port Verification Flow
During engine startup, `Net_InitSubsystems` (`0x007245B0`) executes `Net_StartupPortCheck` (`0x004057E0`):
1. **Port Binding Checks**: `Net_StartupPortCheck` creates temporary UDP sockets and attempts to bind to:
   - Port `40445` (GameSpy LAN query port)
   - Port `40447` (Host listen port)
2. **Flag Evaluation**: If either port is in use (e.g., by another application or an unclosed previous game process), `Net_StartupPortCheck` closes its test sockets and returns `0`.
3. **UI Block Flag**: `Net_InitSubsystems` receives the `0` return value and sets global byte flag `byte_80E5E6` (`ADDR_Flag_PortErrorUIBlock` at `0x0080E5E6`) to `0`.
4. **LAN UI Blocking**: When the user clicks the LAN / Multiplayer menu button, `UI_HandleLANMenu` (`0x006631A0`) evaluates `byte_80E5E6`:
   ```assembly
   0x00663421  cmp  byte_80E5E6, 0
   0x00663428  jne  short loc_6634A4  ; Conditional branch (75 7A)
   ```
   If `byte_80E5E6 == 0`, control branches to the error modal dialog at `0x006634A4` displaying `"Couldn't open port 40445 or 40447"`, preventing the user from accessing the LAN menu even though `Net_BindSocket` has a +100 port retry loop capability.

### Port Check Bypass Methods

#### Method 1: Executable / In-Memory Patching (Branch Bypass)
Patch the conditional jump at address `0x00663428`:
- **Target Address**: `0x00663428`
- **Original Opcodes**: `75 7A` (`jne short loc_6634A4`)
- **Patched Opcodes**: `EB 7A` (`jmp short loc_6634A4` / unconditional jump)
- **Effect**: Replaces the conditional port error check with an unconditional jump that bypasses the error dialog, allowing the game to enter the LAN menu and utilize `Net_BindSocket`'s dynamic port increment fallback.

#### Method 2: Memory Flag Override (Runtime DLL Hook)
Override the value of `byte_80E5E6` directly in process memory:
- **Target Memory Address**: `0x0080E5E6` (`ADDR_Flag_PortErrorUIBlock`)
- **Action**: Set `*(uint8_t*)(0x0080E5E6) = 1;` after engine network initialization completes.
- **Effect**: Forces the UI logic in `UI_HandleLANMenu` to read `byte_80E5E6 == 1`, proceeding normally into the LAN menu without triggering the port block dialog.

## The "2 Instances on 1 PC" LAN Issue

### Analysis
The LAN filtering issue is caused by Windows socket behavior combined with the GameSpy SDK's IP caching:
1. **Socket Binding**: `Net_BindSocket` (`0x70E370`) has explicit logic that converts `127.0.0.1` into `0.0.0.0` (`INADDR_ANY`). While this allows the socket to listen on all interfaces, it prevents the game from strictly using the loopback interface for isolated testing.
2. **Broadcasting**: The client (`SB_SendQuery`) broadcasts LAN queries to `255.255.255.255`. On Windows, broadcasting to `255.255.255.255` without a specific subnet route sends the packet out of the default physical adapter and **does not loop back** to other sockets on the same machine (even if they are on `INADDR_ANY`).
3. **Local IP Caching**: The server explicitly appends its local IPs (`localip0`) to its status packet. The client SDK caches the machine's own IPs using `gethostname`. If the game uses these variables to drop packets originating from itself, it will prevent two instances on the same machine from seeing each other's packets.

### Proposed Fix
To fix the LAN issue for two instances:
1. **Hook `gethostname` or `gethostbyname`** to force it to return a mock IP for one of the instances (e.g. `127.0.0.2`), preventing the "own IP" filter from triggering.
2. **Hook `sendto`** in the client's ServerBrowser update loop to explicitly duplicate the `255.255.255.255` broadcast as a unicast directly to `127.0.0.1`. This ensures the packet physically reaches the second instance's socket on the same machine.

