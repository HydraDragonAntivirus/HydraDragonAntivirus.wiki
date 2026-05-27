# API & IPC Documentation

Complete reference for inter-process communication protocols and APIs used in HydraDragonAntivirus.

## Named Pipe Architecture

HydraDragon components communicate via Windows Named Pipes using a message-based protocol. All pipes use `PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE` for reliable message framing.

```
┌─────────────────────┐      ┌──────────────────────┐      ┌─────────────────────┐
│   antivirus.py      │      │  Owlyshield Engine   │      │  HydraDragonFirewall│
│   (Core AV Engine)  │      │  (Behavioral EDR)    │      │  (Network Filter)   │
└────┬───────┬────────┘      └────┬───────┬─────────┘      └────┬────────────────┘
     │       │                    │       │                      │
     │  ┌────┴────────────────────┴──┐    │                      │
     │  │  PIPE_AV_TO_EDR            │    │                      │
     │  │  \\.\pipe\Global\           │    │                      │
     │  │  hydradragon_to_owlyshield │    │                      │
     │  └───────────────────────────-┘    │                      │
     │                                    │                      │
     │  ┌─────────────────────────────────┴──┐                   │
     │  │  PIPE_EDR_TO_AV                    │                   │
     │  │  \\.\pipe\Global\                   │                   │
     │  │  owlyshield_to_hydradragon         │                   │
     │  └────────────────────────────────────┘                   │
     │                                                           │
     │  ┌────────────────────────────────────────────────────────┴──┐
     │  │  PIPE_AV_TO_FIREWALL                                     │
     │  │  \\.\pipe\HydraDragonFirewall                             │
     │  └──────────────────────────────────────────────────────────┘
     │
     │  ┌──────────────────────┐
     │  │  PIPE_HYDRADRAGON_AV │
     │  │  \\.\pipe\HydraDragonAV  (Self-pipe for launcher commands)
     │  └──────────────────────┘

┌──────────────────────┐      ┌─────────────────────┐
│  Owlyshield Engine   ├──────►  Firewall GUI       │
│  (HIPS Alerts)       │      │  (User Prompts)     │
└──────────────────────┘      └─────────────────────┘
         │
         │  ┌──────────────────────┐
         └──►  \\.\pipe\HydraHipEvent  (HIPS alert → Firewall GUI)
            └──────────────────────┘
```

## Pipe Definitions

### 1. `PIPE_HYDRADRAGON_AV`

| Property | Value |
|---|---|
| **Path** | `\\.\pipe\HydraDragonAV` |
| **Direction** | Bidirectional |
| **Server** | `antivirus.py` |
| **Client** | `HydraDragonController` |
| **Purpose** | Receives controller commands (scan requests, shutdown). |

### 2. `PIPE_AV_TO_EDR`

| Property | Value |
|---|---|
| **Path** | `\\.\pipe\Global\hydradragon_to_owlyshield` |
| **Direction** | AV → Owlyshield (Inbound on EDR side) |
| **Server** | Owlyshield (`pipe_events.py`) |
| **Client** | `antivirus.py` / `notify_user.py` |
| **Purpose** | Sends threat events and scan results from AV to the EDR engine for behavioral correlation. |

**Message Format** (JSON):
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

### 3. `PIPE_EDR_TO_AV`

| Property | Value |
|---|---|
| **Path** | `\\.\pipe\Global\owlyshield_to_hydradragon` |
| **Direction** | Owlyshield → AV |
| **Server** | `antivirus.py` |
| **Client** | Owlyshield Engine |
| **Purpose** | Sends EDR telemetry (process creation, file I/O anomalies, behavioral detections) back to the main AV engine. |

**Message Format** (JSON):
```json
{
    "event_type": "behavioral_detection",
    "pid": 1234,
    "app_name": "suspicious.exe",
    "rule_name": "HEUR:Win64.Ransomware.BehavesLike.FileEncryptor",
    "severity": 95,
    "action_taken": "kill",
    "alert_sources": ["HighEntropy", "ExtensionMatch", "Sanctum"]
}
```

