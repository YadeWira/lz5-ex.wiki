# Installing

## Release archives

Every release from v1.5.3 on carries one executable per system, built and tested by the
release workflow before it is attached, plus a `SHA256SUMS` file:

| System | Archive |
| --- | --- |
| Linux x86_64 (static) | `lz5-ex-<version>-linux-x86_64.tar.gz` |
| Linux i386 (static) | `lz5-ex-<version>-linux-i386.tar.gz` |
| Linux arm64 (static) | `lz5-ex-<version>-linux-arm64.tar.gz` |
| macOS Apple Silicon (11+) | `lz5-ex-<version>-macos-arm64.tar.gz` |
| Windows x64 | `lz5-ex-<version>-windows-x64.zip` |
| Windows x86 | `lz5-ex-<version>-windows-x86.zip` |

Each archive holds the `lz5` executable (and `lz5.exe` on Windows), README, NEWS and the
license files; the Unix archives also carry the man page, and the Windows zip names the
licenses `COPYING-programs.txt` and `LICENSE-lib.txt`. No external dependencies. The same
release also has the source tarball `lz5-<version>.tar.gz`.

## Check and install

Download the archive and `SHA256SUMS` into the same directory, then:

```sh
sha256sum -c --ignore-missing SHA256SUMS
tar xzf lz5-ex-1.5.8-linux-x86_64.tar.gz
lz5-ex-1.5.8-linux-x86_64/lz5 -V
```

On macOS, check the hash with `shasum -a 256 -c --ignore-missing SHA256SUMS` (the GNU
`sha256sum` is not installed by default), and the downloaded binary is quarantined by
Gatekeeper. After checking it:

```sh
xattr -d com.apple.quarantine lz5-ex-1.5.8-macos-arm64/lz5
```

On Windows, unzip the archive and run `lz5.exe` from `cmd.exe` or PowerShell; no runtime
or DLL is needed.

To put the tool on `PATH`, copy the executable somewhere in it, or build and run
`make install` (see [Building](Building)).

## Self test

After installing, the binary can check itself:

```sh
lz5 selftest
```

It runs in-memory block, HC and frame round trips and exits 0 when all of them match. A
full smoke test with a file is:

```sh
lz5 a -9 file && lz5 x -c file.lz5 | cmp - file
lz5 t file.lz5
```

Building from source, with the full test suite, is described in [Building](Building).
