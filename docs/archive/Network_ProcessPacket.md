# `Network_ProcessPacket` (0x407D70)

**Signature:**
```c
int __userpurge Network_ProcessPacket@<eax>(int a1@<ecx>, int a2@<ebx>, char a3@<dil>, int a4@<esi>, u_long packetType, u_long ArgList, unsigned int a7, u_long a8)
```

**Description:**
This is the core central packet routing function in the Rising Kingdoms network engine. It is responsible for parsing raw UDP payloads, dispatching reliability mechanisms (ACK/NACK), handling desync detections, and passing valid data frames to the game logic.

## Packet Types (`packetType`)

The function switches heavily on `packetType` (passed as `a5`):

*   **`packetType == 0` (DATA RECVD)**
    *   Standard reliable payload data.
    *   Logs to `LogPackets_Write` with string `%10d - DATA RECVD. - tick %d - %d.%d.%d.%d`.
*   **`packetType == 2` (NACK RECVD)**
    *   Negative Acknowledgement packet. Indicates a peer missed a specific sequence frame.
    *   Logs with `%10d - NACK RECVD. - tick %d - FROM %d.%d.%d.%d (%d) - REGARDING - ...`.
    *   Triggers an immediate re-send (`DATA SENDRP`) by calling `Net_QueuePacket` (0x404CA0).
*   **`packetType == 3` (Connection/Handshake)**
    *   Appears to be standard connection initialization or keep-alive handshake.
*   **`packetType == 4` (ACK / Confirm)**
    *   Acknowledgement frame.
*   **`packetType == 5` (Desync / Network Split)**
    *   Triggers when the network simulation state diverges or packet delays exceed the threshold.
    *   Calls `LogDesync_WriteNetworkDesync` (0x408270).
    *   Logs `------ Attempt to split the network ------` via `sub_404090`.

## Subsystem Links
*   **Logging:** Heavily tied to `LogPackets_Write` (0x405B10) for writing out the `.log` files in a formatted string.
*   **Packet Dispatch:** Unreliable and Reliable sends are queued via `Net_QueuePacket` (0x404CA0).
