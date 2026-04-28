# .NET & C# Analysis

The .NET analysis suite is designed to defeat common obfuscators and provide readable C# source code for security analysts.

## Deobfuscation
- **de4dot**: The industry standard for removing obfuscation from various .NET protectors.
- **NETReactorSlayer**: Specifically tuned for binaries protected by .NET Reactor.
- **UnConfuserEx**: Targeted at the popular ConfuserEx obfuscator.

## Decompilation
- **ILSpyCmd**: A command-line version of the powerful ILSpy decompiler, used to reconstruct full projects.
- **dnSpy (Reference)**: The engine's logic is often compared against dnSpy's output for consistency.

## Specialized Targets
- **Obfuscar**: Handling of assemblies renamed or modified by the Obfuscar tool.
