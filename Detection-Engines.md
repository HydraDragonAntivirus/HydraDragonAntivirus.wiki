# Detection Engines

HydraDragonAntivirus combines multiple scanning technologies to achieve a balanced and comprehensive detection strategy.

## 1. ClamAV
- **Integration**: Uses `libclamav` via `python-clamav` and direct C++ integration in [`HydraDragonAV.exe`](../HydraDragonAV/HydraDragonAV/HydraDragonAV.cpp).
- **Database**: Standard ClamAV signatures (daily, main, bytecode).
- **Updates**: Periodic updates are performed via `freshclam` (every 12 hours).
- **Detection Method**: Signature-based pattern matching.

## 2. YARA-X
- **Rules**: A vast collection of custom and curated YARA rules, including those for Icewater, Valhalla, Windows Defender, and others.
- **Engine**: Uses YARA-X for fast and efficient rule matching.
- **Detection Method**: Pattern-based rules with conditions and metadata.
- **Performance**: Highly optimized for speed with minimal false positives.

## 3. Machine Learning (AI)
- **Model**: Uses XGBoost for ransomware protection and PE file analysis.
- **Training**: Trained on a large database of PE and JavaScript malware/benign samples.
- **Novelty Detection**: Owlyshield's novelty detection engine identifies unusual application behavior through machine learning (Autoencoders).

## 4. Behavioral Analysis
- **HIPS**: Host-based Intrusion Prevention System for monitoring system-level activities.
- **Process Activity Tracking**: Monitors process trees and file access patterns to detect anomalies.
- **Ransomware Protection**: Real-time behavioral monitoring specifically for ransomware activities (e.g., mass file encryption).
- **Rule Engine**: YAML-based behavioral rules in Owlyshield.

## 5. Website Signatures
- **Purpose**: Detects known malicious IPs and domains.
- **Scope**: Large blocklists of known threats (Scam, Malware, Phishing).
- **Integration**: Used by the Firewall component for network-level blocking.

## 6. Detect-It-Easy (DIE)
- **Integration**: Identifies file types, packers, and compilers to guide the analysis process.
- **Workflow**: DIE output is used to determine which unpacking or decompilation tools should be applied.
- **Use Case**: Pre-analysis step before deep scanning.

## 7. Hayabusa (Sigma HQ)
- **Function**: Uses Sigma rules for threat hunting and forensic analysis in Windows event logs.
- **Updates**: Periodic rule updates are performed automatically.
- **Scope**: Post-infection forensics and threat hunting.

## Engine Comparison

| Engine | Type | Speed | False Positives | Offline | Scoring |
|--------|------|-------|-----------------|---------|---------|
| **ClamAV** | Signatures | Fast | Very Low | Yes | No |
| **YARA-X** | Pattern Rules | Very Fast | Low-Medium | Yes | No |
| **XGBoost** | Machine Learning | Medium | Medium | Yes | Yes (probability) |
| **Behavioral** | Heuristics | Real-time | Low | Yes | Yes (severity) |
| **DIE** | Static Analysis | Very Fast | N/A | Yes | No |
| **Hayabusa** | Log Analysis | Medium | Low | Yes | Yes (level) |

## Detection Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    File Scan Request                        │
└────────────────────────┬────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────▼────┐    ┌────▼────┐    ┌────▼────┐
    │ ClamAV  │    │ YARA-X  │    │XGBoost  │
    │ Scan    │    │ Scan    │    │ Scan    │
    └────┬────┘    └────┬────┘    └────┬────┘
         │               │               │
         └───────────────┼───────────────┘
                         │
                    ┌────▼────┐
                    │ Unified │
                    │ Result  │
                    └────┬────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────▼────┐    ┌────▼────┐    ┌────▼────┐
    │Malicious│    │  Clean  │    │Suspicious│
    │ Action  │    │  Allow  │    │  Alert   │
    └─────────┘    └─────────┘    └──────────┘
```

## Multi-Engine Benefits

1. **Layered Defense**: Multiple engines provide redundancy and catch different threat types.
2. **Reduced False Negatives**: If one engine misses a threat, others may catch it.
3. **Confidence Scoring**: Multiple detections increase confidence in the verdict.
4. **Specialized Detection**: Each engine excels at different threat categories.
5. **Zero-Day Protection**: AI/ML engines (XGBoost) can detect unknown threats.

## Engine Timeline

See [`Architecture.md`](Architecture.md) for the complete engine integration timeline and evolution of the detection stack.

## See Also

- [`ClamAV-Integration.md`](ClamAV-Integration.md) - ClamAV integration details
- [`YARA-X-Usage.md`](YARA-X-Usage.md) - YARA-X rule usage
- [`AI-ML-Models.md`](AI-ML-Models.md) - Machine learning models
- [`Behavioral-Engine-HIPS.md`](Behavioral-Engine-HIPS.md) - Behavioral analysis
