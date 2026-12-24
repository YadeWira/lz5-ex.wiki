# Releases

Newest first. Every version reads every stream earlier versions wrote, and every stream
it writes is read by LZ5 1.5.0. The format did not change in any release of this line.

| Version | Date | What changed | Format |
| --- | --- | --- | --- |
| [1.5.8](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.8) | 2026-12-23 | Crash fix: on 32-bit builds the level 0 compressor could crash when the input lay below the 4 MB address (32-bit Windows). Inherited from LZ5 1.5.0; **upgrade any 32-bit build** | unchanged |
| [1.5.7](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.7) | 2026-12-23 | Correctness and safety release: `t` never writes, decode limits on every frame, skippable frames in a loop, temporaries that Ctrl+C/Ctrl+Break remove, outputs never replaced without `-f`, symlink destinations, c-ex progress and `lz5: ` prefix; the block decoders reject offset 0 and out-of-range matches, `LZ5F_compressEnd()` and `LZ5F_decompress()` fixes | unchanged |
| [1.5.6](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.6) | 2026-12-03 | Command-line release: common c-ex commands (`a`, `x`, `t`, `list`, `info`, `bench`, `selftest`), `-o`/`--output-dir`/limits/`--json`/presentation, atomic writes with refusal to overwrite the input, verification before publishing; directory input refused; MinGW stdout binary mode | unchanged |
| [1.5.5](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.5) | 2026-11-10 | Levels 0-3 compress 2-6% faster on 64-bit builds (same output bytes); JCC-erratum mitigation on x86; two memory-safety bugs in the new order found by the release build and ASan | unchanged |
| [1.5.4](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.4) | 2026-10-30 | Reused frame contexts no longer keep the first frame's HC level or stale tables; `blockSizeID` validation; `lz5 -m`/`-b` without a file; skippable frames from a pipe | unchanged |
| [1.5.3](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.3) | 2026-10-17 | Ready-made binaries for seven systems (including macOS x86_64, dropped in 1.5.4) with `SHA256SUMS`; `test_cli.sh` covering every option, run in CI; MSVC x64/x86 fixes in the frame decoder; `-t` rejects non-LZ5 files; `null` output fixed | unchanged |
| [1.5.2](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.2) | 2026-10-09 | Levels 2-4 retuned on mixed corpora; every level beats 1.5.0 on Silesia in speed, with the same or smaller output | unchanged |
| [1.5.1](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.1) | 2026-10-08 | First release: the safety fixes, the decoder and parser work, faster at every level | unchanged |

The binaries of each release are built by the release workflow from the tag and attached
with `SHA256SUMS`. Download and verification instructions are in [Installing](Installing).
The full notes are in
[NEWS](https://github.com/YadeWira/lz5-ex/blob/main/NEWS).

1.5.7 is a correctness and safety release: it corrects what the tests found wrong
in the command line of 1.5.6 (a test that wrote, limits checked only on the first
frame, temporaries a signal could leave behind) and the block decoders reject
matches that reach outside their buffers. It has no format, API or codec change.
