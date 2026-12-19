# PPA

**PPA** (**packPNG Algorithm**) recompresses the **PNG family** (PNG, APNG,
MNG and JNG) without loss: PNG photographs come down to about 60% of their
size, a mixed corpus of the family to about 56% (PPA 0.1.1, measured on
2026-11-07; see [[Benchmarks]]), and `ppa x` gives back the original
**byte for byte**. It is written in FreePascal, with the hot loops in C and
no libraries; it runs on Linux, macOS and Windows (x64, and x86 from XP
on). PPA is
the successor of [packPNG](https://github.com/YadeWira/packPNG): a new
codec and format of its own, not compatible with `.ppg`.

```sh
ppa a image.png          # -> image.ppa, about 40% smaller for a photo
ppa x image.ppa          # -> image.png, the same file byte for byte
```

Nothing is written under an output's name unless it verified: `a`
decompresses its own result and compares it with the input first, and `x`
checks the size and the BLAKE3 hash the `.ppa` carries.

## The family

PPA belongs to a family of recompressors that share that rule.

| Sibling | Formats | Successor of |
|---|---|---|
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| **PPA** | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| [PDA](https://github.com/YadeWira/PDA) | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |
| [PZA](https://github.com/YadeWira/PZA) | deflate streams: zip, gzip, zlib | packZIP |
| [PEA](https://github.com/YadeWira/PEA) | executables (PE, ELF, Mach-O), UPX-packed or not | (new) |

| Cousin | What it does | Why a cousin |
|---|---|---|
| [PLZO](https://github.com/YadeWira/plzo) | LZO: a compressor (LZO1X) and a recompressor of LZO streams (lzop, kernels and initramfs, squashfs, ...) | a clean-room LZO, byte for byte with LZO 2.10; not a pack* successor |

A JNG's JPEG goes through PJA's codec, which PPA carries inside.

## Pages

- [[Installing]]: the release binaries for each platform, and checking them
- [[Using ppa|Using-ppa]]: commands, switches, examples
- [[What PPA handles|What-PPA-handles]]: which PNG, APNG, MNG and JNG files, and what goes as bytes
- [[Benchmarks]]: size and speed against packPNG, precomp and archivers
- [[Safety and robustness|Safety-and-robustness]]: damage, fuzzing, full disks, links and kills, measured against the others
- [[Reporting bugs|Reporting-bugs]]: `ppa report`, and what it does and does not contain
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: PPA inside zpaq archives (codec `ppa1`, in zpaq-std since 2.9.0)
- [[Library and 7-Zip|Library-and-7-Zip]]: libppa, and PPA as a 7-Zip codec
- [[Platforms]]: what is built and tested where
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]] and [[FreePascal pitfalls|FreePascal-pitfalls]]: for contributors
- [[How it works|How-it-works]]: a short tour, with links to the full notes
- [[Releases]]: what each version changed
- [[FAQ]]

The repository's own documents go deeper: [CLI.md](https://github.com/YadeWira/PPA/blob/main/doc/CLI.md) (the
command), [CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md) (the codec, everything measured and
tried, with dates), [FORMAT.md](https://github.com/YadeWira/PPA/blob/main/doc/FORMAT.md) (the `.ppa` file) and
[LIBRARY.md](https://github.com/YadeWira/PPA/blob/main/doc/LIBRARY.md) (libppa and the 7-Zip plugin).

The formats are fixed since 0.9.0: every `.ppa`, filter stream and 7-Zip
archive that 0.9.0 or an earlier published release wrote opens in every
later release. What is fixed, and what may still change, is in
[doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md).