### 4. `PIPE_AV_TO_FIREWALL`

| Property | Value |
|---|---|
| **Path** | `\\.\pipe\HydraDragonFirewall` |
| **Direction** | AV → Firewall |
| **Server** | `HydraDragonFirewall` (Rust) |
| **Client** | `antivirus.py` |
| **Purpose** | Sends updated blocklists, C2 indicators, and termination requests to the firewall. |

### 5. `HydraHipEvent` (HIPS Alert Pipe)

| Property | Value |
|---|---|
| **Path** | `\\.\pipe\HydraHipEvent` |
| **Direction** | Owlyshield → Firewall GUI |
| **Server** | `HydraDragonFirewall` GUI |
| **Client** | Owlyshield Behavior Engine, MBR Alert Listener |
| **Purpose** | Sends Host Intrusion Prevention System (HIPS) alerts that require user interaction (Allow/Block prompts). |

**HIPS Alert Message Format** (JSON):
```json
{
    "request_id": "hips_1234_5678",
    "alert_kind": "BEHAVIORAL_HIPS",
    "pid": 5678,
    "app_name": "unknown_app.exe",
    "exe_path": "C:\\Temp\\unknown_app.exe",
    "target": "C:\\Users\\victim\\Documents\\*",
    "reason": "Process attempting mass file encryption. Rule: HEUR:Win64.Ransomware.BehavesLike.FileEncryptor (Severity: 95)"
}
```

**MBR Alert Message Format** (JSON):
```json
{
    "request_id": "mbr_usb_0_1234",
    "alert_kind": "MBR_USB_WRITE",
    "pid": 0,
    "app_name": "MBRFilter",
    "exe_path": "kernel",
    "target": "PhysicalDrive1",
    "reason": "Blocked MBR write to removable/external disk 1 by process: unknown.exe. This may indicate USB MBR malware."
}
```

## Security: Peer Validation

All Named Pipe connections undergo **peer process validation** to prevent interception attacks:

```python
def validate_pipe_peer(handle, expected_path, is_server=True):
    """
    Validates the identity of the process on the other end of the pipe.
    - Retrieves the PID of the peer via GetNamedPipeClientProcessId / GetNamedPipeServerProcessId
    - Resolves the PID to an executable path
    - Compares against the expected_path
    - Rejects the connection if the peer is not the expected binary
    """
```

**Validation Flow:**
1. Pipe connection is established.
2. Server calls `GetNamedPipeClientProcessId()` to get the client's PID.
3. PID is resolved to an executable path via `psutil`.
4. Path is compared against the expected binary (e.g., `python.exe` for AV, `owlyshield_ransom.exe` for EDR).
5. If mismatch → connection is **rejected** and the pipe is disconnected.

## Error Handling & Retry

| Scenario | Behavior |
|---|---|
| Pipe server not ready | Client retries with exponential backoff (`WaitNamedPipe` with configurable timeout). |
| Peer validation fails | Connection rejected, logged as security warning. |
| Message read error | Pipe is disconnected, cleaned up, and re-created. |
| `ERROR_PIPE_CONNECTED` (535) | Treated as successful connection (race condition recovery). |

## JSON-RPC Interface

Owlyshield exposes a JSON-RPC HTTP server on `localhost:3030` for external integrations (e.g., Telegraf → InfluxDB).

### Methods

| Method | Parameters | Description |
|---|---|---|
| `ping` | `[]` | Health check. Returns `"pong"`. |
| `last_prediction` | `[]` | Returns the latest ML prediction timesteps for all monitored processes. |

### Example Call

```bash
curl -X POST http://127.0.0.1:3030/ \
  -H 'content-type: application/json' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "last_prediction",
    "params": []
  }'
```

### Response Format

```json
[
    {
        "appname": "chrome.exe",
        "ops_read": 150,
        "ops_written": 42,
        "entropy_written": 3.2,
        "files_opened": 12,
        "files_deleted": 0,
        "pids": 3,
        "exe_exists": true,
        "time": "2026-05-04T12:00:00Z"
    }
]
```
