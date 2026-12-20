# How it works

A PNG's pixels are already compressed, with deflate. PPA undoes deflate,
codes the pixels again with models made for images, and on the way back
writes **the same deflate bits** the original had, although deflate leaves
the encoder many choices. Each layer gives back exactly what it took.

1. **Chunks** (`ppapng`). The file is split into its chunks, and the data
   of the image chunks (IDAT, fdAT, JDAT, JDAA) is gathered into one stream
   per image, as a decoder reads it. Recorded: each chunk's length, APNG's
   sequence numbers, a CRC that was wrong; every other chunk and the bytes
   after the end are kept verbatim.
2. **Undo deflate** (`ppadeflate`). Each stream is inflated, and every
   choice its encoder made is recorded: block ends and types, a dynamic
   block's header as written, every literal and match, the pad bits.
3. **Prove it can rebuild the stream** (`ppazlib`, `ppaminiz`,
   `ppacorr`, `ppapreflate`). A port of zlib 1.3's deflate predicts those
   choices from the bytes alone, given zlib's four parameters (level,
   strategy, memLevel, windowBits); PPA searches for them, and a stream
   zlib wrote is then told by four numbers. Since 0.3.0 the recipe can
   also hold zlib's flushes, miniz's flags (its deflate ported exactly),
   or, for any other encoder, a predictor's settings and the places where
   the stream parts from its guess. The image is kept only if the recipe
   gives the very bits back; otherwise the stream goes as bytes
   ([doc/PREFLATE.md](https://github.com/YadeWira/PPA/blob/main/doc/PREFLATE.md)).
4. **Pixels** (`ppapixels`). Each line's filter is undone, and Adam7's
   passes split; the filter bytes are kept. From stream version 8 (0.9.2)
   an interlaced image of 8 or 16 bits is put back in raster order and
   coded as the same image not interlaced, its passes' filters kept apart.
5. **Model and code** (`ppastatic`, `ppafast`, `ppamodel`, `ppaarith`).
   Three models, chosen image by image from a sample of it: the static one
   (LOCO-I's prediction, each residual in one of 320 contexts, coded by
   rANS: a table lookup a sample, for photographs), the fast one (eight
   predictors blended, the residual coded with few binary decisions) and
   the slow one (each byte bit by bit from eight contexts, a match model,
   two mixers and an APM). A colour channel is predicted from the channel
   before: in the slow model's tuning, the largest single gain (doc/CODEC.md).
   A JNG's JPEG goes to PJA's codec.
6. **Verify.** The compressor decompresses its own stream and compares it
   with the input before writing anything.
7. **Wrap** (`ppaformat`). The `.ppa` adds the original's size, a
   BLAKE3-128 hash and its extension, so `ppa x` can refuse damage and size
   bombs before writing.

A large image is split into horizontal bands of at least 2 MB, coded on
several threads; since 0.1.1 a deflate stream of zlib levels 4 to 9
(default or filtered strategy) is also rebuilt in segments on several
threads. The streams are the same with any number of threads
and on every platform. The hot loops are in C, each with a Pascal reference
that must give the same streams.

Extracting is mostly zlib's choices rebuilt: on a 1920x1080 photo, about
0.45 s of 0.74 s on one thread (01/11/2026, the static model as 0.1.0 had
it): rebuilding a stream costs about what writing it cost zlib.

PPA's format is its own: it is not compatible with packPNG's `.ppg`.

## Further reading

- [doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md):
  every layer, every measurement, every idea tried and dropped.
- [doc/FORMAT.md](https://github.com/YadeWira/PPA/blob/main/doc/FORMAT.md):
  the `.ppa` file, byte by byte.
- [doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md):
  what every later release keeps reading.
