# `Net_AdvanceSimulationTick` (0x407500)

**Signature:**
```c
int __stdcall Net_AdvanceSimulationTick(int a1)
```

**Description:**
This function is the heart of the Peer-to-Peer lockstep engine in Rising Kingdoms. It is invoked by the networking subsystem when a simulated frame/tick has concluded, or when enough peer packets have arrived to advance the simulation frame.

## Key Behaviors

1. **State Hashing:**
   The game relies on deterministic lockstep execution. At the end of every tick, this function compares a locally computed game-state hash (`*(_DWORD *)(a1 + 124)`) against the hashes provided by connected peers (stored in the array around `v84`).

2. **Desync Detection:**
   If a mismatch occurs, it calls `LogDesync_WriteNetworkDesync` (`0x408270`). This writes a `[DESYNC]` entry in the desync log with the current tick, the local hash, and the expected hash from the peers.

3. **Tick Advancement:**
   Logs the tick change explicitly into the packet logs:
   `[TICKCHANGE] Time=%d(%d + 0), Duration=%d, hash=0x%x`
   This is critical for debugging why two game clients diverge.

4. **Action Queue Clearing:**
   Iterates through an internal queue (`*(_DWORD *)(a1 + 36)`) and processes/clears action commands that were scheduled for the current tick. It frees allocated blocks associated with processed commands.
