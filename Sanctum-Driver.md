# Sanctum Driver: Kernel Syscall Monitoring

The Sanctum Driver is the "heart" of the antivirus's kernel monitoring capability on modern Windows systems.

## Key Feature: Alt Syscalls
Traditional EDRs use user-mode hooks (inline patching of `ntdll.dll`). Sanctum implements **Alt Syscalls**, which allow:
- **Direct Interception**: Catching system calls as they enter the kernel.
- **Evasion Resistance**: Malware that uses "direct syscalls" to bypass user-mode hooks is still caught by Sanctum.

## Threat Intelligence (ETW-TI)
- Subscribes to the Microsoft-Windows-Threat-Intelligence provider.
- Receives events for process creation, thread injection, and memory allocation from a trusted kernel source.

## Deployment Path
- Installed Sanctum user-mode components are kept under `C:\Program Files\HydraDragonAntivirus\hydradragon\Sanctum`.
- Supporting binaries such as `sanctum.dll` and the kernel drivers remain deployed in Windows system locations when required.

## Driver Security
- Designed to be resistant to PatchGuard and HyperGuard.
- Operates under VBS (Virtualization-Based Security) constraints.
