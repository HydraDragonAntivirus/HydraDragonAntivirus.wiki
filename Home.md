# Hydra Dragon Antivirus



Welcome to the official wiki for **Hydra Dragon Antivirus**, a unified framework for executable analysis, detection, and real-time system protection.



## Overview

HydraDragon is a comprehensive security suite designed for research, malware analysis experimentation, and deep system defense. It combines multiple detection engines, EDR/XDR components, and low-level protection mechanisms to provide a powerful local-only antivirus.

> **Note**: This project is strictly for **x86-64 Windows** only. aarch64 and other architectures are currently not supported.



## Wiki Navigation



### 🏗️ Core & Architecture

- [[Architecture]]: High-level system design and integration.

- [[IPC-Communication]]: Named pipe communication between components.

- [[Logging-Forensics]]: Where to find logs and analysis artifacts.

- [[Performance-Optimization]]: Caching and thread-pooling details.



### 🔍 Detection Engines

- [[Detection-Engines]]: Overview of all scanning technologies.

- [[ClamAV-Integration]]: Details on the signature-based engine.

- [[YARA-X-Usage]]: Fast pattern matching implementation.

- [[AI-ML-Models]]: Predictive detection and novelty engines.

- [[Behavioral-Engine-HIPS]]: Dynamic monitoring and protection.

- [[TinyAntivirus]]: TinyAntivirus is an open source antivirus engine designed for detecting polymorphic virus and disinfecting it. 



### 🛡️ EDR & Protection

- [[EDR-XDR-Components]]: Overview of the EDR stack.

- [[Sanctum-Driver]]: Kernel-level syscall monitoring (Win 11).

- [[Owlyshield-Minifilter]]: File I/O activity tracking.

- [[MBRFilter]]: Protecting the boot sector.

- [[Protection-Mechanisms]]: Self-defense and kernel-level safety.



### 🕸️ Network Security

- [[Network-Security]]: Overview of the firewall layer.

- [[Firewall-Deep-Packet-Inspection]]: DPI and entropy analysis.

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



### 🚀 Getting Started & FAQ

- [[Installation-Setup]]: Requirements and installation guide.

- [[Developer-Guide]]: Compiling the project from source.

- [[Security-Policies]]: Anti-analysis and sample policies.

- [[Troubleshooting]]: Common issues and FAQ.

- [[Roadmap]]: Future plans and planned improvements.



> **Warning**: HydraDragon is currently in **active development** and is intended for research purposes only. It is not recommended for use as a primary production antivirus. Use in a virtual machine (VM) environment is strongly suggested.
