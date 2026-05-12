# Developer Guide: Compiling from Source

Compiling HydraDragonAntivirus is a complex task due to its many cross-language components. This guide covers every step.

## Prerequisites

### System Requirements

| Requirement | Details |
|---|---|
| **OS** | Windows 11 (25H2+) x86-64 |
| **RAM** | 16 GB recommended (build can be memory-intensive) |
| **Disk** | 30+ GB free (source + build artifacts + dependencies) |

### ⚠️ Enable Long Paths (CRITICAL for Building!)

The repository contains deeply nested paths that exceed the 260-character Windows limit. **Building will fail** without long path support.

```powershell
# Enable long paths system-wide (requires admin + reboot)
reg add "HKLM\SYSTEM\CurrentControlSet\Control\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f

# Enable long paths for Git
git config --system core.longpaths true
```

> **⚠️ This is the #1 cause of build failures.** If you get `path too long` or `filename too long` errors, you have not enabled this setting.

### Required Toolchains

| Toolchain | Version | Components |
|---|---|---|
| **Python** | 3.12+ | Main AV engine, scripts, ML models |
| **Rust** | Nightly | Firewall, EDR engines, Owlyshield, Sanctum |
| **C++ (MSVC)** | VS 2022 | OpenEDR, driver components, analysis tools |
| **Windows Driver Kit (WDK)** | Latest | Kernel driver compilation |
| **Java (JDK)** | 25+ | Ghidra automated analysis |
| **Node.js** | 18+ | Tauri GUI builds (Sanctum, Firewall) |

### Install Rust Nightly

```powershell
rustup install nightly
rustup default nightly
rustup component add rust-src --toolchain nightly
```

### Install Cargo Make (for Sanctum)

```powershell
cargo install cargo-make
```

## Source Code Archive (v0.1+)

Starting from the v0.1 release, a **Google Drive link** will be provided with the compiled source archive. This allows you to download the full source tree (with pre-built dependencies where applicable) and recompile the project yourself, without needing to reproduce the entire CI/CD pipeline from scratch.

### Extracting Compiled Binaries from Installer

The release installer is built with **Inno Setup**. If you want to extract the pre-compiled binaries without running the installer, you can use an **Inno Setup Unpacker** tool:

```powershell
# Using innounp (Inno Setup Unpacker)
innounp -x HydraDragonAntivirusSetup.exe

# Or use innoextract
innoextract HydraDragonAntivirusSetup.exe -d extracted/
```

This extracts all compiled binaries, drivers, and resources from the installer package — useful for inspection, repackaging, or manual deployment.

## Build Steps by Component

### 1. Owlyshield (Behavioral EDR Engine)

```powershell
cd Owlyshield/owlyshield_predict

# Release build (recommended)
cargo build --release --features hydradragon,behavior_engine

# Debug build (for development only)
cargo build --features hydradragon,behavior_engine
```

**Key Feature Flags:**
| Flag | Purpose |
|---|---|
| `hydradragon` | Enable HydraDragon AV integration |
| `behavior_engine` | Enable behavioral detection engine |
| `sanctum` | Enable Sanctum EDR telemetry |
| `firewall` | Enable firewall packet inspection |
| `realtime_learning` | Enable ML-based learning engine |
| `service` | **⚠️ DO NOT USE** for normal builds (breaks user-path resolution) |

> **Important:** Do not build with the `service` feature unless you are explicitly testing service-account behavior. In service mode, Windows resolves `%APPDATA%`, `%LOCALAPPDATA%`, `%USERPROFILE%`, `%TEMP%` in the service account context, which breaks user-targeted path logic.

**Output:** `target/release/owlyshield_ransom.exe`

### 2. HydraDragonFirewall

```powershell
cd HydraDragonFirewall

# Release build
cargo build --release
```

**Output:** `target/release/hydradragonfirewall.exe`

### 3. Sanctum EDR

```powershell
cd Sanctum

# Build all components (driver + um_engine + GUI)
cargo make build-release
```

**Components Built:**
- `sanctum_driver.sys` — Kernel driver (Alt Syscalls)
- `um_engine.exe` — User-mode detection engine
- `sanctum_ppl_runner.exe` — PPL runner
- `app.exe` — Tauri GUI

> **Note:** The Sanctum kernel driver requires WDK and driver signing.

### 4. Kernel Drivers (MSVC)

Open **Developer Command Prompt for VS 2022**:

```cmd
:: MBRFilter
cd MBRFilter
msbuild MBRFilter.sln /p:Configuration=Release /p:Platform=x64

:: PYAS Protection
cd SimplePYASProtection
msbuild SimplePYASProtection.sln /p:Configuration=Release /p:Platform=x64

:: OpenEDR
cd OpenEDR/edrav2
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

### 5. Python AV Engine

```powershell
cd hydradragon

