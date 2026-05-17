# Xvirus Integration

HydraDragonAntivirus integrates the **Xvirus SDK** as one of its core detection engines, providing AI-powered malware detection capabilities alongside ClamAV and YARA-X.

## Overview

Xvirus is a cloud-based antivirus solution that uses artificial intelligence and machine learning to detect malware. The Xvirus SDK provides a native C++ interface for integrating Xvirus scanning capabilities into HydraDragonAV.

## Features

- **AI-Powered Detection**: Uses deep learning models trained on millions of malware samples
- **Real-Time Scanning**: Fast file scanning with minimal performance impact
- **Malware Scoring**: Provides confidence scores (0.0 - 1.0) for detected threats
- **Signature + Heuristic**: Combines traditional signatures with behavioral heuristics
- **Regular Updates**: Automatic database and model updates

## Architecture

### Integration Points

```
┌─────────────────────────────────────────────────────────────┐
│                    HydraDragonAV.exe                        │
│                    (C++ Scan Engine)                        │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   ClamAV     │  │   YARA-X     │  │   Xvirus SDK     │  │
│  │  Signatures  │  │    Rules     │  │   AI Engine      │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│         │                 │                    │            │
│         └─────────────────┴────────────────────┘            │
│                           │                                 │
│                    ┌──────▼──────┐                          │
│                    │   Unified   │                          │
│                    │   Response  │                          │
│                    └─────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

### File Location

The Xvirus SDK is located at:
```
C:\Program Files\HydraDragonAntivirus\Xvirus\NativeSDK-Windows\
├── XvirusSDK.dll              # Main SDK library
├── onnxruntime.dll            # ONNX Runtime for AI models
├── onnxruntime_providers_shared.dll
├── onnxruntime.lib
└── example\
    ├── xvneng.h               # SDK header file
    └── xvbdc.cpp              # Example implementation
```

## SDK API

### Core Functions

#### `load(bool force)`
Loads the Xvirus engine, including databases and AI models.

**Parameters:**
- `force`: If `true`, forces a reload even if already loaded

**Returns:** `ActionResult` with success status and message

#### `scan(const wchar_t* filepath)`
Scans a file for malware.

**Parameters:**
- `filepath`: Full path to the file to scan

**Returns:** `ScanResult` containing:
- `sucess`: Whether the scan completed successfully
- `isMalware`: Whether the file is detected as malware
- `name`: Detection name (e.g., "Trojan.Generic")
- `malwareScore`: Confidence score (0.0 - 1.0)
- `path`: Path of the scanned file
- `error`: Error message if scan failed

#### `unload()`
Unloads the Xvirus engine and frees resources.

**Returns:** `ActionResult` with success status

#### `version()`
Returns the SDK version string.

**Returns:** `wchar_t*` version string

## Implementation in HydraDragonAV

### Initialization

The Xvirus SDK is initialized during [`HydraDragonAV.exe`](../HydraDragonAV/HydraDragonAV/HydraDragonAV.cpp) startup:

```cpp
bool InitializeXvirusSDK() {
  // Load XvirusSDK.dll
  g_xvirusHandle = LoadLibraryW(XVIRUS_SDK_DLL);
  
  // Resolve function pointers
  g_xvirusVersion = (VersionFn)GetProcAddress(g_xvirusHandle, "version");
  g_xvirusLoad = (LoadFn)GetProcAddress(g_xvirusHandle, "load");
  g_xvirusUnload = (UnloadFn)GetProcAddress(g_xvirusHandle, "unload");
  g_xvirusScan = (ScanFn)GetProcAddress(g_xvirusHandle, "scan");
  
  // Load engine
  ActionResult loadResult = g_xvirusLoad(false);
  if (!loadResult.sucess) {
    return false;
  }
  
  g_xvirusReady = true;
  return true;
}
```

### Scanning Workflow

When a file scan is requested via the Named Pipe interface:

1. **File Path Extraction**: Extract file path from JSON request
2. **Parallel Scanning**: Run ClamAV, YARA, and Xvirus scans concurrently
3. **Result Aggregation**: Combine results from all engines
4. **JSON Response**: Return unified detection results

```cpp
// Xvirus Scan
if (g_xvirusReady && g_xvirusScan && fs::exists(wFilePath)) {
  ScanResult xvirusResult = g_xvirusScan(wFilePath.c_str());
  if (xvirusResult.sucess && xvirusResult.isMalware) {
    xvirusDetectionName = ConvertToUTF8(xvirusResult.name);
    xvirusMalwareScore = xvirusResult.malwareScore;
    isMalicious = true;
  }
}
```

### Response Format

The scan response includes Xvirus results in JSON format:

```json
{
  "status": "success",
  "malicious": true,
  "is_vmprotect": false,
  "yara": ["Trojan_Generic", "Suspicious_PE"],
  "clamav": "Win.Trojan.Agent-1234",
  "xvirus": {
    "detection": "Trojan.Generic.AI",
    "score": 0.95
  }
}
```

## Configuration

### SDK Path Configuration

The Xvirus SDK path is defined in [`HydraDragonAV.cpp`](../HydraDragonAV/HydraDragonAV/HydraDragonAV.cpp):

```cpp
#define XVIRUS_SDK_DLL L"C:\\Program Files\\HydraDragonAntivirus\\Xvirus\\NativeSDK-Windows\\XvirusSDK.dll"
```

### Build Configuration

The Visual Studio project ([`HydraDragonAV.vcxproj`](../HydraDragonAV/HydraDragonAV/HydraDragonAV.vcxproj)) includes Xvirus SDK paths:

```xml
<AdditionalIncludeDirectories>
  $(SolutionDir)..\Xvirus\NativeSDK-Windows\example;
  %(AdditionalIncludeDirectories)
