# Library API

The API is LZ5 1.5.0's, unchanged: the same functions, the same names, the same
behaviour. Three headers:

| Header | Source | What it gives you |
| --- | --- | --- |
| `lz5.h` | `lz5.c` | level 0 compression, all decompression, streaming at level 0 |
| `lz5hc.h` | `lz5hc.c` | levels 1-15, streaming at those levels |
| `lz5frame.h` | `lz5frame.c`, `xxhash.c` | the frame format (`.lz5` files): headers, checksums, blocks |

Use the **block** functions when you store sizes yourself (a container format, a
database page, a network message). Use the **frame** functions when you want
self-describing data that the `lz5` tool can read.

## Block compression

```c
int LZ5_compressBound(int inputSize);
int LZ5_compress_default(const char* src, char* dst, int srcSize, int maxDstSize);              /* level 0 */
int LZ5_compress_fast(const char* src, char* dst, int srcSize, int maxDstSize, int acceleration);
int LZ5_compress_HC(const char* src, char* dst, int srcSize, int maxDstSize, int level);        /* 1-15 */
int LZ5_compress_destSize(const char* src, char* dst, int* srcSizePtr, int targetDstSize);
```

All return the compressed size, or 0 if the output did not fit in `maxDstSize`.

- **With `maxDstSize >= LZ5_compressBound(srcSize)` compression always succeeds**, at
  every level. In 1.5.0 this promise was broken for some data at levels 9-13; lz5-ex
  stores a block that would not fit as literals instead (see [Safety and robustness](Safety-and-robustness)).
- With a smaller `maxDstSize` the result may be 0, but nothing is ever written past
  `maxDstSize`.
- `acceleration` > 1 trades ratio for speed at level 0 (1 = default).
- `LZ5_compress_destSize` fills `dst` with as much input as fits in `targetDstSize`
  bytes and writes the amount it consumed to `*srcSizePtr`.
- `LZ5_compress_HC` with level 0 uses the HC default (level 6), not the fast
  compressor.
- The `_extState` / `_withStateHC` variants let you supply the state memory
  (`LZ5_sizeofState()`, `LZ5_sizeofStateHC()`), to avoid an allocation per call.
- `srcSize` is limited to `LZ5_MAX_INPUT_SIZE` (about 2 GB). Negative sizes are
  rejected.

## Block decompression

```c
int LZ5_decompress_safe(const char* src, char* dst, int compressedSize, int maxDecompressedSize);
int LZ5_decompress_safe_partial(const char* src, char* dst, int compressedSize,
                                int targetOutputSize, int maxDecompressedSize);
int LZ5_decompress_fast(const char* src, char* dst, int originalSize);
```

- `LZ5_decompress_safe` returns the decompressed size, or a negative number for a
  damaged stream. It never reads outside `src[0 .. compressedSize-1]` and never writes
  outside `dst[0 .. maxDecompressedSize-1]`, whatever the input. **Use it for any data
  you did not just produce yourself.**
- `LZ5_decompress_fast` trusts the stream and only takes the original size. It is not
  protected against malicious input; prefer `_safe`.
- `_safe_partial` stops once `targetOutputSize` bytes are decoded.

## Streaming (linked blocks)

Compress successive blocks so that each one can refer back to the previous ones (up to
the 4 MB window). Decompression must then see the blocks in the same order.

```c
LZ5_streamHC_t* s = LZ5_createStreamHC(9);            /* the level is fixed per stream */
LZ5_loadDictHC(s, dict, dictSize);                     /* optional: start from a dictionary */
n = LZ5_compress_HC_continue(s, block, dst, blockSize, dstCapacity);
LZ5_saveDictHC(s, safeBuffer, 4 << 20);                /* if the previous input will move */
LZ5_freeStreamHC(s);
```

Level 0 has the same set: `LZ5_createStream`, `LZ5_loadDict`,
`LZ5_compress_fast_continue`, `LZ5_saveDict`, `LZ5_freeStream`. On the decoding side:

```c
LZ5_streamDecode_t* d = LZ5_createStreamDecode();
LZ5_setStreamDecode(d, dict, dictSize);                /* the same dictionary, if any */
n = LZ5_decompress_safe_continue(d, src, dst, srcSize, dstCapacity);
LZ5_freeStreamDecode(d);
```

or, for a single block compressed against a dictionary,
`LZ5_decompress_safe_usingDict(src, dst, srcSize, dstCapacity, dict, dictSize)`.

The previous input blocks (and the dictionary) must stay in memory, unmodified, while
the stream uses them; `LZ5_saveDict*` copies the last part of the history into a buffer
you own when that is not the case. Dictionaries longer than 4 MB are cut to their last
4 MB.

Compressing against an external dictionary (`LZ5_loadDictHC`, or blocks that are not
contiguous in memory) produced wrong output at levels 6-15 in LZ5 1.5.0; that is fixed in
lz5-ex.

## Frame format

```c
size_t LZ5F_compressFrameBound(size_t srcSize, const LZ5F_preferences_t* prefs);
size_t LZ5F_compressFrame(void* dst, size_t dstCapacity, const void* src, size_t srcSize,
                          const LZ5F_preferences_t* prefs);   /* prefs may be NULL */
```

For data that does not fit in memory at once, use a compression context:
`LZ5F_createCompressionContext`, `LZ5F_compressBegin`, `LZ5F_compressUpdate` (call as
often as needed), `LZ5F_compressEnd`, `LZ5F_freeCompressionContext`. Decompression:
`LZ5F_createDecompressionContext`, then `LZ5F_decompress` in a loop until it returns 0.
Every `size_t` result must be checked with `LZ5F_isError()`; `LZ5F_getErrorName()`
describes it.

`LZ5F_preferences_t` holds the compression level (`compressionLevel`), the block size,
whether blocks are linked, the content checksum and the optional content size. The
format itself is specified in
[lz5_Frame_format.md](https://github.com/YadeWira/lz5-ex/blob/main/lz5_Frame_format.md).

## Example

A complete block round trip:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "lz5.h"
#include "lz5hc.h"

int main(void)
{
    const char* const src = "lz5-ex lz5-ex lz5-ex: the same API, the same format, faster.";
    const int srcSize = (int)strlen(src) + 1;
    const int bound = LZ5_compressBound(srcSize);
    char* const comp = malloc((size_t)bound);
    char* const back = malloc((size_t)srcSize);
    int cSize, dSize;

    if (!comp || !back) return 1;
    cSize = LZ5_compress_HC(src, comp, srcSize, bound, 9);       /* level 1-15; LZ5_compress_default() for -0 */
    if (cSize <= 0) return 1;
    dSize = LZ5_decompress_safe(comp, back, cSize, srcSize);     /* negative on a damaged stream */
    if (dSize != srcSize || memcmp(src, back, (size_t)srcSize)) return 1;
    printf("%d -> %d bytes, round trip OK\n", srcSize, cSize);
    free(comp); free(back);
    return 0;
}
```

```sh
cc -O2 -Ilz5-ex/lib example.c lz5-ex/lib/lz5.c lz5-ex/lib/lz5hc.c -o example
```

## Version

`LZ5_VERSION` is `"v1.5.4"`, `LZ5_VERSION_NUMBER` is 10504, and `LZ5_versionNumber()`
returns the number the library was built with. The shared library is `liblz5.so.1`, as
in LZ5 1.5.0.
