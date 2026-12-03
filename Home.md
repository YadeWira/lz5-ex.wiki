# lz5-ex

**lz5-ex** is the extended line of [LZ5](https://github.com/inikep/lz5): the LZ5 1.5.x
code base, kept alive and made faster, with the original API and the original block and
frame formats unchanged. Lossless.

```sh
lz5 -9 file            # -> file.lz5
lz5 -d file.lz5        # -> file
```

On Silesia (211,938,580 bytes) lz5-ex 1.5.5 writes the same size or smaller than LZ5 1.5.0
at every level, up to 2.5% smaller (`-4`/`-6`), and is faster: compression 3-21% faster,
decompression 17-90% faster depending on the level. `-0` reaches 235 MB/s compressing and
1125 MB/s decompressing at 41.62% of the original size.

**Compatibility.** Same `LZ5_*` functions, headers and `liblz5.so.1` as LZ5 1.5.0; streams
interchange in both directions. **Every stream any version of lz5-ex wrote still decodes.**

**Integrity.** Frames carry a checksum by default (`-t` and `-d` verify it), the decoder
never trusts a length or a match offset, and file writes are atomic: an interrupted run
leaves at most a temporary file, never a truncated `.lz5`.

## Pages

| Page | What it covers |
| --- | --- |
| [Installing](Installing) | release archives, `SHA256SUMS`, macOS quarantine |
| [Using lz5](Using-lz5) | every command and option, pipes, exit codes |
| [Compression levels](Compression-Levels) | what `-0` to `-15` do, parsers, memory, which to pick |
| [Compatibility and format](Compatibility-and-format) | what "compatible" means, the formats, limits, how it is tested |
| [Benchmarks](Benchmarks) | Silesia results, the comparison with 1.5.0, how to reproduce |
| [Safety and robustness](Safety-and-robustness) | fixed defects, damaged input, atomic writes, what it does not do |
| [Library API](Library-API) | block, HC, streaming and frame functions, with an example |
| [Platforms](Platforms) | supported systems, CI and what it checks |
| [Building](Building) | build, install, cross-compile |
| [Testing](Testing) | the suites, the fuzzer and what counts as passed |
| [Source layout](Source-layout) | what each file and folder does |
| [Releases](Releases) | version, date, what changed, format compatibility |
| [FAQ](FAQ) | common questions and where to report a bug |
| [History](History) | the original LZ5 introduction and its 2015 benchmark (optional) |

## The c-ex family

| Project | What it is |
| --- | --- |
| [bcm-ex](https://github.com/YadeWira/bcm-ex) | BWT compressor, reads BCM 1.x, two new models |
| [heatshrink-ex](https://github.com/YadeWira/heatshrink-ex) | tiny LZSS codec for embedded systems |
| [lizard-ex](https://github.com/YadeWira/lizard-ex) | LZ5's successor format, kept and extended |
| **lz5-ex** | LZ5 1.5.x format and API, kept and made faster |
| [lzham-ex](https://github.com/YadeWira/lzham-ex) | LZHAM codec and its test tools |
| [lzfse-ex](https://github.com/YadeWira/lzfse-ex) | Apple's LZFSE, kept and extended |
| [ultra-fast-lzma2](https://github.com/YadeWira/ultra-fast-lzma2) | fast LZMA2 library |
| [FreeArc-ex](https://github.com/YadeWira/FreeArc-ex) | FreeArc archiver |

lz5-ex implements the shared c-ex command line (`a`, `x`, `t`, `list`, `info`, `bench`,
`selftest`); every existing flag and exit code keeps working. See [Using lz5](Using-lz5).
