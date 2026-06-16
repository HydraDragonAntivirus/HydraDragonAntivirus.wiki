# System Architecture

HydraDragonAntivirus is designed as a multi-layered security antivirus, integrating various open-source and custom-built components into a unified framework for malware detection and system protection.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            USER SPACE                                       │
│                                                                             │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  HydraDragon    │   │  Firewall GUI    │   │  Sanctum GUI             │  │
│  │  Launcher (Rust)│   │  (Tauri/Rust)    │   │  (Tauri/Rust)            │  │
│  └───────┬─────────┘   └───────┬──────────┘   └───────┬──────────────────┘  │
│          │                     │                       │                    │
│  ┌───────▼─────────────────────▼───────────────────────▼──────────────────┐ │
│  │                     Named Pipe IPC Layer                               │ │
│  │  HydraDragonAV | hydradragon_to_owlyshield | HydraHipEvent | etc.      │ │
│  └───────┬─────────────────────┬───────────────────────┬──────────────────┘ │
│          │                     │                       │                    │
│  ┌───────▼─────────┐   ┌──────▼───────────┐   ┌───────▼──────────────────┐  │
│  │  antivirus.py   │   │  Owlyshield      │   │  Sanctum um_engine       │  │
│  │  (Core Engine)  │   │  (Behavioral EDR)│   │  (Syscall Monitor)       │  │
│  │                 │   │                  │   │                          │  │
│  │  • ClamAV       │   │  • ML Novelty    │   │  • Alt Syscalls          │  │
│  │  • YARA-X       │   │  • Behavior Rules│   │  • ETW-TI                │  │
│  │  • AI/ML Models │   │  • HIPS Alerts   │   │  • Tamper Detection      │  │
│  │  • PE Analyzer  │   │  • Cloud Relay   │   │  • DLL Injection Monitor │  │
│  │  • Unpackers    │   │  • Ransomware    │   │                          │  │
│  └─────────────────┘   └──────────────────┘   └──────────────────────────┘  │
│                                                                             │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  Firewall       │   │  OpenEDR         │   │  TinyAntivirus           │  │
│  │  Engine (Rust)  │   │  (C++ EDR)       │   │  (Polymorphic Scanner)   │  │
│  │                 │   │                  │   │                          │  │
│  │  • WinDivert    │   │  • Process Mon   │   │  • Disinfection          │  │
│  │  • DPI          │   │  • Valkyrie Cloud│   │  • Sality detection      │  │ 
│  │  • TLS Proxy    │   │  • Self-Protect  │   │  • Heuristic Detection   │  │
│  │  • Rule Engine  │   │                  │   │                          │  │
│  └─────────────────┘   └──────────────────┘   └──────────────────────────┘  │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                            KERNEL SPACE                                     │
│                                                                             │
│  ┌─────────────────┐   ┌──────────────────────────────────────────────────┐ │
│  │  Sanctum Driver │   │  MBRFilter (.sys)                                │ │
│  │  (.sys)         │   │                                                  │ │
│  │                 │   │  Sector 0 Protection / Bootkit Prevention        │ │
│  │  Alt Syscalls   │   │                                                  │ │
│  │  (Win 11 based) │   └──────────────────────────────────────────────────┘ │
│  └─────────────────┘                                                        │
│                                                                             │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  edrdrv         │   │  WinDivert       │   │  HyperDbg (Optional)     │  │
│  │  (.sys)         │   │  (Network Filter)│   │  Hypervisor Debugging    │  │
│  │                 │   │                  │   │                          │  │
│  │  EDR Telemetry  │   │  Packet Capture  │   │     VMM-Level Monitoring │  │
│  └─────────────────┘   └──────────────────┘   └──────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Core Hub: `HydraDragonController`

The `HydraDragonController` is the primary orchestrator for the entire usermode security stack. It provides:
- **Sequential Initialization**: Executes the ELAM installer, starts the PPL Runner service, and launches all engines in the correct order.
- **Active Supervision**: Monitors the **Rust AV Engine** (`HydraDragonAV.exe`) and the **Python Core** (`antivirus.py`), automatically restarting them if they fail.
- **Environment Management**: Configures critical system paths (`SANCTUM_HOME`) for all child processes.

### Central Integration: `antivirus.py`

