# Pochodzenie historycznych ścieżek kompilacji

Przy przygotowaniu publikacji sprawdzono 22 unikalne pliki (44 kopie w paczce) zawierające historyczne ścieżki kompilacji i testów Windows. Każdy ma identyczny Git blob SHA jak publiczny plik projektu FreeArc-ex. Są to zastane przykłady i domyślne ustawienia upstream, nie odczyty ścieżek z komputera użytkownika. Dwa duplikaty historycznego raportu benchmarków mimo to pominięto w publikacji.

| Git blob SHA | Publiczny oryginał |
| --- | --- |
| `12e6a1e235c217187356496effbd36919ab25d9a` | [docs/upstream/Documentation/tests](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/upstream/Documentation/tests) |
| `0c97507e3ff6a6323e7396683bf8ec5e8341789d` | [src/codecs/Tornado/compile.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/Tornado/compile.cmd) |
| `099aceb76c6fd6eeba42248a0855759ce9e3ea34` | [src/codecs/Delta/compile-profiling.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/Delta/compile-profiling.cmd) |
| `1e422a3b3999e96662bce07e860639b9b1f63a3f` | [legacy/haskell/compile.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/legacy/haskell/compile.cmd) |
| `1225a24220ae0fb343f2bb8f52f57496fe2d7a39` | [src/codecs/_CLS/compile-gcc.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/_CLS/compile-gcc.cmd) |
| `03aa5e2577570c866b29969b3c9638803a8e47ea` | [src/codecs/Dict/compile.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/Dict/compile.cmd) |
| `3b62f69241a9c936b2bbe321991a956a01f740b1` | [src/codecs/Delta/compile-all.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/Delta/compile-all.cmd) |
| `596a5b9799aae49e09ca80ac0875433634a4e4c1` | [src/codecs/_Encryption/hashes/blake2/makefile](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/_Encryption/hashes/blake2/makefile) |
| `30cb48b7565006cbfd7485269e7735190709b738` | [legacy/haskell/win32-common.mak](https://github.com/YadeWira/FreeArc-ex/blob/main/legacy/haskell/win32-common.mak) |
| `5ec05ad035887e835ea1092a897b849562a6617a` | [src/codecs/Delta/Delta.cpp](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/Delta/Delta.cpp) |
| `7b771001011e901561387eb406317fe6be92c032` | [src/codecs/_Examples/compile-4x4-C.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/_Examples/compile-4x4-C.cmd) |
| `a933daf4088d8e494a1178f439db867afe8c62b2` | [docs/upstream/readme-0.67.txt](https://github.com/YadeWira/FreeArc-ex/blob/main/docs/upstream/readme-0.67.txt) |
| `d25c400e3016c1281305176f4b96ab1a2f3a480d` | [src/codecs/Tornado/compile-O0.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/Tornado/compile-O0.cmd) |
| `dd5c4dbf1944e1317511ebddd0190d672a7db360` | [src/unarc/Unarc/UnarcDllExample/compile-gcc.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/unarc/Unarc/UnarcDllExample/compile-gcc.cmd) |
| `b242b5c94d8f05f72b87c96a84e1f177b19a592e` | [src/codecs/_TABI/Examples/runall.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/_TABI/Examples/runall.cmd) |
| `c11310e92ea9b9e24511d8350cc46cb99e22b727` | [src/shellext/ArcShellExt/compile-gcc-buggy.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/shellext/ArcShellExt/compile-gcc-buggy.cmd) |
| `89966709f67464ab7f81458c8b5356d820a01de9` | [src/codecs/SREP/test4.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/SREP/test4.cmd) |
| `dfcb71efacd7884afbfd6730d34d8c560118a5b2` | [src/codecs/LZMA2/compile-FreeArc-LZMA.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/LZMA2/compile-FreeArc-LZMA.cmd) |
| `e0d334cdbf7c54cb18443557a0780ce176a9b3d4` | [src/unarc/Unarc/gui/compile-gcc.bat](https://github.com/YadeWira/FreeArc-ex/blob/main/src/unarc/Unarc/gui/compile-gcc.bat) |
| `f22e1a204d485679949aa8fd4f6d9646344ea266` | [src/codecs/SREP/compile.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/SREP/compile.cmd) |
| `f0209d9a30fc923afc23289e1355a554af12eb8e` | [src/shellext/ArcShellExt/all2arc/compile.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/shellext/ArcShellExt/all2arc/compile.cmd) |
| `ffae237233f5346a41a76cff58bff82898422103` | [src/codecs/Tornado/compile-gcc3.cmd](https://github.com/YadeWira/FreeArc-ex/blob/main/src/codecs/Tornado/compile-gcc3.cmd) |
