# Testing

```sh
make -C tests test
```

| Test | What it checks |
| --- | --- |
| `test_hc_tables` | HC tables start zeroed: the output is the same under a poisoned heap (run three times, twice with `MALLOC_PERTURB_`) |
| `test_stream` | linked-block streaming and `LZ5_loadDictHC` round trips at every HC level, with exact-size buffers |
| `test_decode_fuzz` | the safe decoder on 6400 damaged streams plus every 1- and 2-byte input and the empty input: it must reject or decode within its buffers |
| `test_bound` | no level writes past `maxDstSize = LZ5_compressBound()` (2 MB of base64), each level still succeeds there, and tight buffers at every level and acceleration stay within bounds |
| `test_destsize` | `LZ5_compress_destSize` stays within `targetDstSize` and its output decodes to the prefix it reports |
| `test_frame_ctx` | reused and fresh frame contexts write the same bytes for every pair of levels, and `blockSizeID` 8-15 is rejected |

All buffers are allocated at their exact size with canary bytes after them, so an
overrun shows up even without a sanitizer.

## Command line options

`tests/test_cli.sh [path-to-lz5]` runs every option of the program and checks the exit
code, the round trip, the frame header bytes or the files left behind: all levels, `-z -d
-t -c -f -k -v -q -m -B# -b -i# -p`, the long forms, `--[no-]frame-crc`,
`--[no-]content-size`, `--[no-]sparse`, the overwrite question, `stdin`/`stdout`/`null`,
grouped options and, on Linux, the console guard. It needs only bash, so CI runs it on
Linux, macOS and Windows (Git Bash), and the release workflow runs it on every binary.
LZ5 1.5.0 fails 4 of its checks (`-t` accepting non-lz5 files, the `null` output); and
the Windows x64 build of 1.5.0 fails the stored-block round trips with current MSVC.
See NEWS for v1.5.3.

## Fuzzing

The v1.5.4 fixes came from libFuzzer harnesses run with ASan and UBSan: the block and
frame decoders on arbitrary input, and round trips through every compression API, level
and frame preference, including a frame context reused across inputs.
`tests/test_frame_ctx` keeps the context-reuse case in the regular test suite.

## With sanitizers

```sh
make -C tests clean
make -C tests test MOREFLAGS='-g -O1 -fsanitize=address,undefined -fno-sanitize-recover=undefined'
```

The library builds and runs clean under AddressSanitizer and UndefinedBehaviorSanitizer.
`make -C lib MOREFLAGS=-Werror` builds without warnings.

## Interoperability with LZ5 1.5.0

```sh
tests/test_compat_lz5_15.sh /path/to/lz5-1.5.0/programs/lz5 [corpus-dir]
```

See [Compatibility and format](Compatibility-and-format).

## Other architectures

The tests are plain C and need no special setup.

- **32-bit x86:** build with `-m32`.
- **ARM64:** v1.5.1 and v1.5.2 pass the full suite (then five tests) on AArch64 Linux, as well as the
  LZ5 1.5.0 interop test. Cross-compile with
  `aarch64-linux-gnu-gcc -static` and run under `qemu-aarch64` or on real hardware.
  This is how the decoder offset defect in [Safety and robustness](Safety-and-robustness) was found.
- **macOS:** CI runs the six tests, the LZ5 1.5.0 interop test and an ASan+UBSan
  build on Apple Silicon (`macos-latest`). macOS on Intel is not supported from v1.5.4
  on (v1.5.3 still has an Intel binary).

```sh
L=lib; for t in test_hc_tables test_stream test_decode_fuzz test_bound test_destsize; do
  aarch64-linux-gnu-gcc -O2 -static -I$L tests/$t.c $L/lz5.c $L/lz5hc.c $L/lz5frame.c $L/xxhash.c \
      -DXXH_NAMESPACE=LZ5_ -o /tmp/$t && qemu-aarch64 /tmp/$t | tail -1
done
```

## Release checks

`./make-release.sh` checks that `lib/lz5.h` and `lib/Makefile` agree on the version,
builds, runs a smoke test and the regression tests, and packages only files under
version control into `lz5-<version>.tar.gz` with a `.sha256` manifest.
