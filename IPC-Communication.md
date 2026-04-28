# IPC: Named Pipe Communication

HydraDragon components communicate via a robust system of Named Pipes to ensure low latency and high reliability.

## Key Pipes
- `PIPE_AV_TO_EDR`: Main engine sending configuration or scan requests to Sanctum/Owlyshield.
- `PIPE_EDR_TO_AV`: Telemetry and detection events coming back to the main engine.
- `PIPE_AV_TO_FIREWALL`: Sending updated blocklists or requests to terminate suspicious connections.

## Security
- **Peer Validation**: The IPC layer validates the identity of the process on the other end of the pipe to prevent "Interception" attacks.
- **Async Handling**: Uses Python's `asyncio` to handle high-volume telemetry without blocking the main scanning logic.
