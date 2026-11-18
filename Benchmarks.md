# Benchmarks

The published PPA 0.5.0 (its release binary for Linux x86-64, and the
7-Zip plugin of its library tarball) against the other recompressors that
give a PNG back byte for byte, file by file; and inside archivers, against
zpaq-std with PPA's `ppa1` codec, an archiver that recompresses PNG itself,
and plain archivers. PPA and 7-Zip + PPA measured on 16/11/2026, the
others on 13/11/2026 (same machine, same sets, same scripts; their
binaries have not changed since); every file of every set extracted and
compared with its original, and every one came back
([how](#how-it-was-measured)).

## Against other compressors

One file at a time: [packPNG](https://github.com/YadeWira/packPNG) 2.0l
(its default backend: preflate and WebP-lossless) and
[precomp](https://github.com/schnaader/precomp-cpp) 0.4.7 (preflate and
LZMA), against `ppa` 0.5.0. Each set's whole output against its input; a
file a tool does not take, or that does not come back the same, would
count at its own size (every tool took and gave back every file).

| set | files | size | packPNG 2.0l | precomp 0.4.7 | PPA 0.5.0 | PPA 0.4.0 | PPA 0.3.0 | PPA 0.2.1 |
|---|---|---|---|---|---|---|---|---|
| corpus: the PNG family of a sample corpus (PNG, APNG, MNG, JNG, CgBI) | 70 | 32.9 MB | 76.99% | 97.81% | **56.22%** | 56.22% | 56.22% | 56.30% |
| photos as PNG (1.0 to 2.9 MP) | 20 | 40.3 MB | 73.92% | 103.62% | **60.51%** | 60.51% | 60.51% | 60.51% |
| generated (zlib levels, filters and strategies, colour types, 16 bits, Adam7, optipng, oxipng) | 75 | 15.7 MB | 75.59% | 95.86% | **57.10%** | 57.10% | 57.52% | 58.86% |

**0.6.0** (17/11/2026, its release binary): the same `.ppa` as 0.5.0 on
the three sets, byte for byte (they hold no zopfli image; 0.6.0 adds
oxipng's `--zopfli`, the Rust port, as zopfli's variant 1). Its runs met a
load of 10 to 25 from other jobs (photos on one thread 33.7 / 13.5 s
against 0.5.0's 28.3 / 11.5 s), so the tables keep 0.5.0's times; the raw
lines are in `bench060/`.

**0.7.0** (17/11/2026): the same `.ppa` as 0.6.0 on the three sets, 165
files byte for byte (0.7.0 adds the library's `ppa_deflate_*`; the codec's
choices are unchanged). Not timed again: the tables keep 0.5.0's times.

**0.7.1** (18/11/2026): the same `.ppa` as 0.7.0 on the three sets, 165
files byte for byte; zopfli's searches are faster (its memory kept within
a call), and the sets hold no zopfli image.

0.5.0 rebuilds zopfli's streams (zopflipng, advpng `-z4`) with zopfli's
own deflate: the three sets hold none, and give 0.4.0's `.ppa` byte for
byte. On the 42 zopflipng and advpng `-z4` PNGs under 400 KB of the
preflate study's png-synth (2.2 MB), 8 at once: at the default level
(zopfli for images of up to 64 KiB of bytes) 1,567,002 -> 1,561,175 B, 11
images exact, extracting 4.8 -> 5.4 s; at `-3` (every zopfli image)
1,515,618 -> 1,344,434 B (-11.3%), 37 exact, extracting 11.6 -> 40.4 s and
compressing 35 -> 221 s: rebuilding is a zopfli run, about 0.2 MB/s.

0.4.0 rebuilds libdeflate's streams, and so oxipng's, with libdeflate's
own compressor at their level (deflate recipe kind 2's encoder 2, about
10 bytes an image), where 0.3.0 took a predictor and its corrections: the
generated set's 5 oxipng files come down by 3 to 20% each (photo 316,583
-> 285,331 B, rgba 137,037 -> 109,996 B), the set 9,006,469 -> 8,940,195
B; every other file of the three sets is 0.3.0's `.ppa` byte for byte.

0.3.0 rebuilds deflate streams zlib did not write (deflate recipes of
kinds 1 to 3, [doc/PREFLATE.md](https://github.com/YadeWira/PPA/blob/main/doc/PREFLATE.md)),
which 0.2.1 kept as bytes. The generated set's 5 oxipng files
(libdeflate) come down by 20 to 36% each (photo 424,887 -> 316,583 B) and
10 of the corpus's by 2 to 66% (8 doodles by miniz 1.x, kind 2;
`arrowdwn.png` 4,529 -> 1,553 B; the iPad's CgBI, zlib with a flush,
11,155 -> 5,741 B): the sets 9,216,406 -> 9,006,469 B and 18,549,124 ->
18,522,015 B. Every other file is 0.2.1's `.ppa` byte for byte (codec
stream version 2). The photos are all zlib's:
the same bytes. packPNG 2.0l's sizes are the same as 2.0b's (measured on
01/11/2026).

How fast, on the 20 photos, the best of three runs. "8 at once": `ppa -th
8` on all the files; the others, 8 processes of one file each. PPA and
packPNG (`-ver`) verify what they write; precomp does not.

| | packPNG 2.0l | precomp 0.4.7 | PPA 0.5.0 | PPA 0.4.0 |
|---|---|---|---|---|
| compress, 1 thread | 75.5 s | **16.8 s** | 28.3 s | 28.9 s |
| decompress, 1 thread | **8.0 s** | 11.6 s | 11.5 s | 11.4 s |
| compress, 8 at once | 12.3 s | **2.6 s** | 4.9 s | 5.1 s |
| decompress, 8 at once | **1.3 s** | 1.8 s | 2.0 s | 2.0 s |
| decompress one photo (`03BBDEEFD.png`, 1920x1080), 1 / 8 threads | | | 0.49 / **0.26 s** | 0.49 / 0.24 s |

All three with 8 at once on every set, write / extract (best of three):

| set | packPNG 2.0l | precomp 0.4.7 | PPA 0.5.0 | PPA 0.4.0 |
|---|---|---|---|---|
| corpus | 13.6 / 4.2 s | 35.7 / 34.9 s | 31.7 / 15.4 s | 34.2 / 16.4 s |
| photos | 12.3 / 1.3 s | 2.6 / 1.8 s | 4.9 / 2.0 s | 5.1 / 2.0 s |
| generated | 12.2 / 1.5 s | 5.0 / 4.0 s | 14.9 / 6.1 s | 15.4 / 6.7 s |

PPA 0.5.0 is the smallest on every set: 27.0% smaller than packPNG on the
corpus, 18.1% on the photos, 24.5% on the generated set. On the photos it
compresses 2.7 times as fast as packPNG on one thread and 2.5 times at 8
at once; precomp compresses 1.7 times as fast as PPA on one thread, and
its output of the photos is 3.6% larger than the PNGs. PPA decompresses
1.4 times slower than packPNG on one thread and 1.5 times at 8 at once:
most of PPA's extraction is the encoder's choices rebuilt for the deflate
stream, about as long as packPNG's whole decompression.

Against 0.3.0: the same bytes but for the oxipng files, and the same
times within the runs' spread (this time the machine was quieter: load
0.5 to 6.6 against 2.7 to 9.0); the generated set compresses a little
faster (15.4 against 16.1 s), its oxipng files found by their level
instead of a predictor's corrections.

Against 0.2.1 (0.3.0's measurement): the photos (all zlib's, the same bytes) take the same time
within the runs' spread (the machine was busier this time: load up to 9.0
against 6.2). The generated set takes 27% longer to compress (16.1 s
against 12.7 s) and the corpus 8%: their non-zlib streams are analysed
now (a predictor's parameters searched, its corrections found and the
stream rebuilt to check), where 0.2.1 gave up on them early; extracting
them costs the rebuild, 6.7 against 6.0 s. A kind-3 stream is still
rebuilt on one thread ([doc/PREFLATE.md](https://github.com/YadeWira/PPA/blob/main/doc/PREFLATE.md)).

The levels (since 0.4.0), measured on 16/11/2026 with the build of
`c5038fd` (the same models as 0.4.0; generated before its oxipng change),
8 at once, every file extracted and compared, size and write / extract:

| level | corpus | photos | generated |
|---|---|---|---|
| `-1` (`--fast`): no slow model where the static or fast one takes the image | 58.79%, 10.8 / 6.0 s | 60.51%, 5.2 / 2.1 s | 58.46%, 9.8 / 4.0 s |
| `-2`, the default | 56.22%, 38.2 / 18.0 s | 60.51%, 5.4 / 2.3 s | 57.52%, 16.9 / 6.9 s |
| `-3` (`--max`): the slow model for every image | 50.96%, 52.8 / 52.3 s | 58.53%, 36.2 / 18.3 s | 53.89%, 26.4 / 13.1 s |

(One run each, load 5.3 to 11.6; the default's times here are those of a
busier machine than the tables above.)

oxipng's files in the generated set are libdeflate's (oxipng `-o 2`:
level 11). Since 0.4.0 PPA rebuilds them with libdeflate itself, a recipe
of about 10 bytes, so they are no longer its weak case: oxipng's photo
gives a `.ppa` of 285,331 B (316,583 B in 0.3.0, through a predictor and
its corrections), the same photo written by zlib 9 one of 285,370 B.

## Against archivers

One archive per set, 8 threads; every file extracted and compared, three
times, and every one came back. Size, then the best of three times to
write the archive / to extract it.

- **7-Zip + PPA**: 7-Zip 25.01 on Linux with PPA 0.5.0's plugin (`ppa.so`
  of `ppa-0.5.0-lib-linux-x86_64.tar.gz`, in a `Codecs` folder beside a
  copy of `/usr/lib/7zip/7z` and `7z.so`, as CI's test does), `7z a
  -m0=PPA -m1=LZMA2 -mmt=8`, `7z x -mmt=8`
  ([[Library and 7-Zip|Library-and-7-Zip]]).
- **zpaq-std -sa -m5**: [zpaq-std](https://github.com/YadeWira/zpaq-std)
  2.9.0, its published Linux x64 binary, with `codecs/` of its
  extra-codecs zip beside it, whose `ppa.so` is PPA 0.2.0's (`ppa1`, the
  static model; source `eaf0b4a`): `zpaq-std a -sa -m5 -t8`, `zpaq-std x
  -t8` ([[The zpaq-std plugin|The-zpaq-std-plugin]]).
- **zpaq-std -m5**: the same binary, `-m5 -t8` without `-sa`.
- **Aqueous**: [Aqueous](https://github.com/lifthrasiir/aqueous) `aqr`
  0.0.20261101, its release binary for Linux x86-64, `aqr -T 8 -o a.aqr`
  (its default level, `mid`), `aqr -d -T 8`. It recompresses PNG itself.
- **7-Zip**: 7-Zip 25.01 (`7zz a -mx=9 -mmt=8`, LZMA2) without PPA.

| set | 7-Zip + PPA | zpaq-std -sa -m5 | zpaq-std -m5 | Aqueous | 7-Zip |
|---|---|---|---|---|---|
| corpus (70) | **41.98%**, 61.5 / 27.7 s | 83.33%, 63.3 / 61.6 s | 83.26%, 119.2 / 123.4 s | 94.18%, 2.0 / 0.3 s | 84.36%, 3.1 / 0.5 s |
| photos (20) | **60.51%**, 5.8 / 2.3 s | 66.17%, 15.7 / 13.3 s | 96.31%, 170.2 / 168.9 s | 81.42%, 1.2 / 0.4 s | 99.11%, 3.6 / 1.0 s |
| generated (75) | **25.71%**, 17.3 / 7.3 s | 60.43%, 7.4 / 6.8 s | 69.53%, 46.5 / 45.1 s | 52.27%, 0.9 / 0.2 s | 70.69%, 1.1 / 0.2 s |

7-Zip + PPA is the smallest on every set (0.3.0's plugin, 15/11/2026:
41.98%, 60.51% and 26.12%, in 66.5 / 29.3 s, 5.8 / 2.3 s and 18.7 / 7.1
s; 0.2.1's, 13/11/2026: 42.06%, 60.51% and 27.47%). Where files repeat an image the archive is much smaller than `ppa`
alone (corpus 41.98% against 56.22%, generated 25.71% against 57.10%): the corpus holds the same pictures in several files, the
generated set five images written 15 ways, and in one solid block LZMA2
finds the repeats PPA alone cannot. The photos, which repeat nothing, come
out the same size as with `ppa` alone (60.51%).

zpaq-std's `-sa` (PPA's `ppa1`) takes 30.1 points off the photos and 9.1
off the generated set against `-m5` alone, and makes the archive 6 to 13
times faster to write and to extract there, since the PNGs leave zpaq's
context mixing. On the corpus it gives 0.07 points more: the 7 MiB of
image a file `ppa1` takes leaves the corpus's large files out, and the
small ones it takes do not pay for their decoder; it is still twice as
fast. `ppa1` is the static model alone, where `ppa` and 7-Zip + PPA choose
a model image by image: 66.17% of the photos against 60.51%.

Aqueous leaves 1.3 to 2.2 times as much as 7-Zip + PPA, and is 5 to 33
times faster to write and 6 to 98 times faster to extract. 7-Zip alone
and zpaq-std `-m5` alone barely shrink the photos (99.11%, 96.31%).

## How it was measured

- **The machine.** Two Xeon E5-2697A v4 (64 threads), Linux 6.12, shared:
  PPA and 7-Zip + PPA from 21:43 to 21:55 on 16/11/2026 (load average
  over one minute 0.8 to 14.0, counting the benchmark's own threads and
  other agents' jobs); the
  others from 13:41 to 14:50 on 13/11/2026. The load
  average over one minute went from 0.7 to 10.7, counting the benchmark's
  own threads (up to 8); besides them, three game servers (about a
  quarter of one core) and, during the corpus's archives, two or three
  other agents' jobs of one thread each. Every time is the best of three
  runs.
- **The binaries.** PPA: `ppa-0.5.0-linux-x86_64.tar.gz` and
  `ppa-0.5.0-lib-linux-x86_64.tar.gz` from the
  [v0.5.0 release](https://github.com/YadeWira/PPA/releases/tag/v0.5.0),
  checked against its `SHA256SUMS` (`ppa 0.5.0`, commit `c17b233`, clang
  18 for the C). packPNG 2.0l (its banner: `packPNG v2.0l`), the build in
  `/usr/bin`. precomp 0.4.7 (the last tag of precomp-cpp, built here with
  gcc 14 and a wrapper that turns gcc 14's new errors for its old C back
  into warnings), the same binary as on 01/11/2026, and the same sizes.
  zpaq-std 2.9.0 and its extra-codecs zip from its
  [v2.9.0 release](https://github.com/YadeWira/zpaq-std/releases/tag/v2.9.0),
  checked against its `SHA256SUMS.txt`. 7-Zip 25.01 (`7zz`, and Debian's
  `/usr/lib/7zip/7z` for the plugin).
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
  made by `tools/bench/mkgen.py`. The sets were only read; every output
  went to a folder of its own.
- **Every file back.** Each tool's output was extracted and compared byte
  for byte with the original (every run, the three of each); a file that
  did not come back would count at its own size (none did not).
- **The commands.** PPA: `ppa a -q -th N --output-dir=DIR FILES` (it
  verifies by default), `ppa x -q -th N`. packPNG: `packPNG a -np -o -ver
  -th1 -odDIR FILE`, `packPNG x -np -o -th1 -odDIR FILE.ppg`. precomp:
  `precomp -oOUT FILE`, `precomp -r -oOUT FILE.pcf`. One photo: `ppa x -q
  -th 1` and `-th 8` on `03BBDEEFD.ppa`. Archivers: as listed above, each
  run in the set's folder with the files' names, extracted in an empty
  folder. Every process under `ulimit -v 6000000` (6 GB of address space).
- **Times** are wall clock, for the whole set. zpaq-std's archives differ
  by a byte from run to run at most; the table gives the last run's.

The scripts: [`tools/bench/vs.py`](https://github.com/YadeWira/PPA/blob/main/tools/bench/vs.py)
for the compressors (run with `PACKPNG=/usr/bin/packPNG`, three times for
each thread count; 0.3.0 to 0.5.0 with `PPA_ONLY=1`, PPA alone), and
[`tools/bench/mkgen.py`](https://github.com/YadeWira/PPA/blob/main/tools/bench/mkgen.py)
(the generated set); the archivers with `arch.sh` in the author's lab
(`bench021/`, `bench030/`, `bench040/`, `bench050/` and `bench060/`: `tools/bench/arch.sh` with the plugin and zpaq-std's `-sa`,
three runs each), with the raw lines of every run. The codec's own
measurements, and everything tried along the way, are in
[doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md).
