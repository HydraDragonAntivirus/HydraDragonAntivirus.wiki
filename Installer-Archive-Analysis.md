# Installer & Archive Unpacking

Malware often hides within installers or nested archives. HydraDragon automates the "peeling" of these layers.

## Common Installers
- **Inno Setup**: Unpacks the `install_script.iss` and embedded files using specialized extraction logic.
- **InstallShield (ISx)**: Targeted extraction for the complex InstallShield format.
- **Advanced Installer**: Recovers files from MSI-based Advanced Installer packages.
- **NSIS**: Support for Nullsoft Scriptable Install System archives.

## Archive Support
- **7-Zip / ZIP / TAR**: Standard archive extraction to reveal hidden payloads.
- **Nested Analysis**: Recursively scans extracted contents to ensure no malware is hidden deep within a file structure.
