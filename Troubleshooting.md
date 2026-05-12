# Troubleshooting & FAQ



Common issues and frequently asked questions for HydraDragonAntivirus.



## Troubleshooting



### Q: Why is my internet restricted after installation?

The HydraDragon Firewall may be blocking traffic by default. Check `settings.json` and ensure `late_blocking_mode` is set to `true`. You may also need to approve the application or create an allow rule.



### Q: Why does the program take so long to open?

HydraDragon loads a vast amount of data, including signature databases and analysis tools, which can take several minutes the first time you run it.



### Q: Why am I seeing false positives?

Due to its comprehensive detection strategy, including website signatures and HIPS rules, some benign files may be flagged. You can exclude the `%ProgramFiles%\aHydraDragonAntivirus\hydradragon` folder from analysis.



### Q: What if a driver fails to install?
Disable Secure Boot in your BIOS or VM settings and try the installation again. Some drivers also require memory integrity to be disabled.

### Q: System crashes with NMI_HARDWARE_FAILURE (0x80) after Owlyshield installation
This bugcheck indicates a critical kernel-mode issue with the Owlyshield minifilter driver. See the [Owlyshield Kernel Debugging](#owlyshield-kernel-debugging) section below for detailed troubleshooting steps.


### Q: Why is the program taking up so much disk space?

HydraDragon stores extensive logs for forensic analysis and maintains large signature databases for various engines. Regular cleanup of log files and analysis artifacts may be needed.



## FAQ



### Q: Does HydraDragon collect any data?

No. The antivirus operates locally, and all telemetry data remains on your system.



### Q: Can malware terminate the antivirus process?

The antivirus is protected by drivers that verify the origin of termination requests, making it difficult for malware to terminate it.



### Q: Why is it 2 GB+ in size?

The size is mainly due to the inclusion of large components like Ghidra, the Java Development Kit (JDK), and the extensive ClamAV and website signature databases.



### Q: Which Windows versions are supported?

Windows 11 (25H2 and later) is recommended. Windows 10 is no longer officially supported.



### Q: Is this product production-ready?

No. HydraDragon is currently in **active development** and is intended for research, learning, and malware analysis experimentation.



### Q: How can I contribute?

Contributions are welcome. You can fork the repository, report issues, and provide feedback on undetected malware to help improve the detection engines.



### Q: Why is this repository still mostly YARA?**



- This is mainly because auto-generated YARA rules produced through machine learning have not been archived. As a result, the repository still contains a large number of manually created rules.



- Additionally, the archived rules remain substantial in size because, for many years, malware analysts heavily relied on signature-based detection methods. While effective in certain scenarios, this approach is now considered less optimal compared to more modern techniques.



- As you may notice, with the introduction of OpenEDR, the proportion of YARA has decreased significantly, and C++ has become the second most prominent language in the repository.



###Q:Why SourceForge?

- There is no 100MB limits on SourceForge.

- Very easy to download executable by clicking download button instead of finding correct release from github.

- SourceForge collects telemetry for download results.

- Project link: https://sourceforge.net/projects/hydradragonantivirus/

- Please notice my Github account also limited second time for no reason so I can't look your issues from Github.
- I don't have Github Actions on Github feature anymore so it's not very different for me.

---

## Owlyshield Kernel Debugging

### Critical Crash Analysis: NMI_HARDWARE_FAILURE (0x80)

If you encounter a Blue Screen of Death (BSOD) with bugcheck code `0x80` (`NMI_HARDWARE_FAILURE`) after installing Owlyshield, this indicates a critical kernel-mode driver issue.

#### Crash Signature
```
NMI_HARDWARE_FAILURE (80)
Arguments:
Arg1: 00000000004f4454  ('TDO')
Arg2: 0000000000000010  (Status Byte)
```

#### Common Causes

1. **Memory Corruption in Minifilter Context**
   - Buffer overruns in IRP handling
   - Invalid pointer dereferences in pre/post operation callbacks
   - Race conditions in shared data structures

2. **Invalid IRQL Operations**
   - Accessing paged memory at `DISPATCH_LEVEL` or higher
   - Improper spinlock usage
   - Incorrect synchronization primitives

3. **Communication Port Issues**
   - Named pipe `\\.\pipe\hydra_port` connection failures
   - User-mode service (`edrsvc.exe`) communication breakdown
   - Message queue overflow or corruption

4. **Symbol Loading Problems**
   - Missing or corrupt PDB files
   - Unable to load module base names (Win32 error 30)
   - Indicates potential memory corruption affecting driver metadata

#### Debugging Steps

##### 1. Enable Kernel Debugging
```cmd
bcdedit /debug on
bcdedit /dbgsettings serial debugport:1 baudrate:115200
```

##### 2. Capture Full Memory Dump
Configure system for complete memory dumps:
```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Control\CrashControl" /v CrashDumpEnabled /t REG_DWORD /d 1 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\CrashControl" /v DumpFile /t REG_EXPAND_SZ /d "%SystemRoot%\MEMORY.DMP" /f
```

##### 3. WinDbg Analysis Commands
When connected to kernel debugger:
```
!analyze -v                    # Detailed crash analysis
!process 0 0                   # List all processes
!drvobj OwlyshieldRansomFilter # Examine driver object
!devstack                      # Show device stack
lm m Owlyshield*               # List Owlyshield modules
!irql                          # Check current IRQL
!locks                         # Display lock information
!vm                            # Virtual memory statistics
```

##### 4. Check Driver Verifier
Enable Driver Verifier for Owlyshield to catch issues early:
```cmd
verifier /standard /driver OwlyshieldRansomFilter.sys
```

**Warning**: This will make the system more unstable but helps identify bugs faster.

##### 5. Examine Communication Port
Check if the minifilter communication port is properly initialized:
```
!fltmgr.filters                # List all minifilters
!fltmgr.filter OwlyshieldRansomFilter  # Detailed filter info
```

#### Known Issues & Workarounds

##### Issue: Module Base Name Read Failures
```
Unable to read NT module Base Name string at 00000214`809ca8d8 - Win32 error 0n30
```

**Cause**: Memory corruption or paged-out driver data structures.

**Workaround**:
- Increase non-paged pool size
- Verify driver is properly signed
- Check for conflicting minifilters

##### Issue: edrsvc.exe Image Load Failure
```
Unable to load image C:\Program Files\HydraDragonAntivirus\OpenEDR\edrsvc.exe, Win32 error 0n2
```

**Cause**: User-mode service not running or path incorrect.

**Solution**:
1. Verify [`edrsvc.exe`](../HydraDragonAntivirus/OpenEDR/edrsvc.exe) exists
2. Check service status: `sc query edrsvc`
3. Review service configuration in [`edrsvc.cfg`](../HydraDragonAntivirus/OpenEDR/edrav2/iprj/edrsvc/data/edrsvc.cfg)

##### Issue: Symbol Path Problems
Ensure proper symbol path configuration:
```
.sympath C:\Users\semae\OneDrive\Belgeler\GitHub\HydraDragonAntivirus\Owlyshield\owlyshield_minifilter\OwlyshieldRansomFilter\x64\release;srv*C:\ProgramData\Dbg\sym*https://msdl.microsoft.com/download/symbols
.reload /f
```

#### Prevention Strategies

1. **Code Review Checklist**
   - Validate all buffer sizes before memory operations
   - Use `__try/__except` blocks around risky operations
   - Implement proper IRQL-aware memory allocation (`ExAllocatePoolWithTag`)
   - Add extensive logging with `DbgPrint` or ETW

2. **Testing Protocol**
   - Test on clean VM before production
   - Use Driver Verifier during development
   - Perform stress testing with high I/O workloads
   - Test with various file system types (NTFS, ReFS, FAT32)

3. **Minifilter Best Practices**
   - Always check `FLT_IS_FASTIO_OPERATION` before accessing IRP
   - Use `FltGetRequestorProcessId` safely with NULL checks
   - Implement proper cleanup in `FilterUnloadCallback`
   - Handle altitude conflicts with other minifilters

#### Emergency Recovery

If system is unbootable:

1. **Boot to Safe Mode**
   ```
   Press F8 during boot → Safe Mode
   ```

2. **Disable Owlyshield Driver**
   ```cmd
   sc config OwlyshieldRansomFilter start= disabled
   fltmc unload OwlyshieldRansomFilter
   ```

3. **Remove Driver Files**
   ```cmd
   del /f "C:\Windows\System32\drivers\OwlyshieldRansomFilter.sys"
   ```

4. **Clean Registry Entries**
   ```cmd
   reg delete "HKLM\SYSTEM\CurrentControlSet\Services\OwlyshieldRansomFilter" /f
   ```

#### Additional Resources

- [Windows Driver Kit (WDK) Documentation](https://docs.microsoft.com/en-us/windows-hardware/drivers/)
- [Minifilter Driver Development Guide](https://docs.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts)
- [Debugging Tools for Windows](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/)
- [OSR Online - Windows Driver Development Community](https://www.osronline.com/)

#### Reporting Bugs

When reporting Owlyshield crashes, include:
- Full WinDbg `!analyze -v` output
- Memory dump file (if available)
- System specifications (CPU, RAM, Windows version)
- Steps to reproduce
- List of other security software installed
- Recent file operations before crash

See also: [`Owlyshield-Minifilter.md`](Owlyshield-Minifilter.md) for architecture details.