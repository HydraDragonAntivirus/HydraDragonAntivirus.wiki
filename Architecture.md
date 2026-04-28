# System Architecture

HydraDragonAntivirus is designed as a multi-layered security antivirus, integrating various open-source and custom-built components into a unified framework for malware detection and system protection.

## Core Hub: `antivirus.py`
The `hydradragon/antivirus_scripts/antivirus.py` script acts as the central integration point. It orchestrates the following:
- **Real-Time Protection (RTP)**: Monitors system events and file access.
- **Inter-Process Communication (IPC)**: Uses Named Pipes to communicate with the EDR components (`Sanctum`, `Owlyshield`) and the `Firewall`.
- **Scan Engine Orchestration**: Dispatches scan requests to ClamAV, YARA-X, AI/ML models, and specialized analysis tools (unpackers/decompilers).

## Layers of Defense

### 1. User-Mode Layer
- **AV Engine**: Python-based engine handling static and dynamic analysis.
- **EDR User-Mode Engines**: `um_engine` (Sanctum) and `Owlyshield` (Rust) for process monitoring and novelty detection.
- **Firewall UI**: Tauri-based GUI for managing network policies.

### 2. Kernel-Mode Layer (Drivers)
- **Sanctum Driver**: Implements "Alt Syscalls" for Windows 11 to intercept and monitor system calls from the kernel.
- **MBRFilter**: A disk filter driver protecting Sector 0 (MBR) from unauthorized writes.
- **PYAS_Protection**: Driver for self-protection of the antivirus processes.
- **Owlyshield Minifilter**: File system minifilter for tracking file activity.
- **WinDivert**: Used by the Firewall for low-level packet filtering.

## Data Flow
1. **File/Process Event**: Captured by a kernel driver (Sanctum/Owlyshield) or the Python RTP.
2. **Notification**: Sent via Named Pipe to the main AV engine (`antivirus.py`).
3. **Analysis**: 
    - **Static**: ClamAV signatures, YARA rules, PE feature extraction, ML prediction.
    - **Deep Analysis**: If suspected to be packed/obfuscated, the file is sent to the appropriate analysis tool (e.g., UPX, de4dot, PyInstaller extractor).
4. **Action**: If malicious, the file is quarantined (`C:\ProgramData\HydraDragonAntivirus\Quarantine`) and the user is notified.

## Network Integration
The Firewall operates independently but can be configured to block malicious beacons identified during binary analysis. It uses optimized blocklists and performs deep packet inspection with HTTP telemetry.

## Performance Optimization
- **Thread Pooling**: Uses a bounded thread pool to manage concurrent scan tasks and periodic updates.
- **Caching**: Implements various caches (MD5, PE features, DIE results) to minimize redundant analysis.
