# MBRFilter: Master Boot Record Protection

MBRFilter is a critical security driver designed to protect the system's boot process from destructive malware.

## Functionality
- **Write Blocking**: Intercepts all write requests directed at Sector 0 (the MBR) of PhysicalDrive0.
- **Driver Type**: Implemented as an UpperFilter for the Disk Class in the Windows registry.

## Security Impact
- **Ransomware Protection**: Prevents "Locker" style ransomware (like Petya or NotPetya) from replacing the MBR with a malicious bootloader.
- **Persistence Prevention**: Blocks bootkits from establishing persistence at the lowest possible level of the OS.

## Technical Details
- **Location**: `HKLM\System\CurrentControlSet\Control\Class\{4d36e967-e325-11ce-bfc1-08002be10318}`
- **Test Mode**: Requires Test Signing to be enabled if using a non-production certificate.
