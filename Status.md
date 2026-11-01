# Status

PPA is built bottom up: nothing moves to the next layer with a red test.

| layer | what | status |
|---|---|---|
| 1 | the file ↔ its chunks and one data stream per image | done |
| 2a | a zlib stream ↔ its bytes and every choice its encoder made | done |
| 2b | those choices predicted the way zlib makes them; only differences kept | in progress |
| 3 | filtered scanlines ↔ pixels, interlaced or not | |
| 4 | arithmetic coder | |
| 5 | context model of the pixels | |
| 6 | the compressed stream, verified when compressing | |
| 7 | the `.ppa` file and the `ppa` command | |

A JNG's JPEG goes to PJA's codec.

## Measured

On the PNG family of a shared sample corpus (77 files: 47 PNG/APNG,
13 MNG, 13 JNG, and 7 that are not of the family), 31/10/2026:

- layer 1: 70/70 files back byte for byte;
- layer 2a: 224/224 zlib streams back bit for bit, the bytes the same as
  zlib's;
- under damage (every bit of the first bytes flipped, and cuts): 64,568
  damaged files and 68,264 damaged streams, never a different rebuild nor
  an exception.

The full table, kept up to date, is in
[CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md#measurements).
