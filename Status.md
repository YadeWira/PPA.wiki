# Status

PPA is built bottom up: nothing moves to the next layer with a red test.

| layer | what | status |
|---|---|---|
| 1 | the file ↔ its chunks and one data stream per image | done |
| 2a | a zlib stream ↔ its bytes and every choice its encoder made | done |
| 2b | those choices predicted the way zlib makes them; only differences kept | zlib's own choices exact; corrections next |
| 3 | filtered scanlines ↔ pixels, interlaced or not | done |
| 4 | arithmetic coder | done |
| 5 | context model of the pixels | second version |
| 6 | the compressed stream, verified when compressing | done |
| 7 | the `.ppa` file and the `ppa` command | done: version 0.1.0 |

A JNG's JPEG goes to PJA's codec.

## Measured

On the PNG family of a shared sample corpus (77 files: 47 PNG/APNG,
13 MNG, 13 JNG, and 7 that are not of the family), 31/10/2026:

- layer 1: 70/70 files back byte for byte;
- layer 2a: 224/224 zlib streams back bit for bit, the bytes the same as
  zlib's;
- layer 2b: 211/224 streams told by their zlib parameters alone (the
  other 13 come from optimizers that write one block per image);
- layer 3: 224/224 images unfiltered and back, the same pixels as
  ImageMagick where it can be checked;
- layer 5, the second model (01/11/2026): the images in **50.89%** of
  their zlib streams (the first model: 59.0%), every one decoded back. On
  a tuning set, smaller than packPNG 2.0 (WebP-lossless) on every image,
  the photo and the synthetic diagram included;
- the whole codec, file to `.ppa` (01/11/2026): the 70 files of the
  family in **51.11%** of their size, every one back byte for byte; with
  8 threads `ppa a` takes 220 s and `ppa x` 111 s for the whole corpus
  (big images go in bands, coded in parallel);
- the six CI platforms make the same `.ppa` bytes;
- under damage (every bit of the first bytes flipped, and cuts): 64,568
  damaged files and 68,264 damaged streams, never a different rebuild nor
  an exception.

The full table, kept up to date, is in
[CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md#measurements).
