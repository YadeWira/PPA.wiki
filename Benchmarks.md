# Benchmarks

Measured on 01/11/2026, `ppa` 0.1.0 at commit `35e55e5` (the release
build: `-O3 -dPPA_FAST -dPJA_FAST`, the C with gcc), on two Xeon E5-2697A
v4 (64 threads, with other work running). The scripts are in the
repository: `tools/bench/vs.py` (compressors), `tools/bench/arch.sh`
(archivers), `tools/bench/mkgen.py` (the generated set).

## The sets

| set | files | size | what |
|---|---|---|---|
| corpus | 70 | 32.9 MB | the PNG family of a shared sample corpus: 45 PNG and APNG (12 of them an iPhone's CgBI), 12 MNG, 13 JNG; real files from many encoders | 94.17%, 2.0 / 0.3 s |
| photos | 20 | 40.3 MB | 20 of PJA's photo set (JPEG, 1.3 to 2.9 MP) decoded and written as PNG by ImageMagick 7.1.1 (libpng, zlib at its defaults) | 81.42%, 1.3 / 0.4 s |
| generated | 75 | 15.7 MB | five images (a photo at 960 px, a diagram, an RGBA frame, an RGBA drawing, an icon) each written 15 ways: zlib levels 1, 6, 9 with filters none and adaptive, the huffman-only and RLE strategies, gray, a 256-colour palette, 16 bits, Adam7, ImageMagick's default, optipng -o2 (zlib) and oxipng -o 2 (libdeflate) | 52.27%, 0.9 / 0.2 s |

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
| compress, 1 thread | 81.4 s | 17.6 s | 230.9 s |
| decompress, 1 thread | 8.7 s | 12.1 s | 112.8 s |
| compress, 8 at once | 12.6 s | 2.7 s | 39.2 s |
| decompress, 8 at once | 1.3 s | 1.9 s | 19.7 s |

All three, with 8 at once, on every set:

| set | packPNG 2.0b | precomp 0.4.7 | PPA 0.1.0 |
|---|---|---|---|
| corpus | 14.1 / 4.5 s | 39.8 / 40.2 s | 213.6 / 102.0 s |
| photos | 12.6 / 1.3 s | 2.7 / 1.9 s | 39.2 / 19.7 s |
| generated | 12.6 / 1.6 s | 5.6 / 4.2 s | 29.4 / 14.2 s |

## Archivers (`arch.sh`)

One archive per set, 8 threads: written, extracted, every file compared.
PPA has no plugin for 7-Zip or zpaq-std yet, so it goes in a row: `ppa a
-th 8` on every file, then 7-Zip on the `.ppa` files; to extract, 7-Zip
then `ppa x -th 8`. 7-Zip 24 (`7zz a -mmt=8`, its defaults) and zpaq-std
2.0.3 (`-t8`, its defaults). [aqueous](https://github.com/lifthrasiir/aqueous)
`aqr` 0.0.20261101, its release binary for Linux x86-64 (`aqr -T 8 -o
a.aqr`, its default level `mid`; `aqr -d -T 8`): it recompresses PNG
itself, not MNG, JNG or CgBI.

| set | PPA, then 7-Zip | 7-Zip | zpaq-std 2.0.3 | aqueous 0.0.20261101 |
|---|---|---|---|---|
| corpus | **38.39%**, 214.1 / 108.2 s | 84.36%, 3.2 / 0.5 s | 85.45%, 0.3 / 0.3 s |
| photos | **58.54%**, 41.1 / 19.9 s | 99.11%, 3.8 / 1.0 s | 100.06%, 0.4 / 0.3 s |
| generated | **25.65%**, 30.6 / 14.2 s | 70.70%, 1.2 / 0.2 s | 71.94%, 0.2 / 0.2 s |

In one archive the same content compresses once: the corpus has the same
images in several files, and the generated set's `.ppa` files of the same
image are nearly the same bytes (the pixels are the same, whatever wrote
the PNG).
