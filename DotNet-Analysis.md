# .NET & C# Analysis



The .NET analysis suite is designed to defeat common obfuscators and provide readable C# source code for security analysts.



## Deobfuscation
- **de4dot**: The industry standard for removing obfuscation from various .NET protectors.
- **NETReactorSlayer**: Specifically tuned for binaries protected by .NET Reactor.
- **UnConfuserEx**: Targeted at the popular ConfuserEx obfuscator.
- **EazFixer**: A deobfuscation tool for Eazfuscator, a commercial .NET obfuscator. Handles string encryption, resource encryption, and assembly embedding.


## Decompilation

- **ILSpyCmd**: A command-line version of the powerful ILSpy decompiler, used to reconstruct full projects.

- **dnSpy (Reference)**: The engine's logic is often compared against dnSpy's output for consistency.



## Specialized Targets

- **Obfuscar**: Handling of assemblies renamed or modified by the Obfuscar tool.

## EazFixer - Eazfuscator Deobfuscation

**EazFixer** is a specialized deobfuscation tool for Eazfuscator, a commercial .NET obfuscator. It is integrated into HydraDragonAntivirus to automatically detect and deobfuscate Eazfuscator-protected assemblies.

### Features
- **String Encryption Removal**: Decrypts obfuscated strings embedded in the assembly.
- **Resource Encryption Removal**: Decrypts encrypted resources.
- **Assembly Embedding Resolution**: Resolves and extracts embedded assemblies.

### Security Warning
⚠️ **CRITICAL SECURITY NOTICE**: EazFixer works by invoking code in the binary it operates on. Either due to fuzzy heuristics or intentional effort on the obfuscator's part, EazFixer may execute code in the binary that is malicious in nature.

**Never use EazFixer on untrusted binaries unless you are in an insulated environment.** Assume that running EazFixer is equivalent to running the binary.

### Usage
When Detect It Easy identifies a .NET assembly protected with Eazfuscator (via the "Protector: Eazfuscator" signature), HydraDragonAntivirus automatically:
1. Copies the file to the `eazfixer/` working directory
2. Invokes EazFixer with the `--file` flag
3. Waits for the cleaned output (typically suffixed with `-cleaned`)
4. Scans the deobfuscated assembly for threats

### References
- **GitHub Repository**: [https://github.com/holly-hacker/EazFixer](https://github.com/holly-hacker/EazFixer)
- **Related Tools**:
  - [EazDecode](https://github.com/holly-hacker/EazDecode) - For decrypting encrypted symbol names with a known key
  - [EazyDevirt](https://github.com/saneki/eazdevirt) - For devirtualizing older versions of Eazfuscator

