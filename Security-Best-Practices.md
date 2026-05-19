# Security Best Practices

Hardening guide for deploying HydraDragonAntivirus securely.

## Driver Signing

All kernel-mode drivers must be signed to load on Windows. HydraDragonAntivirus uses the **HydraDragonAntivirus** certificate for all driver components.

### Certificate Hierarchy

| Driver | Signing Certificate | Notes |
|---|---|---|
| Sanctum Driver | HydraDragonAntivirus | Alt Syscalls kernel driver (Win 11 only) |
| MBRFilter | HydraDragonAntivirus | Disk filter driver (MBR protection) |
| PYAS_Protection | HydraDragonAntivirus | Self-protection driver |
| Owlyshield Minifilter | HydraDragonAntivirus | File system minifilter |
| WinDivert | Third-party signed | Network packet filter (used by Firewall) |

> **Important:** All HydraDragon drivers use the **HydraDragonAntivirus** certificate — not OpenEDR or any other certificate.

### Test Signing vs Production Signing

| Aspect | Test Signing | Production Signing |
|---|---|---|
| **Use Case** | Development and testing | Release builds |
| **Requirement** | Enable Test Signing mode in `bcdedit` | WHQL or EV Code Signing certificate |
| **Secure Boot** | Must be disabled | Compatible |
| **ELAM Support** | ❌ Not supported | ✅ Required for boot-time loading |
| **User Action** | `bcdedit /set testsigning on` | No special user action needed |

### ELAM (Early Launch Anti-Malware)

The Sanctum ELAM driver has special requirements:
- Requires WHQL or Microsoft-approved production signing.
- Test signing is **not sufficient** for ELAM.
- ELAM loads before other third-party drivers at boot time.
- Must be installed via the dedicated `elam_installer` tool.

## Cloud Trust Policy

HydraDragonAntivirus integrates with OpenEDR's Valkyrie cloud analysis. The trust policy is designed to **never blindly trust cloud verdicts**:

### Zero-Trust Behavioral Override

Even when `should_trust_cloud` is set to `true` on a rule, the engine will **refuse to bypass** local detection if any of the following behavioral alerts are active:

| Alert Source | Description |
|---|---|
| **Rootkit** | Rootkit findings or implications detected by kernel driver. |
| **Hypervisor** | Security events from VMM-level monitoring. |
| **KernelApiAlert** | Suspicious kernel-level API calls from driver callbacks. |
| **BehavioralConditions** | Local behavioral rules have started matching. |
| **SuspiciousApiCall** | High-confidence suspicious API patterns detected. |
| **Sanctum** | EDR hits or suspicious syscall sequences from Sanctum. |
| **HighEntropy** | Encrypted/packed buffer detection (ransomware indicator). |
| **FileAction** | Suspicious file manipulation patterns. |
| **ExtensionMatch** | Suspicious file extension patterns (e.g., `.encrypted`). |

### Recommended Cloud Trust Configuration

```yaml
# In all behavioral YAML rules:
should_trust_cloud: false
```

The default for `should_trust_cloud` is `false` in the engine code. This ensures:
1. All detections rely on **local behavioral analysis first**.
2. Cloud verdicts are informational, not authoritative.
3. Process hollowing attacks cannot abuse "clean" cloud labels.

## IPC Security

### Pipe Peer Validation

All Named Pipe connections validate the identity of the connecting process:
1. The server retrieves the client's PID via `GetNamedPipeClientProcessId`.
2. The PID is resolved to an executable path.
3. The path is compared against the expected binary.
4. Unauthorized connections are **immediately rejected**.

This prevents malware from impersonating HydraDragon components by connecting to internal pipes.

### Principle of Least Privilege

| Component | Required Privilege | Reason |
|---|---|---|
| Kernel drivers | System/Kernel | Hardware-level access |
| Owlyshield Engine | Administrator | Minifilter communication |
| Firewall | Administrator | WFP/WinDivert packet filtering |
| AV Engine | Standard User (via Launcher) | File scanning and analysis |

> **Critical:** Always start the stack through `HydraDragonLauncher` to ensure correct user-context resolution of `%APPDATA%`, `%LOCALAPPDATA%`, `%USERPROFILE%`, and `%TEMP%`. Running Owlyshield as a Windows Service will cause path resolution failures.

## Self-Protection Mechanisms

### Driver-Level Protection
- **PYAS_Protection**: Prevents unauthorized termination of AV processes.
- **Process Validation**: Termination requests are validated at the kernel level — only authorized processes can stop the AV.

### Anti-Tamper
- **MBRFilter**: Blocks all writes to Sector 0 (MBR), protecting against bootkits.
- **Sanctum ETW-TI**: Monitors `ntdll.dll` integrity to detect rootkit modifications.
- **File System Minifilter**: Owlyshield tracks file I/O to detect tampering with AV components.

## Hardening Checklist

- [ ] Set `should_trust_cloud: false` in all behavioral rules.
- [ ] Enable `late_blocking_mode: true` in firewall settings.
- [ ] Install all kernel drivers with valid HydraDragonAntivirus certificates.
- [ ] Ensure Sanctum driver is loaded (check via `sc query sanctum_driver`).
- [ ] Verify MBRFilter is active (check via `fltmc`).
- [ ] Exclude `%ProgramFiles%\HydraDragonAntivirus\hydradragon` from other AV products.
- [ ] Review `app_decisions` in `settings.json` — remove any unnecessary Allow entries.
- [ ] Enable `prune_old_logs: true` to prevent unbounded disk growth.
- [ ] Set `block_quic_udp_443: true` to force all TLS traffic through the DPI proxy.
- [ ] Run in a clean Windows 11 VM with snapshots for malware analysis.

## Network Security Considerations

- The JSON-RPC interface listens on `localhost:3030` — ensure no port forwarding or firewall rules expose this externally.
- The embedded TLS proxy (`http-mitm-proxy`) listens on `127.0.0.1:8877` by default — same restriction applies.
- `block_quic_udp_443: true` keeps browsers on the inspectable TCP path while transparent TLS proxy mode is active.
- Review `tls_proxy.bypass_hosts` so malicious domains are not trusted without TLS interception.
