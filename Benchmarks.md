# Benchmarks

All figures: [Silesia corpus](http://sun.aei.polsl.pl/~sdeor/index.php?page=silesia)
(12 files, 211,938,580 bytes), [lzbench](https://github.com/inikep/lzbench) 2.4.1, one core
of an Intel Xeon E5-2697A v4 @ 2.60 GHz, 64-bit Linux, GCC 14.2.0.

**Size** is the compressed size as a percentage of the original, so **lower is better**.
Sizes are exact; speeds are single-thread figures from one shared machine (run-to-run
noise of a few percent) and will be different on your hardware. Compare speeds within
one table, not across tables: the tables below come from separate lzbench runs in
November 2026, and the README reproduces the interleaved LZ5 1.5.0 comparison.

## lz5-ex against other compressors

Sorted by size, smallest first; lz5-ex rows in bold. Speeds are MB of original data
per second, so higher is better.

| Compressor and level | Size | Compression | Decompression | Compressed bytes |
| :------------------- | ---: | ----------: | ------------: | ---------------: |
| xz 5.8.4 -9 | 23.02% | 2.6 MB/s | 114.8 MB/s | 48,795,480 |
| xz 5.8.4 -6 | 23.31% | 2.9 MB/s | 114.2 MB/s | 49,408,824 |
| brotli 1.2.0 -11 | 23.75% | 0.5 MB/s | 362.2 MB/s | 50,328,370 |
| zstd 1.5.7 -19 | 24.96% | 2.8 MB/s | 765.6 MB/s | 52,891,946 |
| bzip2 1.0.8 -9 | 25.72% | 11.2 MB/s | 32.2 MB/s | 54,506,769 |
| zstd 1.5.7 -9 | 27.88% | 52.4 MB/s | 823.7 MB/s | 59,081,628 |
| brotli 1.2.0 -5 | 28.10% | 31.6 MB/s | 402.4 MB/s | 59,553,197 |
| **lz5-ex 1.5.5 -15** | 30.95% | 2.2 MB/s | 1311.4 MB/s | 65,595,195 |
| **lz5-ex 1.5.5 -14** | 31.11% | 4.6 MB/s | 1317.9 MB/s | 65,938,065 |
| zstd 1.5.7 -3 | 31.21% | 154.6 MB/s | 796.6 MB/s | 66,137,723 |
| zlib 1.3.2 -9 | 31.92% | 11.2 MB/s | 340.9 MB/s | 67,643,273 |
| **lz5-ex 1.5.5 -13** | 32.12% | 6.7 MB/s | 1263.5 MB/s | 68,066,924 |
| **lz5-ex 1.5.5 -12** | 32.79% | 11.3 MB/s | 1214.7 MB/s | 69,498,052 |
| **lz5-ex 1.5.5 -11** | 33.45% | 13.8 MB/s | 1167.7 MB/s | 70,891,340 |
| **lz5-ex 1.5.5 -10** | 33.45% | 20.4 MB/s | 1287.0 MB/s | 70,898,501 |
| **lz5-ex 1.5.5 -9** | 34.32% | 27.4 MB/s | 1248.4 MB/s | 72,730,525 |
| zstd 1.5.7 -1 | 34.55% | 342.9 MB/s | 1164.4 MB/s | 73,229,468 |
| **lz5-ex 1.5.5 -8** | 35.95% | 44.7 MB/s | 1240.4 MB/s | 76,188,482 |
| **lz5-ex 1.5.5 -7** | 36.30% | 49.3 MB/s | 1255.4 MB/s | 76,941,338 |
| lz4hc 1.10.0 -9 | 36.75% | 28.8 MB/s | 3409.1 MB/s | 77,884,211 |
| **lz5-ex 1.5.5 -6** | 37.05% | 55.2 MB/s | 1304.3 MB/s | 78,524,092 |
| **lz5-ex 1.5.5 -5** | 39.11% | 149.8 MB/s | 1198.2 MB/s | 82,882,713 |
| **lz5-ex 1.5.5 -4** | 39.80% | 190.4 MB/s | 1268.0 MB/s | 84,353,607 |
| **lz5-ex 1.5.5 -0 (default)** | 41.62% | 240.4 MB/s | 1139.6 MB/s | 88,218,423 |
| **lz5-ex 1.5.5 -3** | 44.76% | 357.0 MB/s | 1530.2 MB/s | 94,860,714 |
| lizard 2.1 -20 | 45.73% | 320.5 MB/s | 1810.4 MB/s | 96,927,713 |
| lz4 1.10.0 | 47.60% | 538.4 MB/s | 3602.6 MB/s | 100,880,147 |
| **lz5-ex 1.5.5 -2** | 48.29% | 484.2 MB/s | 1659.3 MB/s | 102,346,914 |
| **lz5-ex 1.5.5 -1** | 53.42% | 610.1 MB/s | 1834.4 MB/s | 113,212,615 |

## lz5-ex against LZ5 1.5.0

LZ5 1.5.0 (the upstream `v1.5` tag, unmodified) built into the same lzbench next to
lz5-ex. The runs were interleaved level by level (1.5.0 `-0`, lz5-ex `-0`, 1.5.0 `-1`,
...), three rounds, so machine drift hits both; speeds are the median of the three, in
MB/s. The figures are for lz5-ex 1.5.5, which sped up levels 0-3; levels 4-15 and the
decoder loop are unchanged since 1.5.2. Each group shows LZ5 1.5.0, lz5-ex, and how
lz5-ex compares: "same" means identical size, "2.5% smaller" or "64% faster" are
lz5-ex's gains.

|  | Size | | | Compression, MB/s | | | Decompression, MB/s | | |
| :---- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Level** | **1.5.0** | **lz5-ex** | **lz5-ex is** | **1.5.0** | **lz5-ex** | **lz5-ex is** | **1.5.0** | **lz5-ex** | **lz5-ex is** |
| `-0` (default) | 41.62% | 41.62% | same | 224.4 | 234.9 | 4.7% faster | 670.7 | 1125.1 | 68% faster |
| `-1` | 53.57% | 53.42% | 0.3% smaller | 517.6 | 614.4 | 18.7% faster | 1541.5 | 1855.8 | 20% faster |
| `-2` | 49.11% | 48.29% | 1.7% smaller | 427.8 | 486.0 | 13.6% faster | 1411.7 | 1646.2 | 17% faster |
| `-3` | 45.10% | 44.76% | 0.7% smaller | 318.7 | 352.3 | 10.5% faster | 1188.2 | 1506.4 | 27% faster |
| `-4` | 40.82% | 39.80% | 2.5% smaller | 172.0 | 183.3 | 6.6% faster | 956.2 | 1251.9 | 31% faster |
| `-5` | 39.85% | 39.11% | 1.9% smaller | 121.5 | 147.4 | 21.3% faster | 794.1 | 1187.2 | 50% faster |
| `-6` | 38.02% | 37.05% | 2.5% smaller | 49.1 | 55.0 | 12.0% faster | 949.1 | 1306.0 | 38% faster |
| `-7` | 37.21% | 36.30% | 2.4% smaller | 45.0 | 48.9 | 8.7% faster | 897.3 | 1249.8 | 39% faster |
| `-8` | 36.80% | 35.95% | 2.3% smaller | 41.2 | 44.6 | 8.3% faster | 827.9 | 1234.4 | 49% faster |
| `-9` | 35.03% | 34.32% | 2.0% smaller | 27.1 | 28.7 | 5.9% faster | 801.3 | 1262.1 | 58% faster |
| `-10` | 34.10% | 33.45% | 1.9% smaller | 20.1 | 21.6 | 7.5% faster | 771.6 | 1298.0 | 68% faster |
| `-11` | 33.53% | 33.45% | 0.2% smaller | 14.8 | 15.2 | 2.7% faster | 763.3 | 1178.8 | 54% faster |
| `-12` | 32.79% | 32.79% | same | 11.0 | 11.5 | 4.5% faster | 751.7 | 1202.8 | 60% faster |
| `-13` | 32.12% | 32.12% | same | 6.4 | 6.9 | 7.8% faster | 755.6 | 1280.4 | 69% faster |
| `-14` | 31.11% | 31.11% | same | 4.6 | 4.8 | 4.3% faster | 711.2 | 1320.2 | 86% faster |
| `-15` | 30.95% | 30.95% | same | 2.1 | 2.2 | 4.8% faster | 707.7 | 1345.2 | 90% faster |

- At every level lz5-ex compresses at least as well over the corpus, decompresses faster
  and compresses faster.
- `-0` and `-12` to `-15` write the same bytes as 1.5.0; the gain there is pure speed.
- Every level's median is faster than 1.5.0. The smallest margins are `-11` (2.7%),
  `-14` (4.3%), `-12` (4.5%) and `-0` (4.7%); single rounds vary by a few percent, so
  read the margins as medians, not as exact figures.
- Decompression is 17-90% faster at every level: the decoder change benefits streams
  written by 1.5.0 as well.
- Silesia is not the only check. On a 210-file mixed corpus (audio, documents,
  executables, images, music, text, random data; 212 MB) levels 1-11 are smaller than
  1.5.0 in total as well. 1.5.1's `-3` and `-4` were not (0.22% and 0.80% larger); 1.5.2
  retunes both, and at `-4` no file of either corpus is larger than with 1.5.0. 1.5.2
  also puts `-2` back on 1.5.0's parameters: 1.5.1's row was smaller in total but made
  73 of the 210 files larger than 1.5.0 (by up to 9.0%); now 55 are (by up to 2.7%).

## Where the speed comes from

- **Decoder:** a fast path that decodes short sequences with fixed 8- and 16-byte copies,
  and a branch-free decode of the 16-bit, 24-bit and repeat offsets.
- **Levels 1-3:** a new fast parser (accelerating step, every tested position indexed,
  cache-sized tables, no chain table), prefetching and compile-time specialisation.
- **Levels 0-3 (1.5.5):** without a dictionary, the match candidate is compared with the
  current position before its distance is checked, as LZ4 1.11 does: a data mismatch is
  the common case and that branch is cheaper to predict. The order of the predicates is
  the only change, so the output is identical.
- **Levels 4-15:** parsers run on a local copy of their context and are specialised for
  the parameters these levels use (levels 4 and 5 get their own out-of-line copies with
  the hash widths as constants); one cheap output bound per sequence replaces two exact
  checks with divisions; the optimal parser computes the fixed part of a
  match's price once per match; no zeroing of chain tables that are written before they
  are read; huge pages for large tables.
- **Level 0:** constant-step search chunks and cheaper output checks.

## Reproducing

```sh
bench/run-silesia.sh
```

writes `bench/silesia.csv` (raw lzbench output) and `bench/silesia-aggregated.csv`. The
1.5.0 comparison's raw numbers are in `bench/compare-lz5-1.5.0.csv`. Pin the benchmark to
one core and run several rounds; single runs on a busy machine vary by several percent.
