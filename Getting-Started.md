# Getting started

## Download a binary

From v1.5.3 on, every release has the `lz5` program ready to run, built and checked by
CI (`.github/workflows/release.yml`), with a `SHA256SUMS` file:

| System | Archive |
|---|---|
| Linux x86_64, i386, arm64 (static) | `lz5-ex-<version>-linux-<arch>.tar.gz` |
| macOS Apple Silicon (11+), Intel (10.13+) | `lz5-ex-<version>-macos-<arch>.tar.gz` |
| Windows x64, x86 (no runtime needed) | `lz5-ex-<version>-windows-<arch>.zip` |

Each binary passes `tests/test_cli.sh` on its own system before it is attached.

## Build

Any C compiler with C99 support (gcc, clang, MSVC 2010+). On Linux, BSD or macOS:

```sh
git clone https://github.com/YadeWira/lz5-ex.git
cd lz5-ex
make                 # lib/liblz5.a, lib/liblz5.so and programs/lz5
make -C tests test   # the regression tests
```

Or download the release tarball from the
[releases page](https://github.com/YadeWira/lz5-ex/releases) and run `make` in it; check
it with the `.sha256` file that `make-release.sh` writes next to the tarball.

`make install` installs the libraries, the three headers (`lz5.h`, `lz5hc.h`,
`lz5frame.h`), `liblz5.pc` and the `lz5` tool. `PREFIX` (default `/usr/local`) and
`DESTDIR` work as usual:

```sh
make install PREFIX=/usr DESTDIR=/tmp/stage
```

Visual Studio 2010 projects are in `projects/`.

### Using it in your own project

The library is four C files; you can also just compile them into your program:

```sh
cc -O2 -Ilz5-ex/lib myprog.c lz5-ex/lib/lz5.c lz5-ex/lib/lz5hc.c \
   lz5-ex/lib/lz5frame.c lz5-ex/lib/xxhash.c -o myprog
```

`lz5.c` alone is enough for level 0 and decompression; add `lz5hc.c` for levels 1-15,
and `lz5frame.c` + `xxhash.c` for the frame format (`.lz5` files).

## The `lz5` command line

```sh
lz5 file                 # compress to file.lz5 at -0
lz5 -9 file              # level 9 (any of -0 ... -15)
lz5 -d file.lz5          # decompress to file
lz5 -t file.lz5          # test integrity
tar cf - dir | lz5 -12 > dir.tar.lz5
lz5 -b -6 file           # benchmark a level in memory
```

Useful options:

| Option | Meaning |
| --- | --- |
| `-0` ... `-15` | compression level (default `-0`); see [Compression levels](Compression-Levels) |
| `-d` / `-z` | force decompression / compression |
| `-c` | write to standard output |
| `-f` | overwrite the output without asking |
| `-m` | several input files, automatic output names |
| `-B1` ... `-B7` | block size 64 KB, 256 KB, 1 MB, 4 MB (default), 16 MB, 64 MB, 256 MB |
| `--no-frame-crc` | omit the content checksum |
| `--content-size` | store the original size in the frame header |
| `-v` / `-q` | verbose / quiet |

Files are in the LZ5 frame format, so `.lz5` files made by lz5-ex open with LZ5 1.5.0's
`lz5` and the other way round.
