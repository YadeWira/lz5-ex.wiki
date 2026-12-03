# Using lz5

`programs/lz5` compresses and decompresses files and streams in the LZ5 frame format.
The 32-bit build takes the same options.

## Commands

| Command | What it does |
| --- | --- |
| `lz5 a FILE...` | compress (alias of `-z`) |
| `lz5 x FILE...` | decompress (alias of `-d`) |
| `lz5 t FILE...` | decode and verify; write nothing |
| `lz5 list FILE...` | one line per frame: original size (if stored), compressed size, block size, CRC; `--json` |
| `lz5 info FILE...` | describe a file, or say `not an LZ5 stream` with exit 0; `--json` |
| `lz5 bench FILE...` | benchmark (same as `-b`) |
| `lz5 selftest` | in-memory block, HC and frame round trips |
| `lz5 --version`, `-V` | version, compiler, system and architecture |

The first bare argument equal to a command is the command; a file with that name is `./a`
or comes after `--`. Put the command before options that take a separate value (`-o out`).

```sh
lz5 a -9 file                  # file.lz5
lz5 x file.lz5                 # file
lz5 t file.lz5                 # verify, write nothing
lz5 list --json file.lz5       # one JSON object per frame
lz5 info /etc/hostname         # "not an LZ5 stream", exit 0
lz5 a -m --output-dir out a b  # out/a.lz5, out/b.lz5
lz5 selftest
```

## Options

| Option | Meaning |
| --- | --- |
| `-0` ... `-15` | compression level (default `-0`); above 15 acts as 15 |
| `-d`, `-z` | force decompression / compression |
| `-t` | decode and verify; write nothing |
| `-f`, `--force` / `--no-force` | overwrite an existing output / undo |
| `-o FILE` | exact output path |
| `--output-dir=DIR` | automatic output names inside DIR |
| `-c`, `--stdout` | write to standard output; `-` reads stdin |
| `-m`, `--multiple` | several input files, automatic names |
| `-B#` | block size 1..7 = 64 KB, 256 KB, 1 MB, 4 MB (default), 16 MB, 64 MB, 256 MB |
| `--no-frame-crc` / `--frame-crc` | omit / store the content checksum (stored by default) |
| `--content-size` / `--no-content-size` | store the original size in the frame |
| `--[no-]sparse` | sparse output on files (default on) |
| `--verify` / `--no-verify` | verify before publishing (default on for file outputs) |
| `--verify-max=SIZE` | limit for `--verify` with `--stdout` (default 64 MB) |
| `--max-output=SIZE`, `--max-memory=SIZE` | decode limits |
| `-n`, `--dry-run` | show what would be done, write nothing |
| `--clean-temps` | remove this program's temporaries older than 1 hour |
| `--no-sync` | skip fsync and directory sync |
| `--color=auto\|always\|never`, `--progress=auto\|always\|never`, `--no-progress` | presentation |
| `-v`, `-q` (`-qq`) | verbose, quiet (errors too) |
| `-b` / `-i#` | benchmark / iterations |
| `-k`, `--keep` | accepted for xz compatibility; the source is always kept |

Sizes accept `K`, `M`, `G` (1024-based). New options take `=` or a space; glued forms are
refused, while upstream flags such as `-19` and `-B4` keep their old form.

## Output names and pipes

With one name, an output file is derived only when standard output is a terminal (`file` →
`file.lz5`, `file.lz5` → `file`); when stdout is redirected or piped, the data goes to
stdout. With two names, the second is the exact output path. `--output-dir` forces an
automatic name inside the directory; `-o` sets the exact path and cannot be combined
with `-m`.

## Guarantees

- **`a` verifies before publishing** a file output: it decodes its temporary and compares
  it with the source, and only then renames it into place. The source must be a seekable
  file; with `--stdout`, verification is off unless `--verify` is given, which buffers up
  to `--verify-max` (exit 2 if it does not fit). `--no-verify` turns it off.
- **`x` and `t`** check the declared content size against `--max-output`, the block size
  against `--max-memory`, the decode, and the XXH32 content checksum when present.
- **The output is never the input**, also with `-f`, through a symlink, a hard link, or
  stdin redirected from the output.
- **Atomic writes**: temporary in the same directory, fsync/`_commit`, rename, directory
  sync. A failed or interrupted run leaves at most `<output>.tmp.XXXXXX`; the temporary is
  removed on a signal. With `-c` there is no temporary and no rename.
- **Several files**: a failure does not stop the run; lz5 continues and exits 1 at the end.
  A directory as input, or a missing input, is an error.
- Without `-f` an existing output is kept: lz5 asks only when stdin is a terminal, and
  refuses otherwise (exit 11). A broken pipe ends with 141.

## Exit status

0 success; 1 a file failed or a legacy usage error; 2 usage error of the common commands;
3 internal error or failed `selftest`; 11/12 an existing output was kept; 13 cannot open
the output; 30-38 compression and write errors; 40-44 frame header errors (44: not an LZ5
stream); 50 pass-through write error; 60-67 decompression or stream errors (67: unfinished
stream); 69-75 decoded-block write or sparse-seek errors; 128 + signal when killed (130
Ctrl+C, 141 broken pipe). Codes 11-75 are the existing modes' and are kept in the
`a`/`x`/`t` aliases. The full reference is
[doc/CLI.md](https://github.com/YadeWira/lz5-ex/blob/main/doc/CLI.md).

## Determinism

There is no multithreading: the same input, level and pointer size give the same bytes.
32-bit and 64-bit builds may choose different matches; both are valid and interoperable.
