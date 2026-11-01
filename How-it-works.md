# How it works

A PNG's pixels are already compressed, with deflate. To compress them
better, PPA has to undo deflate, model the pixels, and on the way back
write **the same deflate bits** the original had, although deflate leaves
the encoder many choices. Each layer below gives back exactly what it took.

1. **Chunks** (`ppapng`). The file is split into its chunks, and the data
   of the image chunks is gathered into one stream per image, as a decoder
   reads it. Recorded: where each stream was cut into chunks, APNG's
   sequence numbers, a CRC that was wrong, bytes after the end.
2. **Deflate**. (a) `ppadeflate` inflates each stream and records every
   choice its encoder made: block ends and types, a dynamic block's header
   as written, every literal and match, the pad bits. (b) `ppazlib`, a port
   of zlib 1.3's deflate, predicts those choices from the bytes alone: a
   stream zlib wrote is told by its parameters (level, strategy, memLevel,
   windowBits), and one it did not will be told by its differences from the
   prediction.
3. **Pixels**: each scanline's filter undone, Adam7 undone.
4. **Arithmetic coder**, and 5. **context model** of the pixels: where the
   size is won.
6. **Stream**: the compressed stream, decompressed and compared when
   compressing.
7. **File and command**: the `.ppa` file (with a BLAKE3 hash of the
   original) and `ppa`.

Details, and everything measured, in
[CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md).
