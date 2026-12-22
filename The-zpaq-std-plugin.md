# The zpaq-std plugin

PPA also ships as a codec plugin for
[zpaq-std](https://github.com/YadeWira/zpaq-std), so the PNG, APNG and MNG
files inside a zpaq archive get PPA's compression. zpaq-std ships it since
2.9.0 (13/11/2026), in its extra-codecs zip for its six platforms, and
uses it with `-sa`, after PJA's codecs. It was marked experimental from
2.9.0; since 2.24.0 (19/12/2026), with PPA 0.9.0's frozen formats and the
codec `ppa2`, it is stable, beside PJA's; `ppa3` (PPA 0.9.2) is stable from its first release, and zpaq-std 2.25.0 (21/12/2026) tries it before `ppa1` (its test set's PNGs 1,282,681 -> 1,158,062 bytes, -9.7%). `-sat` and `-sae` name a codec by
hand.

From PPA 0.9.3 the plugin parks PJA's models between calls: before, every one of zpaq-std's threads that decoded a JNG with `ppa2` left about 26 MB behind when it ended.

## Installing

zpaq-std's extra-codecs zip has `ppa.so` (`ppa.dll` on Windows): put it in
the `codecs/` folder next to `zpaq-std`. PPA's releases carry the sources
it is built from, as zpaq-std vendors them: `ppa-<tag>-zpaqstd.tar.gz`,
with `VENDOR.md` (the build, what was checked) and `SHA256SUMS`;
`pas/plugin/build.sh` builds the `.so` and both Windows `.dll`s.

```sh
zpaq-std a images.zpaq images/ -sa -m5        # every codec whose plugin is there
zpaq-std a images.zpaq images/ -sa:ppa1 -m5   # ppa1 alone
zpaq-std a images.zpaq images/ -sa -rcmd -m5  # and what ppa1 refuses, with its method (below)
```

## The codec

A codec's name freezes two things with it:

- **the stream**: what the plugin writes for a file. `ppa1`'s is PPA's
  codec stream version 2 with every image through the static model, the
  streams PPA does not rebuild kept as bytes.
- **the ZPAQL decoder**: the program every block carries, in zpaq's own
  language, so that any zpaq extracts the block without the plugin. Once
  published, it never changes, byte for byte; a smaller or faster decoder,
  even for the same stream, is a new codec with a new name.

| codec | since | takes | ZPAQL |
|---|---|---|---|
| `ppa1` | PPA 0.2.0, zpaq-std 2.9.0 | PNG, APNG and MNG (no JNG, no MNG holding one) whose every image is 8-bit gray, gray and alpha, RGB or RGBA (Adam7 too), up to 7 MiB of filtered image a file | 19,264 bytes, `comp 0 0 $3 $4 0` |
| `ppa3` | PPA 0.9.2, zpaq-std 2.25.0 | what `ppa1` takes, up to 6 MiB of filtered image a file (a larger one is left to `ppa1`: detect says 0); each image with the static model or PPA's fast one, whichever codes its sample smaller: drawings and screenshots 20 to 24% smaller than `ppa1`, photographs about 5%; its ZPAQL extracts about twice as slowly on images | 27,347 bytes: `ppa1`'s with the fast model's decoder inside |
| `ppa2` | PPA 0.9.0, zpaq-std 2.24.0 | a JNG, or an MNG holding one: each JPEG 8-bit Huffman, sequential or progressive, as PJA's `pja7` takes; the other images as `ppa1`'s, the rest as bytes | 51,009 bytes: `ppa1`'s with PJA's `pja78` JPEG decoder inside, without its arithmetic coder |

What the encoder chooses may still change without a new name (the same
decoder reads it): an image that the static model would not shrink goes
as bytes, for one. Its detection answers 2 for a file of the PNG family it
does not take (palette, 1, 2, 4 or 16 bits, JNG, past the cap), which
zpaq-std's `+rcmd` stores with the codec's own recommendation. `ppa1`
answers 2 for a JNG and `ppa2` 1, so `-sa` takes a JNG with `ppa2`; `ppa2`
takes nothing else. A block carries its 51 KB decoder once, so a few small
JNGs gain nothing and go to `-m` (zpaq-std checks the gain): 13 large JNGs
came to 74.9% in zpaq-std's own test.

