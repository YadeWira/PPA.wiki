# Source layout

The codec is built in layers, each with its own unit and its own test
([doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md)).
Pascal is the reference: every C loop has a Pascal version that gives the
same bits, and the suite demands it (`PPA_NOC=1` runs the Pascal ones).

## `pas/`: the codec and the command

| | |
|---|---|
| `pas/ppa.inc` | the options every unit includes; range and overflow checks mandatory (a unit without them does not compile) |
| `pas/ppapng.pas` | layer 1: a file of the PNG family (PNG, APNG, MNG, JNG) ↔ its chunks and one data stream per image, byte for byte |
| `pas/ppadeflate.pas`, `pas/ppadeflatec.c` | layer 2a: a zlib stream (or a CgBI PNG's bare deflate) ↔ its bytes and every choice its encoder made, bit for bit; the C writes a block's tokens as bits |
| `pas/ppazlib.pas`, `pas/ppazlibc.c` | layer 2b: zlib 1.3's deflate choices, ported from `deflate.c` and `trees.c`, so a stream zlib wrote is told by its four parameters; the C has `longest_match` and the deflate loop; the parallel rebuild of one stream in segments |
| `pas/ppaminiz.pas`, `pas/ppaminizc.c` | layer 2b: miniz's deflate choices (1.14 and 3.0.2, `tdefl`), ported, so a stream miniz wrote is told by its flags (recipe kind 2, since 0.3.0); the C has the parse |
| `pas/ppalibdeflate.pas`, `pas/ppaldfc.c` | layer 2b: libdeflate's own compressor (`vendor/libdeflate`, unmodified), built with no C runtime, so a stream libdeflate or oxipng wrote is told by its level (recipe kind 2's encoder 2, codec stream version 4, since 0.4.0) |
| `pas/ppazopfli.pas`, `pas/ppazopc.c` | layer 2b: zopfli's own deflate (`vendor/zopfli`, unmodified), built with no C runtime and the same bits everywhere (SSE2 doubles, its own correctly rounded log, its own setjmp on arm64), so a stream zopflipng or advpng `-z4` wrote is told by its iterations (recipe kind 2's encoder 3, codec stream version 5, since 0.5.0), and oxipng `--zopfli`'s by variant 1, the Rust port's optimal pass written again here (version 6, since 0.6.0) |
| `pas/ppamemc.c` | `memcpy`, `memmove`, `memset` and `memcmp` for the C that is not PPA's own (libdeflate's, zopfli's), linked once |
| `pas/ppacorr.pas`, `pas/ppacorrc.c` | layer 2b: recipe kind 3 (since 0.3.0), a zlib-like predictor that follows the stream's own parse and the corrections where the stream parts from it, and the tree builders of other encoders (libdeflate, miniz, zopfli); the C has the hash chains and the match search |
| `pas/ppapreflate.pas` | layer 2 as one stream's API, nothing of PNG in it (for PDA's and PRA's deflate streams too): a deflate stream ↔ its bytes and a recipe (kinds 0 to 3: zlib's parameters, zlib's flushes, miniz's flags, a predictor and its corrections), the search, the recipe's bytes, the rebuild |
| `pas/ppadeflctx.pas` | libppa's `ppa_deflate_*` (since 0.7.0): a context per thread over `ppapreflate` (the cap, zlib's tables, the last stream's recipe tried first), a recipe's version byte, `consumed` |
| `pas/ppapixels.pas`, `pas/ppapixc.c` | layer 3: filtered scanlines ↔ each line's filter and the image's bytes, Adam7 pass by pass; the C does Paeth filtering |
| `pas/ppaarith.pas` | layer 4: PJA's binary arithmetic coder, the adaptive counters, stretch/squash and the mixing, integers only |
| `pas/ppamodel.pas`, `pas/ppamodelc.c` | layer 5, the slow model: each byte bit by bit, eight contexts, a match model, two weight sets, an APM (what `--max` takes for every image) |
| `pas/ppafast.pas`, `pas/ppafastc.c` | layer 5, the fast model for 8-bit images: eight predictors blended by their errors, the residual in a few binary decisions, a match model |
| `pas/ppastatic.pas`, `pas/ppastaticc.c` | layer 5, the static model for 8-bit images: LOCO-I's MED, 320 contexts (stream version 2), rANS with each band's frequencies sent first |
| `pas/ppacodec.pas` | layer 6: a file ↔ the codec stream (one version byte, the structure, each image stream as an image or as bytes, bands in parallel, a JNG's JPEG through PJA's codec); verified when compressing |
| `pas/ppaformat.pas` | layer 7: the `.ppa` file (header, original size, BLAKE3-128, extension), the writer and the reader with the same limits |
| `pas/ppacrc.pas` | CRC-32 and Adler-32 |
| `pas/ppafs.pas` | writing an output: no links followed, a temporary flushed and then renamed, the signals that delete temporaries, `--clean-temps` (PJA's `pjafs.pas`) |
| `pas/ppacli.pas` | the `ppa` command: `a`, `x`, `list`, `t`, `info`, `report`, `bench`, `selftest`; jobs, threads shared out by size, the thread that flushes outputs |
| `pas/ppainfo.pas` | `ppa info`, and the structure in `report` and `--json`: a file's chunks and image streams, or a `.ppa`'s descriptor, without printing pixels or metadata contents |
| `pas/ppaconsole.pas` | what PPA prints, in UTF-8 on every system (PJA's `pjaconsole`) |
| `pas/ppareport.pas` | `ppa report`: the plain-text report and the link that opens a GitHub issue |
| `pas/ppasysinfo.pas`, `pas/ppasysc.c` | `--version` and `--path`: version, commit, compilers, target, system, processor, the code path (C or Pascal); the C says its compiler and vector code |
| `pas/ppabench.pas` | `ppa bench`: the best of N runs of `a`, `a --no-verify` and `x`, in a temporary folder |
| `pas/ppaselftest.pas`, `pas/ppaselftest.inc` | `ppa selftest`: the 11 samples inside the binary (the `.inc`, written by `tools/gen_selftest.py`), on both code paths, 1 and 2 threads, each `.ppa` checked by size and hash |
| `pas/ppastage.pas` | the per-thread stage clock behind `--stats` and `bench` |
| `pas/ppathreads.pas` | a parallel for on up to N threads; gives back PJA's per-thread models as each thread ends |
| `pas/ppajoin.pas` | a thread join by event (FreePascal's `WaitFor` naps 100 ms on Unix) |
| `pas/ppacpu.pas` | the processor count (FreePascal's is 1 on Unix; PJA's code) |
| `pas/ppaheap.pas` | the process heap for the Windows library, with 16 bytes after every block (PJA's code, plus the Windows XP fix of 0.1.1) |
| `pas/build_c.sh` | builds the C part (PPA's and PJA's) as objects for FreePascal to link |
| `pas/run_tests.sh` | the whole test suite, layer by layer |
| `pas/collisions.py` | stops the suite on identifiers that clash ignoring case (from PJA) |

## `pas/lib/`: libppa and the 7-Zip plugin

| | |
|---|---|
| `pas/lib/ppa.h` | the C interface: `ppa_compress`, `ppa_decompress`, `ppa_filter_encode`, `ppa_filter_decode`, `ppa_free`, `ppa_version`, return codes 0 to 7 |
| `pas/lib/ppalib.pas` | the library: its exports, the filter's thread pool, no exception across the C boundary, the command's test settings reset at load |
| `pas/lib/ppafilter.c` | the filter (`PPAF` version 1): PNG, MNG and JNG files found in a stream of any bytes by signature and chunk walk, every other byte passed through |
| `pas/lib/ppa7z.c` | 7-Zip's COM interfaces in plain C: method `PPA`, experimental ID `03 7F 11` |
| `pas/lib/test_lib.c` | the library's test in C, the way an archiver uses it (98 checks in 0.1.1) |
| `pas/lib/build.sh` | builds `ppa.so`, `ppa.dll` or `ppa.dylib` |

## `pas/tests/`: the test programs

| | |
|---|---|
| `test_png.pas`, `test_png_corrupt.pas` | layer 1: every file back byte for byte; every bit of the first N bytes flipped and every cut |
| `test_deflate.pas`, `test_deflate_corrupt.pas` | layer 2a: every zlib stream back bit for bit (`-dump` for `tests/zcheck.py`); under damage |
| `test_zlib.pas` | layer 2b: the zlib parameters of each stream, and the same bits from the predicted choices |
| `test_pixels.pas` | layer 3: every image unfiltered and filtered back (`-dump` for `tests/pxcheck.py`) |
| `test_arith.pas` | layer 4: the coder gives back every bit at any probability; the tables are sane |
| `measure_model.pas`, `measure_fast.pas`, `measure_static.pas` | layer 5: each model codes and decodes every image, with sizes and a CRC of the streams (compared between C and Pascal) |
| `test_codec.pas` | layer 6: every file compressed, verified, decompressed and compared |
| `test_blake3.pas`, `kat.txt` | BLAKE3 against the official implementation's vectors (sizes 0 to 1 MiB) |
| `test_format.pas` | layer 7: every sample packed and unpacked, then damaged: refused or the very original, never another file |
| `cli.sh` | the command, end to end, and the 0.1.0 files of `tests/ppa1/` |
| `measure_parse.pas`, `measure_phases.pas` | measurements, not tests: what a zlib parse would cost to store; how long each phase takes on a file |

## `tests/`, `tools/`, `scripts/`, `vendor/`

| | |
|---|---|
| `tests/png/` | 14 synthetic samples: RGB 8 and 16, RGBA 8, gray 8 and 1 bit, a palette, Adam7, cut IDATs, a wrong CRC and bytes after IEND, a file cut short, an APNG, two JNG, an MNG ([tests/README.md](https://github.com/YadeWira/PPA/blob/main/tests/README.md)) |
| `tests/mkpng.py` | makes `tests/png/` again, the same bytes (needs ImageMagick) |
| `tests/ppa1/` | six `.ppa` files PPA 0.1.0 wrote (stream version 1): every later build must extract them |
| `tests/zcheck.py` | layer 2a's decoded bytes against Python's zlib |
| `tests/pxcheck.py` | layer 3's unfiltered pixels against ImageMagick |
| `tools/gen_selftest.py` | writes `pas/ppaselftest.inc`; `--check` fails when it no longer matches the code |
| `tools/bench/vs.py` | the benchmark against packPNG and precomp, one file at a time |
| `tools/bench/arch.sh` | the benchmark against archivers, one archive per set |
| `tools/bench/mkgen.py` | makes the "generated" benchmark set (zlib levels, filters and strategies, colour types, optipng, oxipng) |
| `scripts/fpc-i386.sh` | installs a 32-bit FreePascal from Debian's packages, for CI's `linux-x86` job |
| `vendor/pja/` | PJA 0.9.13's vendor tarball, unmodified (sha256 in `VERSION.txt`): its codec for a JNG's JPEG (`pjacodec`, `pjajpeg`, `pjamodel`, the version 7 model in `pjav7.pas` and `pjav7c.c`, `pjasysc.c`, its `build_c.sh`; BLAKE3 is pBLAKE3's `pjablake3.pas` and `b3chunks.c`, which PPA uses too); `plugin/` is PJA's zpaq-std plugin, which PPA does not build. Not patched here: a new PJA release replaces the folder |
| `vendor/libdeflate/` | libdeflate 1.26's compressor (`lib/deflate_compress.c` and the headers it includes), from its release tarball, unmodified (sha256 in `VERSION.txt`), for recipe kind 2's encoder 2 (since 0.4.0) |
| `vendor/zopfli/` | zopfli 1.0.3's deflate (`src/zopfli`, without its containers and command), from its release tarball, unmodified (sha256 in `VERSION.txt`), for recipe kind 2's encoder 3 (since 0.5.0) |

## Elsewhere

| | |
|---|---|
| `README.md`, `LICENSE` | the overview, and the MIT license |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | the form a GitHub issue opens with |
| `doc/` | `CODEC.md` (the layers, the models, every measurement), `FORMAT.md`, `CLI.md`, `STABILITY.md`, `LIBRARY.md` |
| `.github/test.sh` | the check every CI platform runs, and `hash.txt`, compared across the six |
| `.github/workflows/ci.yml`, `release.yml` | CI on six platforms plus the determinism job; the release builds and `SHA256SUMS` |
| `NOTICE` | the credits: PJA's vendored codec and units, and zlib's deflate choices (the zlib license) |
