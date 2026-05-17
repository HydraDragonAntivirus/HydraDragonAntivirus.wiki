# Known Limitations

HydraDragon is an experimental research antivirus. These limitations are currently expected behavior:

- Files larger than **2 GB** are skipped by the scanner and are not scanned. Do not treat a skipped file as clean.
- TLS inspection may install a local **HydraDragon Firewall CA** certificate when certificate installation consent is enabled. This is required for HTTPS DPI and should be removed by the uninstaller; verify manually if uninstall is interrupted.

