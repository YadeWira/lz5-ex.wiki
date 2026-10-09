# Benchmarks

All figures: [Silesia corpus](http://sun.aei.polsl.pl/~sdeor/index.php?page=silesia)
(12 files, 211,938,580 bytes), [lzbench](https://github.com/inikep/lzbench) 2.4.1, one core
of an Intel Xeon E5-2697A v4 @ 2.60 GHz, 64-bit Linux, GCC 14.2.0.

`Ratio` is the compressed size as a percentage of the original, so **lower is better**.
Sizes are exact; speeds are single-thread figures from one shared machine (run-to-run
noise of a few percent) and will be different on your hardware. Compare speeds within
one table, not across tables.

## lz5-ex against other compressors

Sorted by ratio, best first.

| Compressor name | Compression | Decompress. | Compr. size | Ratio |
| --------------- | ----------- | ----------- | ----------- | ----- |
| xz 5.8.4 -9            |      2.6 MB/s |    113.9 MB/s |    48795480 |  23.02 |
| xz 5.8.4 -6            |      3.0 MB/s |    114.5 MB/s |    49408824 |  23.31 |
| brotli 1.2.0 -11       |      0.5 MB/s |    363.1 MB/s |    50328370 |  23.75 |
| zstd 1.5.7 -19         |      2.8 MB/s |    759.4 MB/s |    52891946 |  24.96 |
| bzip2 1.0.8 -9         |     11.1 MB/s |     31.8 MB/s |    54506769 |  25.72 |
| zstd 1.5.7 -9          |     52.9 MB/s |    827.0 MB/s |    59081628 |  27.88 |
| brotli 1.2.0 -5        |     32.4 MB/s |    404.1 MB/s |    59553197 |  28.10 |
| lz5-ex 1.5.2-dev -15   |      2.2 MB/s |   1322.5 MB/s |    65595195 |  30.95 |
| lz5-ex 1.5.2-dev -14   |      4.8 MB/s |   1308.2 MB/s |    65938065 |  31.11 |
| zstd 1.5.7 -3          |    158.7 MB/s |    831.6 MB/s |    66137723 |  31.21 |
| zlib 1.3.2 -9          |     11.1 MB/s |    337.3 MB/s |    67643273 |  31.92 |
| lz5-ex 1.5.2-dev -13   |      6.8 MB/s |   1257.0 MB/s |    68066924 |  32.12 |
| lz5-ex 1.5.2-dev -12   |     11.6 MB/s |   1195.1 MB/s |    69498052 |  32.79 |
| lz5-ex 1.5.2-dev -11   |     15.1 MB/s |   1173.4 MB/s |    70891340 |  33.45 |
| lz5-ex 1.5.2-dev -10   |     21.4 MB/s |   1276.3 MB/s |    70898501 |  33.45 |
| lz5-ex 1.5.2-dev -9    |     28.6 MB/s |   1259.8 MB/s |    72730525 |  34.32 |
| zstd 1.5.7 -1          |    354.0 MB/s |   1202.9 MB/s |    73229468 |  34.55 |
| lz5-ex 1.5.2-dev -8    |     44.8 MB/s |   1230.3 MB/s |    76188482 |  35.95 |
| lz5-ex 1.5.2-dev -7    |     48.7 MB/s |   1247.0 MB/s |    76941338 |  36.30 |
| lz4hc 1.10.0 -9        |     29.7 MB/s |   3526.4 MB/s |    77884211 |  36.75 |
| lz5-ex 1.5.2-dev -6    |     54.9 MB/s |   1293.7 MB/s |    78524092 |  37.05 |
| lz5-ex 1.5.2-dev -5    |    148.2 MB/s |   1186.5 MB/s |    82882713 |  39.11 |
| lz5-ex 1.5.2-dev -4    |    188.8 MB/s |   1256.9 MB/s |    84353607 |  39.80 |
| lz5-ex 1.5.2-dev -0    |    234.4 MB/s |   1118.4 MB/s |    88218423 |  41.62 |
| lz5-ex 1.5.2-dev -3    |    346.2 MB/s |   1527.5 MB/s |    94860714 |  44.76 |
| lizard 2.1 -20         |    319.7 MB/s |   1798.6 MB/s |    96927713 |  45.73 |
| lz4 1.10.0             |    547.7 MB/s |   3640.1 MB/s |   100880147 |  47.60 |
| lz5-ex 1.5.2-dev -2    |    454.0 MB/s |   1580.8 MB/s |   102346914 |  48.29 |
| lz5-ex 1.5.2-dev -1    |    583.5 MB/s |   1867.8 MB/s |   113212615 |  53.42 |

## lz5-ex against LZ5 1.5.0

LZ5 1.5.0 (the upstream `v1.5` tag, unmodified) built into the same lzbench next to
lz5-ex. The runs were interleaved level by level (1.5.0 `-0`, lz5-ex `-0`, 1.5.0 `-1`,
...), three rounds, so machine drift hits both; speeds are the median of the three, in
MB/s. The figures are for the current `main` (1.5.2 in development), shown as
`lz5-ex 1.5.2-dev` above. `Size` is how much
smaller lz5-ex's output is; the unlabelled columns are the speed change, positive meaning
lz5-ex is faster.

| Level | Ratio 1.5.0 | Ratio lz5-ex | Size | Encode 1.5.0 | Encode lz5-ex | | Decode 1.5.0 | Decode lz5-ex | |
| ----- | ----------- | ------------ | ---- | ------------ | ------------- | --- | ------------ | ------------- | --- |
| `-0` | 41.62 | 41.62 | +0.0% |  224.2 |  231.9 | +3.4% |   674.3 |  1103.1 | +64% |
| `-1` | 53.57 | 53.42 | -0.3% |  518.4 |  590.2 | +13.9% |  1527.5 |  1866.4 | +22% |
| `-2` | 49.11 | 48.29 | -1.7% |  404.0 |  448.3 | +11.0% |  1357.6 |  1567.4 | +15% |
| `-3` | 45.10 | 44.76 | -0.7% |  318.1 |  343.8 | +8.1% |  1185.4 |  1517.9 | +28% |
| `-4` | 40.82 | 39.80 | -2.5% |  174.6 |  187.1 | +7.2% |   966.4 |  1245.4 | +29% |
| `-5` | 39.85 | 39.11 | -1.9% |  121.2 |  145.7 | +20.2% |   775.4 |  1173.8 | +51% |
| `-6` | 38.02 | 37.05 | -2.5% |   49.1 |   55.0 | +12.1% |   952.5 |  1296.3 | +36% |
| `-7` | 37.21 | 36.30 | -2.4% |   45.9 |   49.9 | +8.8% |   911.7 |  1260.8 | +38% |
| `-8` | 36.80 | 35.95 | -2.3% |   41.6 |   45.2 | +8.8% |   836.1 |  1240.1 | +48% |
| `-9` | 35.03 | 34.32 | -2.0% |   27.0 |   28.3 | +4.6% |   803.7 |  1237.9 | +54% |
| `-10` | 34.10 | 33.45 | -1.9% |   19.9 |   21.1 | +5.9% |   766.4 |  1280.0 | +67% |
| `-11` | 33.53 | 33.45 | -0.2% |   14.9 |   15.5 | +4.0% |   768.4 |  1190.4 | +55% |
| `-12` | 32.79 | 32.79 | +0.0% |   11.2 |   11.7 | +4.8% |   766.1 |  1202.5 | +57% |
| `-13` | 32.12 | 32.12 | +0.0% |    6.4 |    6.9 | +6.7% |   750.4 |  1260.2 | +68% |
| `-14` | 31.11 | 31.11 | +0.0% |    4.5 |    4.8 | +5.8% |   710.4 |  1330.2 | +87% |
| `-15` | 30.95 | 30.95 | +0.0% |    2.1 |    2.2 | +5.0% |   711.7 |  1330.3 | +87% |

- At every level lz5-ex compresses at least as well over the corpus, decompresses faster
  and compresses faster.
- `-0` and `-12` to `-15` write the same bytes as 1.5.0; the gain there is pure speed.
- The smallest encode margins are `-0` (+3.4%), `-11` (+4.0%), `-9` (+4.6%) and `-12`
  (+4.8%). Of the 48 level-rounds, one came out below 1.5.0 (`-9`, -0.6%); single
  rounds vary by a few percent, so read the margins as medians, not as exact figures.
- Decompression is 15-87% faster at every level: the decoder change benefits streams
  written by 1.5.0 as well.
- Silesia is not the only check. On a 210-file mixed corpus (audio, documents,
  executables, images, music, text, random data; 212 MB) levels 1-11 are smaller than
  1.5.0 in total as well. 1.5.1's `-3` and `-4` were not (+0.22% and +0.80%); 1.5.2
  retunes both, and at `-4` no file of either corpus is larger than with 1.5.0. 1.5.2
  also puts `-2` back on 1.5.0's parameters: 1.5.1's row was smaller in total but made
  73 of the 210 files larger than 1.5.0 (up to +9.0%); now 55 are (up to +2.7%).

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