The `hydradragon/antivirus_scripts/antivirus.py` script acts as the central analysis hub. It orchestrates:
- **Real-Time Protection (RTP)**: Monitors system events and file access via kernel notifications.
- **Inter-Process Communication (IPC)**: Uses Named Pipes to communicate with the EDR components (`Sanctum`, `Owlyshield`) and the `Firewall`.
- **Scan Engine Orchestration**: Dispatches scan requests to ClamAV, YARA-X, AI/ML models, and specialized analysis tools.

## Layers of Defense

### 1. User-Mode Layer
- **AV Engine**: Python-based engine handling static and dynamic analysis.
- **EDR User-Mode Engines**: `um_engine` (Sanctum) and `Owlyshield` (Rust) for process monitoring and novelty detection.
- **Firewall UI**: Tauri-based GUI for managing network policies.

### 2. Kernel-Mode Layer (Drivers)
- **Sanctum Driver**: Implements "Alt Syscalls" for Windows 11 to intercept and monitor system calls from the kernel.
- **MBRFilter**: A disk filter driver protecting Sector 0 (MBR) from unauthorized writes.
- **edrdrv**: OpenEDR kernel telemetry driver. All kernel→usermode events are delivered exclusively via the **OpenEDR LBVS (Log Binary Variant Stream)** `FltSendMessage` path — the old Owlyshield IRP queue (`AddIrpMessage`) has been fully removed. Event producers: `procmon`, `regmon`, `filemon`, `ProcessProtection`, `AmsiProtection`, `RootkitDetector`. The Owlyshield minifilter (`.sys`) has been removed — `edrdrv`'s `filemon` already covers file I/O tracking, making a second minifilter redundant.
- **WinDivert**: Used by the Firewall for low-level packet filtering.

## Data Flow: Threat Detection

```
  ┌──────────┐     ┌──────────────┐     ┌─────────────────┐
  │ Kernel   │     │  User-Mode   │     │  Decision       │
  │ Event    │────►│  Processing  │────►│  & Response     │
  └──────────┘     └──────────────┘     └─────────────────┘
       │                  │                      │
       │                  │                      ▼
  ┌────▼─────┐     ┌──────▼──────┐     ┌─────────────────┐
  │ Driver   │     │ Static Scan │     │ Action:         │
  │ captures │     │ ClamAV +    │     │ • Quarantine    │
  │ file I/O │     │ YARA-X +    │     │ • Kill Process  │
  │ or API   │     │ ML Models   │     │ • HIPS Alert    │
  │ call     │     └──────┬──────┘     │ • Block Network │
  └──────────┘            │            │ • Log           │
                   ┌──────▼──────┐     └─────────────────┘
                   │ Deep        │
                   │ Analysis:   │
                   │ • Unpackers │
                   │ • Ghidra    │
                   │ • Decompile │
                   └─────────────┘
```

### Detailed Flow

1. **File/Process Event**: Captured by a kernel driver (Sanctum/OpenEDR).
2. **Notification**: Sent via Named Pipe to the main AV engine (`antivirus.py`).
3. **Analysis**:
    - **Static**: ClamAV signatures, YARA rules, PE feature extraction, ML prediction.
    - **Behavioral**: Owlyshield behavior engine evaluates against YAML rules, checks entropy, API patterns, and attack stages.
    - **Deep Analysis**: If suspected to be packed/obfuscated, the file is sent to the appropriate analysis tool (e.g., UPX, de4dot, PyInstaller extractor, Ghidra).
4. **Cloud Correlation** (Optional): OpenEDR relays telemetry to Valkyrie cloud for additional analysis. Cloud results are **never trusted blindly** — local behavioral alerts always take precedence.
5. **Action**: If malicious, the file is quarantined (`C:\ProgramData\HydraDragonAntivirus\Quarantine`) and the user is notified via the Firewall GUI (HydraHipEvent pipe).

## Behavioral Alert Override Architecture

The behavior engine implements a **"Local-First"** trust model:

```
Cloud says "Safe"
        │
        ▼
┌───────────────────────────────────────┐
│  Check Local Behavioral Indicators:   │
│                                       │
│  Rootkit findings?         ─── YES ──►│── IGNORE cloud, continue rule
│  Hypervisor alerts?        ─── YES ──►│── IGNORE cloud, continue rule
│  Kernel API alerts?        ─── YES ──►│── IGNORE cloud, continue rule
│  Sanctum EDR hits?         ─── YES ──►│── IGNORE cloud, continue rule
│  Behavioral conditions?    ─── YES ──►│── IGNORE cloud, continue rule
│  Suspicious API calls?     ─── YES ──►│── IGNORE cloud, continue rule
│  High entropy?             ─── YES ──►│── IGNORE cloud, continue rule
│  File/extension action?    ─── YES ──►│── IGNORE cloud, continue rule
│                                       │
│  ALL clear?                ─── YES ──►│── Trust cloud, skip rule
└───────────────────────────────────────┘
```

