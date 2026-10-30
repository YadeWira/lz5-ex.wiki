# lz5-ex

**lz5-ex** is the extended line of [LZ5](https://github.com/inikep/lz5): the LZ5 1.5.x
code base, kept alive and made faster, with the original API and the original block and
frame formats unchanged.

- **Drop-in.** Same `LZ5_*` symbols, same header names, same byte format. Streams written
  by lz5-ex decode with LZ5 1.5.0 and the other way round, at every level.
- **Faster and smaller than LZ5 1.5.0 at every level** on the Silesia corpus:
  decompression 15-87% faster, compression 3-20% faster, output the same size or up to 2.5%
  smaller. See [Benchmarks](Benchmarks).
- **Safer.** A set of buffer overruns and over-reads inherited from 1.5.0 is fixed and
  covered by tests. See [Safety fixes](Safety-Fixes).

Current release: **[v1.5.4](https://github.com/YadeWira/lz5-ex/releases/tag/v1.5.4)**
(fixes found by fuzzing: reused `LZ5F` compression contexts, `lz5 -m`/`-b` without files,
skippable frames from a pipe; ready-made binaries for Linux, macOS and Windows).
v1.5.2 retuned levels 2-4 for mixed data.
Later releases are maintenance only.

## Pages

| Page | What it covers |
| --- | --- |
| [Getting started](Getting-Started) | build, install, the `lz5` command line |
| [Compression levels](Compression-Levels) | what `-0` to `-15` do, parsers, memory, which to pick |
| [Library API](Library-API) | block, HC, streaming and frame functions, with an example |
| [Compatibility with LZ5 1.5.0](Compatibility) | what "compatible" means here and how it is tested |
| [Benchmarks](Benchmarks) | Silesia results, the comparison with 1.5.0, how to reproduce |
| [Safety fixes](Safety-Fixes) | the defects fixed in v1.5.1 and the tests that cover them |
| [Testing](Testing) | the test suite, sanitizers, fuzzing, other architectures |
| [FAQ](FAQ) | LZ5 vs Lizard, why `-0` beats `-3`, and similar questions |
| [History](History) | where LZ5 comes from, the original introduction and 2015 benchmark |

## Licence

The library (`lib/`) is BSD 2-clause; the command line tools (`programs/`) are GPLv2.
