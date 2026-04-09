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
