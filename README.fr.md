# fathom-remill : remill pour Windows

[![Licence](https://img.shields.io/badge/licence-GPL--3.0%20%2F%20Apache--2.0-blue)](#licences)

*[English](README.md) · Français*

[remill](https://github.com/lifting-bits/remill) (Trail of Bits) traduit du code machine en bitcode LLVM : chaque instruction devient des appels à sa sémantique, écrite en C++ et compilée en IR LLVM, sur une structure `State` qui contient les registres. remill vise Linux et macOS ; ceci en est une **version Windows** : `remill-lift-17.exe`, avec les sémantiques x86 et x64 à côté, qui n'a besoin que de Windows et du runtime Visual C++.

Ce dépôt est le dossier `remill` de [Fathom](https://github.com/EGKrb/Fathom) (un débogueur basé sur x64dbg), seul. Il est développé dans Fathom, où la commande `remill.lift` d'ExtraCmds traduit une fonction du programme débogué ; `remill-lift-17.exe` fonctionne aussi sans Fathom.

## Téléchargement

La [dernière release](https://github.com/EGKrb/fathom-remill/releases/latest) contient `remill-windows-x64.zip` (`remill-lift-17.exe` et `semantics\*.bc` : `amd64`, `amd64_avx`, `amd64_avx512`, `x86`, `x86_avx`, `x86_avx512`) et `SHA256SUMS`.

## Utilisation

```
remill-lift-17.exe --arch amd64_avx --os windows --address 0x140001000 --bytes 4889c84801d0c3 --ir_out out.ll
remill-lift-17.exe --arch x86_avx   --os windows --address 0x401000    --bytes 8b44240403442408c3 --ir_out out.ll
```

Les sémantiques sont cherchées dans `semantics\` à côté de l'exécutable, où qu'il soit installé. L'IR LLVM est prête pour les outils de LLVM (`opt -O2`, un exécuteur symbolique sur l'IR LLVM, KLEE...).

Dans Fathom :

```
remill.lift                          // la fonction de la sélection (sinon cip) : l'analyse de x64dbg donne sa fin
remill.lift mymodule.decrypt, 0x80   // 0x80 octets à partir de là
```

Le code est lu dans la mémoire du processus (code décompressé, déchiffré ou patché tel qu'il est), traduit avec les sémantiques de l'architecture du programme débogué (`amd64_avx` dans x64dbg, `x86_avx` dans x32dbg), et l'IR est écrite dans le journal et dans `%TEMP%\Fathom\remill\<adresse>.ll`. `$result` = son nombre de lignes.

## Compilation

`build.ps1` (Visual Studio 2022, CMake, Ninja, git, Python) fait ce que disent les instructions de remill, pour Windows :

1. la superbuild de ses dépendances (`third_party/remill/dependencies`) : LLVM 17.0.6 avec clang, XED, glog, gflags, googletest et sleigh, compilés avec MSVC dans `C:\Users\<vous>\remill-deps` (un chemin court : sinon les chemins des objets de LLVM dépassent 260 caractères ; `-Deps` en donne un autre). Plusieurs heures la première fois ;
2. remill lui-même avec le clang-cl de ce LLVM (remill utilise `__int128` et des attributs GCC que MSVC n'a pas), avec le sleigh de la superbuild (`-DREMILL_FETCH_SLEIGH=OFF`) et `_ALLOW_COMPILER_AND_STL_VERSION_MISMATCH` (la bibliothèque C++ de Visual Studio demande un clang plus récent) ;
3. `dist` : `remill-lift-17.exe` et les sémantiques x86 / x64 à côté (`semantics\*.bc`). LLVM est compilé sans zlib ni zstd, l'exécutable n'a donc besoin que de Windows et du runtime Visual C++.

```
powershell -ExecutionPolicy Bypass -File build.ps1 [-Deps C:\remill-deps]
```

Pas de CI : la superbuild de LLVM prend des heures, plus que ce qu'accorde un runner hébergé.

Les chemins du build sont compilés dans les exécutables (les sources de LLVM et de remill dans leurs messages, l'arbre de build de remill comme chemin de recherche des sémantiques). Pour que le nom de l'utilisateur qui compile n'y figure pas, lancez le script depuis un lecteur substitué : `subst L: %USERPROFILE%`, puis `powershell -File L:\<chemin de remill>\build.ps1 -Deps L:\remill-deps` (les releases de Fathom sont compilées ainsi).

## Modifications de remill

Voir [`third_party/FATHOM.md`](third_party/FATHOM.md) : les sémantiques sont aussi cherchées à côté de l'exécutable (`semantics\`), pour que remill fonctionne où qu'il soit installé ; LLVM est compilé avec clang seulement (pas lld ni clang-tools-extra, que remill n'utilise pas), sans zlib ni zstd.

## Tests

Dans Fathom, [`extracmds/tests/test_tools.py`](https://github.com/EGKrb/Fathom/blob/main/extracmds/tests/test_tools.py) (headless, x64 et x32) lance `remill.lift` sur une fonction de son programme de test, lue en mémoire, et vérifie l'IR.

## Licences

GPL-3.0 ([`LICENSE`](LICENSE)) pour les scripts de Fathom. remill : Apache-2.0 ([`third_party/remill/LICENSE`](third_party/remill/LICENSE)). Liés dans l'exécutable : LLVM (Apache-2.0 avec exceptions LLVM), XED (Apache-2.0), glog et gflags (BSD-3-Clause), sleigh / Ghidra (Apache-2.0).
