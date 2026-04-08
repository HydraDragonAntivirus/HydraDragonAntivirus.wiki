# Logging & Forensics

Comprehensive logging is a cornerstone of HydraDragon's approach to malware analysis.

## Log Categories
- **Engine Logs**: `antivirusconsolestdout.log` and `antivirusconsolestderr.log` for core engine activity.
- **EDR Logs**: Specialized logs from Sanctum and Owlyshield detailing process and syscall activity.
- **Firewall Logs**: Detailed JSON-based logs of network flows, including payload snippets.
- **Ghidra Logs**: Output from automated Ghidra scripts.

## Forensic Artifacts
- **Extracted Sources**: All decompiled code is saved for manual review.
- **Memory Dumps**: Captured process memory during suspicious activity.
- **Quarantine Metadata**: Information about the detection that led to a file being quarantined.

> **Note**: Logs can grow very large during intensive analysis. It is recommended to monitor disk space and clear logs after a research session.
