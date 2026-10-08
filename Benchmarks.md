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
| xz 5.8.4 -9            |      2.3 MB/s |    105.5 MB/s |    48795480 |  23.02 |
| xz 5.8.4 -6            |      2.5 MB/s |    105.7 MB/s |    49408824 |  23.31 |
| brotli 1.2.0 -11       |      0.5 MB/s |    328.6 MB/s |    50328370 |  23.75 |
| zstd 1.5.7 -19         |      2.5 MB/s |    726.8 MB/s |    52891946 |  24.96 |
| bzip2 1.0.8 -9         |     10.7 MB/s |     31.6 MB/s |    54506769 |  25.72 |
| zstd 1.5.7 -9          |     48.9 MB/s |    793.4 MB/s |    59081628 |  27.88 |
| brotli 1.2.0 -5        |     30.6 MB/s |    383.8 MB/s |    59553197 |  28.10 |
| lz5-ex 1.5.1 -15       |      2.1 MB/s |   1222.7 MB/s |    65595195 |  30.95 |
| lz5-ex 1.5.1 -14       |      4.2 MB/s |   1250.3 MB/s |    65938065 |  31.11 |
| zstd 1.5.7 -3          |    155.9 MB/s |    777.6 MB/s |    66137723 |  31.21 |
| zlib 1.3.2 -9          |     10.3 MB/s |    322.9 MB/s |    67643273 |  31.92 |
| lz5-ex 1.5.1 -13       |      6.0 MB/s |   1219.0 MB/s |    68066924 |  32.12 |
| lz5-ex 1.5.1 -12       |     10.1 MB/s |   1152.6 MB/s |    69498052 |  32.79 |
| lz5-ex 1.5.1 -11       |     13.0 MB/s |   1117.7 MB/s |    70891340 |  33.45 |
| lz5-ex 1.5.1 -10       |     17.7 MB/s |   1229.7 MB/s |    70898501 |  33.45 |
| lz5-ex 1.5.1 -9        |     25.7 MB/s |   1229.0 MB/s |    72730525 |  34.32 |
| zstd 1.5.7 -1          |    339.6 MB/s |   1142.8 MB/s |    73229468 |  34.55 |
| lz5-ex 1.5.1 -8        |     39.2 MB/s |   1185.2 MB/s |    76188482 |  35.95 |
| lz5-ex 1.5.1 -7        |     45.3 MB/s |   1196.5 MB/s |    76941338 |  36.30 |
| lz4hc 1.10.0 -9        |     27.4 MB/s |   3353.3 MB/s |    77884211 |  36.75 |
| lz5-ex 1.5.1 -6        |     47.8 MB/s |   1243.2 MB/s |    78524092 |  37.05 |
| lz5-ex 1.5.1 -5        |    128.4 MB/s |   1137.5 MB/s |    82882713 |  39.11 |
| lz5-ex 1.5.1 -4        |    170.7 MB/s |   1255.1 MB/s |    86018599 |  40.59 |
| lz5-ex 1.5.1 -0        |    228.8 MB/s |   1067.4 MB/s |    88218423 |  41.62 |
| lz5-ex 1.5.1 -3        |    356.2 MB/s |   1511.1 MB/s |    95027228 |  44.84 |
| lizard 2.1 -20         |    304.7 MB/s |   1733.8 MB/s |    96927713 |  45.73 |
| lz4 1.10.0             |    510.8 MB/s |   3410.7 MB/s |   100880147 |  47.60 |
| lz5-ex 1.5.1 -2        |    436.9 MB/s |   1722.2 MB/s |   102870177 |  48.54 |
| lz5-ex 1.5.1 -1        |    561.8 MB/s |   1812.9 MB/s |   113212615 |  53.42 |

## lz5-ex against LZ5 1.5.0

LZ5 1.5.0 (the upstream `v1.5` tag, unmodified) built into the same lzbench next to
lz5-ex. The runs were interleaved (1.5.0, lz5-ex, 1.5.0, ...), three rounds each, so
machine drift hits both; speeds are the median of the three, in MB/s. `Size` is how much
smaller lz5-ex's output is; the unlabelled columns are the speed change, positive meaning
lz5-ex is faster.

