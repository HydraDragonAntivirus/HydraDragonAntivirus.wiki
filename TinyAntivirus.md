# TinyAntivirus

TinyAntivirus 0.2 is the focused C++ antivirus engine in this repository for polymorphic malware research, repair, and conservative PE detection.

Original TinyAntivirus copyright and upstream authorship remain attributed to develbranch.com / quangnh89. HydraDragon 0.2 integration, MOS work, VS2022 updates, and later extensions are credited separately to Emirhan Ucan.

Copyright (C) 2016, develbranch.com.
Copyright (C) 2026, Emirhan Ucan.

## What This Component Contains

- `TinyAvCore` - core scanning, PE parsing, file system abstraction, archive traversal, and emulator support
- `TinyAvConsole` - command-line scanner used to load scan modules and scan a target path
- `SalityKiller` - plug-in module that detects and disinfects `W32.Sality.PE`
- `MinimalOpenSignatures (MOS)` - PE signature and conservative heuristic plug-in with runtime matching for loaded decompile databases
- `tests/Unittests` - GoogleTest-based unit tests for file system, core API, and PE signature logic

## Detection Scope

- Current repair target: `W32.Sality.PE`
- Current generic PE detection layer: `MinimalOpenSignatures (MOS)`
- Current archive support already includes `ZIP`
- TinyAntivirus is a focused engine, not a replacement for the rest of HydraDragon's multi-engine stack

> "Minimal" here is naming, not capability. The engine is not intentionally weak; it is simply the compact research engine that fits the TinyAntivirus naming line.

## Visual Studio 2022 Build Requirements

- Visual Studio 2022 with the `Desktop development with C++` workload
- Windows 10 or Windows 11 SDK
- CMake 3.20 or newer
- Source trees present under `TinyAntivirus\libs\googletest\googletest` and `TinyAntivirus\libs\zlib`

## Quick Build

From the repository root:

```powershell
Set-Location .\TinyAntivirus
.\ci\windows\build_appveyor.bat x64 Release
```

If TinyAntivirus is used as a vendored folder inside HydraDragon instead of as its own standalone repository, the nested `.gitmodules` file is not activated automatically by the parent repo. In that layout, make sure the `googletest` and `zlib` source trees are already present under `TinyAntivirus\libs\`.

This helper script:

1. Builds GoogleTest in a Visual Studio 2022 developer command environment.
2. Builds zlib in a Visual Studio 2022 developer command environment.
3. Builds the TinyAntivirus projects with MSBuild from the latest installed Visual Studio 2022 instance.

## Build Outputs

For `x64` release builds, the main outputs are:

- `TinyAntivirus\x64\Release\TinyAvCore.lib`
- `TinyAntivirus\x64\Release\TinyAvConsole.exe`
- `TinyAntivirus\x64\Release\SalityKiller.plg`
- `TinyAntivirus\x64\Release\MinimalOpenSignatures.plg`
- `TinyAntivirus\x64\Release\Unittests.exe`

## Usage

Run the console scanner from the output directory so it can load the plug-ins next to the executable:

```powershell
.\TinyAvConsole.exe -d C:\sample -m s
.\TinyAvConsole.exe -d C:\sample -g C:\repo\TinyAntivirus\decompile -m s
.\TinyAvConsole.exe -d C:\sample -A 2 -D 4 -m k
```

Common options:

- `-d` - target path to scan
- `-e` - plug-in directory, default is the executable directory
- `-g` - signature file or directory (`.cvd`, `.ivd`, `.rvd`, `.xmd` and other parseable containers)
- `-p` - file pattern, default is `*.*`
- `-D` - directory recursion depth, default is `-1`
- `-A` - archive recursion depth, default is `-1`
- `-s` - maximum file size in bytes, default is `10485760`
- `-m s` - detect only
- `-m k` - disinfect mode
- `-h` - show command help

If you want to load the reverse-engineered signature set from this repo directly, point `-g` to `TinyAntivirus\decompile`.

When you do that, TinyAntivirus enumerates every parseable signature container in that directory, exposes the loaded database list in the console, and enables MOS runtime matching.

## MOS Notes

- MOS still uses the `HEUR:` verdict prefix because those verdicts are heuristic verdict types.
- The engine name is MinimalOpenSignatures (MOS).
- Loading decompile databases now activates MOS runtime matching and not just visibility of the files.
- If unicorn.dll is unavailable, SalityKiller now disables itself quietly and MOS continues scanning.
- MOS was tightened to avoid broad false positives from single weak signals; it now prefers stronger signal combinations before flagging a file.
- Common PE section names, including driver-style sections such as `PAGE` and `INIT`, are treated more conservatively.

## Core API Notes

TinyAntivirusEngine now exposes a more complete `Core*` surface for local use:

- automatic scan-module loading from the executable directory
- directory-aware signature loading for the full parseable `decompile` database set, not just `xlmrd.cvd`, `xlmrd.ivd`, and `orice.rvd`
- parser coverage for real `.cvd`, `.ivd`, and `.rvd` containers used in the `decompile` folder
- UTF-16 <-> UTF-8 helper conversions
- last-open-error pointer for callers that want low-level status inspection

## Future Roadmap

Linux is intentionally out of scope here.

- Improve Sality detection and repair coverage for more variants.
- Add detect/disinfect modules for Virut and Polip.
- Add more archive readers: `RAR`, `7z`, `gzip`, and `cab`.
- Expand memory scanning with a memory-backed `IVirtualFs` path and safer in-memory repair work.
- Prefer generic repair and quarantine over deleting critical files whenever repair confidence is sufficient.
- Continue modernizing the emulator side with Windows-focused alternatives instead of the old Chrome sandbox idea.
- Improve the update module so signatures and plug-ins can be refreshed without a full rebuild.
- Replace high-level file APIs with lower-level file handling where that materially improves repair reliability.



