# Benchmarks

Measured on 01/11/2026, `ppa` 0.1.0 at commit `040674e` (the release
build: `-O3 -dPPA_FAST -dPJA_FAST`, the C with gcc), on two Xeon E5-2697A
v4 (64 threads, with other work running). The scripts are in the
repository: `tools/bench/vs.py` (compressors), `tools/bench/arch.sh`
(archivers), `tools/bench/mkgen.py` (the generated set).

## The sets

| set | files | size | what |
|---|---|---|---|
| corpus | 70 | 32.9 MB | the PNG family of a shared sample corpus: 45 PNG and APNG (12 of them an iPhone's CgBI), 12 MNG, 13 JNG; real files from many encoders |
| photos | 20 | 40.3 MB | 20 of PJA's photo set (JPEG, 1.3 to 2.9 MP) decoded and written as PNG by ImageMagick 7.1.1 (libpng, zlib at its defaults) |
| generated | 75 | 15.7 MB | five images (a photo at 960 px, a diagram, an RGBA frame, an RGBA drawing, an icon) each written 15 ways: zlib levels 1, 6, 9 with filters none and adaptive, the huffman-only and RLE strategies, gray, a 256-colour palette, 16 bits, Adam7, ImageMagick's default, optipng -o2 (zlib) and oxipng -o 2 (libdeflate) |

oxipng's files are not zlib's: PPA keeps their deflate streams as bytes
(its corrections mode, which would model them, is not written yet), so
they show its weak case.

## Compressors (`vs.py`)

One file at a time. Each set's whole output against its input; every file
is extracted and compared byte for byte with the original, and a file a
tool does not take, or that does not come back the same, counts at its own
size (none did not). Times are wall clock: "8 at once" is `ppa -th 8` on
all the files, and 8 processes of one file each for the others.

| set | packPNG 2.0b | precomp 0.4.7 | PPA 0.1.0 |
|---|---|---|---|
| corpus | 76.99% | 97.81% | **51.04%** |
| photos | 73.92% | 103.62% | **58.53%** |
| generated | 75.59% | 95.86% | **55.39%** |

- packPNG 2.0b: `packPNG a -np -o -ver -th1`, its default backend (TCIP:
  preflate and WebP-lossless); `packPNG x -np -o -th1`.
- precomp 0.4.7 (the last tag of precomp-cpp, built here with gcc 14 and a
  wrapper that turns gcc 14's new errors for its old C back into warnings):
  `precomp -o<out> <file>`, its default (preflate and LZMA); `precomp -r`.
  On the photos its LZMA of the unfiltered lines is bigger than the PNG's
  own deflate.

Speed, the photos:

| | packPNG 2.0b | precomp 0.4.7 | PPA 0.1.0 |
|---|---|---|---|
| compress, 1 thread | 79.6 s | 17.4 s | 292.4 s |
| decompress, 1 thread | 8.7 s | 11.7 s | 145.5 s |
| compress, 8 at once | 12.3 s | 2.6 s | 50.7 s |
| decompress, 8 at once | 1.3 s | 1.8 s | 24.6 s |

All three, with 8 at once, on every set:

| set | packPNG 2.0b | precomp 0.4.7 | PPA 0.1.0 |
|---|---|---|---|
| corpus | 13.9 / 4.4 s | 37.1 / 35.8 s | 221.5 / 111.7 s |
| photos | 12.3 / 1.3 s | 2.6 / 1.8 s | 50.7 / 24.6 s |
| generated | 12.4 / 1.6 s | 5.3 / 4.2 s | 33.8 / 16.9 s |

## Archivers (`arch.sh`)

One archive per set, 8 threads: written, extracted, every file compared.
PPA has no plugin for 7-Zip or zpaq-std yet, so it goes in a row: `ppa a
-th 8` on every file, then 7-Zip on the `.ppa` files; to extract, 7-Zip
then `ppa x -th 8`. 7-Zip 24 (`7zz a -mmt=8`, its defaults) and zpaq-std
2.0.3 (`-t8`, its defaults).

| set | PPA, then 7-Zip | 7-Zip | zpaq-std 2.0.3 |
|---|---|---|---|
| corpus | **38.39%**, 227.6 / 112.3 s | 84.36%, 2.9 / 0.5 s | 85.45%, 0.3 / 0.2 s |
| photos | **58.54%**, 50.8 / 24.9 s | 99.11%, 3.7 / 0.9 s | 100.06%, 0.3 / 0.3 s |
| generated | **25.65%**, 33.7 / 16.5 s | 70.70%, 1.1 / 0.2 s | 71.94%, 0.2 / 0.2 s |

In one archive the same content compresses once: the corpus has the same
images in several files, and the generated set's `.ppa` files of the same
image are nearly the same bytes (the pixels are the same, whatever wrote
the PNG).