# Option A: Poetry (recommended)
poetry install

# Option B: pip
pip install -r requirements.txt
```

### 6. Integration: Place Artifacts

After building, ensure all binaries are placed in the expected directories:

```
C:\Program Files\HydraDragonAntivirus\
├── hydradragon\
│   ├── antivirus_scripts\          # Python AV engine
│   ├── Sanctum\                    # Sanctum user-mode files
│   ├── Owlyshield\
│   │   ├── rules\                  # Behavioral YAML rules
│   │   └── Owlyshield Service\     # owlyshield_ransom.exe
│   └── HydraDragonFirewall\
│       ├── json\                   # settings.json, rules
│       └── hydradragonfirewall.exe
├── hydradragonlauncher.exe         # Unified Launcher Orchestrator
└── drivers\                        # .sys + .inf files
```

## Driver Signing

All drivers must be signed with the **HydraDragonAntivirus** certificate.

### Development (Test Signing)

```powershell
# Enable test signing mode
bcdedit /set testsigning on
# Reboot required

# Sign with test certificate
signtool sign /v /s PrivateCertStore /n "HydraDragonAntivirus" /t http://timestamp.digicert.com driver.sys
```

### Production Signing

Production builds require an EV Code Signing certificate or WHQL attestation for kernel drivers. ELAM drivers specifically require Microsoft-approved signing.

## Running Clippy (Lint)

The project enforces a **zero-warning policy**:

```powershell
# Owlyshield
cd Owlyshield/owlyshield_predict
cargo clippy -- -D warnings

# Firewall
cd HydraDragonFirewall
cargo clippy -- -D warnings

# Sanctum (workspace)
cd Sanctum
cargo clippy -- -D warnings
```

## Debugging

### User-Mode Debugging

- Enable `VERBOSE_LOGGING` in the registry for driver-level info.
- Check `antivirusconsolestdout.log` and `antivirusconsolestderr.log` for Python engine logs.
- Owlyshield behavioral debug: Set `debug: true` on individual YAML rules to get per-rule match logging.

### Kernel-Mode Debugging

- Use **WinDbg** for kernel-mode debugging of Sanctum and MBRFilter drivers.
- Attach via serial/network debugger to the target VM.
- Key breakpoints:
  - `sanctum_driver!DriverEntry` — Driver initialization
  - `MBRFilter!MBRFilterWrite` — MBR write interception

### Common Build Errors

| Error | Cause | Fix |
|---|---|---|
| `filename too long` | Long paths not enabled | `reg add "HKLM\...\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f` |
| `linker error: curl-sys` | Missing OpenSSL/curl dev libs | Install via `vcpkg` or ensure `curl-sys` build script succeeds |
| `error[E0433]: BehaviorResponse` | Outdated code reference | Use `ResponseAction` instead |
| `BOOL is_ok()` | Windows FFI type mismatch | Use `.as_bool()` for `windows::Win32::Foundation::BOOL` |
| `profiles ignored for non-root` | Cargo workspace config | Specify profiles at workspace root `Cargo.toml` |
| `feature "service" breaks paths` | User-context path resolution | Remove `service` feature from build flags |

## CI/CD Pipeline

The project uses GitHub Actions for automated builds. Key workflows:

| Workflow | Purpose |
|---|---|
| `vs2022owlyshield.yml` | Build Owlyshield (Debug + Release) |
| `vs2022hydradragonav.yml` | Build HydraDragon AV components |
| `vs2022tinyantivirus.yml` | Build TinyAntivirus engine |
| `vs2022hydradragonservice.yml` | Build Unified Service Orchestrator |
| `vs2022mbrfilter.yml` | Build MBRFilter driver |
| `vs2022pyasprotection.yml` | Build PYAS Protection driver |
| `vs2022reddbg.yml` | Build RedDbg driver |
| `vs2022hyperdbg.yml` | Build HyperDbg components |
| `publish-owlyshield.yml` | Publish Owlyshield release binaries |
| `publish-sanctum.yml` | Publish Sanctum release binaries |
| `publish-hydradragonav.yml` | Publish HydraDragon AV release |
| `publish-binaries.yml` | Unified binary release pipeline |

> **Note:** Debug builds are compiled for validation but are **never uploaded** as release artifacts. Only Release binaries are published.

## Contributing

1. Fork the repository.
2. Enable long paths (`git config --system core.longpaths true`).
3. Create a feature branch.
4. Ensure `cargo clippy -- -D warnings` passes with zero warnings.
5. Submit a Pull Request with a clear description.

Report undetected malware samples and false positives via GitHub Issues or SourceForge.
