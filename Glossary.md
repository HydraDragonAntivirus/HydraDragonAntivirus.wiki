# Glossary

Technical terms, abbreviations, and concepts used throughout HydraDragonAntivirus documentation.

## A

| Term | Definition |
|---|---|
| **Alt Syscalls** | Alternative System Calls — Sanctum's technique for intercepting Windows 11 syscalls directly from the kernel, bypassing user-mode hooks that malware can unhook. |
| **APK** | Android Package Kit — Android application format analyzed by the Java/Android analysis module. |
| **Autoencoder** | A type of neural network used by Owlyshield for novelty detection — learns "normal" process behavior and flags deviations. |

## B

| Term | Definition |
|---|---|
| **Behavioral Engine** | The Owlyshield component that evaluates process activity against YAML-defined rules to detect malicious behavior patterns. |
| **Bootkit** | Malware that infects the Master Boot Record (MBR) to load before the operating system — blocked by MBRFilter. |

## C

| Term | Definition |
|---|---|
| **ClamAV** | Open-source signature-based antivirus engine integrated for known malware detection. |
| **Cloud Trust** | The `should_trust_cloud` policy that governs whether cloud analysis (Valkyrie) can bypass local behavioral rules. Default: `false`. |
| **Core Isolation** | Windows security feature (Memory Integrity / HVCI) that may need to be disabled for unsigned driver loading. |

## D

| Term | Definition |
|---|---|
| **de4dot** | .NET deobfuscator tool used to reverse obfuscated .NET malware samples. |
| **DIE** | Detect It Easy — packer/compiler identification tool used to classify executable types before deep analysis. |
| **DPI** | Deep Packet Inspection — the Firewall's ability to inspect packet contents beyond headers, including HTTP bodies and TLS-decrypted traffic. |

## E

| Term | Definition |
|---|---|
| **EDR** | Endpoint Detection and Response — security technology for real-time monitoring and response to threats on endpoints. Components: Sanctum, Owlyshield, OpenEDR. |
| **ELAM** | Early Launch Anti-Malware — Windows mechanism allowing AV drivers to load before third-party drivers at boot time. Requires production signing. |
| **ETW-TI** | Event Tracing for Windows - Threat Intelligence — kernel telemetry channel that Sanctum subscribes to for security events. |

## F

| Term | Definition |
|---|---|
| **fltmc** | Windows Filter Manager Control — command-line tool to list, load, and manage minifilter drivers (e.g., `fltmc instances`). |

## G

| Term | Definition |
|---|---|
| **Ghidra** | NSA's software reverse engineering framework — used for automated binary analysis via headless scripts. |

## H

| Term | Definition |
|---|---|
| **HIPS** | Host Intrusion Prevention System — proactive defense that monitors process behavior and prompts the user to Allow/Block suspicious actions. Alerts are sent via the `HydraHipEvent` pipe. |
| **HydraHipEvent** | The Named Pipe (`\\.\pipe\HydraHipEvent`) used to send HIPS alerts from Owlyshield to the Firewall GUI for user interaction. |

## I

| Term | Definition |
|---|---|
| **Inno Setup** | Installer framework used to package HydraDragonAntivirus releases. Compiled installers can be extracted using `innounp` or `innoextract`. |
| **IRP** | I/O Request Packet — kernel data structure representing a file system operation. Owlyshield's minifilter tracks IRPs to monitor file activity. |

## L

| Term | Definition |
|---|---|
| **Late Blocking Mode** | Firewall setting (`late_blocking_mode: true`) that allows packets to flow while decisions are pending, preventing network lockout. **Always recommended.** |
| **Long Paths** | Windows feature that must be enabled (`LongPathsEnabled = 1`) for the repository to clone and build correctly. Required because the project's nested directory structure exceeds the 260-character default limit. |

## M

| Term | Definition |
|---|---|
| **MBR** | Master Boot Record — the first sector of a disk containing the bootloader. Protected by MBRFilter. |
| **MBRFilter** | Kernel disk filter driver that blocks unauthorized writes to Sector 0 (MBR) on all attached disks. |
| **Minifilter** | A Windows file system filter driver that intercepts file I/O operations. Owlyshield uses a minifilter for real-time file activity tracking. |
| **http-mitm-proxy** | Embedded Rust TLS interception proxy used by the Firewall for HTTPS deep packet inspection. It listens locally on `127.0.0.1:8877` by default and does not require Windows system proxy settings. |

