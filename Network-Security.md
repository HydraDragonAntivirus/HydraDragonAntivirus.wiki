# Network Security



The network security layer in HydraDragonAntivirus is primarily handled by the **HydraDragon Firewall**, a high-performance packet filter written in Rust.



## HydraDragon Firewall

Powered by **WinDivert**, the firewall provides kernel-mode packet filtering for Windows.



### Core Features

- **Deep Packet Inspection (DPI)**: Analyzes all incoming and outgoing network traffic.

- **Process Association**: Identifies the PID and executable name for every network flow.

- **Web Filtering**: Blocks malicious IPs and domains using optimized blocklists.

- **Entropy Analysis**: Logs payload entropy to identify suspicious encrypted traffic.

- **HTTP Telemetry**: Captures HTTP methods, paths, User-Agents, and headers.
- **Payload Harvesting**: Scans packet payloads for embedded URLs or beacons.
- **QUIC Protocol Blocking**: Blocks QUIC (UDP port 443) traffic to prevent encrypted protocol bypass and force traditional TLS inspection.


### Detection Strategy

- **Signature-First Filtering**: Relies on curated threat feeds for blocking.

- **Default-Deny Remote Policy**: Blocks all non-localhost traffic unless explicitly approved.

- **Malware Beacons**: Identifies C2 (Command and Control) callbacks by scanning payloads.



## Alert Handling Note

- Do not quarantine every firewall "new connection" alert automatically.

- A new connection alert is not the same thing as a full malware verdict.

- Firewall and HIPS telemetry still need correlation, so some alerts are contextual or require manual review before quarantine.

- Review the executable path, parent process, destination, and supporting telemetry first.



### Performance

- **Zero-Copy Packet Handling**: Minimizes latency during inspection.

- **Tauri GUI**: A modern interface for managing network policies and viewing logs.



## DNS Protection

- **Malicious Domain Blocking**: Integrates domain-based blocklists into the firewall and AV engine.

- **Real-Time DNS Inspection**: Monitors DNS queries for suspicious lookups.



## Important Note

After installation, internet browsing may be restricted until the firewall is properly configured. Ensure that `late_blocking_mode` is set to `true` in `settings.json` to prevent connection speed loss.

