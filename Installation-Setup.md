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

- **RAM**: Minimum 8 GB (3 GB for ClamAV, 5 GB for other engines).

- **Storage**: Sufficient disk space is needed as the antivirus logs extensive data and handles large signature databases.

- **Long Paths**: Must be enabled — see [[Quick-Start-Guide]] for instructions.

- **Development Tools**: 

    - Python 3.x

    - Rust & Cargo (for compiling the firewall and EDR components)

    - Visual Studio Build Tools

    - Windows Driver Kit (WDK) for driver components

    - JDK 25+ for Ghidra

> **Tip:** The release installer is built with Inno Setup. You can extract compiled binaries without running the installer using `innounp` or `innoextract`.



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

    - Start the **HydraDragon Unified Service** (`HydraDragonService`). This service will automatically orchestrate the sequential launch of the ELAM installer, PPL Runner, UM Engine, and the GUI.

    - The service also provides **Active Supervision**, monitoring the C++ and Python engines and automatically restarting them if they crash.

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
*   **Main Service Orchestrator**: Check the **Windows Event Viewer** (Source: `HydraDragonService`).

## Uninstallation

For complete removal instructions, including driver cleanup and Safe Mode procedures, please see the **[[Uninstallation]]** guide.
