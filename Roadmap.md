# Future Roadmap

HydraDragon is an evolving project with several planned improvements.

## Stability & Performance
- **Driver Refinement**: Moving more analysis logic into the kernel for better performance and tamper resistance.
- **Beter UI**: Improving Tauri/Rust for a more modern and responsive feel.

## Detection Improvements
- **Improved AI Models**: Training on even larger datasets, including more diverse Linux and macOS samples.


## Recovery & Rollback
- **Shadow Copy File Rollback**: Planned recovery workflow for restoring files after ransomware activity when usable Windows Shadow Copies are available.
- **Registry Rollback**: Already available for supported ransomware-related persistence or configuration changes. This is separate from restoring encrypted or modified file contents.
- **Current File Restore Limitation**: HydraDragon does not currently provide automatic file restore after ransomware detection; users should keep independent backups and restore points.

## Community & Open Source
- **Better Documentation**: Continuous updates to this wiki and the main README.
- **Plugin System**: Allowing the community to easily add their own analysis tools or detection engines.

