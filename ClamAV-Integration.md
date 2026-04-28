# ClamAV Integration Details

ClamAV provides the "traditional" signature-based backbone for HydraDragon.

## libclamav
The engine interacts directly with the ClamAV library for high-speed scanning of large files.

## Signature Databases
- `main.cvd`: The core signature database.
- `daily.cvd`: Daily updates for emerging threats.
- `bytecode.cvd`: For identifying complex malware patterns using ClamAV's bytecode engine.

## Updates
Updates are managed by the `freshclam` service, which runs every 12 hours by default. If `freshclam` fails due to network issues, HydraDragon can fall back to the bundled signatures provided in the installer.
