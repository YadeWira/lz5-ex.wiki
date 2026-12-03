# Building

Any C compiler with C99 support (gcc, clang, MSVC 2010+). On Linux, BSD or macOS:

```sh
git clone https://github.com/YadeWira/lz5-ex.git
cd lz5-ex
make all             # lib/liblz5.a, lib/liblz5.so and programs/lz5
make -C tests test   # the regression suite
```

Or download the release tarball from the [releases page](https://github.com/YadeWira/lz5-ex/releases)
and run `make all` in it; check it with the `.sha256` file that `make-release.sh` writes
next to the tarball. (Plain `make` builds only the programs; `make all` adds the library.)

## Install

`make install` installs the libraries, the three headers (`lz5.h`, `lz5hc.h`,
`lz5frame.h`), `liblz5.pc` and the `lz5` tool. `PREFIX` (default `/usr/local`) and
`DESTDIR` work as usual:

```sh
make install PREFIX=/usr DESTDIR=/tmp/stage
```

Visual Studio 2010 projects are in `projects/`.

## Using the library in your own project

The library is four C files; you can also compile them into your program:

```sh
cc -O2 -Ilz5-ex/lib myprog.c lz5-ex/lib/lz5.c lz5-ex/lib/lz5hc.c \
   lz5-ex/lib/lz5frame.c lz5-ex/lib/xxhash.c -o myprog
```

`lz5.c` alone is enough for level 0 and decompression; add `lz5hc.c` for levels 1-15, and
`lz5frame.c` + `xxhash.c` for the frame format (`.lz5` files). See [Library API](Library-API).

## Tests

```sh
make -C tests test                                   # 6 suites: HC tables, streaming, fuzzer, bounds, destSize, frame contexts
bash tests/test_cli.sh programs/lz5                  # every command-line option
bash tests/test_cli.sh programs/lz5_32               # same, 32-bit build
tests/test_compat_lz5_15.sh /path/to/lz5-1.5.0/programs/lz5 [corpus]
```

The sanitizer run is the same suite under the flags:

```sh
make -C tests test MOREFLAGS="-g -fsanitize=address,undefined"
```

What each suite covers is in [Testing](Testing).

## 32-bit and ARM64

```sh
make -C programs lz5_32                 # needs a toolchain with -m32 (gcc-multilib)
aarch64-linux-gnu-gcc -static ...       # static ARM64, as the release workflow does
```

The release workflow builds Linux x86_64, i386 and arm64 (static), macOS arm64 and
Windows x64/x86; each binary passes `test_cli.sh` before it is attached. See
[Platforms](Platforms).
