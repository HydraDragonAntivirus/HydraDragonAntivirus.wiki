# Contributing to HydraDragonAntivirus

Thank you for your interest in contributing. This guide covers everything you need to get started.

## Ways to Contribute

| Contribution Type | Description |
|---|---|
| **Bug Reports** | Report build failures, false positives, or runtime errors |
| **Malware Samples** | Submit undetected samples to improve detection rates |
| **Code** | Fix bugs, add features, improve performance |
| **Documentation** | Improve wiki pages, add examples, fix typos |
| **Rules** | Write new YARA or behavioral YAML rules |
| **Testing** | Test on different malware families and report results |

## Getting Started

### 1. Prerequisites

- Windows 11 (25H2+) x86-64
- **Enable Long Paths** (critical for building):
  ```powershell
  reg add "HKLM\SYSTEM\CurrentControlSet\Control\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f
  git config --system core.longpaths true
  ```
- See [[Developer-Guide]] for full toolchain requirements.

### 2. Fork & Clone

```bash
git clone https://github.com/YOUR_USERNAME/HydraDragonAntivirus.git
cd HydraDragonAntivirus
git remote add upstream https://github.com/HydraDragonAntivirus/HydraDragonAntivirus.git
```

### 3. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

## Code Standards

### Rust Code

- **Zero-warning policy**: `cargo clippy -- -D warnings` must pass.
- Use `rustfmt` for formatting.
- All drivers use the **HydraDragonAntivirus** certificate — never OpenEDR or other certificates.
- Feature flags must be correctly gated with `#[cfg(...)]`.
- Windows-only code must use `#[cfg(target_os = "windows")]`.

### Python Code

- Follow PEP 8 style guidelines.
- Use type hints where practical.
- All pipe operations must include peer validation.
- Use `asyncio` for I/O-bound operations.

### YAML Rules

- Every behavioral rule must include `should_trust_cloud: false`.
- Rules must have a descriptive `name` following the `HEUR:` naming convention.
- Include `author`, `date`, and `description` fields.
- Set appropriate `severity` (0-100) and `level`.

## Submitting Changes

### Pull Request Process

1. Ensure your code compiles and passes clippy with zero warnings.
2. Test your changes in a Windows 11 VM.
3. Write a clear PR description explaining what changed and why.
4. Reference any related issues.

### Commit Message Format

```
[Component] Brief description

- Detail 1
- Detail 2

Fixes #123
```

**Component prefixes:**
- `[Owlyshield]` — Behavioral engine changes
- `[Firewall]` — Network filter changes
- `[Sanctum]` — Kernel EDR changes
- `[AV]` — Python engine changes
- `[CI]` — Pipeline changes
- `[Docs]` — Documentation changes
- `[Rules]` — YAML/YARA rule changes

## Reporting Issues

### Bug Reports

Include:
1. Windows version and build number.
2. Which component failed (Owlyshield, Firewall, Sanctum, etc.).
3. Full error output or log snippets.
4. Steps to reproduce.

### Undetected Malware

Submit undetected samples via:
- GitHub Issues (hash + description only — **never upload malware to GitHub**).
- SourceForge project page.

Include:
1. SHA256 hash of the sample.
2. VirusTotal link (if available).
3. Brief description of the malware family/behavior.
4. Which engines missed it (ClamAV, YARA-X, Behavioral, ML).

### False Positives

Include:
1. Full detection name (e.g., `HEUR:Win64.Ransomware.BehavesLike.FileEncryptor`).
2. SHA256 hash of the false positive file.
3. Description of the legitimate software.
4. Which engine triggered the detection.

## Project Structure Overview

```
HydraDragonAntivirus/
├── hydradragon/                # Main AV installation files
│   ├── antivirus_scripts/      # Python AV engine
│   ├── Owlyshield/rules/       # Behavioral YAML rules
│   └── HydraDragonFirewall/    # Firewall config & rules
├── Owlyshield/                 # Rust EDR engine source
├── Sanctum/                    # Rust kernel EDR source
├── HydraDragonFirewall/        # Rust firewall source
├── OpenEDR/                    # C++ EDR (Comodo fork)
├── MBRFilter/                  # C disk filter driver
├── SimplePYASProtection/       # C self-protection driver
├── TinyAntivirus/              # Polymorphic virus scanner
└── .github/workflows/          # CI/CD pipelines
```

## Contact

- **GitHub Issues**: Primary channel for bugs and feature requests.
- **SourceForge**: [hydradragonantivirus](https://sourceforge.net/projects/hydradragonantivirus/) — alternative download and discussion.

> **Note:** The maintainer's GitHub account has been limited, so response times on GitHub may vary. SourceForge is monitored more actively.
