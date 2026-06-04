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

- **Kernel Telemetry Source**: File I/O, process, registry, and kernel API hook events are received from **`edrdrv`** via the **OpenEDR LBVS** binary stream (`FltSendMessage`/`FilterGetMessage`). The standalone Owlyshield minifilter driver has been removed — `edrdrv`'s `filemon` module is the sole file system monitoring source.



## 3. OpenEDR

An open-source EDR antivirus developed by Comodo (Xcitium).

- **Process Hierarchy Tracking**: Provides granular visibility into process creation and activity.

- **Base Event Analysis**: Collects details on file access, network activity, registry changes, and process events.

- **Components**:

    - **Process Monitor**: Uses an injected DLL and a kernel driver for comprehensive monitoring.

    - **Self-Protection**: Prevents unauthorized changes to the EDR configuration.

- **Cloud Integration (Valkyrie)**: OpenEDR sends telemetry to the **Valkyrie** cloud (valkyrie.comodo.com) for additional malware analysis.
    - **Telemetry Relay**: Owlyshield monitors OpenEDR local logs and transforms cloud threat signals into `HIPS_ASK` events, which are forwarded to the HydraDragon Firewall GUI via the `HydraHipEvent` pipe.
    - **Granular Trust Policy**: Using the `should_trust_cloud: true` option in YAML rules, analysts can choose to trust Valkyrie's **Static Analysis** results (e.g., to automatically allow known-clean files). **Dynamic Analysis** results are always verified against local heuristics to prevent cloud-evasion techniques.
    - **Defense Against Process Hollowing**: Owlyshield does not signal a "Safe" state to the firewall. This prevents "blind trust" where a malicious payload could be injected into a legitimate, cloud-trusted process (Hollowing). Continuous behavioral monitoring remains active for all processes to ensure integrity throughout their execution lifecycle.


## Integration & Telemetry

These components are integrated via a unified communication layer:

- **Named Pipes**: Telemetry data is shared between the EDR modules and the main AV engine.

- **Unified Log Directory**: Detailed logs are maintained for forensic analysis.

- **Action Coordination**: When a threat is detected by any component, the framework coordinates the response, such as process termination and file quarantine.

## Design Philosophy: Proactive Defense

HydraDragon is built on the principle of **Zero-day Detection in Action**. Unlike traditional antivirus products that rely heavily on manual file scanning, this project prioritizes real-time behavioral monitoring and cloud-backed telemetry.

- **No Manual Scan Button**: Except for the experimental Sanctum module, the system does not feature a traditional on-demand scan button. It is designed to be "always on," catching threats as they attempt to execute or manifest suspicious patterns.
- **Architectural Scale**: The integration of these diverse EDR/XDR components represents over **60,000 lines of specialized security logic**, ensuring that the system can reconcile cloud intelligence (OpenEDR) with kernel-level visibility (Sanctum) and machine learning (Owlyshield) to provide a unified defense.

