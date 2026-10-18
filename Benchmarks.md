# Benchmarks

All figures: [Silesia corpus](http://sun.aei.polsl.pl/~sdeor/index.php?page=silesia)
(12 files, 211,938,580 bytes), [lzbench](https://github.com/inikep/lzbench) 2.4.1, one core
of an Intel Xeon E5-2697A v4 @ 2.60 GHz, 64-bit Linux, GCC 14.2.0.

**Size** is the compressed size as a percentage of the original, so **lower is better**.
Sizes are exact; speeds are single-thread figures from one shared machine (run-to-run
noise of a few percent) and will be different on your hardware. Compare speeds within
one table, not across tables.

## lz5-ex against other compressors

Sorted by size, smallest first; lz5-ex rows in bold. Speeds are MB of original data
per second, so higher is better.

| Compressor and level | Size | Compression | Decompression | Compressed bytes |
| :------------------- | ---: | ----------: | ------------: | ---------------: |
| xz 5.8.4 -9 | 23.02% | 2.6 MB/s | 113.9 MB/s | 48,795,480 |
| xz 5.8.4 -6 | 23.31% | 3.0 MB/s | 114.5 MB/s | 49,408,824 |
| brotli 1.2.0 -11 | 23.75% | 0.5 MB/s | 363.1 MB/s | 50,328,370 |
| zstd 1.5.7 -19 | 24.96% | 2.8 MB/s | 759.4 MB/s | 52,891,946 |
| bzip2 1.0.8 -9 | 25.72% | 11.1 MB/s | 31.8 MB/s | 54,506,769 |
| zstd 1.5.7 -9 | 27.88% | 52.9 MB/s | 827.0 MB/s | 59,081,628 |
| brotli 1.2.0 -5 | 28.10% | 32.4 MB/s | 404.1 MB/s | 59,553,197 |
| **lz5-ex 1.5.2 -15** | 30.95% | 2.2 MB/s | 1322.5 MB/s | 65,595,195 |
| **lz5-ex 1.5.2 -14** | 31.11% | 4.8 MB/s | 1308.2 MB/s | 65,938,065 |
| zstd 1.5.7 -3 | 31.21% | 158.7 MB/s | 831.6 MB/s | 66,137,723 |
| zlib 1.3.2 -9 | 31.92% | 11.1 MB/s | 337.3 MB/s | 67,643,273 |
| **lz5-ex 1.5.2 -13** | 32.12% | 6.8 MB/s | 1257.0 MB/s | 68,066,924 |
| **lz5-ex 1.5.2 -12** | 32.79% | 11.6 MB/s | 1195.1 MB/s | 69,498,052 |
| **lz5-ex 1.5.2 -11** | 33.45% | 15.1 MB/s | 1173.4 MB/s | 70,891,340 |
| **lz5-ex 1.5.2 -10** | 33.45% | 21.4 MB/s | 1276.3 MB/s | 70,898,501 |
| **lz5-ex 1.5.2 -9** | 34.32% | 28.6 MB/s | 1259.8 MB/s | 72,730,525 |
| zstd 1.5.7 -1 | 34.55% | 354.0 MB/s | 1202.9 MB/s | 73,229,468 |
| **lz5-ex 1.5.2 -8** | 35.95% | 44.8 MB/s | 1230.3 MB/s | 76,188,482 |
| **lz5-ex 1.5.2 -7** | 36.30% | 48.7 MB/s | 1247.0 MB/s | 76,941,338 |
| lz4hc 1.10.0 -9 | 36.75% | 29.7 MB/s | 3526.4 MB/s | 77,884,211 |
| **lz5-ex 1.5.2 -6** | 37.05% | 54.9 MB/s | 1293.7 MB/s | 78,524,092 |
| **lz5-ex 1.5.2 -5** | 39.11% | 148.2 MB/s | 1186.5 MB/s | 82,882,713 |
| **lz5-ex 1.5.2 -4** | 39.80% | 188.8 MB/s | 1256.9 MB/s | 84,353,607 |
| **lz5-ex 1.5.2 -0 (default)** | 41.62% | 234.4 MB/s | 1118.4 MB/s | 88,218,423 |
| **lz5-ex 1.5.2 -3** | 44.76% | 346.2 MB/s | 1527.5 MB/s | 94,860,714 |
| lizard 2.1 -20 | 45.73% | 319.7 MB/s | 1798.6 MB/s | 96,927,713 |
| lz4 1.10.0 | 47.60% | 547.7 MB/s | 3640.1 MB/s | 100,880,147 |
| **lz5-ex 1.5.2 -2** | 48.29% | 454.0 MB/s | 1580.8 MB/s | 102,346,914 |
| **lz5-ex 1.5.2 -1** | 53.42% | 583.5 MB/s | 1867.8 MB/s | 113,212,615 |

## lz5-ex against LZ5 1.5.0

LZ5 1.5.0 (the upstream `v1.5` tag, unmodified) built into the same lzbench next to
lz5-ex. The runs were interleaved level by level (1.5.0 `-0`, lz5-ex `-0`, 1.5.0 `-1`,
...), three rounds, so machine drift hits both; speeds are the median of the three, in
MB/s. The figures are for lz5-ex 1.5.2; 1.5.3 did not change the compressor or the
decoder loop. Each group shows LZ5 1.5.0, lz5-ex, and how lz5-ex compares: "same" means
identical size, "2.5% smaller" or "64% faster" are lz5-ex's gains.

|  | Size | | | Compression, MB/s | | | Decompression, MB/s | | |
| :---- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Level** | **1.5.0** | **lz5-ex** | **lz5-ex is** | **1.5.0** | **lz5-ex** | **lz5-ex is** | **1.5.0** | **lz5-ex** | **lz5-ex is** |
| `-0` (default) | 41.62% | 41.62% | same | 224.2 | 231.9 | 3.4% faster | 674.3 | 1103.1 | 64% faster |
| `-1` | 53.57% | 53.42% | 0.3% smaller | 518.4 | 590.2 | 13.9% faster | 1527.5 | 1866.4 | 22% faster |
| `-2` | 49.11% | 48.29% | 1.7% smaller | 404.0 | 448.3 | 11.0% faster | 1357.6 | 1567.4 | 15% faster |
| `-3` | 45.10% | 44.76% | 0.7% smaller | 318.1 | 343.8 | 8.1% faster | 1185.4 | 1517.9 | 28% faster |
| `-4` | 40.82% | 39.80% | 2.5% smaller | 174.6 | 187.1 | 7.2% faster | 966.4 | 1245.4 | 29% faster |
| `-5` | 39.85% | 39.11% | 1.9% smaller | 121.2 | 145.7 | 20.2% faster | 775.4 | 1173.8 | 51% faster |
| `-6` | 38.02% | 37.05% | 2.5% smaller | 49.1 | 55.0 | 12.1% faster | 952.5 | 1296.3 | 36% faster |
| `-7` | 37.21% | 36.30% | 2.4% smaller | 45.9 | 49.9 | 8.8% faster | 911.7 | 1260.8 | 38% faster |
| `-8` | 36.80% | 35.95% | 2.3% smaller | 41.6 | 45.2 | 8.8% faster | 836.1 | 1240.1 | 48% faster |
| `-9` | 35.03% | 34.32% | 2.0% smaller | 27.0 | 28.3 | 4.6% faster | 803.7 | 1237.9 | 54% faster |
| `-10` | 34.10% | 33.45% | 1.9% smaller | 19.9 | 21.1 | 5.9% faster | 766.4 | 1280.0 | 67% faster |
| `-11` | 33.53% | 33.45% | 0.2% smaller | 14.9 | 15.5 | 4.0% faster | 768.4 | 1190.4 | 55% faster |
| `-12` | 32.79% | 32.79% | same | 11.2 | 11.7 | 4.8% faster | 766.1 | 1202.5 | 57% faster |
| `-13` | 32.12% | 32.12% | same | 6.4 | 6.9 | 6.7% faster | 750.4 | 1260.2 | 68% faster |
| `-14` | 31.11% | 31.11% | same | 4.5 | 4.8 | 5.8% faster | 710.4 | 1330.2 | 87% faster |
| `-15` | 30.95% | 30.95% | same | 2.1 | 2.2 | 5.0% faster | 711.7 | 1330.3 | 87% faster |

- At every level lz5-ex compresses at least as well over the corpus, decompresses faster
  and compresses faster.
- `-0` and `-12` to `-15` write the same bytes as 1.5.0; the gain there is pure speed.
- The smallest compression gains are `-0` (3.4% faster), `-11` (4.0%), `-9` (4.6%) and
  `-12` (4.8%). Of the 48 level-rounds, one came out slower than 1.5.0 (`-9`, by 0.6%); single
  rounds vary by a few percent, so read the margins as medians, not as exact figures.
- Decompression is 15-87% faster at every level: the decoder change benefits streams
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
