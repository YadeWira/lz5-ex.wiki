# Source layout

| Path | What it does |
| --- | --- |
| `lib/lz5.c` | block API: level 0 compression and the fast decoder |
| `lib/lz5hc.c` | high-compression levels 1-15 (HC parsers) |
| `lib/lz5frame.c` | frame format: headers, blocks, checksums, contexts |
| `lib/xxhash.c` | XXH32, used by the frame checksum |
| `lib/lz5.h`, `lz5hc.h`, `lz5frame.h` | public headers, same names and API as LZ5 1.5.0 |
| `lib/Makefile` | builds `liblz5.a`, `liblz5.so` and `liblz5.pc` |
| `programs/lz5cli.c` | argument parsing and the `lz5` entry point |
| `programs/lz5io.c` | file and pipe I/O, atomic writes, output naming, overwrite policy |
| `programs/bench.c` | `-b` benchmark mode |
| `programs/datagen.c`, `datagencli.c` | test data generator |
| `programs/frametest.c`, `fullbench.c` | frame stress test and the in-memory benchmark |
| `programs/Makefile`, `lz5.1` | build rules and the man page |
| `tests/` | regression suites, the decoder fuzzer and the CLI, compat and ratio-guard scripts |
| `doc/CLI.md` | command-line reference: options, exit codes, safety |
| `lz5_Block_format.md`, `lz5_Frame_format.md` | the format specifications (kept at the root) |
| `NEWS` | per-release notes, newest first |
| `packaging/` | packaging files (RPM/DEB metadata) |
| `projects/` | Visual Studio 2010 projects |
| `.github/workflows/` | CI (`ci.yml`) and release builds (`release.yml`) |
| `make-release.sh` | builds `lz5-<version>.tar.gz` and its `.sha256` after checking the version and tests |
