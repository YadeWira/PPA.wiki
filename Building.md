# Building

It needs FreePascal 3.2.2 and a C compiler, gcc or clang, for the same
target. The tests also need Python 3 (the source guard, the selftest check,
the comparisons with Python's zlib) and, for the full suite, ImageMagick's
`convert` (pixels checked against it). The C objects call no library; the
command links only the system's C library (the Linux release builds need
glibc 2.34 or later).

```sh
git clone https://github.com/YadeWira/PPA.git
cd PPA
sh pas/build_c.sh build/c                          # the C part
fpc -O3 -dPPA_FAST -dPJA_FAST -Fupas -Fipas -Fuvendor/pja/pas -Fivendor/pja/pas \
    -Fobuild/c -FUbuild -obuild/ppa pas/ppacli.pas  # the command
pas/lib/build.sh build/lib                         # libppa (ppa.so, ppa.dll, ppa.dylib)
pas/run_tests.sh                                   # every test
```

`build/ppa selftest` then checks the build on the samples inside it.
`PPA_COMMIT=<hash>` in the environment puts the commit in `ppa --version`
and `ppa report` (`.github/test.sh` sets it from git).

The C part is PPA's hot loops: the three pixel models (`ppamodelc.c`,
`ppafastc.c`, `ppastaticc.c`), zlib's match finder and deflate loop
(`ppazlibc.c`), the deflate bit writer (`ppadeflatec.c`), Paeth filtering
(`ppapixc.c`) and what `--version` says about the C (`ppasysc.c`), plus
PJA's C for a JNG's JPEG, built by `vendor/pja/pas/build_c.sh`. Each C
loop has a Pascal reference that gives the same bits; `PPA_NOC=1` or
`--path=pascal` runs the references. The objects call no library and need
no C runtime: `build_c.sh` gives `-O3 -fwrapv -ffp-contract=off
-fno-stack-protector`, `-fno-builtin` with clang or
`-fno-tree-loop-distribute-patterns` with gcc (no loop turned into a call
to `memset`), and `-fno-pic` on 32-bit x86. On Linux, CI checks with `nm`
that no object has an undefined symbol.

`-dPPA_FAST` turns off range and overflow checks in the five hot units
(`ppaarith`, `ppamodel`, `ppafast`, `ppastatic`, `ppazlib`); every other
unit keeps them in every build, and a unit compiled without them does not
compile at all (`pas/ppa.inc`). `-dPJA_FAST` does the same for PJA's
vendored units. The test programs are built without either: the checked
reference.

`CC` picks the C compiler: `gcc`, `clang`, `"gcc -m32"`, or a cross
compiler such as `x86_64-w64-mingw32-gcc` or `i686-w64-mingw32-gcc`. The
release builds use clang on Linux x86-64 and arm64 ("its C is faster, with
the same bytes", `.github/workflows/release.yml`), gcc on Linux x86 and
Windows, and the system's `cc` on macOS.

## 32-bit Linux

`scripts/fpc-i386.sh DIR` installs a 32-bit FreePascal 3.2.2 from Debian's
i386 packages into `DIR` and writes `DIR/fpc`, a wrapper with the unit
paths (it needs `curl` and `dpkg-deb`). Then:

```sh
FPC=/tmp/fpc-i386/fpc CC="gcc -m32" sh .github/test.sh
```

as CI's `linux-x86` job does (with `libc6:i386` and `gcc-multilib`
installed).

## Windows

CI and the releases build on Windows itself: FreePascal 3.2.2's
`win32.and.win64` installer, MSYS2's MinGW-w64 gcc, and `sh .github/test.sh`
under Git Bash with `FPC="fpc -Px86_64"` (or `-Pi386`) and
`CC=/c/msys64/mingw64/bin/gcc` (or `mingw32`). `pas/lib/build.sh` turns a
folder into Windows' `d:/...` form and keeps MSYS from rewriting
FreePascal's `-Fu` arguments.

