# fathom-remill: remill for Windows

[![License](https://img.shields.io/badge/license-GPL--3.0%20%2F%20Apache--2.0-blue)](#licenses)

*English · [Français](README.fr.md)*

[remill](https://github.com/lifting-bits/remill) (Trail of Bits) translates machine code into LLVM bitcode: each instruction becomes calls to its semantics, written in C++ and compiled to LLVM IR, over a `State` structure that holds the registers. remill targets Linux and macOS; this is a **Windows build** of it: `remill-lift-17.exe`, with the x86 and x64 semantics next to it, that needs only Windows and the Visual C++ runtime.

This repository is the `remill` folder of [Fathom](https://github.com/EGKrb/Fathom) (a debugger based on x64dbg), on its own. It is developed in Fathom, where the `remill.lift` command of ExtraCmds lifts a function of the debuggee; `remill-lift-17.exe` works without Fathom too.

## Download

The [latest release](https://github.com/EGKrb/fathom-remill/releases/latest) has `remill-windows-x64.zip` (`remill-lift-17.exe` and `semantics\*.bc`: `amd64`, `amd64_avx`, `amd64_avx512`, `x86`, `x86_avx`, `x86_avx512`) and `SHA256SUMS`.

## Use

```
remill-lift-17.exe --arch amd64_avx --os windows --address 0x140001000 --bytes 4889c84801d0c3 --ir_out out.ll
remill-lift-17.exe --arch x86_avx   --os windows --address 0x401000    --bytes 8b44240403442408c3 --ir_out out.ll
```

The semantics are found in `semantics\` next to the executable, wherever it is installed. The LLVM IR is ready for LLVM's tools (`opt -O2`, a symbolic executor on LLVM IR, KLEE...).

In Fathom:

```
remill.lift                          // the function at the selection (else cip): x64dbg's analysis gives its end
remill.lift mymodule.decrypt, 0x80   // 0x80 bytes from there
```

The code is read from the process memory (unpacked, decrypted or patched code as it is now), lifted with the semantics of the debuggee's architecture (`amd64_avx` in x64dbg, `x86_avx` in x32dbg), and the IR is written to the log and to `%TEMP%\Fathom\remill\<address>.ll`. `$result` = its number of lines.

## Building

`build.ps1` (Visual Studio 2022, CMake, Ninja, git, Python) does what remill's own instructions do, for Windows:

1. its dependency superbuild (`third_party/remill/dependencies`): LLVM 17.0.6 with clang, XED, glog, gflags, googletest and sleigh, compiled with MSVC into `C:\Users\<you>\remill-deps` (a short path: LLVM's object paths exceed 260 characters otherwise; `-Deps` gives another). Several hours the first time;
2. remill itself with the clang-cl of that LLVM (remill uses `__int128` and GCC attributes that MSVC lacks), against the sleigh of the superbuild (`-DREMILL_FETCH_SLEIGH=OFF`), with `_ALLOW_COMPILER_AND_STL_VERSION_MISMATCH` (Visual Studio's C++ library asks for a newer clang);
3. `dist`: `remill-lift-17.exe` and the x86 / x64 semantics next to it (`semantics\*.bc`). LLVM is built without zlib and zstd, so the executable needs only Windows and the Visual C++ runtime.

```
powershell -ExecutionPolicy Bypass -File build.ps1 [-Deps C:\remill-deps]
```

There is no CI: the LLVM superbuild takes hours, beyond what a hosted runner gives.

The paths of the build are compiled into the executables (LLVM's and remill's sources in their messages, remill's build tree as a search path for the semantics). To keep the builder's user name out of them, run the script from a substituted drive: `subst L: %USERPROFILE%`, then `powershell -File L:\<path to remill>\build.ps1 -Deps L:\remill-deps` (Fathom's releases are built so).

## Changes to remill

See [`third_party/FATHOM.md`](third_party/FATHOM.md): the semantics are also looked for next to the executable (`semantics\`), so that remill works wherever it is installed; LLVM is built with clang only (not lld and clang-tools-extra, which remill does not use), without zlib and zstd.

## Test

In Fathom, [`extracmds/tests/test_tools.py`](https://github.com/EGKrb/Fathom/blob/main/extracmds/tests/test_tools.py) (headless, x64 and x32) runs `remill.lift` on a function of its test program, read from memory, and checks the IR.

## Licenses

GPL-3.0 ([`LICENSE`](LICENSE)) for Fathom's scripts. remill: Apache-2.0 ([`third_party/remill/LICENSE`](third_party/remill/LICENSE)). Linked into the executable: LLVM (Apache-2.0 with LLVM exceptions), XED (Apache-2.0), glog and gflags (BSD-3-Clause), sleigh / Ghidra (Apache-2.0).
