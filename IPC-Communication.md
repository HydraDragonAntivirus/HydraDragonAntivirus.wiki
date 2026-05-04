# IPC: Named Pipe Communication

HydraDragon components communicate via a robust system of Windows Named Pipes to ensure low latency and high reliability.

## Pipe Registry

| Constant | Pipe Path | Direction | Purpose |
|---|---|---|---|
| `PIPE_HYDRADRAGON_AV` | `\\.\pipe\HydraDragonAV` | Bidirectional | Launcher ↔ AV Engine commands |
| `PIPE_AV_TO_EDR` | `\\.\pipe\Global\hydradragon_to_owlyshield` | AV → Owlyshield | Threat events from scanner to EDR |
| `PIPE_EDR_TO_AV` | `\\.\pipe\Global\owlyshield_to_hydradragon` | Owlyshield → AV | EDR telemetry to scanner |
| `PIPE_AV_TO_FIREWALL` | `\\.\pipe\HydraDragonFirewall` | AV → Firewall | Blocklists and kill commands |
| *(internal)* | `\\.\pipe\HydraHipEvent` | Owlyshield → Firewall GUI | HIPS alerts requiring user action |

> **Note:** `Global\` prefix pipes are accessible across sessions, enabling service-to-user communication.

## Protocol Details

All pipes use **message mode** (`PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE`):
- Each `WriteFile` sends exactly one message.
- Each `ReadFile` receives exactly one message.
- Messages are UTF-8 encoded JSON strings.
- Buffer size: 65536 bytes per message.
- Unlimited pipe instances allowed.

## Message Formats

### Threat Event (AV → EDR)

```json
{
    "event": "threat_detected",
    "file_path": "C:\\Users\\victim\\malware.exe",
    "detection_name": "Trojan.GenericKD.12345",
    "engine": "clamav",
    "hash": "d41d8cd98f00b204e9800998ecf8427e",
    "action": "quarantined",
    "timestamp": "2026-05-04T12:00:00Z"
}
```

### HIPS Alert (Owlyshield → Firewall GUI)

```json
{
    "request_id": "hips_1234_5678",
    "alert_kind": "BEHAVIORAL_HIPS",
    "pid": 5678,
    "app_name": "unknown_app.exe",
    "exe_path": "C:\\Temp\\unknown_app.exe",
    "target": "C:\\Users\\victim\\Documents\\*",
    "reason": "Rule: HEUR:Win64.Ransomware (Severity: 95)"
}
```

### MBR Alert (MBRFilter → Firewall GUI)

```json
{
    "request_id": "mbr_usb_0_1234",
    "alert_kind": "MBR_USB_WRITE",
    "pid": 0,
    "app_name": "MBRFilter",
    "exe_path": "kernel",
    "target": "PhysicalDrive1",
    "reason": "Blocked MBR write to removable disk 1"
}
```

## Security

### Peer Validation

The IPC layer validates the identity of the process on the other end of the pipe to prevent interception attacks:

1. After connection, the server calls `GetNamedPipeClientProcessId()`.
2. The PID is resolved to an executable path via `psutil`.
3. The path is compared against the expected binary.
4. **Unauthorized connections are immediately rejected and logged.**

```python
if not validate_pipe_peer(pipe, expected_path, is_server=True):
    logger.warning("Rejected unauthorized client connection")
    win32pipe.DisconnectNamedPipe(pipe)
    win32file.CloseHandle(pipe)
```

### Error Handling

| Error Code | Meaning | Recovery |
|---|---|---|
| `535` (`ERROR_PIPE_CONNECTED`) | Client already connected (race condition) | Treat as success |
| `232` (`ERROR_NO_DATA`) | Pipe closing | Reconnect with backoff |
| `109` (`ERROR_BROKEN_PIPE`) | Pipe disconnected | Clean up and recreate |
| Timeout | Server not ready | `WaitNamedPipe` with configurable timeout, then retry |

### Async Handling

The Python AV engine uses `asyncio` with dedicated daemon threads for pipe I/O:

```python
# Each pipe gets its own thread to prevent blocking the scan loop
thread = threading.Thread(target=pipe_worker, daemon=True, name="AVToEDRPipe")
thread.start()
```

This ensures high-volume telemetry from the EDR does not block the main scanning logic.

## See Also

- [[API-Documentation]] — Full API reference including JSON-RPC.
- [[Architecture]] — System-level component diagram.
- [[Security-Best-Practices]] — IPC hardening details.