| Level | Ratio 1.5.0 | Ratio lz5-ex | Size | Encode 1.5.0 | Encode lz5-ex | | Decode 1.5.0 | Decode lz5-ex | |
| ----- | ----------- | ------------ | ---- | ------------ | ------------- | --- | ------------ | ------------- | --- |
| `-0` | 41.62 | 41.62 | +0.0% |  213.5 |  221.4 | +3.7% |   612.5 |  1019.2 | +66% |
| `-1` | 53.57 | 53.42 | -0.3% |  493.1 |  556.9 | +12.9% |  1454.1 |  1769.8 | +22% |
| `-2` | 49.11 | 48.54 | -1.2% |  406.0 |  430.3 | +6.0% |  1334.8 |  1666.3 | +25% |
| `-3` | 45.10 | 44.84 | -0.6% |  304.2 |  340.4 | +11.9% |  1141.1 |  1478.3 | +30% |
| `-4` | 40.82 | 40.59 | -0.6% |  164.3 |  167.4 | +1.9% |   903.1 |  1242.6 | +38% |
| `-5` | 39.85 | 39.11 | -1.9% |  117.1 |  125.7 | +7.4% |   725.2 |  1091.0 | +50% |
| `-6` | 38.02 | 37.05 | -2.5% |   44.4 |   50.0 | +12.8% |   910.5 |  1206.8 | +33% |
| `-7` | 37.21 | 36.30 | -2.4% |   40.2 |   44.6 | +10.9% |   826.2 |  1160.2 | +40% |
| `-8` | 36.80 | 35.95 | -2.3% |   35.8 |   41.4 | +15.8% |   769.1 |  1149.1 | +49% |
| `-9` | 35.03 | 34.32 | -2.0% |   22.8 |   25.8 | +13.5% |   728.8 |  1158.0 | +59% |
| `-10` | 34.10 | 33.45 | -1.9% |   18.0 |   19.4 | +7.7% |   716.2 |  1158.7 | +62% |
| `-11` | 33.53 | 33.45 | -0.2% |   13.4 |   13.9 | +3.9% |   699.5 |  1084.4 | +55% |
| `-12` | 32.79 | 32.79 | +0.0% |   10.1 |   10.3 | +1.7% |   712.7 |  1087.3 | +53% |
| `-13` | 32.12 | 32.12 | +0.0% |    5.7 |    6.0 | +5.7% |   677.2 |  1155.4 | +71% |
| `-14` | 31.11 | 31.11 | +0.0% |    3.9 |    4.3 | +10.9% |   636.3 |  1170.0 | +84% |
| `-15` | 30.95 | 30.95 | +0.0% |    1.8 |    2.0 | +11.5% |   643.5 |  1197.7 | +86% |

- At every level lz5-ex compresses at least as well, decompresses faster and compresses
  faster.
- `-0` and `-12` to `-15` write the same bytes as 1.5.0; the gain there is pure speed.
- The encode margins at `-0` (+3.7%), `-4` (+1.9%), `-11` (+3.9%) and `-12` (+1.7%) are
  inside the noise of the machine; other runs of the same code measured them between
  +4% and +6.5%. Treat them as "at least as fast", not as a firm percentage.
- Decompression is 22-86% faster at every level: the decoder change benefits streams
  written by 1.5.0 as well.

## Where the speed comes from

- **Decoder:** a fast path that decodes short sequences with fixed 8- and 16-byte copies,
  and a branch-free decode of the 16-bit, 24-bit and repeat offsets.
- **Levels 1-3:** a new fast parser (accelerating step, every tested position indexed,
  cache-sized tables, no chain table), prefetching and compile-time specialisation.
- **Levels 4-15:** parsers run on a local copy of their context and are specialised for
  the parameters these levels use; the optimal parser computes the fixed part of a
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