## N

| Term | Definition |
|---|---|
| **Named Pipe** | Windows IPC mechanism used for inter-component communication. All HydraDragon pipes use message mode for reliable framing. |
| **Novelty Detection** | ML technique where the model learns "normal" and flags anything sufficiently different — used by Owlyshield for zero-day detection. |

## O

| Term | Definition |
|---|---|
| **OpenEDR** | Open-source EDR by Comodo (Xcitium) integrated for process hierarchy tracking and cloud-based analysis via Valkyrie. |
| **Owlyshield** | Rust-based EDR framework providing behavioral analysis, ransomware protection, and novelty detection through file system minifilter monitoring. |

## P

| Term | Definition |
|---|---|
| **PE** | Portable Executable — the Windows executable format (.exe, .dll, .sys). PE feature extraction is central to the ML detection pipeline. |
| **PPL** | Protected Process Light — Windows protection level for critical system processes. Sanctum's `ppl_runner` operates at this level. |
| **PYAS_Protection** | Self-protection kernel driver that prevents unauthorized termination of HydraDragon AV processes. |

## Q

| Term | Definition |
|---|---|
| **Quarantine** | Isolated storage (`C:\ProgramData\HydraDragonAntivirus\Quarantine\`) where detected malware is moved to prevent execution. |
| **QUIC** | Google's UDP-based transport protocol. The Firewall blocks QUIC (UDP/443) by default to force traffic through the inspectable TLS proxy path. |

## R

| Term | Definition |
|---|---|
| **RTP** | Real-Time Protection — continuous monitoring of file system and process activity for immediate threat detection. |
| **Rootkit** | Malware that hides its presence by modifying the OS kernel or system files. Detected by Sanctum's ETW-TI and ntdll integrity checks. |

## S

| Term | Definition |
|---|---|
| **Sanctum** | Rust-based kernel EDR for Windows 11 — uses Alt Syscalls and ETW-TI for deep syscall monitoring and tamper detection. |
| **Shannon Entropy** | Mathematical measure of randomness in data. High entropy in written files (>7.5) often indicates encryption (ransomware) or packing. |
| **should_trust_cloud** | Boolean field in behavioral YAML rules. When `false` (default), cloud "clean" verdicts cannot bypass local behavioral detection. |

## T

| Term | Definition |
|---|---|
| **Tauri** | Rust-based GUI framework used for the Firewall and Sanctum user interfaces. |
| **Test Signing** | Windows mode (`bcdedit /set testsigning on`) that allows loading drivers signed with test certificates. Not sufficient for ELAM. |
| **TinyAntivirus** | Polymorphic virus detection engine capable of identifying and disinfecting shape-shifting viruses. |

## V

| Term | Definition |
|---|---|
| **Valkyrie** | Comodo's cloud analysis platform (`valkyrie.comodo.com`) — OpenEDR sends telemetry for additional malware classification. Results are never blindly trusted locally. |

## W

| Term | Definition |
|---|---|
| **WDK** | Windows Driver Kit — Microsoft toolchain required for building kernel drivers. |
| **WFP** | Windows Filtering Platform — kernel framework for network packet filtering used by the Firewall. |
| **WHQL** | Windows Hardware Quality Labs — Microsoft certification required for production driver signing. |
| **WinDivert** | Third-party network packet capture/injection driver used by HydraDragonFirewall for low-level packet filtering. |
| **WinVerifyTrust** | Windows API for verifying digital signatures on executables. Used by Owlyshield to check code-signing trust. |

## X

| Term | Definition |
|---|---|
| **XDR** | Extended Detection and Response — security approach that unifies EDR, network, and cloud telemetry. HydraDragon achieves this through its multi-component integration. |
| **XGBoost** | Gradient boosting ML algorithm used by Owlyshield for classification alongside autoencoders. |

## Y

| Term | Definition |
|---|---|
| **YAML** | YAML Ain't Markup Language — configuration format used for behavioral rules (`.yaml` files) and firewall rules. |
| **YARA-X** | Fast pattern matching engine (Rust implementation) for signature-based malware detection using custom rule definitions. |
