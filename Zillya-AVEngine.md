# Zillya AVEngine

Zillya AVEngine is integrated as a fast service-backed scanner for HydraDragon minimal mode. The Rust Owlyshield integration connects directly to the Zillya named pipe and sends the combined service verdicts to the Python coordinator.

## Runtime Layout

Preferred runtime path:

```text
C:\Program Files\HydraDragonAntivirus\hydradragon\Zillya\
  AVEngineService.exe
  AVEngineClient.exe
  aveng\
    CoreMain.DLL
    *.dat
```

The launcher falls back to:

```text
C:\Program Files\HydraDragonAntivirus\ZillyaAVEngineSDK\bin\AVEngineService.exe
```

## Minimal Mode Flow

1. Owlyshield queues a minimal scan request in Rust.
2. Rust queries `HydraDragonAV.exe` through `\\.\pipe\HydraDragonAV`.
3. Rust queries Zillya through `\\.\pipe\ZSDK-{F671A1CA-7BA6-4e57-9E98-0D2AE0985A42}`.
4. Rust attaches the results as `rust_service_scan_results` in the EDR-to-Python request.
5. Python consumes those service results and only falls back to the legacy direct HydraDragonAV pipe if Rust did not provide usable results.

Deep mode remains Python-heavy and is reserved for unpacking, decompilation, and extended analysis.

## Running Locally

From a source checkout, populate the preferred runtime folder when needed:

```powershell
powershell -ExecutionPolicy Bypass -File hydradragon\Zillya\sync-runtime.ps1
```

Then start HydraDragonLauncher. It will try to install/start the `ZillyaAVEngine` Windows service. If service installation is not available, it starts `AVEngineService.exe` as a background process so the named pipe is still available.

## Signature Database

The `aveng` directory contains the Zillya engine binaries and `.dat` signature files. The large `vs*.dat` files are the main malware signature shards. Smaller files such as `vl*.dat`, `wlist.dat`, `nexcl.dat`, and `release.dat` provide labels, allow/exclusion data, metadata, and release/version information used by the engine.

## GitHub Issue Integration

### Automated Detection Reporting

The Zillya engine is integrated with GitHub Actions for automated detection reporting:

**Workflow**: `.github/workflows/vs2022zillya.yml`
- Builds Zillya SDK automatically on code changes
- Tests detection capabilities after successful build
- Creates GitHub issues automatically when detections occur
- Labels: `zillya-detection`, `automated`, `needs-review`

### Manual Issue Reporting

Users can report Zillya detections through GitHub issue templates:

#### False Positive Reports
- **Template**: `.github/ISSUE_TEMPLATE/false_positive_report.md`
- **Use Case**: Report clean files incorrectly flagged by Zillya
- **Label**: `false positive`
- **Component**: "Zillya AVEngine SDK" checkbox

#### False Negative Reports
- **Template**: `.github/ISSUE_TEMPLATE/false_negative_report.md`
- **Use Case**: Report malware that Zillya failed to detect
- **Label**: `false negative`
- **Component**: "Zillya AVEngine SDK" checkbox

#### Human Analysis Requests
- **Template**: `.github/ISSUE_TEMPLATE/human_analysis_request.md`
- **Use Case**: Request manual analysis of uncertain detections
- **Label**: `analysis request`

### Issue Workflow

```
Zillya Detection
      │
      ├─→ Automated (CI/CD)
      │   └─→ GitHub Actions creates issue
      │       └─→ Team reviews detection
      │           ├─→ True Positive: Update signatures
      │           └─→ False Positive: Add to whitelist
      │
      └─→ User Report
          ├─→ False Positive
          │   └─→ Verify logs in C:\ProgramData\HydraDragonAntivirus\
          │       └─→ Add to exclusion list
          │
          ├─→ False Negative
          │   └─→ Analyze sample
          │       └─→ Update Zillya signatures
          │
          └─→ Analysis Request
              └─→ Manual review by team
                  └─→ Provide verdict and action
```

## Path Configuration

Zillya paths are defined in `antivirus_scripts/path_and_variables.py`:

```python
# Zillya AVEngine SDK paths
zillya_dir = os.path.join(script_dir, "Zillya")
zillya_aveng_dir = os.path.join(zillya_dir, "aveng")
zillya_core_main_dll = os.path.join(zillya_aveng_dir, "CoreMain.DLL")
zillya_scanner_exe = os.path.join(zillya_dir, "ZillyaScanner.exe")
```

## Rust Integration

The Rust code (HydraDragonAV.exe) integrates with Zillya through:

1. **Named Pipe Communication**: `\\.\pipe\ZSDK-{F671A1CA-7BA6-4e57-9E98-0D2AE0985A42}`
2. **Service Query**: Sends file paths to AVEngineService.exe
3. **Result Aggregation**: Combines Zillya results with other engines
4. **Python Forwarding**: Sends combined results to Python via `PIPE_EDR_TO_AV`

### Detection Result Format

```json
{
  "file_path": "C:\\suspicious\\file.exe",
  "rust_service_scan_results": {
    "zillya": {
      "detected": true,
      "threat_name": "Trojan.Win32.Agent",
      "engine_version": "2.0.1.0"
    },
    "hydradragonav": {
      "clamav_detected": false,
      "yara_detected": true
    }
  }
}
```

## See Also

- [`Architecture.md`](Architecture.md) - Overall system architecture
- [`Detection-Engines.md`](Detection-Engines.md) - All detection engines
- [`Xvirus-Integration.md`](Xvirus-Integration.md) - Xvirus SDK integration
- [`IPC-Communication.md`](IPC-Communication.md) - Named pipe communication
