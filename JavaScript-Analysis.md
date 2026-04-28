# JavaScript & Electron Analysis

As modern malware increasingly uses web technologies, HydraDragon includes dedicated tools for analyzing JS-based threats.

## Deobfuscation
- **Webcrack**: Advanced tool for cleaning up obfuscated, minified, or bundled JavaScript code.
- **De-bundling**: Capability to extract original source files from large Webpack or Rollup bundles.

## Electron & Node.js
- **ASAR Extraction**: Unpacks `.asar` archives used by Electron apps to reveal the underlying application logic.
- **Nexe/Pkg**: Specialized unpackers for Node.js executables that embed a runtime and script.

## Bytecode Analysis
- **V8 / JSC**: Experimental support for analyzing or decompiling JavaScript bytecode objects found in memory dumps.
