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

## 3. Xvirus SDK
- **Integration**: Native C++ SDK integrated directly into [`HydraDragonAV.exe`](../HydraDragonAV/HydraDragonAV/HydraDragonAV.cpp).
- **Technology**: AI/ML-powered detection using deep learning models and ONNX Runtime.
- **Detection Method**: Hybrid approach combining signatures, heuristics, and neural networks.
- **Malware Scoring**: Provides confidence scores (0.0 - 1.0) for detected threats.
- **Updates**: Automatic database and model updates managed by the SDK.
- **Performance**: Fast scanning with low resource usage.
- **Documentation**: See [`Xvirus-Integration.md`](Xvirus-Integration.md) for detailed integration information.

## 4. Machine Learning (AI)
- **Model**: Uses XGBoost for ransomware protection and PE file analysis.
- **Training**: Trained on a large database of PE and JavaScript malware/benign samples.
- **Novelty Detection**: Owlyshield's novelty detection engine identifies unusual application behavior through machine learning (Autoencoders).
- **Integration**: Works alongside Xvirus to provide multiple AI perspectives.

## 5. Behavioral Analysis
- **HIPS**: Host-based Intrusion Prevention System for monitoring system-level activities.
- **Process Activity Tracking**: Monitors process trees and file access patterns to detect anomalies.
- **Ransomware Protection**: Real-time behavioral monitoring specifically for ransomware activities (e.g., mass file encryption).
- **Rule Engine**: YAML-based behavioral rules in Owlyshield.

## 6. Website Signatures
- **Purpose**: Detects known malicious IPs and domains.
- **Scope**: Large blocklists of known threats (Scam, Malware, Phishing).
- **Integration**: Used by the Firewall component for network-level blocking.

## 7. Detect-It-Easy (DIE)
- **Integration**: Identifies file types, packers, and compilers to guide the analysis process.
- **Workflow**: DIE output is used to determine which unpacking or decompilation tools should be applied.
- **Use Case**: Pre-analysis step before deep scanning.

## 8. Hayabusa (Sigma HQ)
- **Function**: Uses Sigma rules for threat hunting and forensic analysis in Windows event logs.
- **Updates**: Periodic rule updates are performed automatically.
- **Scope**: Post-infection forensics and threat hunting.

## 9. Zillya AVEngine
- **Integration**: Service-backed AVEngine scanner queried directly from Owlyshield/Rust.
- **Runtime**: Preferred files live under `hydradragon\Zillya`; launcher falls back to `ZillyaAVEngineSDK\bin`.
- **Detection Method**: Signature and heuristic scanning using the Zillya `aveng` database.
- **Minimal Mode**: Rust scans with Zillya and `HydraDragonAV.exe`, then sends `rust_service_scan_results` to Python.
- **Deep Mode**: Python deep analysis remains separate for unpacking and decompilation-heavy workflows.

## Engine Comparison

| Engine | Type | Speed | False Positives | Offline | Scoring |
|--------|------|-------|-----------------|---------|---------|
| **ClamAV** | Signatures | Fast | Very Low | Yes | No |
| **Zillya AVEngine** | Signatures + Heuristics | Fast | Low | Yes | No |
| **YARA-X** | Pattern Rules | Very Fast | Low-Medium | Yes | No |
| **Xvirus** | AI/ML + Signatures | Fast | Low-Medium | Yes* | Yes (0.0-1.0) |
| **XGBoost** | Machine Learning | Medium | Medium | Yes | Yes (probability) |
| **Behavioral** | Heuristics | Real-time | Low | Yes | Yes (severity) |
| **DIE** | Static Analysis | Very Fast | N/A | Yes | No |
| **Hayabusa** | Log Analysis | Medium | Low | Yes | Yes (level) |

*Xvirus requires initial internet connection for database download, then works offline.

## Detection Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    File Scan Request                        │
└────────────────────────┬────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┬───────────────┐
         │               │               │               │
    ┌────▼────┐    ┌────▼────┐    ┌────▼────┐    ┌────▼────┐
    │ ClamAV  │    │ Zillya  │    │ YARA-X  │    │ Xvirus  │
    │ Scan    │    │ Scan    │    │ Scan    │    │ Scan    │
    └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘
         │               │               │               │
         └───────────────┼───────────────┼───────────────┘
                         │               │
                    ┌────▼───────────────▼────┐
                    │   Unified Result        │
                    │   (Multi-Engine Vote)   │
                    └────┬────────────────────┘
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
5. **Zero-Day Protection**: AI/ML engines (Xvirus, XGBoost) can detect unknown threats.
6. **Complementary Coverage**: Signature engines (ClamAV, Zillya) + AI engines (Xvirus, XGBoost) + Behavioral (Owlyshield).

## GitHub Issue Integration

All detection engines support GitHub issue reporting for quality improvement:

### Issue Templates

- **False Positive Reports**: Report clean files incorrectly flagged
  - Components: ClamAV, Zillya, Xvirus, YARA-X, and all other engines
  - Template: `.github/ISSUE_TEMPLATE/false_positive_report.md`

- **False Negative Reports**: Report malware that bypassed detection
  - Components: All engines including Zillya and Xvirus
  - Template: `.github/ISSUE_TEMPLATE/false_negative_report.md`

- **Human Analysis Requests**: Request manual review of uncertain files
  - Template: `.github/ISSUE_TEMPLATE/human_analysis_request.md`

### Automated Detection Issues

The Zillya engine includes automated GitHub Actions integration:
- Workflow: `.github/workflows/vs2022zillya.yml`
- Automatically creates issues when detections occur during CI/CD
- Labels: `zillya-detection`, `automated`, `needs-review`

## Engine Timeline

See [`Architecture.md`](Architecture.md) for the complete engine integration timeline and evolution of the detection stack.

## See Also

- [`Xvirus-Integration.md`](Xvirus-Integration.md) - Detailed Xvirus SDK integration
- [`ClamAV-Integration.md`](ClamAV-Integration.md) - ClamAV integration details
- [`YARA-X-Usage.md`](YARA-X-Usage.md) - YARA-X rule usage
- [`AI-ML-Models.md`](AI-ML-Models.md) - Machine learning models
- [`Behavioral-Engine-HIPS.md`](Behavioral-Engine-HIPS.md) - Behavioral analysis
- [[Zillya-AVEngine]] - Zillya service scanner and minimal-mode Rust flow
