# Performance Tuning & Optimization

Because HydraDragon runs many intensive engines simultaneously, optimization is critical.

## Threading & Concurrency
- **Bounded Thread Pool**: Limits the number of concurrent "worker" threads to prevent system-wide slowdowns.
- **Async Orchestration**: Uses an event-driven model for I/O bound tasks like IPC and database updates.

## Caching Strategy
- **MD5/Hash Cache**: Prevents re-scanning files that haven't changed.
- **PE Feature Cache**: Stores extracted PE vectors to speed up ML re-evaluation.
- **DIE Cache**: Remembers the packer/type of previously analyzed files.

## Configuration Tips
- **Exclude Directories**: Ensure the `hydradragon/` folder is excluded from other antivirus software.
- **Late Blocking**: Enable `late_blocking_mode` in the firewall for a smoother browsing experience.
