# Platforms

| System | Built | Tested |
| --- | --- | --- |
| Linux x86_64 | release, static (`LDFLAGS=-static`) | CI: gcc default, gcc and clang `-Werror`, clang `-Wconversion`, UBSan, ASan+UBSan, valgrind, poisoned heap (`MALLOC_PERTURB_`); `test_cli.sh` on the release binary |
| Linux i386 | release, static (`gcc -m32`) | CLI suite on the 32-bit release binary; local 32-bit regression run (`programs/lz5_32`, `test_cli.sh`) |
| Linux arm64 | release, static, native ARM runner | CLI suite on the release binary; the regression suite and interop also ran on an ARM64 VM |
| macOS Apple Silicon (11+) | CI (`clang`, `-mmacosx-version-min=11.0`) and release | CI: build, regression suite (without the 6 GB cases), `test_cli.sh`, LZ5 1.5.0 interop, ASan+UBSan |
| Windows x64 | CI with MSVC and release (zip) | CI: build, round trip and the command-line suite on the x64 binary; the v1.5.3 binaries also ran on a real Windows 7 SP1 (v1.5.5 not re-run there yet) |
| Windows x86 (Win32) | CI with MSVC and release (zip) | CI: build only; the release workflow runs the command-line suite on the x86 binary |

## What CI checks

- **Linux jobs**: the library and tools with the default and strict warning sets, the
  regression suite under the sanitizers, valgrind, and a run with a non-zeroed heap
  (`MALLOC_PERTURB_`) so uninitialised tables would show.
- **macOS job**: the same suites on Apple Silicon, plus interoperability with a real
  LZ5 1.5.0 build.
- **Windows job**: MSVC builds x64 and Win32; the round trip and `test_cli.sh` (under Git
  Bash) run on the x64 binary.
- **Release workflow**: builds each binary, runs `test_cli.sh` on it and attaches it with
  `SHA256SUMS`.

## Extras not offered

- **macOS Intel (x86_64)** was dropped on 2026-10-30: CI and releases are Apple Silicon
  only.
- **Windows XP** is not supported and no XP build or test is offered. The Windows binaries
  are built with the current MSVC toolset and target Windows 7 SP1 or newer.
- **32-bit ARM** has no release build.

The 32-bit x86 build is a first-class target: the release workflow compiles it and the
same command-line suite runs against it.
