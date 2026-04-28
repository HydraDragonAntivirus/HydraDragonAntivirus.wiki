# Go Analysis: Ungarbler

Go-based malware is notoriously difficult to analyze due to its unique symbol and string handling.

## Ungarbler
A specialized tool integrated into HydraDragon to handle Go binaries that have been "garbled" (obfuscated).
- **Symbol Restoration**: Attempts to recover original function names and package structures.
- **String Deobfuscation**: Decrypts and restores obfuscated strings in the Go binary.

## Recognition
The engine automatically detects Go binaries and applies the Ungarbler pipeline if obfuscation is suspected.
