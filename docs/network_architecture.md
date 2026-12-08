# Rising Kingdoms Network Architecture

> **SUPERSEDED.** This note was written before the RUDP framing was fully reversed and several
> claims in it are wrong — see the correction table in [`network.md`](network.md#12-corrections-to-earlier-notes).
> The current authoritative description is [`network.md`](network.md), with per-subsystem detail in
> [`net/`](net/README.md). Kept only because the GameSpy port-block and LAN sections (§2 onward) are
> still accurate and are not repeated elsewhere.

## 1. Socket and Routing Layer

All networking is UDP-based. The game does not import or use DirectPlay; it handles UDP directly via `ws2_32.dll`.

*   **`Net_BindSocket` (`0x70E370`)**: The core function that initializes `WSAStartup` and binds a raw UDP socket.
*   **`Net_RecvLoop` (`0x70E550`)**: The main thread that continuously loops `recvfrom` (with a max buffer size of 255 bytes). Every packet received is synchronously passed to `Net_PacketHandler`.
*   **`Net_PacketHandler` (`0x70F290`)**: Acts as a dispatcher based on the first bytes of the UDP payload:
    *   `0xFE 0xFD`: GameSpy query packets (Ping, Info, Server Rules).
    *   `0x5C` (`\`): Master server query handling.
    *   `0x3B` (`;`): Gameplay and Lobby packets. Handled by a callback stored in the `CSocket` instance at offset `0xDC` (220).

## 2. Reliable UDP Layer (RUDP) & Packet Dispatch

Gameplay requires reliable, ordered delivery of commands. The game implements a custom Reliable UDP stack over the raw UDP sockets.

*   **`Network_ProcessPacket` (`0x407D70`)**: The core packet routing function. Receives valid data frames and dispatches logic based on `packetType`:
    *   Type 0: Reliable data payload.
    *   Type 2: NACK (Negative Acknowledgment). Triggers a resend.
    *   Type 4: ACK (Acknowledgment).
    *   Type 5: Desync/Split network.
*   **`Net_QueuePacket` (`0x404CA0`)**: Constructs RUDP packets and queues them for delivery to a specific connection/peer.
*   **`Net_BroadcastQueuePacket` (`0x407130`)**: Loops over the active player bitmask (max 8 players) and pushes an outgoing packet to all active connections using `Net_QueuePacket`.

## 3. Game Command Stream

The game uses a deterministic lockstep simulation. Instead of synchronizing unit positions, it synchronizes the input commands.

*   **`Net_AdvanceSimulationTick` (`0x407500`)**: A massive function (`0x867` bytes) that acts as the core of the Lockstep state machine. It is called to advance the tick once all peer commands are gathered. It also clears out the local execution queue.
*   **Command Stream (`dword_8F3704`)**: The game abstracts the incoming/outgoing network commands as a virtual stream named `"data/commands"`. 
    *   Initialization is done at `0x508100`, which allocates the stream buffer via `0x4DAEC0(int "data/commands")`.
    *   When the RUDP layer receives a DATA payload, the commands are serialized into `dword_8F3704`.

## 4. Lockstep Desync Detection

To ensure all clients remain synchronized, the game periodically computes a hash of the simulation state.

*   **Hash Calculation (`0x4078A7`)**: XORs several global random seeds (`dword_A6F1C8` through `dword_A6F1E8`).
*   **Validation (`LogDesync_WriteNetworkDesync` - `0x408270`)**: If a peer's hash differs from the local hash for a given tick, the game triggers a `DESYNC` event and logs the mismatch to `desync.txt`:
    ```
    [DESYNC]
    Tick=0x%08x
    Hash=0x%08x
    ComparedTo=0x%08x
    ```
