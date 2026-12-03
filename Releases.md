# Releases

Newest first. Every version reads every stream earlier versions wrote, and every stream
it writes is read by LZ5 1.5.0. The format did not change in any release of this line.

| Version | Date | What changed | Format |
| --- | --- | --- | --- |
| [1.5.5](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.5) | 2026-11-10 | Levels 0-3 compress 2-6% faster on 64-bit builds (same output bytes); JCC-erratum mitigation on x86; two memory-safety bugs in the new order found by the release build and ASan | unchanged |
| [1.5.4](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.4) | 2026-10-30 | Reused frame contexts no longer keep the first frame's HC level or stale tables; `blockSizeID` validation; `lz5 -m`/`-b` without a file; skippable frames from a pipe | unchanged |
| [1.5.3](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.3) | 2026-10-17 | Ready-made binaries for seven systems (including macOS x86_64, dropped in 1.5.4) with `SHA256SUMS`; `test_cli.sh` covering every option, run in CI; MSVC x64/x86 fixes in the frame decoder; `-t` rejects non-LZ5 files; `null` output fixed | unchanged |
| [1.5.2](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.2) | 2026-10-09 | Levels 2-4 retuned on mixed corpora; every level beats 1.5.0 on Silesia in speed, with the same or smaller output | unchanged |
| [1.5.1](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.1) | 2026-10-08 | First release: the safety fixes, the decoder and parser work, faster at every level | unchanged |

The binaries of each release are built by the release workflow from the tag and attached
with `SHA256SUMS`. Download and verification instructions are in [Installing](Installing).
The full notes are in
[NEWS](https://github.com/YadeWira/lz5-ex/blob/main/NEWS).

The next release contains the maintenance work after 1.5.5: atomic file writes and the
refusal to write over the input, plus the common c-ex command line (`a`, `x`, `t`,
`list`, `info`, `bench`, `selftest`). No format or API change.
