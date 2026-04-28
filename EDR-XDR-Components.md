# EDR & XDR Components

HydraDragonAntivirus incorporates several advanced EDR (Endpoint Detection and Response) and XDR (Extended Detection and Response) modules to provide deep visibility and behavioral monitoring.

## 1. Sanctum EDR
A proof-of-concept EDR written in Rust that focuses on kernel-level monitoring for Windows 11.
- **Alt Syscalls**: Intercepts system calls directly from the kernel to bypass user-mode hooking limitations.
- **ETW-TI**: Subscribes to ETW (Event Tracing for Windows) Threat Intelligence telemetry.
- **Tamper Detection**: Identifies rootkits and unauthorized changes to key system components like `ntdll.dll`.
- **Architecture**: Includes a kernel driver, a user-mode engine (`um_engine`), and a Tauri-based GUI.
- **Install Location**: Sanctum user-mode files are deployed under `C:\Program Files\HydraDragonAntivirus\hydradragon\Sanctum`.

## 2. Owlyshield
A flexible EDR framework designed for novelty detection and behavioral learning.
- **Process Activity Tracking**: Learns the "normal" behavior of application process trees.
- **Novelty Detection**: Uses machine learning (Autoencoders/XGBoost) to detect intrusions based on deviations from learned behavior.
- **Ransomware Protection**: Real-time detection and response to ransomware activities.
- **Cross-Platform**: Designed for both Windows and Linux/IoT servers.

## 3. OpenEDR
An open-source EDR antivirus developed by Comodo (Xcitium).
- **Process Hierarchy Tracking**: Provides granular visibility into process creation and activity.
- **Base Event Analysis**: Collects details on file access, network activity, registry changes, and process events.
- **Components**:
    - **Process Monitor**: Uses an injected DLL and a kernel driver for comprehensive monitoring.
    - **Self-Protection**: Prevents unauthorized changes to the EDR configuration.

## Integration & Telemetry
These components are integrated via a unified communication layer:
- **Named Pipes**: Telemetry data is shared between the EDR modules and the main AV engine.
- **Unified Log Directory**: Detailed logs are maintained for forensic analysis.
- **Action Coordination**: When a threat is detected by any component, the framework coordinates the response, such as process termination and file quarantine.
