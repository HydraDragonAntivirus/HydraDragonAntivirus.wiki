# MITRE ATT&CK Integration

HydraDragon uses MITRE ATT&CK as the analyst-facing language for explaining what Owlyshield, Sanctum, firewall telemetry, and behavior monitoring saw during a suspicious process run.

The goal is not only to say "malware detected". The report should answer:

- Which behavior happened first?
- Which process, PID, file, registry key, IP, domain, or URL was involved?
- Which ATT&CK tactic and technique does the behavior map to?
- Which telemetry source produced the evidence?
- How confident is the detection and why?
- What should an analyst inspect next?

## Runtime Data Flow

```mermaid
flowchart LR
    Sanctum["Sanctum syscall and kernel telemetry"]
    Owly["Owlyshield behavior engine"]
    Firewall["Firewall DPI and MITM telemetry"]
    Tracker["ApiTracker per process GID"]
    Timeline["ATT&CK TimelineBuilder"]
    Evidence["EvidenceEngine and confidence scoring"]
    Report["Owlyshield HTML report and JSON cache"]
    GUI["Sanctum GUI timeline view"]

    Sanctum --> Owly
    Firewall --> Owly
    Owly --> Tracker
    Tracker --> Timeline
    Timeline --> Evidence
    Evidence --> Report
    Report --> GUI
```

Owlyshield stores per-process timeline cache files so Sanctum can show the same attack story even when live IPC is unavailable:

- `latest_timeline_pid_{pid}.html`
- `latest_timeline_pid_{pid}.json`
- `attack_timeline_pid_{pid}_{timestamp}_gid_{gid}.html`
- `attack_timeline_pid_{pid}_{timestamp}_gid_{gid}.json`
- `latest_timeline_gid_{gid}.html` and `.json` when no PID is available

The expected report location is the Owlyshield report directory under the HydraDragon/Owlyshield threat-report path, commonly under `C:\ProgramData\HydraDragonAntivirus\Owlyshield\threats`.

## Report Sections

The realtime-learning report path now uses the previously unused MITRE modules as live report sections:

- **Evidence Report**: technique-level evidence chains with source diversity, correlation score, confidence, and false-positive risk.
- **Explainability**: plain-language reasons for the alert, including high severity events, primary tactic, C2 count, impact count, and matched techniques.
- **Attack Story**: kill-chain style phase narrative built from timeline events.
- **Correlation Graph**: graph-like view of process, event, and technique nodes connected by temporal correlation.
- **ATT&CK Coverage**: coverage heatmap by tactic and technique, including detection sources.
- **Raw Evidence**: scoring text, evidence JSON, confidence JSON, and coverage JSON for analyst export.
- **Attack Timeline**: chronological event stream with verbose details.

## Timeline Event Types

The ATT&CK timeline should preserve low-level forensic detail rather than collapsing everything into one alert.

### Process and API Events

Examples:

- process start and PID/GID context
- process injection
- suspicious process creation
- memory allocation, write, protect, and execute patterns
- anti-debug or evasion APIs
- ransomware-like API sequences
- shell execution and child process behavior

### File System Events

Examples:

- file creation, read, write, delete, and rename
- mass file operations
- encrypted or renamed document patterns
- remote or shared drive access
- suspicious extension changes

### Registry Events

Examples:

- persistence keys
- startup locations
- security policy changes
- suspicious autorun behavior

### Network, DNS, HTTP, TLS, and MITM Events

Examples:

- destination IP and port
- source IP and port
- protocol
- DNS query and resolved domain
- hostname
- HTTP method, path, URL, user-agent, referer, content type
- TLS/SNI or handshake indicators when available
- payload entropy
- payload domains and URLs
- MITM request and response body samples

### Sanctum and Kernel Events

Examples:

- syscall count and suspicious syscall names
- cross-process operations
- shellcode indicators
- ghost hook events
- kernel callback or driver events
- raw kernel event codes and arguments

## Common ATT&CK Mappings

| Technique | Name | Typical HydraDragon Evidence |
| --- | --- | --- |
| T1055 | Process Injection | memory write, remote thread, cross-process handle, shellcode |
| T1059 | Command and Scripting Interpreter | command shell, PowerShell, scripted child process |
| T1071 | Application Layer Protocol | HTTP, DNS, TLS, C2-like network traffic |
| T1486 | Data Encrypted for Impact | mass file writes, extension changes, encrypted output |
| T1547 | Boot or Logon Autostart Execution | autorun registry or startup persistence |
| T1003 | OS Credential Dumping | sensitive memory access, credential process targeting |
| T1014 | Rootkit | kernel tampering, driver activity, hidden control flow |
| T1542 | Pre-OS Boot | boot persistence and low-level startup modification |

## Evidence Source Labels

HydraDragon evidence is tagged by source so a single technique can be supported by independent signals:

- Static Analysis
- Dynamic Behavior
- Behavioral Pattern
- Network Activity
- Registry Operation
- File Operation
- Memory Operation
- Hypervisor Event
- Kernel Telemetry
- User-Mode Hook
- OpenEDR
- Sanctum EDR
- Network Filter
- Self-Defense
- Rootkit Detection

Independent sources increase confidence. Single-source detections remain visible, but the false-positive risk stays higher.

## Analyst Workflow

1. Open the Owlyshield report for the detected process.
2. Start with **Evidence Report** to see the primary ATT&CK technique and confidence.
3. Open **Attack Timeline** to confirm event order and raw context.
4. Check **Correlation Graph** for temporally linked process, network, file, registry, and memory signals.
5. Use **Raw Evidence** when exporting to a SIEM, issue, or malware-analysis note.
6. In Sanctum, query the PID. If live IPC is unavailable, the GUI should load the latest Owlyshield timeline cache for that PID.

## Adding New Mappings

When adding a new detection:

1. Emit a specific timeline event type instead of a generic detection string.
2. Attach process info, PID, file path, registry key, network destination, and details whenever available.
3. Map the behavior to one or more ATT&CK techniques in `technique_mapping.rs`.
4. Ensure the event contributes to the evidence source category in `actions_on_kill.rs`.
5. Include the telemetry in the timeline cache so Sanctum can display it later.

Good ATT&CK reporting should be noisy in the right way: every important forensic detail should be visible, but grouped by timeline, evidence, story, correlation, and raw export sections so the analyst can move from summary to detail without losing the thread.
