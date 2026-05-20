# Configuration Reference

Complete reference for all configuration files and parameters in HydraDragonAntivirus.

## Firewall Settings (`settings.json`)

**Location:** `hydradragon/HydraDragonFirewall/json/settings.json`

### Network & Filtering

| Parameter | Type | Default | Description |
|---|---|---|---|
| `whitelisted_ips` | `string[]` | `[]` | IP addresses that bypass all filtering rules. |
| `whitelisted_domains` | `string[]` | `[]` | Domain names that bypass all filtering rules. |
| `whitelisted_ports` | `int[]` | `[]` | Ports that bypass all filtering rules. |
| `app_decisions` | `object` | *(see below)* | Per-application Allow/Block decisions. Keys are lowercase full paths. |
| `rules` | `object[]` | `[]` | Inline rule definitions (alternative to YAML rule files). |
| `kernel_block_paths` | `string[]` | `[]` | Paths to block at the kernel level via WFP. |
| `website_path` | `string` | `"website"` | Path to the website blocklist directory. |

### Operation Modes

| Parameter | Type | Default | Description |
|---|---|---|---|
| `late_blocking_mode` | `bool` | `false` | **Recommended: `true`**. When enabled, packets flow normally while decisions are pending. When `false`, all traffic is blocked until an explicit Allow/Block decision is made. |
| `headless_mode` | `bool` | `false` | Run the firewall without the GUI. Useful for automated/server deployments. |
| `no_alert_mode` | `bool` | `false` | Suppress all user-facing alert popups. Actions still logged. |

### Logging

| Parameter | Type | Default | Description |
|---|---|---|---|
| `log_mode` | `bool` | `false` | Enable verbose logging for all network events. |
| `save_all_logs` | `bool` | `false` | Persist all log entries to disk (warning: high disk usage). |
| `prune_old_logs` | `bool` | `true` | Automatically prune old log entries. |
| `max_visible_logs` | `int` | `2000` | Maximum log entries visible in the GUI. |
| `prune_http_history` | `bool` | `true` | Automatically prune old HTTP history entries. |
| `max_visible_http_events` | `int` | `1000` | Maximum HTTP history entries visible in the GUI. |
| `log_full_bodies` | `bool` | `false` | Log complete HTTP request/response bodies (warning: very high disk usage). |

The Inno Setup script `installer.iss` exposes a default-off **Verbose logging mode** installer option. When selected, it changes `save_all_logs` to `true` for firewall diagnostics and enables Owlyshield verbose logging through the registry. Normal installations should keep this disabled.

The HydraDragonLauncher controller also exposes this Owlyshield toggle after installation. Changing it writes `HKLM\Software\Owlyshield\VERBOSE_LOGGING` and restarts Owlyshield if it is running so the new logging mode is applied.

