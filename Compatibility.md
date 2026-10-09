# Compatibility with LZ5 1.5.0

The rule of the project: **improve what can be improved without breaking compatibility
with LZ5 1.5.0.** Compatibility means interoperability, not identical bytes.

## What is guaranteed

- **Every stream lz5-ex writes decodes with LZ5 1.5.0**, at every level, block or frame.
- **Every stream LZ5 1.5.0 writes decodes with lz5-ex.**
- **The API and ABI are 1.5.0's**: same functions and signatures, same header names, same
  `liblz5.so.1`. A program built against LZ5 1.5.0 links against lz5-ex unchanged.
- The block format ([lz5_Block_format.md](https://github.com/YadeWira/lz5-ex/blob/main/lz5_Block_format.md))
  and the frame format ([lz5_Frame_format.md](https://github.com/YadeWira/lz5-ex/blob/main/lz5_Frame_format.md))
  are unchanged.

## What may differ

- **The compressed bytes.** A better parser is allowed to choose different matches.
  In v1.5.1, levels 0 and 12-15 write byte for byte what 1.5.0 writes; levels 1-11
  write different streams: smaller over a corpus, though a single file can come out a
  few percent larger.
  Do not compare compressed output against stored hashes across versions; compare the
  decompressed data.
- **Behaviour on bad input or too small buffers**: where 1.5.0 wrote out of bounds or read
  past its input, lz5-ex returns an error (0 or a negative value) instead.

## How it is tested

`tests/test_compat_lz5_15.sh` runs the lz5-ex `lz5` tool against a real LZ5 1.5.0 `lz5`
binary (built from the upstream `v1.5` tag) in both directions, at every level, on
synthetic data and optionally on a corpus:

```sh
tests/test_compat_lz5_15.sh /path/to/lz5-1.5.0/programs/lz5 [corpus-dir]
```

It fails on any interoperability error; byte identity is reported for information only.
For v1.5.1 on the Silesia files it gave 176 cases, 0 interoperability failures.

## Relationship to Lizard

LZ5 was renamed and continued upstream as [Lizard](https://github.com/inikep/lizard),
which changed the format and the API. lz5-ex does not follow Lizard: it is the
continuation of the LZ5 format and API as they were in 1.5.
