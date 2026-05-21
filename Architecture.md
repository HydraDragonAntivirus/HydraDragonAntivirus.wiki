# System Architecture

HydraDragonAntivirus is designed as a multi-layered security antivirus, integrating various open-source and custom-built components into a unified framework for malware detection and system protection.

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                            USER SPACE                                        │
│                                                                              │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  HydraDragon    │   │  Firewall GUI    │   │  Sanctum GUI             │  │
│  │  Launcher (Rust)│   │  (Tauri/Rust)    │   │  (Tauri/Rust)            │  │
│  └───────┬─────────┘   └───────┬──────────┘   └───────┬──────────────────┘  │
│          │                     │                       │                     │
│  ┌───────▼─────────────────────▼───────────────────────▼──────────────────┐  │
│  │                     Named Pipe IPC Layer                               │  │
│  │  HydraDragonAV | hydradragon_to_owlyshield | HydraHipEvent | etc.      │  │
│  └───────┬─────────────────────┬───────────────────────┬──────────────────┘  │
│          │                     │                       │                     │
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
│                                                                              │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  Firewall       │   │  OpenEDR         │   │  TinyAntivirus           │  │
│  │  Engine (Rust)  │   │  (C++ EDR)       │   │  (Polymorphic Scanner)   │  │
│  │                 │   │                  │   │                          │  │
│  │  • WinDivert    │   │  • Process Mon   │   │  • Disinfection          │  │
│  │  • DPI          │   │  • Valkyrie Cloud│   │  • Sality detection      │
│  │  • TLS Proxy    │   │  • Self-Protect  │   │  • Heuristic Detection   │  │
│  │  • Rule Engine  │   │                  │   │                          │  │
│  └─────────────────┘   └──────────────────┘   └──────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                            KERNEL SPACE                                      │
│                                                                              │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  Sanctum Driver │   │  Owlyshield      │   │  MBRFilter               │  │
│  │  (.sys)         │   │  Minifilter(.sys)│   │  (.sys)                  │  │
│  │                 │   │                  │   │                          │  │
│  │  Alt Syscalls   │   │  File I/O Track  │   │  Sector 0 Protection     │  │
│  │  (Win 11 based) │   │  IRP Monitoring  │   │  Bootkit Prevention      │  │
│  └─────────────────┘   └──────────────────┘   └──────────────────────────┘  │
│                                                                              │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  PYAS_Protection│   │  WinDivert       │   │  HyperDbg (Optional)     │  │
│  │  (.sys)         │   │  (Network Filter)│   │  Hypervisor Debugging    │  │
│  │                 │   │                  │   │                          │  │
│  │  AV Self-Defense│   │  Packet Capture  │   │  VMM-Level Monitoring    │  │
│  └─────────────────┘   └──────────────────┘   └──────────────────────────┘  │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Core Hub: `HydraDragonLauncher`

The `HydraDragonLauncher` is the primary orchestrator for the entire usermode security stack. It provides:
- **Sequential Initialization**: Executes the ELAM installer, starts the PPL Runner service, and launches all engines in the correct order.
- **Active Supervision**: Monitors the **C++ AV Engine** (`HydraDragonAV.exe`) and the **Python Core** (`antivirus.py`), automatically restarting them if they fail.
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
- **PYAS_Protection**: Driver for self-protection of the antivirus processes.
- **Owlyshield Minifilter**: File system minifilter for tracking file activity (IRP operations).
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

1. **File/Process Event**: Captured by a kernel driver (Sanctum/Owlyshield minifilter) or the Python RTP.
2. **Notification**: Sent via Named Pipe to the main AV engine (`antivirus.py`).
3. **Analysis**:
    - **Static**: ClamAV signatures, YARA rules, Xvirus AI detection, PE feature extraction, ML prediction.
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
- **Minifilter Efficiency**: Owlyshield minifilter uses IRP completion callbacks to minimize kernel-mode overhead.

## Error Handling & Recovery

