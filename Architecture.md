# System Architecture

HydraDragonAntivirus is designed as a multi-layered security antivirus, integrating various open-source and custom-built components into a unified framework for malware detection and system protection.

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                            USER SPACE                                        │
│                                                                              │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  HydraDragon    │   │  Firewall GUI    │   │  Sanctum GUI             │  │
│  │  Service (C#)   │   │  (Tauri/Rust)    │   │  (Tauri/Rust)            │  │
│  └───────┬─────────┘   └───────┬──────────┘   └───────┬──────────────────┘  │
│          │                     │                       │                     │
│  ┌───────▼─────────────────────▼───────────────────────▼──────────────────┐  │
│  │                     Named Pipe IPC Layer                               │  │
│  │  HydraDragonAV | hydradragon_to_owlyshield | HydraHipEvent | etc.     │  │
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
│  │  • DPI          │   │  • Valkyrie Cloud│   │  • Signature Matching    │  │
│  │  • TLS Proxy    │   │  • Self-Protect  │   │  • Heuristic Detection   │  │
│  │  • Rule Engine  │   │                  │   │                          │  │
│  └─────────────────┘   └──────────────────┘   └──────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                            KERNEL SPACE                                      │
│                                                                              │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────────┐  │
│  │  Sanctum Driver │   │  Owlyshield      │   │  MBRFilter               │  │
│  │  (.sys)         │   │  Minifilter(.sys) │   │  (.sys)                  │  │
│  │                 │   │                  │   │                          │  │
│  │  Alt Syscalls   │   │  File I/O Track  │   │  Sector 0 Protection     │  │
│  │  (Win 11 only)  │   │  IRP Monitoring  │   │  Bootkit Prevention      │  │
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

## Core Hub: `HydraDragonService`

The `HydraDragonService` is the primary orchestrator for the entire usermode security stack. It provides:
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
| TLS Inspection | mitmproxy (local) | Decrypt HTTPS for content analysis |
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
| Engine crash | HydraDragonService restarts processes with backoff |
| Cloud unreachable | Graceful degradation to local-only analysis |
| Scan engine timeout | Bounded thread pool prevents cascading failures |
| Quarantine full | Logs warning, oldest entries pruned if `prune_old_logs` enabled |

## Hardened Rule Delivery Model

HydraDragon uses a **Zero-Disk Rule Architecture** to prevent post-infection tampering and path-based attacks:

1. **Authenticated Memory Push**: All kernel-mode protection rules (File, Process, Registry, and Hooking) are pushed into memory by the `sanctum_ppl_runner.exe`.
2. **PPL Enforcement**: The communication channel is gated by Windows Antimalware ProtectedLight (PPL). Only a process with the correct PPL signer and image identity can modify the kernel's active security policy.
3. **Boot-Time Resilience**: Drivers initialize in an "Awaiting Rules" state, avoiding boot-time file I/O races and ensuring that the system is protected as soon as the PPL runner initializes.
4. **Defense Against Early-Boot Sabotage**: By embedding rules within the PPL-protected runner, we prevent malware from tampering with rule files. To defend against **early-launched malware** that attempts to delete the AV binaries before they can start, HydraDragon utilizes **ELAM (Early Launch Anti-Malware)** to establish a trusted boot-chain before third-party code executes.