The static model is PPA's for photographs (a table lookup a sample, fast
to decode in ZPAQL). On drawings and animations it leaves more than PPA's
other models do; a later codec with the fast model is planned for them.

## Its queries

`query(what, ...)`, zpaq-std's plugin ABI 1:

| what | answer |
|---|---|
| `ZS_QUERY_ZPAQL_ARGS` (2) | `$3 | $4 << 8` for a block's stream: log2 of H in words and of M in bytes, exactly what the decoder needs (one word or byte less and it stops with `error()`) |
| `ZS_QUERY_SEGMENTS` (3) | 1: several files a block |
| `ZS_QUERY_WEIGHT` (4) | a file's filtered image bytes, plus 8 KiB an image (from its headers: the same on every platform) |
| `ZS_QUERY_GROUP_WEIGHT` (5) | 7 MiB: zpaq-std closes a group of ppa1's files before their weights pass it |

The card (`ZS_DATA_INFO`) carries `fallback_ma=bzip3:9,flzma2:10,zstd:19,lzma:9,deflate:12`
and `fallback_m=4,1,2,3,5`, measured on 50 PNG, MNG and JNG files ppa1 does
not take (37.2 MB): bzip3:9 85.9% in 6.5 s; `-m5` 84.9% but in 147 s, so
last.

## Why the caps

zpaq without the plugin runs the ZPAQL decoder at up to 4.2 s a MiB of
image (smooth content at zlib level 9; two Xeon E5-2697A v4, zpaq 7.15 and
zpaq-std's JIT), where the plugin takes about 0.1 s. 7 MiB of image a file
keeps any file under about 30 s; the group's weight keeps a block, which
zpaq decodes whole, about as slow as its largest file.

## Measured

zpaq-std 2.7.2 with PPA's plugin (`-sae:ppa:ppa1+1`, the blocks `-sa`
writes), 4 threads, 11/11/2026; every file back with the plugin, without
it and with zpaq 7.15 (Linux, and Windows XP, 7 and 10, 32 and 64 bits):

| set | -m1 | -sa -m1 | -m5 | -sa -m5 |
|---|---|---|---|---|
| 20 photos as PNG, 40.3 MB | 100.06% | 65.62% | 96.31% | 65.35% |
| 75 generated PNG, 15.7 MB | 72.64% | 59.42% | 69.53% | 59.14% |
| 70 files of the PNG family, 32.9 MB | 85.82% | 85.44% | 83.26% | 83.30% |
| 693 mixed files (95 PNG), 90.5 MB | 72.42% | 54.78% | 66.76% | 51.05% |
| 872 mixed files (46 PNG), 80.1 MB | 62.99% | 62.97% | 55.40% | 55.53% |

Where the 7 MiB cap leaves the large PNGs out, ppa1 takes only small
files, whose decoder does not pay for itself: +0.04 and +0.13 points.
With `-sa`, `-m5` also writes and extracts the photos far faster (12.5 s
against 198 s to extract), the PNGs leaving zpaq's context model.

zpaq-std 2.9.0 as published (its extra-codecs zip carries PPA 0.2.0's
`ppa.so`), 8 threads, 13/11/2026, with the 7 MiB cap and the group weight
in force: `-sa -m5` against `-m5` alone, photos 66.17% against 96.31%
(15.7 / 13.3 s against 170.2 / 168.9 s to write / extract), generated
60.43% against 69.53%, corpus 83.33% against 83.26% ([[Benchmarks]]).

zpaq-std 2.9.0-rc7 (the release's code), 12/11/2026: its own `ppa.so` built
from PPA 0.2.0's tarball writes the same streams as PPA's build on 122
files, with 1 and 4 threads, and every archive came back with the plugins,
without them and with zpaq 7.15.
