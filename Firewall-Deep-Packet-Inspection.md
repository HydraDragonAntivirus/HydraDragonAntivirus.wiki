# Firewall: Deep Packet Inspection



The HydraDragon Firewall provides a transparent but rigorous gate for all network traffic.

## Logs Modes

- **Save All Logs**: Saves all logs to the ProgramData directory.


## Payload Visibility

- **Entropy Logging**: Calculates the Shannon entropy of packet payloads. High entropy often indicates encrypted C2 traffic or data exfiltration.

- **Hex Preview**: Provides a hex-view of the first few bytes of any suspicious packet for manual inspection.



## URL & Domain Harvesting

- **Payload Scanning**: Automatically extracts URLs and domain names from packet payloads, even if they aren't part of standard HTTP headers.

- **Beacon Detection**: Identifies potential malware beacons based on frequency and destination patterns.



## Protocol Blocking

- **QUIC UDP Blocking**: The firewall blocks QUIC protocol traffic (UDP port 443) by default. This prevents malware from bypassing traditional TLS inspection by using Google's QUIC protocol, which encrypts both transport and application layers. Blocking QUIC forces applications to fall back to standard HTTPS/TLS, enabling proper deep packet inspection and certificate validation.



## Performance Modes

- **Late Blocking Mode**: Allows packets to pass while they are being analyzed, then blocks the connection if a threat is found. This preserves connection speed but carries slightly higher risk.

- **Standard Mode**: Full inspection before allowing any traffic.

