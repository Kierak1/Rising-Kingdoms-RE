# `Net_BroadcastQueuePacket` (0x407130)

**Signature:**
```c
int __userpurge Net_BroadcastQueuePacket@<eax>(int a1@<eax>, int *a2@<esi>, char a3)
```

**Description:**
This function broadcasts or multi-casts a packet to active peers in the multiplayer session. 

## Key Behaviors
1. **Peer Iteration:**
   It checks an active player/peer bitmask at `*(_BYTE *)(*(_DWORD *)(a1 + 80) + 264)`. It loops from 0 to 8 (max 8 players) and checks if the bit `(1 << v6)` is set.
2. **Dispatch:**
   For every active peer, it calls `Net_QueuePacket` (0x404CA0) to push the packet into the outgoing buffer for that specific connection index.
3. **Usage:**
   This is called heavily by `Network_ProcessPacket` (0x407D70) and is fundamental for propagating lockstep commands to all other nodes.