## Network Integration

The Firewall operates independently but can be configured to block malicious beacons identified during binary analysis. It uses optimized blocklists and performs deep packet inspection with HTTP telemetry.

### Network Stack

| Layer | Component | Function |
|---|---|---|
| Packet Capture | WinDivert (kernel) | Low-level packet interception |
| Filtering | Firewall Engine (Rust) | Rule matching, DPI, entropy analysis |
| TLS Inspection | Embedded `http-mitm-proxy` | Decrypt HTTPS for content analysis |
| Alerting | HydraHipEvent pipe | HIPS prompts for user decisions |
| Blocklists | Website signatures | Domain/URL-based blocking |

## Performance Architecture

- **Thread Pooling**: Uses a bounded thread pool to manage concurrent scan tasks and periodic updates.
- **Caching**: Implements various caches (MD5, PE features, DIE results) to minimize redundant analysis.
- **Async Orchestration**: Uses an event-driven model for I/O-bound tasks like IPC and database updates.
- **edrdrv Efficiency**: `edrdrv` uses IRP completion callbacks and the OpenEDR LBVS binary stream to minimize kernel-mode serialization overhead.

## Error Handling & Recovery

| Failure | Recovery |
|---|---|
| Driver crash | Boot-start MBRFilter ensures baseline protection; others reload via Auto-Start (2) |
| Engine crash | HydraDragonController restarts processes with backoff |
| Cloud unreachable | Graceful degradation to local-only analysis |
| Scan engine timeout | Bounded thread pool prevents cascading failures |
| Quarantine full | Logs warning, oldest entries pruned if `prune_old_logs` enabled |

## Detection Engine Evolution Timeline

HydraDragonAntivirus has evolved through multiple phases, continuously adding new detection capabilities:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DETECTION ENGINE TIMELINE                                │
└─────────────────────────────────────────────────────────────────────────────┘

Phase 1: Foundation (Early Development)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
├─ ClamAV Integration
│  └─ Signature-based detection with daily updates
│
├─ YARA Rules
│  └─ Custom pattern matching for malware families
│
└─ Python Core Engine
   └─ Orchestration and file analysis

Phase 2: Machine Learning (Mid Development)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
├─ XGBoost Models
│  ├─ PE file classification
│  └─ JavaScript malware detection
│
├─ Owlyshield Novelty Detection
│  └─ Autoencoder-based behavioral anomaly detection
│
└─ Enhanced YARA-X
   └─ Upgraded to YARA-X for better performance

Phase 3: Behavioral & EDR (Advanced Development)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
├─ Owlyshield Behavioral Engine
│  ├─ YAML-based behavior rules
│  ├─ Process tree monitoring
│  └─ Ransomware-specific detection
│
├─ Sanctum Driver
│  ├─ Alt Syscall monitoring (Windows 11)
│  └─ Kernel-level protection
│
├─ OpenEDR Integration
│  └─ Cloud telemetry and Valkyrie correlation
│
└─ MBRFilter
   └─ Boot sector protection

Phase 4: AI Enhancement (Current - 2026)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
├─ C++ Native Engine (HydraDragonAV.exe)
│  ├─ Direct ClamAV integration
│  ├─ Embedded YARA engine
│  └─ Named Pipe IPC for Python core
│
└─ Multi-Engine Correlation
   └─ Unified verdict from all engines

Phase 5: Future Roadmap
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
├─ Advanced Behavioral Analysis
│  ├─ Graph-based attack pattern detection
│  └─ Memory forensics integration
│
└─ Threat Intelligence
   ├─ MITRE ATT&CK mapping
   └─ IOC correlation