| Failure | Recovery |
|---|---|
| Driver crash | Boot-start MBRFilter ensures baseline protection; others reload via Auto-Start (2) |
| Engine crash | HydraDragonLauncher restarts processes with backoff |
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
├─ Zillya AVEngine SDK Integration ⭐ NEW
│  ├─ Signature-based detection with heuristics
│  ├─ Service-backed scanner (AVEngineService.exe)
│  ├─ Named pipe integration (ZSDK pipe)
│  ├─ Extensive .dat signature database
│  └─ Minimal mode Rust integration
│
├─ Xvirus SDK Integration ⭐ NEW
│  ├─ Deep learning-based detection
│  ├─ ONNX Runtime AI models
│  ├─ Malware confidence scoring (0.0-1.0)
│  └─ Hybrid signatures + neural networks
│
├─ C++ Native Engine (HydraDragonAV.exe)
│  ├─ Direct ClamAV integration
│  ├─ Embedded YARA engine
│  ├─ Xvirus SDK integration
│  └─ Named Pipe IPC for Python core
│
└─ Multi-Engine Correlation
   └─ Unified verdict from all engines

Phase 5: Future Roadmap
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
├─ Enhanced Xvirus Integration
│  ├─ Cloud reputation lookups
│  └─ Custom model training
│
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
| **Signature** | Zillya AVEngine | Signatures + heuristics | ✅ Active |
| **Pattern** | YARA-X | Rule-based detection | ✅ Active |
| **AI/ML** | Xvirus SDK | Deep learning + signatures | ✅ Active |
| **AI/ML** | XGBoost | Gradient boosting | ✅ Active |
| **Behavioral** | Owlyshield | Novelty detection + rules | ✅ Active |
| **EDR** | Sanctum | Syscall monitoring | ✅ Active |
| **EDR** | OpenEDR | Cloud telemetry | ✅ Active |
| **Static** | DIE | Packer/compiler detection | ✅ Active |
| **Forensics** | Hayabusa | Sigma rule analysis | ✅ Active |
| **Network** | Firewall | DPI + blocklists | ✅ Active |

### Xvirus Integration Highlights

The Xvirus SDK represents a significant advancement in HydraDragon's detection capabilities:

- **Native C++ Integration**: Directly embedded in [`HydraDragonAV.exe`](../HydraDragonAV/HydraDragonAV/HydraDragonAV.cpp) for maximum performance
- **AI-Powered**: Uses ONNX Runtime to execute deep learning models trained on millions of samples
- **Confidence Scoring**: Provides malware probability scores (0.0-1.0) for better decision-making
- **Hybrid Approach**: Combines traditional signatures with neural network analysis
- **Automatic Updates**: Self-updating database and models without manual intervention
- **Low False Positives**: Trained to minimize false alarms while maintaining high detection rates

### Multi-Engine Synergy

The combination of multiple engines provides:

1. **Redundancy**: If one engine fails or is bypassed, others continue protection
2. **Complementary Detection**: Each engine excels at different threat types
3. **Confidence Aggregation**: Multiple detections increase verdict confidence
4. **Zero-Day Coverage**: AI engines (Xvirus, XGBoost) detect unknown threats
5. **Behavioral Context**: Owlyshield adds runtime behavior analysis

## Hardened Rule Delivery Model

HydraDragon uses a **Zero-Disk Rule Architecture** to prevent post-infection tampering and path-based attacks (For Kernel):

 1. **Zero Disk Dependency**: Kernel drivers no longer read configuration or exclusion rules from hardcoded disk paths (e.g., `C:\Program Files\HydraDragonAntivirus\hydradragon`). This eliminates **Directory Squatting** and **TOCTOU (Time-of-Check to Time-of-Use)** vulnerabilities where an attacker could replace or "poison" rule files before the driver initializes.
 2. **Early-Boot Resilience**: By moving rules from disk to memory, we mitigate attacks where **early-launched malware** attempts to delete or replace rule files before the AV service starts. However, in a "Post-Infection" scenario where malware has already achieved persistence, it may attempt to delete the AV binaries themselves. To defend against this, HydraDragon relies on **ELAM (Early Launch Anti-Malware)** and **PPL (Protected Process Lite)** to ensure the antivirus core initializes and protects itself before third-party malicious code can execute.

## See Also

- [`Detection-Engines.md`](Detection-Engines.md) - Detailed engine comparison
- [`Xvirus-Integration.md`](Xvirus-Integration.md) - Xvirus SDK integration guide
- [`ClamAV-Integration.md`](ClamAV-Integration.md) - ClamAV setup and usage
- [`YARA-X-Usage.md`](YARA-X-Usage.md) - YARA rule management
- [`AI-ML-Models.md`](AI-ML-Models.md) - Machine learning models
- [`Behavioral-Engine-HIPS.md`](Behavioral-Engine-HIPS.md) - Behavioral analysis
