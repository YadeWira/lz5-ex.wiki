# Compatibility and format

The rule of the project: **improve what can be improved without breaking compatibility
with LZ5 1.5.0.** Compatibility means interoperability, not identical bytes.

## What is guaranteed

- **Every stream lz5-ex writes decodes with LZ5 1.5.0**, at every level, block or frame.
- **Every stream LZ5 1.5.0 writes decodes with lz5-ex.**
- **Every stream any version of lz5-ex wrote still decodes** with every later version.
- **The API and ABI are 1.5.0's**: same functions and signatures, same header names, same
  `liblz5.so.1`. A program built against LZ5 1.5.0 links against lz5-ex unchanged.
- The block format ([lz5_Block_format.md](https://github.com/YadeWira/lz5-ex/blob/main/lz5_Block_format.md))
  and the frame format ([lz5_Frame_format.md](https://github.com/YadeWira/lz5-ex/blob/main/lz5_Frame_format.md))
  are unchanged.

## What may differ

- **The compressed bytes.** A better parser is allowed to choose different matches. Levels
  0 and 12-15 write byte for byte what 1.5.0 writes; levels 1-11 write different streams:
  smaller over a corpus, though a single file can come out a few percent larger. Do not
  compare compressed output against stored hashes across versions; compare the decompressed
  data.
- **Behaviour on bad input or too small buffers**: where 1.5.0 wrote out of bounds or read
  past its input, lz5-ex returns an error instead.
- **Determinism.** There are no threads: the same input, level and pointer size produce the
  same bytes. 32-bit and 64-bit builds may choose different matches; both outputs are
  valid and interoperable.

## The formats

- **Block format.** A sequence of blocks, each a 4-byte header (literals length, match
  length and the following distance) plus literals and matches. Unchanged since LZ5 1.5.0.
- **Frame format.** A frame header (magic, flags, optional original size, optional
  dictionary ID), blocks of 64 KB to 256 MB, and an optional 4-byte XXH32 content checksum,
  stored by default by the command line tool. Frames can be concatenated and skippable
  frames are skipped. The `.lz5` files lz5 writes are this format.
- **Limits.** Original size is a 64-bit field, stored only with `--content-size`; without
  it the decoder discovers the size as it decodes. Maximum block size is set by the frame
  header (256 MB); the decoder refuses anything larger than its configured maximum.

## Version history

| Version | Format | Notes |
| --- | --- | --- |
| 1.5.1 - 1.5.5 | unchanged from LZ5 1.5.0 | compressed bytes may differ at levels 1-11; every stream still decodes |
| earlier fork | unchanged | maintenance fixes before the first release |

## How it is tested

`tests/test_compat_lz5_15.sh` runs the lz5-ex `lz5` tool against a real LZ5 1.5.0 `lz5`
binary (built from the upstream `v1.5` tag) in both directions, at every level, on
synthetic data and optionally on a corpus:

```sh
tests/test_compat_lz5_15.sh /path/to/lz5-1.5.0/programs/lz5 [corpus-dir]
```

It fails on any interoperability error; byte identity is reported for information only.
The release builds also check 32-bit and 64-bit streams in both directions, and CI runs
the interop script on every push.

## Relationship to Lizard

LZ5 was renamed and continued upstream as [Lizard](https://github.com/inikep/lizard),
which changed the format and the API. lz5-ex does not follow Lizard: it is the
continuation of the LZ5 format and API as they were in 1.5.
