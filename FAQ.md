# FAQ

**Why does `-0` compress better than `-1`, `-2` and `-3`?**
`-1` to `-3` are the fast HC profiles: they are tuned to compress and decompress faster
than `-0`, and pay for it in ratio. The levels form two families: `-1` to `-3` for speed,
then `-0`, and from `-4` upward the ratio improves with every level. See
[Compression levels](Compression-Levels).

**Is lz5-ex the same as Lizard?**
No. Lizard is the renamed successor of LZ5 with a different format and API. lz5-ex keeps
LZ5's format and API. A `.lz5` file is not a Lizard file.

**Can I replace LZ5 1.5.0 with lz5-ex without changing code?**
Yes: same header names, same functions, same `liblz5.so.1`. Rebuild or relink, and that is
all. The only visible differences are different (smaller on the whole) output at levels 1-11
and the safety fixes.
See [Compatibility and format](Compatibility-and-format).

**Will my old `.lz5` files still open?**
Yes, both ways: lz5-ex reads 1.5.0's files and 1.5.0 reads lz5-ex's.

**How does it compare with LZ4 or zstd?**
LZ5 sits between LZ4 and zstd. It compresses better than LZ4HC, and LZ4 decompresses
about 2.7 times faster (3.6 GB/s against 1.3 GB/s at `-14` in the benchmark table).
Against zstd at a similar ratio, lz5-ex decompresses faster (1.32 GB/s at `-14` against
0.80 GB/s for zstd `-3`) but compresses much more slowly. See [Benchmarks](Benchmarks).

**Which level should I use?**
`-0` or `-4` for general use, `-9` to `-12` when you compress once and decompress often,
`-15` only when memory (about 1.1 GB) and time are no concern.

**Are there new features planned?**
No new compression work. v1.5.1 brought the compression and speed work, and v1.5.2 fixed
levels 2-4 on mixed data; later releases are maintenance: bug fixes, portability and
keeping compatibility with LZ5 1.5.0. The common c-ex command line (`a`, `x`, `t`,
`list`, `info`, `bench`, `selftest`), atomic file writes and verification before
publishing are already in; they do not change the format, the API or the existing
options.

**Where do I report a bug?**
[GitHub issues](https://github.com/YadeWira/lz5-ex/issues). For a decoder or buffer issue,
please include the input that triggers it.
