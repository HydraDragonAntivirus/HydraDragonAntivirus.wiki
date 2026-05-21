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
