# Changelog

This repository is the `remill` folder of [Fathom](https://github.com/EGKrb/Fathom), a submodule there. Its history
before this repository is in [Fathom's changelog](https://github.com/EGKrb/Fathom/blob/main/CHANGELOG.md).

## [Unreleased]

- Fathom includes this repository as its `remill` submodule: remill is developed here, no longer copied from
  Fathom.
- `LICENSE` is the GPL-3.0 text as published by the FSF (it was x64dbg's copy, with its plugin section), so GitHub
  recognizes it.

## [1.0.1] - 2026-12-03

The `remill` folder of Fathom 1.12.0.

- `remill-windows-x64.zip` built again from a substituted drive: the executable no longer holds the builder's user
  profile path (LLVM's and remill's source paths, remill's build tree); the README says how.
- `build.ps1` prefers Visual Studio 2022 (the superbuild and what links it must share its C++ library; `vswhere -latest`
  could pick a newer Visual Studio).

## [1.0.0] - 2026-11-27

First release as a repository of its own: the `remill` folder of Fathom 1.11.0 (commit `21b031bb`).

- remill (`master` of 2026-11-26) built for Windows: `remill-lift-17.exe` with `semantics\*.bc` next to it (amd64, amd64_avx, amd64_avx512, x86, x86_avx, x86_avx512), LLVM 17.0.6 without zlib / zstd.
