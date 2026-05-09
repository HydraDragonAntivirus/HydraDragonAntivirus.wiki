# Protection Mechanisms

HydraDragonAntivirus employs several low-level protection mechanisms to safeguard the system and itself from tampering.

## 1. MBR Protection
The **MBRFilter** is a disk filter driver based on Microsoft's `diskperf` and `classpnp` examples.
- **Goal**: Prevent unauthorized writes to Sector 0 (the Master Boot Record).
- **Protection**: Effectively blocks malware like Petya that attempts to overwrite the MBR to compromise the boot process.
- **Limitations**: May interfere with the Disk Management application during new disk initialization.

## 2. Self-Protection
**PYAS_Protection** is a specialized driver designed for the antivirus itself.
- **Function**: Protects the antivirus processes from being terminated by malware.
- **Verification**: The driver verifies the origin of termination requests, ensuring that only the user can manually close the antivirus.

## 3. Kernel-Side Interception
**Sanctum EDR** implements "Alt Syscalls" for Windows 11.
- **Alt Syscalls**: Intercepts system calls directly from the kernel, providing a robust monitoring layer that is resistant to user-mode evasion techniques.
- **Tamper Detection**: Monitors key system components like `ntdll.dll` for unauthorized changes.

## 4. Hypervisor-Based Protection
The antivirus integrates **HyperDbg** for hypervisor-based protection and debugging.
- **Goal**: Provide a hardware-assisted monitoring layer for security analysis and defense.
- **Status**: An experimental and advanced feature for kernel-level protection.
- **Clarification**: This page describes a separate HyperDbg-based feature set, not the installer step that may disable Windows Hyper-V, VBS, or HVCI for compatibility.

## 5. File System Minifilter
**Owlyshield** uses a file system minifilter driver to track all file-related activities in real-time.
- **Activity Monitoring**: Provides the telemetry data needed for the behavioral analysis and novelty detection engines.

## 6. Process Protection
The antivirus framework is designed to be resilient against process-level attacks.
- **User-Mode Hooking**: Injected DLLs provide an additional layer of process monitoring and intervention.
- **Controller Interaction**: A service component interacts with the injected DLLs for real-time control.
## 7. Hardened Rule Communication
The driver-to-service communication pipeline is hardened using Windows **Antimalware ProtectedLight (PPL)**.
- **Memory-Resident Rules**: To eliminate vulnerabilities associated with hardcoded disk paths (Directory Squatting, TOCTOU), drivers no longer read rule files from disk.
- **PPL Injection**: Rules are pushed directly into kernel memory by the `sanctum_ppl_runner.exe` via an authenticated IOCTL channel.
- **Identity Verification**: Drivers verify the runner's identity using image-name suffix validation and PPL process protection, ensuring only the trusted runner can modify security policies.
- **Early-Boot Sabotage**: This model specifically addresses the risk where **early-launched malware** attempts to delete or "neutralize" the AV files on disk before the service starts. While memory-resident rules protect against configuration poisoning, the system relies on **ELAM** and **PPL** to prevent the deletion of the AV binaries themselves during the critical boot window.

