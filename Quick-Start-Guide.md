# Quick Start Guide

Get HydraDragonAntivirus running in under 10 minutes.

## ⚡ Minimum Requirements

| Requirement | Value |
|---|---|
| **OS** | Windows 11 (25H2+) x86-64 |
| **RAM** | 4 GB minimum (8 GB recommended but generally uses less than 1 GB) |
| **Disk** | 10 GB free space |
| **Privileges** | Administrator |
| **Long Paths** | Must be enabled (see below) |

### Enable Windows Long Paths (Required!)

HydraDragonAntivirus uses deeply nested directory structures that exceed the default 260-character path limit. You **must** enable long path support:

**Option A: Group Policy**
1. Open `gpedit.msc` → Computer Configuration → Administrative Templates → System → Filesystem.
2. Enable **"Enable Win32 long paths"**.

**Option B: Registry**
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f
```

**Option C: Git (for cloning)**
```bash
git config --system core.longpaths true
```

**Option D: Git global (required for OpenEDR — long path issue)**

> OpenEDR contains deeply nested paths that exceed Windows' 260-character limit and will cause clone/build failures without this setting:

```bash
git config --global core.longpaths true
```

> **⚠️ Without long paths enabled, cloning, building, and running the antivirus will fail with path-related errors.**

### Source Code Archive (v0.1+)

Starting from v0.1 release, a **Google Drive link** will be provided containing the compiled source archive. Users can download and recompile the entire project from this archive without needing to set up the full CI/CD pipeline.

## 🚀 Step 1: Download & Install

### Option A: SourceForge Release (Recommended)
1. Download the latest installer from [SourceForge](https://sourceforge.net/projects/hydradragonantivirus/).
2. Run the installer as **Administrator**.
3. Follow the on-screen prompts.

### Option B: Build from Source
```bash
git clone https://github.com/HydraDragonAntivirus/HydraDragonAntivirus.git
cd HydraDragonAntivirus
```
See [[Developer-Guide]] for full build instructions.

## 🔧 Step 2: Essential Configuration

### Enable Late Blocking Mode (Critical!)
Edit `HydraDragonFirewall/json/settings.json` and set:
```json
"late_blocking_mode": true
```
> **Why?** Without this, the firewall may block all network traffic immediately after installation, causing internet connectivity issues.

### Driver Installation
1. **Disable Secure Boot** in BIOS/VM settings.
2. **Disable Memory Integrity** (Core Isolation) in Windows Security → Device Security.
3. Install drivers:
   - **Sanctum**: `cargo make` in `Sanctum/` directory.
   - **MBRFilter**: Right-click the `.inf` file → Install.
   - **PYAS_Protection**: Follow the driver signing guide.

Start the **HydraDragon Unified Service** via the Services manager or Command Prompt:
```powershell
sc start HydraDragonController
```

> **Note:** The service will automatically launch all core components (AV Engine, EDR Core, PPL Runner, and GUI) in the correct sequence.

> **Note:** First launch may take several minutes while loading signature databases and initializing engines.

## ✅ Step 4: Verify Installation

Check that the following components are running:
- **Owlyshield** — File I/O monitoring (minifilter driver active).
- **Sanctum** — Kernel-level syscall monitoring (Windows 11 only).
- **HydraDragonFirewall** — Network filtering and DPI.
- **antivirus.py** — Core AV engine orchestrating all scans.

### Quick Health Check
1. Open the Firewall GUI — you should see live traffic logs.
2. Check `antivirusconsolestdout.log` for `[STARTUP]` messages.
3. Verify the Owlyshield minifilter is loaded: `fltmc` in an admin Command Prompt.

## ⚠️ Common First-Run Issues

| Problem | Solution |
|---|---|
| No internet after install | Set `late_blocking_mode: true` in `settings.json` |
| Driver won't install | Disable Secure Boot and Memory Integrity |
| Slow first launch | Normal — ClamAV database and ML models are loading |
| False positives | Exclude `%ProgramFiles%\HydraDragonAntivirus\hydradragon` from analysis |
| High disk usage | Logs grow quickly during analysis; clear them after research sessions |

## 📂 Key Directories

| Path | Purpose |
|---|---|
| `C:\Program Files\HydraDragonAntivirus\` | Main installation |
| `C:\Program Files\HydraDragonAntivirus\hydradragon\Sanctum\` | Sanctum EDR files |
| `C:\Program Files\HydraDragonAntivirus\hydradragon\Owlyshield\` | Owlyshield EDR |
| `C:\ProgramData\HydraDragonAntivirus\Quarantine\` | Quarantined threats |
| `hydradragon\HydraDragonFirewall\json\settings.json` | Firewall config |

## 🎯 Next Steps

- [[Configuration-Reference]] — Full parameter reference for all settings.
- [[Network-Security]] — Configure firewall rules and DPI.
- [[Detection-Engines]] — Understand the scanning pipeline.
- [[Troubleshooting]] — Extended FAQ and debugging tips.
- [[Security-Best-Practices]] — Harden your deployment.
