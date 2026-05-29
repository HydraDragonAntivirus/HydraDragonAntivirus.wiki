# Installation & Setup



HydraDragonAntivirus is a complex, multi-component security framework intended strictly for **expert malware analysts** and **security researchers**. It requires professional knowledge to set up and analyze safely.

> [!CAUTION]
> ### 🛑 USER LIABILITY & SAFEGUARD LIMITATIONS
> HydraDragon is designed to protect against **malicious automated threats**, not human error or intentional system modifications.
>
> *   **Manual Deletion**: The antivirus **WILL NOT** stop you from running commands like `rd C: /s /q` or manually deleting your own files. It recognizes that if you (the Administrator) are explicitly deleting something, it is a **real user mistake** rather than a malware intrusion. The system is designed to permit intentional administrative decisions without interference.
> *   **Driver/System Misconfiguration**: The software does not protect against manual installation of incompatible drivers or incorrect system settings. A "Inaccessible Boot Device" or other system failures caused by manual registry edits or driver experiments are **NOT** considered malware behavior and are not blocked.
> *   **Experimental Nature**: You are responsible for any data loss or system instability caused by using this experimental software. **Always test in a Virtual Machine (VM) first.**




## Prerequisites

- **Operating System**: Windows 11 (25H2 and later recommended). Windows 10 is no longer officially supported.

- **RAM**: 4 GB minimum (8 GB recommended but generally uses less than 3 GB)

- **Storage**: Sufficient disk space is needed as the antivirus logs extensive data and handles large signature databases.

- **Long Paths**: Must be enabled — see [[Quick-Start-Guide]] for instructions.

- **Development Tools**: 

    - Python 3.x

    - Rust & Cargo (for compiling the firewall and EDR components)

    - Visual Studio Build Tools

    - Windows Driver Kit (WDK) for driver components

    - JDK 25+ for Ghidra

> **Tip:** The release installer is built with Inno Setup. You can extract compiled binaries without running the installer using `innounp` or `innoextract`.

## Installer Options

The release installer behavior is controlled by `installer.iss` in the main repository.

During setup, the wizard includes an optional **Verbose logging mode** checkbox. It is **off by default**.

When selected, the installer enables deeper diagnostics by setting:

- Owlyshield registry value `HKLM\Software\Owlyshield\VERBOSE_LOGGING=1`.
- Firewall setting `save_all_logs=true` in the installed firewall settings JSON.

Leave this option unchecked for normal installs. Enable it only for debugging, malware lab investigations, or support captures because it can greatly increase log volume and disk usage.

The launcher can later toggle Owlyshield verbose logging from the controller UI without reinstalling.



## Installation Steps

1. **Clone the Repository**: 

    ```bash

    git clone https://github.com/HydraDragonAntivirus/HydraDragonAntivirus.git

    cd HydraDragonAntivirus

    ```

2. **Setup Driver Components**: 

    - Build the `Sanctum` driver using `cargo make`.

    - The installed Sanctum user-mode files now live under `C:\Program Files\HydraDragonAntivirus\hydradragon\Sanctum`.

    - Legacy `%AppData%\Sanctum` and `Desktop\sanctum` content is migrated back into that Program Files directory during setup.

    - Install `MBRFilter` by right-clicking the `.inf` file and selecting 'install'. **Note:** The driver is now configured as a `BOOT_START` filter (ServiceType 0) to protect the Master Boot Record during the earliest stages of the Windows boot process.

    - Disable Secure Boot if driver installation fails, as test-signed drivers require `testsigning on` in BCD.

3. **Configure Firewall**: 

    - Ensure `WinDivert` driver is present.

    - Set `late_blocking_mode` to `true` in `settings.json`.

4. **Initialize ClamAV**: 

    - Ensure the ClamAV database is correctly installed and updated.

5. **Run the Antivirus**: 

    - Start the **HydraDragonController** (`hydradragoncontroller`). This controller will automatically orchestrate the sequential launch of the ELAM installer, PPL Runner, UM Engine, and the GUI.

    - Wait for the interface to load fully (this may take several minutes as signature databases initialize).



## Usage Recommendations

- **Virtual Machines**: It is strongly recommended to use a clean Windows 11 VM with snapshots.

- **VM Configuration**: Avoid suspicious VM names (e.g., "John Doe") as some malware may use anti-VM techniques.

- **Windows Firewall**: It is recommended to close the Windows Firewall on the VM to prevent interference with testing.

- **Ransomware Protection**: Create dummy files on your system to help detect ransomware activities.



## Quarantine Directory

The default quarantine directory is located at:

`C:\ProgramData\HydraDragonAntivirus\Quarantine`

## Troubleshooting & Logs

If the antivirus interface doesn't load or a protection component fails to start, check the following logs:

*   **Core AV/EDR Engines**: Check the logs at `%ProgramFiles%\HydraDragonAntivirus\hydradragon\antivirus_scripts\log\`.
*   **Sanctum Usermode Engine**: Check `%ProgramFiles%\HydraDragonAntivirus\hydradragon\Sanctum\logs\sanctum.log`.
*   **Sanctum PPL Runner**: This component does not log to a file. Look in the **Windows Event Viewer** under `Windows Logs -> Application` (Source: `SanctumPPLRunner`).
Check the **Windows Event Viewer** for other logs.

## Uninstallation

For complete removal instructions, including driver cleanup and Safe Mode procedures, please see the **[[Uninstallation]]** guide.
