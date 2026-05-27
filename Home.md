# Hydra Dragon Antivirus



Welcome to the official wiki for **Hydra Dragon Antivirus**, a unified framework for executable analysis, detection, and real-time system protection.



## Overview

HydraDragon is a comprehensive security suite designed for research, malware analysis experimentation, and deep system defense. It combines multiple detection engines, EDR/XDR components, and low-level protection mechanisms to provide a powerful local-only antivirus.

The entire suite is managed by a **Unified Controller Orchestrator** (`HydraDragonController`), which handles component lifecycle for the C++ and Python engines.

> **Note**: This project is strictly for **x86-64 Windows 11** only. Windows 10 is no longer supported. aarch64 and other architectures are currently not supported.
>
> **⚠️ NOTICE: This repository is intended strictly for EXPERT MALWARE ANALYSTS and SECURITY RESEARCHERS. It contains experimental low-level system components and security drivers that require professional expertise to deploy and analyze safely.**



## ⚡ Quick Links

- **New here?** Start with the [[Quick-Start-Guide]] — get running in under 10 minutes.
- **Building from source?** See [[Developer-Guide]] — complete build instructions.
- **Having issues?** Check [[Troubleshooting]] — common problems and solutions.
- **Looking for settings?** See [[Configuration-Reference]] — full parameter reference.



## Wiki Navigation



### 🏗️ Core & Architecture

- [[Architecture]]: High-level system design, data flow diagrams, and component interactions.

- [[IPC-Communication]]: Named pipe protocols, message formats, and security.

- [[API-Documentation]]: Full API reference including pipe definitions, JSON-RPC, and message schemas.

- [[Logging-Forensics]]: Log locations, formats, forensic artifacts, and analysis examples.

- [[Performance-Optimization]]: Caching, threading, memory/CPU tuning, and benchmarks.



### 🔍 Detection Engines

- [[Detection-Engines]]: Overview of all scanning technologies.

- [[ClamAV-Integration]]: Details on the signature-based engine.

- [[YARA-X-Usage]]: Fast pattern matching implementation.

- [[AI-ML-Models]]: Predictive detection and novelty engines.

- [[Behavioral-Engine-HIPS]]: Dynamic monitoring, YAML rules, and HIPS alerts.

- [[MITRE-ATTACK]]: ATT&CK timeline, evidence chains, correlation graph, and coverage reporting.

- [[TinyAntivirus]]: Polymorphic virus detection and disinfection engine.



### 🛡️ EDR & Protection

- [[EDR-XDR-Components]]: Overview of the EDR stack (Sanctum, Owlyshield, OpenEDR).

- [[Sanctum-Driver]]: Kernel-level syscall monitoring (Win 11).

- [[Owlyshield-Minifilter]]: File I/O activity tracking.

- [[MBRFilter]]: Protecting the boot sector.

- [[Protection-Mechanisms]]: Self-defense and kernel-level safety.



### 🕸️ Network Security

- [[Network-Security]]: Overview of the firewall layer.

- [[Firewall-Deep-Packet-Inspection]]: DPI, TLS interception, and entropy analysis.

- [[Firewall-Rule-Logic]]: Blocking logic and default-deny policy.



### 🧪 Analysis Toolkit

- [[Analysis-Tools]]: Overview of all unpackers and decompilers.

- [[Python-Analysis]]: Reversing Python-based executables.

- [[DotNet-Analysis]]: Deobfuscating and decompiling .NET.

- [[JavaScript-Analysis]]: Handling JS, Electron, and Node.js.

- [[Java-Android-Analysis]]: JAR and APK analysis.

- [[Native-Binary-Analysis]]: Deep dive into PE/ELF/Mach-O.

- [[Go-Analysis]]: Handling obfuscated Go binaries.

- [[Ghidra-Integration]]: Automated SRE with Ghidra.

- [[Installer-Archive-Analysis]]: Unpacking setup files and archives.



### 🚀 Getting Started & Reference

- [[Quick-Start-Guide]]: Get running in 10 minutes.

- [[Installation-Setup]]: Detailed requirements and installation guide.

- [[Configuration-Reference]]: Full settings.json, YAML rule, and firewall rule reference.

- [[Developer-Guide]]: Compiling from source, build steps, and CI/CD.

- [[Security-Best-Practices]]: Driver signing, cloud trust, hardening checklist.

- [[Contributing]]: How to contribute code, rules, and reports.

- [[Troubleshooting]]: Common issues and FAQ.

- [[Known-Limitations]]: Current scanner and deployment limitations.

- [[Uninstallation]]: Complete removal guide for drivers and services.

- [[Glossary]]: Technical terms and abbreviations.

- [[Security-Policies]]: Anti-analysis and sample policies.

- [[Roadmap]]: Future plans and planned improvements.



> [!CAUTION]
> ### 🛑 USER LIABILITY & SAFEGUARD LIMITATIONS
> HydraDragon is designed to protect against **malicious automated threats**, not human error or intentional system modifications.
>
> *   **Manual Deletion**: The antivirus **WILL NOT** stop you from running commands like `rd C: /s /q` or manually deleting your own files. It recognizes that if you (the Administrator) are explicitly deleting something, it is a **real user mistake** rather than a malware intrusion. The system is designed to permit intentional administrative decisions without interference.
> *   **Driver/System Misconfiguration**: The software does not protect against manual installation of incompatible drivers or incorrect system settings. A "Inaccessible Boot Device" or other system failures caused by manual registry edits or driver experiments are **NOT** considered malware behavior and are not blocked.
> *   **Experimental Nature**: You are responsible for any data loss or system instability caused by using this experimental software. **Always test in a Virtual Machine (VM) first.**

> **Warning**: HydraDragon is currently in **active development** and is intended for research purposes only. It is not recommended for use as a primary production antivirus. Use in a virtual machine (VM) environment is strongly suggested.
