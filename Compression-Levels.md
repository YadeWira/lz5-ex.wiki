# Compression levels

Level `0` is the plain fast compressor in `lz5.c` (`LZ5_compress_default`,
`LZ5_compress_fast`). Levels `1` to `15` are the high-compression (HC) compressor in
`lz5hc.c` (`LZ5_compress_HC`), which has five parsers. `LZ5HC_MAX_CLEVEL` is 15; higher
values behave like 15. Passing level `0` to an HC function selects the HC default, which
is level 6 - only `LZ5_compress_default` gives you the `-0` of the command line.

| Level | Parser | What it does | Silesia ratio | Encode | Decode |
| --- | --- | --- | --- | --- | --- |
| 0 | fast (`lz5.c`) | one hash probe per position, skips faster over incompressible data | 41.62% | 229 MB/s | 1067 MB/s |
| 1 | `LZ5HC_fast` | accelerating step, 7-byte hash, 8K table | 53.42% | 562 MB/s | 1813 MB/s |
| 2 | `LZ5HC_fast` | as 1, tuned for a better ratio | 48.54% | 437 MB/s | 1722 MB/s |
| 3 | `LZ5HC_fast` | 6-byte hash, 16K table | 44.84% | 356 MB/s | 1511 MB/s |
| 4 | `LZ5HC_price_fast` | price-based choice between a few candidates | 40.59% | 171 MB/s | 1255 MB/s |
| 5 | `LZ5HC_price_fast` | as 4, larger hash table | 39.11% | 128 MB/s | 1138 MB/s |
| 6-10 | `LZ5HC_lowest_price` | hash chains, lazy price-based parsing; deeper search per level | 37.05 - 33.45% | 48 - 18 MB/s | ~1200 MB/s |
| 11-12 | `LZ5HC_optimal_price` | optimal parsing over hash-chain matches | 33.45 - 32.79% | 13 - 10 MB/s | ~1130 MB/s |
| 13-15 | `LZ5HC_optimal_price_bt` | optimal parsing over a binary tree of matches | 32.12 - 30.95% | 6 - 2 MB/s | ~1220 MB/s |

Ratio is compressed size as a percentage of the original (lower is better); speeds are
single-thread lzbench figures from one machine (see [Benchmarks](Benchmarks)).

## Picking a level

- **Fastest compression and decompression:** `-1`, which also compresses worst of all
  levels.
- **Balanced:** `-0` or `-4`. Note that `-0` compresses *better* than `-1` to `-3`: those
  three are tuned for speed, not ratio (see [FAQ](FAQ)).
- **Compress once, decompress often:** `-9` to `-12`. Decompression speed hardly
  depends on the level, so a slow level costs only at compression time.
- **Smallest output:** `-13` to `-15`. `-15` needs about 1.1 GB of memory and runs at
  about 2 MB/s.

From `-4` up the ratio improves with every level. `-10` and `-11` land almost on the same
size on Silesia (70.90 MB vs 70.89 MB); `-11` is the first optimal-parsing level and is
slower.

## Parameters and memory

All levels use a 4 MB window (`MAXD_LOG` 22, offsets up to 4 MB - 1). The per-level
parameters are in `lib/lz5common.h` (`LZ5HC_defaultParameters`):

| Level | hashLog | hashLog3 | chain/tree log | searchNum | searchLength | sufficientLength | Tables (approx.) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 13 | - | - | 4 | 7 | - | 32 KB |
| 2 | 13 | - | - | 1 | 7 | - | 32 KB |
| 3 | 14 | - | - | 1 | 6 | - | 64 KB |
| 4 | 13 | 13 | 16 | 1 | 4 | - | 320 KB |
| 5 | 16 | 13 | 16 | 1 | 4 | - | 544 KB |
| 6 | 15 | 13 | 22 | 1 | 4 | - | 16 MB |
| 7 | 17 | 13 | 22 | 1 | 4 | - | 17 MB |
| 8 | 19 | 16 | 22 | 1 | 4 | - | 18 MB |
| 9 | 23 | 16 | 22 | 3 | 4 | - | 48 MB |
| 10 | 23 | 16 | 22 | 8 | 4 | - | 48 MB |
| 11 | 23 | 16 | 22 | 5 | 4 | 24 | 48 MB |
| 12 | 23 | 16 | 22 | 8 | 4 | 64 | 48 MB |
| 13 | 23 | 16 | 23 | 8 | 4 | 64 | 64 MB |
| 14 | 23 | 16 | 23 | 128 | 4 | 64 | 64 MB |
| 15 | 28 | 24 | 23 | 1024 | 4 | 1024 | 1.1 GB |

"Tables" is the hash, 3-byte hash and chain/tree tables (4 bytes per entry), which
dominate an HC context's memory. Levels 1-3 have no chain table at all. On Linux, tables
of 2 MB or more ask for transparent huge pages (`madvise`), which matters for level 15.

`searchLength` is the minimum match length the hash looks for (the format's minimum
match is 3 bytes; the 3-byte hash `hashLog3` finds those). `searchNum` bounds how many
candidates are tried per position, and `sufficientLength` is the match length at which
the optimal parser stops looking further.

## Output stability

Levels 0 and 12-15 write exactly what LZ5 1.5.0 writes. Levels 1-11 write different
streams (the same size or smaller, and decodable by 1.5.0). If you store hashes of
compressed output in tests, regenerate them when you switch from 1.5.0.
