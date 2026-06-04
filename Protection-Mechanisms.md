# Protection Mechanisms

HydraDragonAntivirus employs several low-level protection mechanisms to safeguard the system and itself from tampering.

## 1. MBR Protection
The **MBRFilter** is a disk filter driver based on Microsoft's `diskperf` and `classpnp` examples.
- **Goal**: Prevent unauthorized writes to Sector 0 (the Master Boot Record).
- **Protection**: Effectively blocks malware like Petya that attempts to overwrite the MBR to compromise the boot process.
- **Boot-Critical**: Configured as a **SERVICE_BOOT_START (0)** UpperFilter to ensure protection from the earliest possible moment in the boot cycle.
- **Limitations**: May interfere with the Disk Management application during new disk initialization.

## 2. Self-Protection
**OpenEDR edrdrv** is a specialized driver designed for the antivirus itself.
- **Function**: Protects the antivirus processes from being terminated by malware.

## 3. Kernel-Side Interception
**Sanctum EDR** implements "Alt Syscalls" for Windows 11.
- **Alt Syscalls**: Intercepts system calls directly from the kernel, providing a robust monitoring layer that is resistant to user-mode evasion techniques.
- **Tamper Detection**: Monitors key system components like `ntdll.dll` for unauthorized changes.

## 4. Hypervisor-Based Protection
The antivirus integrates **HyperDbg** for hypervisor-based protection and debugging.
- **Goal**: Provide a hardware-assisted monitoring layer for security analysis and defense.
- **Status**: An experimental and advanced feature for kernel-level protection.
- **Clarification**: This page describes a separate HyperDbg-based feature set, not the installer step that may disable Windows Hyper-V, VBS, or HVCI for compatibility.

## 5. File System Monitoring (via edrdrv)
The standalone Owlyshield minifilter driver has been removed. File I/O telemetry is now provided exclusively by **OpenEDR `edrdrv`**'s `filemon` module via the LBVS (Log Binary Variant Stream) path.
- **Activity Monitoring**: Provides the telemetry data needed for the behavioral analysis and novelty detection engines.
- **Single Filter**: Consolidating onto one minifilter eliminates duplicate kernel-mode overhead and event ordering issues.

## 6. Ransomware Recovery Limitation
Current ransomware protection focuses on detection, blocking, process termination, quarantine, registry rollback, and telemetry. It does not currently provide an automatic file restore fallback after ransomware modifies or encrypts files.

Shadow Copy based file rollback exists, but it should not be treated as perfect solution. Registry rollback already exists for supported ransomware-related persistence or configuration changes; this is separate from file content restoration. Users should keep independent backups and restore points.

## 7. Process Protection
The antivirus framework is designed to be resilient against process-level attacks.
- **User-Mode Hooking**: Injected DLLs provide an additional layer of process monitoring and intervention.
- **Controller Interaction**: A service component interacts with the injected DLLs for real-time control.
## 8. Hardened Rule Communication & Zero-Trust Identity
HydraDragon uses a **Zero-Disk Rule Architecture** to prevent post-infection tampering and path-based attacks (For Kernel):

- **Memory-Resident Rules**: To eliminate vulnerabilities associated with hardcoded disk paths (Directory Squatting, TOCTOU), drivers no longer read rule files from disk.
- **Exemptions**: Debugger components (**HyperDbg** and **RedDbg**) are exempt from this requirement to ensure they can be started normally by analysts for system debugging and research.
- **Cryptographic Identity Verification**: Drivers verify the runner's identity using standard Windows PPL checks (Protected Process Light with Antimalware signer). This eliminates reliance on brittle absolute paths and ensures that even an Administrator cannot easily spoof the identity of the trusted security runner.
- **Early-Boot Sabotage**: This model specifically addresses the risk where **early-launched malware** attempts to delete or "neutralize" the AV files on disk before the service starts. While memory-resident rules protect against configuration poisoning, the system relies on **ELAM** and **PPL** to prevent the deletion of the AV binaries themselves during the critical boot window.

