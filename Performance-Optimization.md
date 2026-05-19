# Performance Tuning & Optimization

Because HydraDragon runs many intensive engines simultaneously, optimization is critical for usable system performance.

## Resource Baseline

| Component | Typical RAM | Typical CPU | Notes |
|---|---|---|---|
| ClamAV DB | ~3 GB | Low | Signature database loaded to memory |
| Ghidra (Headless) | 1–4 GB | Very High | Scales with parallelism; each concurrent analysis instance uses ~1 GB |
| Owlyshield Engine | ~200 MB | Medium | Grows with monitored processes |
| Sanctum um_engine | ~50 MB | Low-Medium | Syscall monitoring overhead |
| Firewall Engine | ~100 MB | Medium | DPI and rule matching |
| Python AV Engine | ~500 MB | High (during scans) | ML models + analysis tools |
| TLS Proxy (`http-mitm-proxy`) | ~100 MB | Low-Medium | Active during HTTPS inspection |
| **Total (idle, no Ghidra)** | **~4 GB** | — | Varies by workload |
| **Total (with Ghidra ×2)** | **~6 GB** | — | 2 parallel Ghidra instances |

## Threading & Concurrency

### Bounded Thread Pool

The AV engine uses a bounded thread pool to limit concurrent scan workers:
- Prevents system-wide slowdowns during batch scans.
- Default pool size scales with CPU core count.
- Long-running scans (Ghidra, deep unpack) get dedicated threads.

### Async Orchestration

I/O-bound tasks use asynchronous patterns:
- Named Pipe listeners run in dedicated daemon threads.
- File system events are queued and processed in batches.
- Network telemetry uses non-blocking I/O.

## Caching Strategy

Caching is the single most impactful optimization. HydraDragon maintains several caches to prevent redundant analysis:

| Cache | Key | Stored Value | Invalidation |
|---|---|---|---|
| **MD5/Hash** | File MD5 | Last scan result | File modification time |
| **PE Features** | File path + hash | Extracted PE feature vectors | File change |
| **DIE Cache** | File hash | Packer/type identification | Never (content-addressed) |
| **ML Prediction** | Feature vector hash | Prediction result + confidence | Model update |
| **YARA Match** | File hash + rule version | Match results | Rule update |
| **Signature Check** | File path | WinVerifyTrust result | File change |

### Cache Hit Rates

Typical cache hit rates during real-time protection:
- **Hash Cache**: 85-95% (most files are re-accessed unchanged)
- **PE Feature Cache**: 70-80% (reduces expensive feature extraction)
- **DIE Cache**: 90%+ (packer type rarely changes)

## Memory Optimization

### Reducing Memory Footprint

1. **ClamAV Database**: The largest memory consumer (~3 GB). If memory is constrained:
   - Use a reduced signature set (remove third-party DBs).
   - Ensure `freshclam` is not running alongside the main engine.

2. **ML Models**: Loaded on-demand rather than at startup where possible.

3. **Process Records**: Owlyshield maintains per-process state. Memory scales linearly with monitored processes:
   - ~1-5 KB per process for basic state.
   - ~50-200 KB per process with full IRP tracking.
   - Dead processes are pruned in the discovery loop.

4. **Firewall Logs**: Enable `prune_old_logs: true` and `prune_http_history: true`:
   ```json
   "max_visible_logs": 2000,
   "max_visible_http_events": 1000
   ```

### Memory Leak Prevention

- Owlyshield prunes dead process states in its periodic discovery loop.
- Named Pipe handles are explicitly closed in `finally` blocks.
- Thread pool workers have bounded lifetimes.

## CPU Optimization

### Reducing CPU Usage

1. **Exclude Safe Directories**: Add directories with high-frequency I/O to exclusion lists:
   ```
   %ProgramFiles%\HydraDragonAntivirus\hydradragon
   C:\Windows\WinSxS
   ```

2. **Rate-Limit Behavioral Analysis**: The behavior engine evaluates rules at configurable intervals, not on every single I/O event.

3. **Batch File Scanning**: Group scan requests to amortize thread creation overhead.

4. **Disable Unused Engines**: If you don't need deep analysis:
   - Disable Ghidra integration for faster scans.
   - Disable `log_full_bodies` to skip HTTP body parsing.

### CPU-Intensive Operations

| Operation | CPU Impact | Optimization |
|---|---|---|
| YARA-X scanning | High | File hash cache prevents re-scans |
| ML prediction | Medium-High | Feature vector cache + batching |
| PE feature extraction | Medium | PE feature cache |
| Ghidra analysis | Very High | Only triggered for suspected packed files |
| Entropy calculation | Low-Medium | Computed in minifilter IRP callback |
| TLS interception | Medium | `tls_proxy.bypass_hosts` can skip trusted hosts |

## Large File Scanning

### Strategies

| File Size | Strategy |
|---|---|
| < 10 MB | Full scan (all engines) |
| 10–100 MB | Hash check first, scan only if unknown |
| 100 MB – 1 GB | Header analysis + YARA only (skip ML) |
| > 1 GB to 2 GB | Skip deep analysis, hash-only monitoring |
| > 2 GB | Not scanned; skipped by the scanner |

### Timeout Configuration

Long-running scans have configurable timeouts to prevent blocking:
- Default PE analysis timeout: 30 seconds
- Default Ghidra analysis timeout: 120 seconds
- Default unpacker timeout: 60 seconds

## Disk I/O Optimization

### Minifilter Efficiency

The Owlyshield minifilter is designed for minimal kernel-mode overhead:
- Uses IRP completion callbacks (post-operation only for most operations).
- Filters by file extension to skip irrelevant I/O.
- Batches telemetry messages to the user-mode engine.

### Log Rotation

Prevent unbounded log growth:

```json
{
    "prune_old_logs": true,
    "save_all_logs": false,
    "log_full_bodies": false
}
```

## Network Performance

### Late Blocking Mode

**Always enable `late_blocking_mode: true`** for usable network performance:
- Without it: All packets are held until a decision is made → severe latency.
- With it: Packets flow normally while decisions are pending → near-zero impact.

### TLS Proxy Optimization

- `block_quic_udp_443: true` forces traffic through the inspectable TCP path.
- Use `tls_proxy.bypass_hosts` for hosts that should be trusted without TLS interception.
- Reduce `max_visible_http_events` if the GUI becomes slow.

## Benchmarking

### Quick Performance Check

```powershell
# Check Owlyshield minifilter altitude and status
fltmc

# Check CPU/Memory usage of AV components
Get-Process -Name "owlyshield*","hydradragon*","python" | Select-Object Name, CPU, WorkingSet64

# Check driver memory usage
!poolused (in WinDbg)
```

## Configuration Checklist for Optimal Performance

- [ ] `late_blocking_mode: true` in firewall settings.
- [ ] `prune_old_logs: true` to prevent disk growth.
- [ ] `save_all_logs: false` unless actively investigating.
- [ ] `log_full_bodies: false` unless inspecting HTTP payloads.
- [ ] Exclude AV installation directory from self-scanning.
- [ ] Keep `tls_proxy.bypass_hosts` small and review trusted bypass entries.
- [ ] Set reasonable `max_visible_logs` and `max_visible_http_events` values.
- [ ] Enable hash/PE/DIE caches (enabled by default).
