# TinyAntivirus

TinyAntivirus is the small C++ antivirus engine shipped in this repository for polymorphic file infector research. In its current form, the engine is focused on detecting and disinfecting `W32.Sality.PE` through the `SalityKiller` plug-in.

## What This Component Contains

* `TinyAvCore` - core scanning, PE parsing, file system abstraction, and emulator support
* `TinyAvConsole` - command-line scanner used to load scan modules and scan a target path
* `SalityKiller` - plug-in module that detects and disinfects Sality-infected PE files
* `tests/Unittests` - GoogleTest-based unit tests for the file system and scanner helpers

## Detection Scope

* Current detection/disinfection target: `W32.Sality.PE`
* Primary use case: polymorphic file infector analysis and cleanup research
* Current limitation: this is a specialized engine, not a general replacement for the rest of HydraDragon's multi-engine stack

## Visual Studio 2022 Build Requirements

* Visual Studio 2022 with the `Desktop development with C++` workload
* Windows 10 or Windows 11 SDK
* CMake 3.20 or newer
* Source trees present under `TinyAntivirus\\libs\\googletest\\googletest` and `TinyAntivirus\\libs\\zlib`

## Quick Build

From the repository root:

```powershell
Set-Location .\TinyAntivirus
.\ci\windows\build_appveyor.bat x64 Release
```

If TinyAntivirus is used as a vendored folder inside HydraDragon instead of as its own standalone repository, the nested `.gitmodules` file is not activated automatically by the parent repo. In that layout, make sure the `googletest` and `zlib` source trees are already present under `TinyAntivirus\libs\`.

This script does three things:

1. Builds GoogleTest inside a Visual Studio 2022 developer command environment.
2. Builds zlib inside a Visual Studio 2022 developer command environment.
3. Builds `TinyAntivirus.sln` with MSBuild from the latest installed Visual Studio 2022 instance.

## Manual VS2022 Build

If you want to build or debug from the IDE:

1. Run `.\ci\windows\build_appveyor.bat x64 Release` once so `zlib` and `googletest` are generated in their expected build folders.
2. Open `TinyAntivirus\TinyAntivirus.sln` in Visual Studio 2022.
3. Select `Release|x64` or `Debug|x64`.
4. Build the solution.

`Win32` is still available. Replace `x64` with `x86` in the helper script if you want a 32-bit build.

## Build Outputs

For `x64` builds, the main outputs are:

* `TinyAntivirus\\x64\\Release\\TinyAvCore.lib`
* `TinyAntivirus\\x64\\Release\\TinyAvConsole.exe`
* `TinyAntivirus\\x64\\Release\\SalityKiller.plg`
* `TinyAntivirus\\x64\\Release\\Unittests.exe`

For `Win32` builds, the same artifacts are emitted under `TinyAntivirus\\Release\\`.

## Usage Notes

Run the console scanner from the matching output directory so it can load the plug-in next to the executable:

```powershell
.\TinyAvConsole.exe -d C:\sample
```

Common options:

* `-d` - target directory to scan
* `-m k` - disinfect mode
* `-m s` - detect-only mode
* `-A` - archive depth
* `-D` - directory recursion depth

## Future Roadmap

The following items are the practical next steps for the TinyAntivirus engine inside HydraDragon. Linux is intentionally out of scope for this roadmap for now.

* Improve Sality detection coverage, especially for additional variants and less brittle repair heuristics.
* Expand scan modules to detect and disinfect other polymorphic file infectors such as Virut and Polip.
* Add more archive readers so the engine can inspect `RAR`, `7z`, `gzip`, and `cab` containers without depending only on ZIP support.
* Add a memory-backed `IVirtualFs` implementation so modules can scan memory dumps and process images with the same scanner abstractions used for files.
* Prefer generic disinfection and repair over deletion:
  restore original entry points when possible,
  rebuild damaged sections or headers when confidence is high,
  quarantine or fall back to delete only when the file cannot be repaired safely.
* Rework the emulator sandbox plan around modern Windows-focused emulation backends instead of the old Chrome sandbox idea:
  evaluate [Speakeasy](https://github.com/mandiant/speakeasy) for modeled Windows user-mode and kernel-mode malware emulation,
  evaluate [Qiling Windows emulation](https://github.com/qilingframework/qiling/wiki/Windows-Emulation) for API, registry, and virtual filesystem emulation,
  keep the emulator module focused on coverage, observability, and repair hints rather than only destructive cleanup.
* Improve the update module so new scan modules and signatures can be delivered without forcing a full rebuild.
* Replace high-level file APIs with lower-level file handling where it materially improves reliability during disinfection and locked-file repair.

## Why This Matters In HydraDragon

HydraDragon already combines multiple engines and analysis layers. TinyAntivirus adds a focused research path for polymorphic file infectors, especially Sality-like cases where disinfection logic matters, not only detection.
