# What PPA handles

The whole PNG family, since the first release (0.1.0). The four formats
share one layout, an 8-byte signature and then chunks, so one reader takes
them all:

| format | signature | where the image is |
|---|---|---|
| PNG | `\x89PNG` | IDAT: a zlib stream, split over as many chunks as the encoder liked |
| APNG | `\x89PNG` | IDAT for the first frame, fdAT for each later one |
| MNG | `\x8AMNG` | each embedded PNG's IDAT, and each embedded JNG |
| JNG | `\x8BJNG` | JDAT: a JPEG; its alpha in IDAT (zlib) or JDAA (a JPEG) |

## Modeled as images

**PNG and APNG**
- every colour type and bit depth: gray, RGB, palette, gray and alpha,
  RGBA; 1, 2, 4, 8 and 16 bits; Adam7 interlacing; any line filter, line by
  line
- each deflate stream rebuilt bit for bit from a recipe, found by search
  and checked to give the very bits back
  ([doc/PREFLATE.md](https://github.com/YadeWira/PPA/blob/main/doc/PREFLATE.md));
  a stream may be cut into chunks of any length, empty IDATs included:
  - zlib's, from zlib's own parameters (level 1 to 9, the default,
    filtered, Huffman-only and RLE strategies, memLevel, windowBits);
  - since 0.3.0, zlib's with flushes and parameter changes (zlib 1.3.1,
    1.2.5 and 1.2.3), miniz's (1.x and 3.x) from its flags, and any other
    encoder's (zopfli, advpng, 7-Zip, pngcrush's odd modes) from a
    predictor that follows zlib's way of working and the few places where
    the stream parts from it;
  - since 0.4.0, libdeflate's (1.19 to 1.26) and so oxipng's (its `-o1` is
    libdeflate's level 10, `-o2` 11, `-o3` and over 12), by libdeflate's
    own compressor at the stream's level: about 10 bytes an image;
  - since 0.5.0, zopfli's (zopflipng, advpng `-z4`), by zopfli's own
    deflate with the stream's iterations: about 12 bytes an image, for
    images of up to 64 KiB of bytes at the default level and any at `-3`
    (rebuilding one is a zopfli run, about 0.2 MB/s);
  - since 0.6.0, oxipng's `--zopfli` too (a Rust port of zopfli, whose
    optimal pass parts from zopfli's in three places), as zopfli's variant
    1, with the same limits
- the pixels coded by one of three models, chosen image by image: an image
  of 8-bit samples that is not a palette takes the static model (a table
  lookup a sample: photographs) unless a sample of the image shows it more
  than 15% larger than the fast model, or the image is under 256 KB
  unfiltered; then the slow model if it is 10% smaller than the fast one,
  else the fast one. Palettes, 1, 2 and 4-bit
  and 16-bit images take the slow model. `ppa a -3` (`--max`) takes the
  slow model for every image, `ppa a -1` (`--fast`, since 0.4.0) never
  where the static or the fast one takes the image (since 0.1.1 the static model has 320 contexts, and is
  taken within 15% of the fast one instead of 25%)
- every APNG frame's stream (fdAT, without its sequence numbers, which are
  recorded) the same way
- Apple's **CgBI** PNG (iPhone apps), whose IDAT is bare deflate without
  the zlib header

**MNG**: the PNG and JNG images it embeds, each as above.

**JNG**: the JPEG (JDAT, and JDAA for a JPEG alpha channel) through
[PJA](https://github.com/YadeWira/PJA)'s codec, vendored unmodified from
PJA 0.6.1 with its version 7 model; a zlib alpha channel (IDAT) as a PNG
stream. On the corpus's 13 JNG files (85,403 bytes): 63.48%, against
88.54% as bytes (01/11/2026, with PJA 0.6.0, whose streams 0.6.1 gives
the same).

**Odd files**, taken and given back as they are: a CRC that is wrong (kept;
a right one is computed again), bytes after IEND (MEND in an MNG), a file
cut short (kept from where the bytes stop being chunks), chunks between the
IDATs. What can be recompressed in them is.

## As bytes

Anything else in a file of the family goes through with a byte model, and
`ppa info` says what PPA does with each image stream:

- an image whose pixels and recipe would not take less than its deflate
  stream (noise, a few colours: a recipe of an optimizer's stream can
  cost more than the model saves); until 0.3.0 every stream zlib did not
  write went this way
- zlib level 0 (stored blocks only): not predicted yet
- the zlib streams of text and colour-profile chunks (zTXt, iTXt, iCCP):
  not modeled yet
- an image whose line filter byte is above 4, or whose stream holds fewer
  bytes than its header needs
- a JNG's JPEG that PJA does not take or does not make smaller
- since 0.1.1, a file's images past 2 GiB of image data in all (each
  image's filtered bytes; one image at most 1 GiB): the decompressor
  refuses a stream that asks for more, so the compressor never writes one

A file that is not of the PNG family, or that the codec does not make
smaller, is stored in the `.ppa` as it is (not an error).

## Every case is checked

PPA keeps an image stream as an image only if its recipe gives its
deflate bits back exactly (checked, not assumed); otherwise it goes as
bytes. And `ppa a` decompresses its whole stream and compares it with the
input before writing anything. Tested on the 14 synthetic files of
`tests/png` (every colour type, Adam7, split IDATs, APNG, MNG, JNG, a wrong
CRC, a cut file), the 70 files of the PNG family of a shared sample corpus
(45 PNG and APNG, 12 of them CgBI, 12 MNG, 13 JNG), 20 photographs written
as PNG, 75 generated files (zlib levels, filters and strategies, colour
types, optipng, oxipng), and tens of thousands of damaged variants of each
layer's input ([tests/README.md](https://github.com/YadeWira/PPA/blob/main/tests/README.md),
[doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md#measurements)).