Cross-compiling libppa from Linux ([doc/LIBRARY.md](https://github.com/YadeWira/PPA/blob/main/doc/LIBRARY.md)):

```sh
CC=x86_64-w64-mingw32-gcc FPC="fpc -Twin64 -Px86_64" pas/lib/build.sh build/w64   # ppa.dll
```

Before 0.1.1 was released, CI's Windows binaries were run in VMs with
7-Zip 25.01: Windows XP SP3 x86, Windows 7 SP1 x86 and x64, Windows 10 x86
and x64 (`ppa selftest`, `a`/`t`/`x` of 40 files, `test_lib`'s 98 checks,
an archive through the 7-Zip plugin). The 40 `.ppa` files made on
Windows 10 x64 and Windows 7 x86 were compared with Linux's: identical. See [[Platforms]].

## libppa and the 7-Zip plugin

`pas/lib/build.sh DIR` builds `DIR/ppa.so` (`ppa.dll`, `ppa.dylib`):
`ppalib.pas`, the C part position-independent, the filter (`ppafilter.c`)
and 7-Zip's interfaces (`ppa7z.c`). `FPC` and `CC` choose the target as
above. `pas/lib/test_lib.c` is its test, in C against `ppa.h`:

```sh
cc -O2 -Ipas/lib pas/lib/test_lib.c -o test_lib build/lib/ppa.so -pthread -Wl,-rpath,build/lib
./test_lib tests/png/* README.md
```

CI runs it on the six platforms, and on Linux x86-64 and Windows x64 also
writes an archive of every sample through a real 7-Zip with the plugin in
its `Codecs` folder and extracts it. See [[Library and 7-Zip|Library-and-7-Zip]].

## The zpaq-std plugin

Not written yet. The plan (versioned codec names, each with its ZPAQL
decoder frozen from the release that publishes it) is in
[doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md#the-zpaq-std-codecs-to-come).
The `vendor/pja/pas/plugin/` files come with PJA's vendored tarball; PPA
does not build them.

## Tests

`pas/run_tests.sh` is the whole suite, layer by layer
([doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md)):

- **source guards**: `pas/collisions.py` (identifiers that clash ignoring
  case), and the 7-Zip plugin's module version against the command's;
- **layer 1**: every sample split into chunks and back byte for byte; every
  bit of the first 512 bytes flipped, and cuts at every length up to 512
  and at 256 more points (`test_png`,
  `test_png_corrupt`);
- **layer 2a**: every zlib stream decoded into its choices and written back
  bit for bit, with the C and the Pascal bit writer; the bytes checked
  against Python's zlib (`tests/zcheck.py`); every bit of each stream's
  first 256 bytes flipped, and cuts (`test_deflate`,
  `test_deflate_corrupt`);
- **layer 2b**: zlib's parameters found for the samples' 16 streams
  (`test_zlib`);
- **layer 3**: every image unfiltered and filtered again, C and Pascal; the
  pixels checked against ImageMagick (`test_pixels`, `tests/pxcheck.py`);
- **layers 4 and 5**: the arithmetic coder (`test_arith`); the three models
  code and decode every image, and the C loops give the same streams as
  their Pascal references (`measure_model`, `measure_fast`,
  `measure_static`, each run twice, once with `PPA_NOC=1`);
- **layer 6**: every file through the codec, also with 4 KB bands decoded
  last first, with `--max`, and with each deflate stream rebuilt in
  segments on 4 threads (`test_codec` with `PPA_TEST_*` settings);
- **layer 7**: BLAKE3 against the official vectors (`test_blake3`,
  `pas/tests/kat.txt`); the `.ppa` file and its damaged variants, in the
  checked build and in a release build (`test_format`); the command
  (`pas/tests/cli.sh`: every sample back, `-f`, `-n`, `list`, `t`, `info`,
  `report`, `selftest`, `--json`, `--stats`, exit statuses, `--keep-corrupt`,
  `--clean-temps`, and the 0.1.0 files of `tests/ppa1/`); and
  `tools/gen_selftest.py --check`, which fails if the samples inside the
  binary no longer match the code.

`PNG_CORPUS=dir1:dir2 pas/run_tests.sh` adds round trips of layers 1, 2a,
3, 5 (the fast and static models) and 6 over your own files. Each test demands its own minimum number of cases, so
one that runs none is not green.

`.github/test.sh` is the shorter check every CI platform runs: the C part
(with the `nm` check on Linux), the release command through `cli.sh`, the
damaged `.ppa` files through the release build, libppa and `test_lib` (and
7-Zip where there is one of the library's word size), and the layer tests
on the samples. It writes `hash.txt`, a hash of everything those tests
found (zlib's parameters, the models' streams, every `.ppa`); CI's last job
demands the same hash from all six platforms. Linux x86-64 also runs the
full `pas/run_tests.sh`.

The samples in `tests/png/` are synthetic and small;
`python3 tests/mkpng.py tests/png` makes them again, the same bytes (it
needs ImageMagick's `convert`); [tests/README.md](https://github.com/YadeWira/PPA/blob/main/tests/README.md)
says what each holds.

[[FreePascal pitfalls|FreePascal-pitfalls]] lists the traps found along the way.
