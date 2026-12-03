# Using lz5

`programs/lz5` compresses and decompresses files and streams in the LZ5 frame format.
The 32-bit build (`lz5_32`) takes the same options.

## Usage

```
lz5 [options] [input [output]]
```

With one name an output file is derived only when standard output is a terminal (`file` →
`file.lz5`, `file.lz5` → `file`); when stdout is redirected or piped, the data goes to
stdout instead. With two names, the second is the exact output path. `-` (or
`stdin`/`stdout`) selects standard input or output; with no name lz5 reads stdin and
writes stdout.

```sh
lz5 -9 file                  # file.lz5
lz5 -d file.lz5              # file
lz5 -t file.lz5              # verify, write nothing
lz5 -c -12 file > file.lz5   # to standard output
tar cf - dir | lz5 -12 > dir.tar.lz5
lz5 -m -9 a.txt b.txt        # a.txt.lz5, b.txt.lz5
```

## Options

| Option | Meaning |
| --- | --- |
| `-0` ... `-15` | compression level (default `-0`); above 15 acts as 15 |
| `-d`, `--decompress`, `--uncompress` | decompress (default for a `.lz5` name) |
| `-z`, `--compress` | force compression, even for a `.lz5` input |
| `-t`, `--test` | decompress in memory and verify; write nothing |
| `-f`, `--force` | overwrite an existing output without asking; `--no-force` undoes it |
| `-c`, `--stdout`, `--to-stdout` | write to standard output |
| `-m`, `--multiple` | several input files, each to its automatic name |
| `-B#` | block size 1..7 = 64 KB, 256 KB, 1 MB, 4 MB (default), 16 MB, 64 MB, 256 MB |
| `-k`, `--keep` | accepted for xz/lzma compatibility; the source is always kept |
| `--no-frame-crc`, `--frame-crc` | do not store / store the frame checksum (stored by default) |
| `--content-size`, `--no-content-size` | store the original size in the frame header |
| `--[no-]sparse` | sparse output on files (default on; always off on stdout) |
| `-v`, `--verbose` | verbose messages |
| `-q`, `--quiet` | suppress warnings; `-qq` also suppresses errors |
| `-b` | benchmark the input files; `-i#` sets the iterations (1..9) |
| `-V`, `--version` | version and exit |
| `-h`, `-H` | short and long help |

`lz5 -d -f` copies data that is not an LZ5 frame through unchanged. `-t` never copies: it
rejects anything that is not an LZ5 frame.

## Files, pipes and safety

- **The output is never the input.** Refused with exit 1, also with `-f`, and also when the
  output is a symlink or hard link to the input, or standard input is redirected from it.
- **Atomic writes.** A file output goes to a temporary in the same directory, is flushed,
  synced and renamed into place. An interrupted or failed run leaves at most a
  `<output>.tmp.XXXXXX`, never a truncated final file; the temporary is removed on a
  signal. With `-c`/stdout there is no temporary and no rename.
- Without `-f` an existing output is kept: lz5 asks only when stdin is a terminal, and
  refuses otherwise (exit 11). With `-f` it is replaced only after the new output was
  written successfully.
- A broken pipe ends with signal 13 (status 141).

## Exit status

0 success; 1 a file could not be processed, a usage error, or the output is the input;
11/12 an existing output was kept; 13 cannot open the output; 30-38 compression and write
errors; 40-44 frame header errors (44: not an LZ5 stream); 50 pass-through write error;
60-67 decompression or stream errors (67: unfinished stream); 69-75 decoded-block write or
sparse-seek errors; 128 + signal when killed (130 Ctrl+C, 141 broken pipe).

Codes 11-75 are the numbers the existing modes have always used and are kept for
compatibility. The reference with the full list is
[doc/CLI.md](https://github.com/YadeWira/lz5-ex/blob/main/doc/CLI.md).

The common c-ex commands (`a`, `x`, `t`, `list`, `info`, `bench`, `selftest`) arrive with
the next version; they will be aliases and additions, not replacements, and will not
change the codes above. `--version` and `--decompress`/`--compress` already work.
