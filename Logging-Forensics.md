# Logging & Forensics

Comprehensive logging is a cornerstone of HydraDragon's approach to malware analysis and incident response.

## Log Locations

| Log File | Component | Location |
|---|---|---|
| `antivirusconsolestdout.log` | Core AV Engine | Working directory |
| `antivirusconsolestderr.log` | Core AV Engine (errors) | Working directory |
| Owlyshield logs | Behavioral EDR | `Owlyshield/logs/` or stdout |
| Sanctum logs | Kernel EDR | Windows Event Log + stdout |
| Firewall logs | Network Filter | Firewall GUI log panel + JSON files |
| Ghidra logs | Automated SRE | `ghidra_scripts/output/` |
| Driver logs | Kernel drivers | WinDbg / `DbgPrint` output |

## Log Formats

### AV Engine Log (Python)

```
2026-05-04 12:00:00,123 [INFO] [SCAN] Scanning: C:\Users\victim\malware.exe
2026-05-04 12:00:00,456 [WARNING] [DETECT] ClamAV: Trojan.GenericKD.12345 in C:\Users\victim\malware.exe
2026-05-04 12:00:00,789 [INFO] [ACTION] Quarantined: C:\Users\victim\malware.exe -> Quarantine\abc123.quar
```

### Behavioral Engine Debug Log (Rust)

```
[BehaviorEngine] Evaluating rule 'HEUR:Win64.Ransomware.BehavesLike.FileEncryptor' for PID 5678
[BehaviorEngine] Cloud says SAFE but IGNORED bypass due to behavioral alerts from ["Sanctum", "HighEntropy"] for PID 5678 (Rule: 'HEUR:Win64.Ransomware.BehavesLike.FileEncryptor')
[BehaviorEngine] Rule matched! Action: kill, Severity: 95
```

> **Tip:** Enable per-rule debug logging by setting `debug: true` in the YAML rule definition.

### Firewall Log (JSON)

```json
{
    "timestamp": "2026-05-04T12:00:00Z",
    "action": "block",
    "protocol": "tcp",
    "src_ip": "192.168.1.100",
    "dst_ip": "45.33.32.156",
    "dst_port": 443,
    "app": "suspicious.exe",
    "pid": 1234,
    "rule": "Block Discord Webhooks",
    "reason": "Matched domain: discord.com, URL: /api/webhooks/*"
}
```

### HIPS Alert Log

```json
{
    "request_id": "hips_1234_5678",
    "alert_kind": "BEHAVIORAL_HIPS",
    "pid": 5678,
    "app_name": "unknown_app.exe",
    "severity": 95,
    "alert_sources": ["Rootkit", "HighEntropy", "Sanctum"],
    "user_decision": "block",
    "timestamp": "2026-05-04T12:00:00Z"
}
```

## Forensic Artifacts

### Quarantine Directory

**Path:** `C:\ProgramData\HydraDragonAntivirus\Quarantine\`

Quarantined files are:
1. Moved from their original location.
2. Renamed with a hash-based filename to prevent accidental execution.
3. Metadata stored alongside for investigation (original path, detection name, timestamp, engine).

### Extracted Sources

All decompiled and unpacked code is saved for manual review:

| Source Type | Output Location |
|---|---|
| Python (PyInstaller) | `extracted/pyinstaller/<hash>/` |
| .NET (de4dot) | `extracted/dotnet/<hash>/` |
| JavaScript (Electron) | `extracted/electron/<hash>/` |
| Java (JAR/APK) | `extracted/java/<hash>/` |
| Go binaries | `extracted/go/<hash>/` |
| Ghidra analysis | `ghidra_scripts/output/<hash>/` |
| Memory dumps | `extracted/memory/<pid>_<timestamp>.dmp` |

### IRP Operation Records

Owlyshield tracks all file I/O operations (IRP records) for each monitored process:

| Field | Description |
|---|---|
| `operation` | IRP type (create, read, write, delete, rename, set_info) |
| `path` | Target file path |
| `entropy` | Shannon entropy of data read/written |
| `timestamp` | Operation timestamp |
| `bytes` | Number of bytes involved |

## Log Analysis Examples

### Finding Ransomware Activity

```powershell
# Search for high-entropy write operations in AV logs
Select-String -Path antivirusconsolestdout.log -Pattern "HighEntropy|entropy_written|\.encrypted"

# Find all quarantine actions
Select-String -Path antivirusconsolestdout.log -Pattern "\[ACTION\] Quarantined"
```

### Correlating EDR and Firewall Events

```powershell
# Find a specific PID across all logs
$pid = 5678
Select-String -Path antivirusconsolestdout.log, firewall_log.json -Pattern "pid.*$pid|PID $pid"
```

### Reviewing Behavioral Rule Matches

```powershell
# Find all rule matches in the behavioral engine
Select-String -Path antivirusconsolestdout.log -Pattern "\[BehaviorEngine\] Rule matched"

# Find cloud trust overrides (behavioral alerts preventing bypass)
Select-String -Path antivirusconsolestdout.log -Pattern "IGNORED bypass due to behavioral alerts"
```

## Log Management

### Rotation & Retention

| Setting | Default | Description |
|---|---|---|
| `prune_old_logs` | `true` | Auto-prune old log entries |
| `max_visible_logs` | `2000` | Max entries in Firewall GUI |
| `prune_http_history` | `true` | Auto-prune HTTP history |
| `max_visible_http_events` | `1000` | Max HTTP entries in GUI |
| `save_all_logs` | `false` | Persist all logs to disk |
| `log_full_bodies` | `false` | Log full HTTP bodies (high disk) |

### Installer Verbose Logging Mode

The Inno Setup installer script `installer.iss` adds a **Verbose logging mode** checkbox. It is unchecked by default.

When enabled during installation, it sets firewall `save_all_logs=true` and Owlyshield `HKLM\Software\Owlyshield\VERBOSE_LOGGING=1`. This is intended for debugging and forensic capture sessions, not routine endpoint use.

The launcher controller can change the same Owlyshield verbose logging value after installation. If Owlyshield is already running, the launcher restarts it so the registry-backed logging mode is picked up.

Disable it for normal installs to avoid excessive event volume and disk growth.

### Disk Space Warning

> **⚠️ Logs can grow very large** during intensive malware analysis sessions. The combination of ClamAV databases, YARA rules, behavioral tracking, and full HTTP body logging can consume gigabytes of disk space. Monitor disk usage and clear logs after research sessions.

### Recommended Cleanup

```powershell
# Clear old AV engine logs (keep last 7 days)
Get-ChildItem -Path "*.log" | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-7) } | Remove-Item

# Clear Ghidra analysis artifacts
Remove-Item -Recurse ghidra_scripts/output/*

# Clear extracted source code
Remove-Item -Recurse extracted/*
```

## Driver-Level Logging

Enable verbose kernel driver logging:

```powershell
# Enable via registry
reg add "HKLM\SYSTEM\CurrentControlSet\Services\sanctum_driver\Parameters" /v VerboseLogging /t REG_DWORD /d 1 /f
```

View driver output via:
- **WinDbg**: Attach kernel debugger and watch `DbgPrint` output.
- **DebugView** (Sysinternals): Capture kernel debug messages in real-time.

## See Also

- [[Troubleshooting]] — Common issues and debugging.
- [[Configuration-Reference]] — Log-related settings.
- [[Security-Best-Practices]] — Log security considerations.
