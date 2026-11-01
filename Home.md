# PPA

**packPNG Algorithm**: recompresses the **PNG family** (PNG, APNG, MNG and JNG) without loss:
`ppa x` will give back the original **byte for byte**. It is written in
FreePascal, with the hot loops in C and some x86-64 assembly, and no
libraries. It is the successor of [packPNG](https://github.com/YadeWira/packPNG),
with a format of its own, the way [PJA](https://github.com/YadeWira/PJA)
followed packJPG.

```sh
ppa a image.png          # -> image.ppa
ppa x image.ppa          # -> image.png, the same file byte for byte
```

**Work in progress: version 0.1.0, no release yet.** Every layer works and
so does the command, with three models for the pixels chosen image by
image; see [[Status]]. Build it from source ([[Building]]).

**The formats are not frozen before 1.0.0**: until then a file made with a
0.x version may not open in a later one. From 1.0.0 on, what is published
is read forever.

Nothing is written under an output's name unless it verified: `a`
decompresses its own result and compares it with the input first, and `x`
checks the size and the BLAKE3 hash the `.ppa` carries.

## The family

PPA belongs to a family of recompressors that share that rule: the original
comes back byte for byte, and nothing is written unless it verified.

| Sibling | Formats | Successor of |
|---|---|---|
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| **PPA** | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [PJA](https://github.com/YadeWira/PJA) | JPEG and JPEG-LS | [packJPG](https://github.com/YadeWira/packJPG) |

## Pages

- [[Status]]: what is done, what is next, and what was measured
- [[Benchmarks]]: size and speed against packPNG, precomp, 7-Zip and zpaq-std
- [[What PPA handles|What-PPA-handles]]: the formats, and what is kept as bytes
- [[How it works|How-it-works]]: the layers of the codec
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]]: for contributors

The repository's own [CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md)
goes deeper: every layer, and everything measured, with its date.
