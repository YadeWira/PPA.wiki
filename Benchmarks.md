# Benchmarks

PPA 0.1.1 against the other recompressors that give a PNG back byte for
byte, file by file, and inside archivers against an archiver that
recompresses PNG itself.

## Against other compressors

One file at a time: [packPNG](https://github.com/YadeWira/packPNG) 2.0b
(its default backend: preflate and WebP-lossless) and
[precomp](https://github.com/schnaader/precomp-cpp) 0.4.7 (preflate and
LZMA), against `ppa`. Each set's whole output against its input, every file
extracted and compared with the original; a file a tool does not take, or
that does not come back the same, would count at its own size (every tool
took and gave back every file). packPNG, precomp and PPA 0.1.0 (commit
`bb5add8`, the codec 0.1.0 shipped) measured on 01/11/2026; the PPA 0.1.1
column, sizes and times, on 07/11/2026 with the main branch at commit
`3777407`, whose models and choices 0.1.1 shipped (the sizes are 0.1.1's;
the times were not taken again after the two later commits that touched
speed, `43c5e8d` and `2bdd3c7`) ([how](#how-it-was-measured)).

| set | files | size | packPNG 2.0b | precomp 0.4.7 | PPA 0.1.0 | PPA 0.1.1 |
|---|---|---|---|---|---|---|
| corpus: the PNG family of a sample corpus (PNG, APNG, MNG, JNG, CgBI) | 70 | 32.9 MB | 76.99% | 97.81% | 56.79% | **56.30%** |
| photos as PNG (1.0 to 2.9 MP) | 20 | 40.3 MB | 73.92% | 103.62% | 62.29% | **60.51%** |
| generated (zlib levels, filters and strategies, colour types, 16 bits, Adam7, optipng, oxipng) | 75 | 15.7 MB | 75.59% | 95.86% | 61.91% | **58.86%** |

And how fast, on the 20 photos (two Xeon E5-2697A v4, 64 threads, with
other work running). "8 at once": `ppa -th 8` on all the files; the others,
8 processes of one file each. PPA and packPNG (`-ver`) verify what they
write; precomp does not.

| | packPNG 2.0b | precomp 0.4.7 | PPA 0.1.0 | PPA 0.1.1 |
|---|---|---|---|---|
| compress, 1 thread | 77.0 s | **17.3 s** | 43.7 s | 32.6 s |
| decompress, 1 thread | **8.3 s** | 11.7 s | 14.3 s | 15.1 s |
| compress, 8 at once | 12.3 s | **2.6 s** | 6.7 s | 6.1 s |
| decompress, 8 at once | **1.3 s** | 2.0 s | 2.4 s | 2.6 s |
| decompress one photo (1920x1080), 8 threads | | | 0.80 s | **0.31 s** |

All three with 8 at once on every set, write / extract, 01/11/2026 (PPA
0.1.0; 0.1.1 not measured on the other two sets):

| set | packPNG 2.0b | precomp 0.4.7 | PPA 0.1.0 |
|---|---|---|---|
| corpus | 13.7 / 4.3 s | 36.8 / 36.3 s | 86.9 / 36.6 s |
| photos | 12.3 / 1.3 s | 2.6 / 2.0 s | 6.7 / 2.4 s |
| generated | 12.4 / 1.5 s | 5.2 / 4.0 s | 17.4 / 6.8 s |

PPA 0.1.1 is the smallest on every set: 26.9% smaller than packPNG on the
corpus, 18.1% on the photos, 22.1% on the generated set. On the photos it
compresses 2.4 times as fast as packPNG on one thread and 2.0 times at 8
at once; precomp compresses 1.9 times as fast as PPA on one thread, and
its output of the photos is 3.6% larger than the PNGs. PPA decompresses
1.8 times slower than packPNG on one thread and 2.0 times at 8 at once:
most of PPA's extraction is zlib's choices rebuilt for the deflate stream,
about as long as packPNG's whole decompression. 0.1.1 is 0.8 s slower than
0.1.0 to extract the photos on one thread: it takes the static model only
within 15% of the fast one (25% before), for size (doc/CODEC.md has the
three margins measured); and since 0.1.1 one file's deflate streams are
rebuilt on several threads, so one photo extracts 2.6 times as fast on 8.

`ppa a --max`, the slow model for every image (measured on 01/11/2026 with
commit `35e55e5`, when it was the only model; not measured again since):
51.04% of the corpus, 58.53% of the photos, 55.39% of the generated set.
Its photos took 230.9 s to compress and 112.8 s to extract on one thread;
with 8 at once, the corpus 213.6 / 102.0 s, the photos 39.2 / 19.7 s, the
generated set 29.4 / 14.2 s.

oxipng's files in the generated set are not zlib's (libdeflate): PPA keeps
their deflate streams as bytes, so they show its weak case.

## Against archivers

One archive per set, 8 threads; every file extracted and compared, and
every one came back. Size, then the time to write the archive / to extract
it.

- **7-Zip + PPA**: 7-Zip 25.01 on Linux with PPA 0.1.1's plugin, `7z a
  -m0=PPA -m1=LZMA2 -mmt=8` ([[Library and 7-Zip|Library-and-7-Zip]]),
  07/11/2026.
- **Aqueous**: [Aqueous](https://github.com/lifthrasiir/aqueous) `aqr`
  0.0.20261101, its release binary for Linux x86-64, `aqr -T 8 -o a.aqr`
  (its default level, `mid`), `aqr -d -T 8`; 01/11/2026. It recompresses
  PNG itself.
- For reference, 7-Zip 25.01 (`7zz a -mmt=8`, LZMA2) and zpaq-std
  (`-t8`, its default method; the build then in use, whose version was
  not recorded) without PPA, 01/11/2026.

| set | 7-Zip + PPA | Aqueous | 7-Zip | zpaq-std |
|---|---|---|---|---|
| corpus (70) | **42.06%**, 72.1 / 33.2 s | 94.17%, 2.3 / 0.3 s | 84.36%, 2.9 / 0.5 s | 85.45%, 0.3 / 0.2 s |
| photos (20) | **60.51%**, 6.7 / 3.2 s | 81.42%, 1.3 / 0.4 s | 99.11%, 3.8 / 1.0 s | 100.06%, 0.3 / 0.3 s |
| generated (75) | **27.47%**, 17.2 / 7.1 s | 52.27%, 1.0 / 0.2 s | 70.70%, 1.2 / 0.2 s | 71.94%, 0.2 / 0.2 s |

7-Zip + PPA is the smallest on every set; Aqueous leaves 1.3 to 2.2 times
as much, and is 5 to 31 times faster to write and 8 to 110 times faster to
extract. Where files repeat an image the archive is much smaller than `ppa`
alone (corpus 42.06% against 56.30%, generated 27.47% against 58.86%): the
corpus holds the same pictures in several files, the generated set five
images written 15 ways, and in one solid block LZMA2 finds the repeats PPA
alone cannot. The photos, which repeat nothing, come out the same size as
with `ppa` alone (60.51%). Before the plugin (0.1.0, commit `bb5add8`,
01/11/2026), `ppa a -th 8` and then 7-Zip on the `.ppa` files gave
42.43%, 62.30% and 27.97%.

**zpaq-std + PPA**: not measured. PPA's zpaq-std codecs, with ZPAQL
decoders so that any zpaq extracts their blocks, are not written yet
([doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md)
says how they will be versioned).

## How it was measured

- **The machine.** Two Xeon E5-2697A v4 (64 threads), Linux, with other
  work running (load averages from 1.18 to 4.05 at the start and the end
  of the 01/11/2026 runs of 0.1.0). PPA 0.1.0 was the release build (`-O3 -dPPA_FAST -dPJA_FAST`, the C
  with gcc).
- **The sets.** Corpus: the 70 files of the PNG family in a shared corpus
  of sample files (45 PNG and APNG, 12 of them an iPhone's CgBI, 12 MNG, 13
  JNG), real files from many encoders. Photos: 20 of PJA's photo set (JPEG,
  1.0 to 2.9 MP) decoded and written as PNG by ImageMagick 7.1.1 at its
  defaults (libpng; zlib level 7, filtered). Generated: five images (a
  photo at 960 px, a diagram, an RGBA frame, a drawing in gray and alpha,
  an RGBA icon), each written 15 ways:
  zlib levels 1, 6 and 9 with filters none and adaptive, the Huffman-only
  and RLE strategies, gray, a 256-colour palette, 16 bits, Adam7,
  ImageMagick's default, optipng -o2 (zlib) and oxipng -o 2 (libdeflate);
  made by `tools/bench/mkgen.py`.
- **Every file back.** Each tool's output was extracted and compared byte
  for byte with the original; a file that did not come back would count at
  its own size (none did not).
- **The commands.** PPA: `ppa a -q -th N --output-dir=DIR FILES` (it
  verifies by default), `ppa x -q -th N`. packPNG 2.0b (its static Linux
  x86-64 binary): `packPNG a -np -o -ver -th1`, `packPNG x -np -o -th1`.
  precomp 0.4.7 (the last tag of precomp-cpp, built here with gcc 14 and a
  wrapper that turns gcc 14's new errors for its old C back into warnings):
  `precomp -o<out> <file>`, `precomp -r -o<out> <file>.pcf`. Archivers: as
  listed above; 7-Zip + PPA `7z x -mmt=8` to extract, the others `7zz x`,
  `zpaq-std x -t8`, `aqr -d -T 8`.
- **Times** are wall clock, for the whole set.

The scripts are in the repository:
[`tools/bench/vs.py`](https://github.com/YadeWira/PPA/blob/main/tools/bench/vs.py)
(compressors),
[`tools/bench/arch.sh`](https://github.com/YadeWira/PPA/blob/main/tools/bench/arch.sh)
(archivers without the plugin) and
[`tools/bench/mkgen.py`](https://github.com/YadeWira/PPA/blob/main/tools/bench/mkgen.py)
(the generated set); 7-Zip + PPA with `bench7.sh` in the author's lab.
The codec's own measurements, and everything tried along the way, are in
[doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md).