### TLS Proxy

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tls_proxy.mode` | `string` | `"tls_proxy"` | TLS interception mode. |
| `tls_proxy.listen_host` | `string` | `"127.0.0.1"` | Address the TLS proxy listens on. |
| `tls_proxy.listen_port` | `int` | `8877` | Port the TLS proxy listens on. |
| `tls_proxy.block_quic_udp_443` | `bool` | `true` | Block QUIC (UDP/443) to force traffic through the TLS proxy. |
| `tls_proxy.auto_start` | `bool` | `true` | Automatically start the embedded `http-mitm-proxy` backend. |
| `tls_proxy.bypass_hosts` | `string[]` | `[]` | Hosts/domains trusted without TLS interception. |
| `tls_proxy.cert_install_consent` | `bool` | `true` | Allow automatic installation of the local firewall CA certificate. |
| `tls_proxy.handshake_timeout_ms` | `int` | `5000` | TLS ClientHello/SNI wait timeout for transparent interception. |
| `tls_proxy.request_timeout_secs` | `int` | `30` | Request body read timeout. |
| `tls_proxy.response_timeout_secs` | `int` | `30` | Response body read timeout. |

> **Certificate note:** When TLS inspection is enabled with certificate installation consent, the firewall generates and installs a local `HydraDragon Firewall CA` certificate into the Windows trust store and Firefox policy so HTTPS DPI can work. The firewall GUI also provides manual Add Certificate and Remove Certificate actions. The uninstaller removes this CA, related Firefox certificate policy, generated CA files, firewall rules, and HydraDragon-owned Windows proxy settings on a best-effort basis.

### Default `app_decisions`

```json
{
    "system": "Allow",
    "c:\\windows\\system32\\svchost.exe": "Allow",
    "c:\\windows\\syswow64\\svchost.exe": "Allow",
    "c:\\windows\\explorer.exe": "Allow",
    "c:\\program files\\hydradragonantivirus\\hydradragonfirewall\\hydradragonfirewall.exe": "Allow",
    "c:\\program files\\hydradragonantivirus\\hydradragon\\owlyshield\\owlyshield service\\owlyshield_ransom.exe": "Allow"
}
```

> **Note:** All paths must be **lowercase**. The firewall normalizes paths to lowercase for comparison.

---

## Behavioral Rules (YAML)

**Location:** `hydradragon/Owlyshield/rules/*.yaml`

Behavioral detection rules are defined in YAML format and loaded by the Owlyshield behavior engine.

### Rule Structure

```yaml
- name: "HEUR:Win64.Ransomware.BehavesLike.Example"
  should_trust_cloud: false
  author: "Author Name"
  date: "2026-01-01"
  status: test           # test | stable | experimental
  level: critical         # informational | low | medium | high | critical
  severity: 100           # 0-100 score
  enabled: true
  debug: false

  description: |
    Human-readable description of what this rule detects
    and how the malware operates.

  response:
    action: kill           # kill | suspend | quarantine | alert | log
    notify: true
    quarantine_path: true

  conditions:
    - type: File
      op: "create"
      path_pattern: "*.encrypted"

    - type: Registry
      op: "set_value"
      key_pattern: "HKCU\\Software\\*\\Run\\*"

    - type: Process
      op: "create"
      pattern: "cmd.exe /c vssadmin*"

    - type: Heuristic
      metric: "entropy_written"
      threshold: 7.5

  stages:
    - name: "initial_access"
      conditions: ["file_drop", "reg_persistence"]
    - name: "execution"
      conditions: ["process_spawn", "script_exec"]

  min_stages_satisfied: 2
```

### Key Rule Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | `string` | *required* | HEUR-style detection name. |
| `should_trust_cloud` | `bool` | `false` | If `true`, cloud "clean" verdicts can bypass this rule. **Default is `false` for maximum security.** |
| `enabled` | `bool` | `true` | Whether the rule is active. |
| `severity` | `int` | `50` | Threat severity score (0-100). |
| `level` | `string` | `"medium"` | Alert priority level. |
| `debug` | `bool` | `false` | Enable verbose debug logging for this rule. |
| `min_stages_satisfied` | `int` | `0` | Minimum attack stages that must match before triggering. |

### Condition Types

| Type | Fields | Description |
|---|---|---|
| `File` | `op`, `path_pattern` | File system operations (create, write, delete, rename). |
| `Registry` | `op`, `key_pattern`, `value_name`, `expected_data` | Registry modifications. |
| `Process` | `op`, `pattern` | Process creation/termination patterns. |
| `Service` | `op`, `name_pattern` | Windows service changes. |
| `Network` | `op`, `dest_pattern` | Network connection patterns. |
| `Api` | `name_pattern`, `module_pattern` | Suspicious API call sequences. |
| `Heuristic` | `metric`, `threshold` | Statistical anomaly thresholds. |

### Response Actions

| Action | Description |
|---|---|
| `kill` | Terminate the process immediately. |
| `suspend` | Suspend the process for investigation. |
| `quarantine` | Move the executable to quarantine. |
| `alert` | Show a user alert via the Firewall GUI. |
| `log` | Log the detection silently. |

---

## Firewall Rules (YAML)

**Location:** `hydradragon/HydraDragonFirewall/rules/rules.yaml`

### Rule Structure

```yaml
rules:
  - name: "Block Telegram Bots"
    description: "Prevents data exfiltration via Telegram bots"
    enabled: true
    protocol: https        # tcp | udp | http | https | any
    action: ask            # allow | block | ask | traffic_attack
    condition_logic: and   # and | or

    domain:
      domains: ["api.telegram.org"]
      case_insensitive: true

    url:
      patterns: ["*/bot*/sendMessage*"]

    json_match:
      key: "chat_id"
      value: ""            # empty = match any value
```

### Firewall Rule Actions

| Action | Description |
|---|---|
| `allow` | Permit the traffic silently. |
| `block` | Drop the packet immediately. |
| `ask` | Show a prompt in the Firewall GUI for user decision. |
| `traffic_attack` | Flag as a network-based attack indicator. |

### Advanced Firewall Conditions

| Condition | Example | Description |
|---|---|---|
| `domain` | `domains: ["*.evil.com"]` | Match by domain name (supports wildcards). |
| `url` | `patterns: ["*/api/webhooks/*"]` | Match URL path patterns. |
| `dst_port` | `ports: [80, 443]` | Match destination ports. |
| `regex` | `pattern: "powershell.*-enc"` | Match content with regex. |
| `encoding` | `base64` or `hex` | Decode content before matching. |
| `json_match` | `key: "content"` | Match JSON keys in HTTP bodies. |
| `file_type` | `file_types: ["exe", "dll"]` | Match file types in transfers. |
| `entropy_threshold` | `7.95` | Detect encrypted/compressed exfiltration. |
| `localhost_type` | `loopback` or `all` | Match local traffic patterns. |

---

## Owlyshield Engine Settings

**Location:** `hydradragon/Owlyshield/rules/settings.yaml`

```yaml
behavior_rules_path: "behavior_rules.yaml"
win_verify_trust_path: "WinVerifyTrust.yaml"
```

| Parameter | Description |
|---|---|
| `behavior_rules_path` | Path to the main behavioral rule definitions. |
| `win_verify_trust_path` | Path to Windows code-signing trust rules. |

---

## Environment Variables

| Variable | Purpose |
|---|---|
| `VERBOSE_LOGGING` | Enable driver-level verbose logging (set in registry). |
| `HYDRADRAGON_HOME` | Override the installation root directory. |

---

## Registry Keys

| Key | Purpose |
|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Services\sanctum_driver` | Sanctum driver configuration. |
| `HKLM\SYSTEM\CurrentControlSet\Services\MBRFilter` | MBRFilter driver status. |
| `HKLM\Software\Owlyshield\VERBOSE_LOGGING` | Installer-controlled Owlyshield verbose logging value. `0` by default, `1` when `installer.iss` Verbose logging mode is selected. |
| `HKLM\SYSTEM\CurrentControlSet\Services\owlyshield_minifilter` | Owlyshield minifilter configuration. |

