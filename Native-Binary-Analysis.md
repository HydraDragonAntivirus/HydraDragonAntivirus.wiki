# Native Binary Analysis (PE/ELF/Mach-O)

HydraDragon's native analysis layer handles compiled executables across multiple platforms, with a focus on Windows PE files.

## Static Analysis
- **Ghidra Integration**: Full-scale SRE framework for deep decompilation and reverse engineering.
- **PE Feature Extraction**: Custom logic to calculate file vectors, entropy, and section anomalies.
- **YARA-X**: Blazing fast signature matching for known malware families.

## Unpacking & Dumping
- **UPX**: Automated unpacking for one of the most common compression formats.
- **MegaDumper**: A specialized fork of MegaDumper for capturing process memory even when packers attempt to hide it.
- **Themida/VMProtect**: Heuristic-based detection and targeted unpacking attempts.

## Platform Support
- **Windows**: Full PE header and resource analysis.
- **Linux**: ELF header inspection and section mapping.
- **macOS**: Mach-O support for analyzing Apple-based binaries.
