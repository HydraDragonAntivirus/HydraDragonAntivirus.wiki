# Behavioral Engine & HIPS

The Host-based Intrusion Prevention System (HIPS) and Behavioral Engine provide the "dynamic" half of HydraDragon's detection logic.

## Behavioral Monitoring
- **Process Tree Analysis**: Monitors how processes spawn children (e.g., `word.exe` spawning `powershell.exe`).
- **Memory Forensics**: Scans for suspicious memory regions (RWX) or hollowed processes.
- **Persistence Detection**: Watches for changes to "Run" keys, Startup folders, and Scheduled Tasks.

## HIPS Signatures
- **Rule-Based**: Uses a large set of behavioral signatures to block known malicious techniques.
- **Aggression Levels**: Users can configure how aggressive the HIPS should be (e.g., block all unknown scripts vs. just warn).

## Response Coordination
- **Kill-Chain Interruption**: Attempts to block the attack at the earliest possible stage (e.g., blocking the initial shellcode execution).
- **Correlation Required**: Firewall "new connection" alerts should not automatically trigger quarantine by themselves; network telemetry still needs to be correlated with HIPS and other detection context.