```

### Current Detection Stack (2026)

| Layer | Engine | Technology | Status |
|-------|--------|------------|--------|
| **Signature** | ClamAV | Pattern matching | ✅ Active |
| **Pattern** | YARA-X | Rule-based detection | ✅ Active |
| **AI/ML** | XGBoost | Gradient boosting | ✅ Active |
| **Behavioral** | Owlyshield | Novelty detection + rules | ✅ Active |
| **EDR** | Sanctum | Syscall monitoring | ✅ Active |
| **EDR** | OpenEDR | Cloud telemetry | ✅ Active |
| **Static** | DIE | Packer/compiler detection | ✅ Active |
| **Forensics** | Hayabusa | Sigma rule analysis | ✅ Active |
| **Network** | Firewall | DPI + blocklists | ✅ Active |

### Multi-Engine Synergy

The combination of multiple engines provides:

1. **Redundancy**: If one engine fails or is bypassed, others continue protection
2. **Complementary Detection**: Each engine excels at different threat types
3. **Confidence Aggregation**: Multiple detections increase verdict confidence
4. **Zero-Day Coverage**: AI engines (XGBoost) detect unknown threats
5. **Behavioral Context**: Owlyshield adds runtime behavior analysis

## Kernel Telemetry Architecture (LBVS)

All kernel-mode events from `edrdrv` are delivered to the Rust usermode (`owlyshield_predict`) via the **OpenEDR LBVS** binary stream over `FltSendMessage`/`FilterGetMessage`. There is no longer a separate Owlyshield IRP queue.

### Event Carriers

| SysmonEvent | Hex | Produced By | Description |
|---|---|---|---|
| `ProcessCreate` | `0x0001` | `procmon.cpp` | Process creation |
| `ProcessTerminate` | `0x0005` | `procmon.cpp` | Process exit |
| `FileCreate` / file events | `0x000B`+ | `filemon.cpp` | File I/O IRP events |
| `ProcessOpen` | `0x000D` | `ProcessProtection.cpp` | Handle open + termination attempts |
| `DeviceIoControl` | `0x000E` | `ProcessProtection.cpp`, `AmsiProtection.cpp`, `RootkitDetector.cpp` | Kernel API hooks, AMSI events, rootkit findings |
| Registry events | `0x000C`+ | `regmon.cpp` | Registry read/write/delete |

### OwlyHook LBVS Fields (kernel API hooks, AMSI, rootkit)

When `irp_op == 0x000E` (DeviceIoControl carrier), [`openedr_lbvs.rs`](Owlyshield/owlyshield_predict/src/windows/openedr_lbvs.rs) reads:

| Field | ID | Type | Meaning |
|---|---|---|---|
| `OwlyHookEventType` | 102 | `uint32` | IRP opcode (`IRP_USERMODE_HOOK_EVENT`, `IRP_ROOTKIT_*`, etc.) |
| `OwlyHookFunctionName` | 103 | `wstr` | API function name or label |
| `OwlyHookArg1`–`Arg4` | 104–107 | `uint64` | Raw API arguments |
| `OwlyHookSourcePid` | 108 | `uint32` | Source/attacker PID |

### Self-Protection Registry Rules

Registry protection paths are configured in [`edrsvc.cfg`](OpenEDR/edrav2/iprj/edrsvc/data/edrsvc.cfg) under `selfprotect.regRules`. The service reads this at startup via `SystemMonitorController::updateRegRules()` which issues `CMD_ERDDRV_IOCTL_UPDATE_REG_RULES` to the kernel driver. All protected keys use `AccessType::NoAccess` with `recursive:true`.

## Hardened Rule Delivery Model

HydraDragon uses a **Zero-Disk Rule Architecture** to prevent post-infection tampering and path-based attacks (For Kernel):

 1. **Zero Disk Dependency**: Kernel drivers no longer read configuration or exclusion rules from hardcoded disk paths (e.g., `C:\Program Files\HydraDragonAntivirus\hydradragon`). This eliminates **Directory Squatting** and **TOCTOU (Time-of-Check to Time-of-Use)** vulnerabilities where an attacker could replace or "poison" rule files before the driver initializes.
 2. **Early-Boot Resilience**: By moving rules from disk to memory, we mitigate attacks where **early-launched malware** attempts to delete or replace rule files before the AV service starts. However, in a "Post-Infection" scenario where malware has already achieved persistence, it may attempt to delete the AV binaries themselves. To defend against this, HydraDragon relies on **ELAM (Early Launch Anti-Malware)** and **PPL (Protected Process Lite)** to ensure the antivirus core initializes and protects itself before third-party malicious code can execute.

## See Also

- [`Detection-Engines.md`](Detection-Engines.md) - Detailed engine comparison
- [`ClamAV-Integration.md`](ClamAV-Integration.md) - ClamAV setup and usage
- [`YARA-X-Usage.md`](YARA-X-Usage.md) - YARA rule management
- [`AI-ML-Models.md`](AI-ML-Models.md) - Machine learning models
- [`Behavioral-Engine-HIPS.md`](Behavioral-Engine-HIPS.md) - Behavioral analysis
