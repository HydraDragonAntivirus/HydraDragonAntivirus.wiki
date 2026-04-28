# Detection Engines

HydraDragonAntivirus combines multiple scanning technologies to achieve a balanced and comprehensive detection strategy.

## 1. ClamAV
- **Integration**: Uses `libclamav` via `python-clamav`.
- **Database**: Standard ClamAV signatures (daily, main, bytecode).
- **Updates**: Periodic updates are performed via `freshclam` (every 12 hours).

## 2. YARA-X
- **Rules**: A vast collection of custom and curated YARA rules, including those for Icewater, Valhalla, Windows Defender, and others.
- **Engine**: Uses YARA-X for fast and efficient rule matching.

## 3. Machine Learning (AI)
- **Model**: Uses XGBoost for ransomware protection and PE file analysis.
- **Training**: Trained on a large database of PE and JavaScript malware/benign samples.
- **Novelty Detection**: Owlyshield's novelty detection engine identifies unusual application behavior through machine learning (Autoencoders).

## 4. Behavioral Analysis
- **HIPS**: Host-based Intrusion Prevention System for monitoring system-level activities.
- **Process Activity Tracking**: Monitors process trees and file access patterns to detect anomalies.
- **Ransomware Protection**: Real-time behavioral monitoring specifically for ransomware activities (e.g., mass file encryption).

## 5. Website Signatures
- **Purpose**: Detects known malicious IPs and domains.
- **Scope**: Large blocklists of known threats (Scam, Malware, Phishing).

## 6. Detect-It-Easy (DIE)
- **Integration**: Identifies file types, packers, and compilers to guide the analysis process.
- **Workflow**: DIE output is used to determine which unpacking or decompilation tools should be applied.

## 7. Hayabusa (Sigma HQ)
- **Function**: Uses Sigma rules for threat hunting and forensic analysis in Windows event logs.
- **Updates**: Periodic rule updates are performed automatically.
