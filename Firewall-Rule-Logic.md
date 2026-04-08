# Firewall: Blocking & Rule Logic

The Firewall uses a "Default-Deny" philosophy to ensure maximum security for local systems.

## Rule Priority
1. **User Allow Rules**: Explicitly trusted applications or IPs.
2. **Signature Blocklists**: Known malicious domains and IPs (Scam, Phishing, Malware).
3. **Behavioral Block**: Real-time decisions made by the AV engine.
4. **Default Deny**: Any non-localhost traffic not covered by the above is blocked.

## Associative Logic
- **PID to IP**: Every network connection is tied back to the specific process ID that initiated it.
- **Executable Identity**: The firewall verifies the digital signature or hash of the executable before applying "Allow" rules to prevent spoofing.

## Data Sources
Integrates thousands of open-source and proprietary threat feeds to maintain an up-to-date blocklist.
