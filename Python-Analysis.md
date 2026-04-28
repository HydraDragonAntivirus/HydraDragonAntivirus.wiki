# Python Analysis Deep Dive

HydraDragon provides a sophisticated pipeline for reversing and analyzing Python-based malware and executables.

## Supported Formats
- **PyInstaller**: Custom extraction of `.exe` stubs to recover `.pyc` and metadata.
- **PyArmor**: Specialized modules for handling obfuscated scripts in versions 7, 8, and 9.
- **Nuitka**: Support for de-compiling C-transpiled Python binaries (with help of me and https://github.com/DimaReverse/nuitka-static-unpacker).
- **cx_Freeze**: Extraction of embedded library archives.

## Toolchain
- **Pylingual**: High-fidelity restoration of Python source code from compiled bytecode.
- **Decompyle++ (pycdas)**: Fast C++ based decompiler for various Python versions.
- **OneShot**: Experimental module for rapid Python script evaluation.

## Output Structure
Analysis results are saved to `python_source_code/` or `python_deobfuscated/` depending on the complexity of the task.
