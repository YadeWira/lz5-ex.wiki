# Safety fixes

Defects fixed in lz5-ex. Most are **inherited from LZ5 1.5.0**, so they affect anyone
still using 1.5.0; switching to lz5-ex fixes them without changing the API or the
format. The authoritative list, with details, is
[NEWS](https://github.com/YadeWira/lz5-ex/blob/main/NEWS).

## Fixed in v1.5.1

| Area | Defect | Origin | Covered by |
| --- | --- | --- | --- |
| Decoder | Match offsets were checked by computing `op - offset` and comparing pointers. With the output buffer at a low address the subtraction wraps, the check passes and the decoder reads outside its buffers. Crashed on ARM64 Linux; 1.5.0's decoder crashes on the same input. Now offsets are compared with distances. | 1.5.0 | `test_decode_fuzz` (on ARM64) |
| Decoder | The safe decoder read past the end of its input: copying literals near the end (also on valid streams), on a one-byte input announcing a long literal run, and on an empty input. | 1.5.0 | `test_decode_fuzz` |
| Compression | With `maxDstSize = LZ5_compressBound(n)`, the documented size, levels 9-13 wrote past `dst` on data they expanded (base64: about 4%). Now output checks are skipped only above the real worst case, and a block that does not fit is stored as literals, so compression always succeeds within the bound. | 1.5.0 | `test_bound` |
| Compression | Level 0 wrote up to 3 bytes past a tight `maxDstSize` after a match found by its "test next position" shortcut. | lz5-ex (the shortcut is 1.5.0's) | `test_bound` |
| Compression | `LZ5_compress_destSize` used LZ4's 4-bit length masks instead of LZ5's: it wrote past `targetDstSize` and could produce streams no decoder accepts. | 1.5.0 | `test_destsize` |
| Compression | The optimal parser (levels 11-15) read one byte past the end of the input. | 1.5.0 | ASan runs |
| Dictionaries | Compressing against an external dictionary (`LZ5_loadDictHC`, or non-contiguous blocks with `LZ5_compress_HC_continue`) produced wrong output at levels 6-15 and could crash; indexing a dictionary read up to 4 bytes past it at levels 1-3; the repeat offset leaked across blocks and corrupted levels 11-15. | 1.5.0 | `test_stream` |
| Undefined behaviour | Pointer arithmetic on NULL in the streaming and dictionary functions. | 1.5.0 | UBSan runs |

## Fixed earlier in the fork

Before the v1.5.1 release, the maintenance work the fork started from fixed, among
others: uninitialised HC tables (non-deterministic output, crashes on a recycled heap), an
out-of-bounds write at levels 1-3 through an undefined 32-bit shift, uninitialised
stream and frame contexts, negative sizes reported as success, an inexact output-limit
check for long matches, an overflow in `LZ5F_compressBound` beyond 4G blocks, and several
NULL-pointer arithmetic sites. All are listed under "v1.5.1 (maintenance release)" in NEWS.

## Do I need to recompress my data?

Usually not. Most of these defects either crash, write out of bounds, or produce a
stream that decoders reject; they do not leave you with archives that decode to the
wrong data. The exception is the dictionary/streaming group: if you compressed with
LZ5 1.5.0 at levels 6-15 through `LZ5_loadDictHC` or `LZ5_compress_HC_continue`, verify
that data by decompressing it and comparing with the original (or with a checksum you
stored). `.lz5` frames carry a content checksum by default, so `lz5 -t` detects such
damage in files made by the command line tool.
