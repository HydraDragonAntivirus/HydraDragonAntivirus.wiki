# Ghidra Integration



Ghidra is a world-class Software Reverse Engineering (SRE) suite that HydraDragon uses for deep, automated analysis.



## Headless Analysis

HydraDragon invokes Ghidra in "headless" mode to perform automated decompilation of suspicious binaries without needing a user interface.



## Custom Scripts

Uses a collection of custom Ghidra scripts (found in `ghidra_scripts/`) to:

- Identify malicious API patterns.

- Resolve dynamic imports.

- Extract embedded configuration or shellcode.



## Requirements

Requires **JDK 25** and significant disk space (approx. 1GB+) for the Ghidra installation and project databases.