</AdditionalIncludeDirectories>

<AdditionalLibraryDirectories>
  $(SolutionDir)..\Xvirus\NativeSDK-Windows;
  %(AdditionalLibraryDirectories)
</AdditionalLibraryDirectories>
```

## Error Handling

The integration includes robust error handling:

- **DLL Not Found**: Logs warning and continues without Xvirus
- **Function Resolution Failure**: Unloads DLL and disables Xvirus
- **Engine Load Failure**: Logs error message from SDK
- **Scan Errors**: Logs error but doesn't fail entire scan request

```cpp
if (!InitializeXvirusSDK()) {
  std::cerr << "[Xvirus] Warning: Failed to initialize Xvirus SDK. "
            << "Continuing without it." << std::endl;
}
```

## Performance Considerations

- **Lazy Loading**: SDK is loaded once at startup, not per-scan
- **Async Scanning**: Xvirus scans run in parallel with other engines
- **Resource Management**: Engine is properly unloaded on shutdown
- **Graceful Degradation**: System continues if Xvirus is unavailable

## Updates

Xvirus databases and AI models are updated automatically by the SDK. The update mechanism is handled internally by the Xvirus engine.

## Troubleshooting

### Common Issues

#### SDK Not Loading

**Symptom:** `[Xvirus] XvirusSDK.dll not found`

**Solution:**
1. Verify DLL exists at: `C:\Program Files\HydraDragonAntivirus\Xvirus\NativeSDK-Windows\XvirusSDK.dll`
2. Check that ONNX Runtime DLLs are present
3. Ensure proper file permissions

#### Engine Load Failure

**Symptom:** `[Xvirus] Engine load failed`

**Solution:**
1. Check internet connectivity (for initial database download)
2. Verify disk space for database storage
3. Check Windows Event Viewer for detailed errors

#### Scan Errors

**Symptom:** `[Xvirus] Scan error: <error message>`

**Solution:**
1. Verify file exists and is accessible
2. Check file is not locked by another process
3. Ensure file path length is within Windows limits

### Debug Logging

Enable verbose logging by checking console output:

```
[Xvirus] Loading Xvirus SDK...
[Xvirus] SDK Version: 1.0.0
[Xvirus] Engine loaded successfully
```

## Security Considerations

- **DLL Verification**: SDK DLLs should be verified for authenticity
- **Path Security**: SDK path is hardcoded to prevent DLL hijacking
- **Privilege Level**: Runs with same privileges as HydraDragonAV.exe
- **Network Access**: SDK may require internet for updates

## Integration with Python Core

The Python core ([`antivirus.py`](../hydradragon/antivirus_scripts/antivirus.py)) communicates with HydraDragonAV.exe via Named Pipe and receives Xvirus results in the unified JSON response.

```python
# Send scan request
request = json.dumps({"path": file_path})
pipe.write(request.encode('utf-8'))

# Receive response with Xvirus results
response = json.loads(pipe.read())
if response['xvirus']['detection']:
    print(f"Xvirus detected: {response['xvirus']['detection']}")
    print(f"Confidence: {response['xvirus']['score']}")
```

## Comparison with Other Engines

| Feature | ClamAV | YARA-X | Xvirus |
|---------|--------|--------|--------|
| Detection Method | Signatures | Pattern Rules | AI/ML + Signatures |
| Update Frequency | Daily | Manual | Automatic |
| False Positive Rate | Low | Medium | Low-Medium |
| Performance | Fast | Very Fast | Fast |
| Offline Capability | Yes | Yes | Yes (after initial load) |
| Malware Score | No | No | Yes (0.0-1.0) |

## Future Enhancements

- **Cloud Lookup**: Optional cloud-based reputation checks
- **Behavioral Analysis**: Integration with Owlyshield behavioral engine
- **Custom Models**: Support for custom-trained AI models
- **Batch Scanning**: Optimize for scanning multiple files
- **Update Control**: Manual update triggers and scheduling

## References

- [Xvirus Official Website](https://www.xvirus.net/)
- [Xvirus SDK Documentation](https://www.xvirus.net/sdk)
- [HydraDragonAV Architecture](Architecture.md)
- [Detection Engines Overview](Detection-Engines.md)

## See Also

- [`ClamAV-Integration.md`](ClamAV-Integration.md) - ClamAV integration details
- [`YARA-X-Usage.md`](YARA-X-Usage.md) - YARA-X rule usage
- [`AI-ML-Models.md`](AI-ML-Models.md) - Machine learning models
- [`API-Documentation.md`](API-Documentation.md) - API reference
