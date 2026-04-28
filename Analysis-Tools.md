# Analysis Tools

HydraDragonAntivirus features an extensive array of analysis tools for unpacking, decompiling, and deobfuscating various binary types. These tools are automatically orchestrated by the main scan engine.

## Extraction & Decompilation Output
All analysis results are stored in a dedicated directory under the analysis root, organized into categories for easier investigation.

### 1. Python Analysis
- **PyInstaller**: `pyinstaller_mod_extractor_ng` for onefile extraction.
- **PyArmor**: Support for PyArmor 7, 8, and 9 unpacking.
- **Nuitka**: Extractor for Nuitka onefile projects.
- **Pylingual**: Reverses Python sources from `.pyc` to `.py`.
- **Decompyle++ (pycdas)**: Extracts Python source code from binaries.
- **cx_Freeze**: Extracts library contents from `library.zip`.

### 2. .NET Analysis
- **de4dot**: For deobfuscating .NET assemblies.
- **NETReactorSlayer**: Specifically for .NET Reactor protected files.
- **UnConfuserEx**: Deobfuscates UnconfuserEx binaries.
- **ILSpyCmd**: Decompiles .NET assemblies to C# source code.
- **Obfuscar**: Handles Obfuscar-obfuscated files.

### 3. Java & Android Analysis
- **JADX**: Decompiles APK files to Java sources.
- **Androguard**: Provides Smali and Java source outputs for Android apps.
- **FernFlower**: Decompiles JAR files.
- **JAR Extraction**: Unpacks JAR contents for static analysis.

### 4. JavaScript & Web Analysis
- **Webcrack**: Deobfuscates JavaScript files.
- **ASAR**: Extracts Electron archive contents.
- **NPM Package Extraction**: Unpacks JavaScript bundles from NPM packages.

### 5. Native & Packer Analysis
- **UPX**: Unpacks UPX-packed binaries.
- **Themida & VMProtect**: Support for unpacking Themida and VMProtect binaries.
- **MegaDumper**: Dumps process memory for analysis of packed files.
- **Ghidra**: Fully integrated Ghidra for advanced decompilation and static analysis.

### 6. Installer Analysis
- **Inno Setup**: Unpacks Inno Setup installer packages.
- **InstallShield**: Extracts contents from InstallShield installers.
- **Advanced Installer**: Extracts files from Advanced Installer packages.

### 7. Go Analysis
- **Go Garble**: Detects and deobfuscates Go binaries using Garble.
- **GoStringUngarbler**: Deobfuscates strings from Go Garble outputs.

## Automated Workflow
1. **Detection**: `Detect-It-Easy (DIE)` identifies the binary type and protection.
2. **Dispatch**: The scan engine routes the file to the appropriate analysis tool.
3. **Investigation**: Analysts can find the extracted artifacts in the numbered subfolders (e.g., `1/`, `2/`, ...) to avoid overwrites.
