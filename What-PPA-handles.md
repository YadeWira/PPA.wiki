# What PPA handles

The whole PNG family. The four formats share one layout, a signature and
then chunks, so one reader takes them all:

| format | signature | where the image is |
|---|---|---|
| PNG | `\x89PNG` | IDAT: a zlib stream, split over as many chunks as the encoder liked |
| APNG | `\x89PNG` | IDAT for the first frame, fdAT for each later one |
| MNG | `\x8AMNG` | each embedded PNG's IDAT (and each embedded JNG) |
| JNG | `\x8BJNG` | JDAT: a JPEG; its alpha in IDAT (zlib) or JDAA (a JPEG) |

Also an iPhone's CgBI PNG, whose IDAT is bare deflate, without the zlib
header.

What is kept as it is, byte for byte: every other chunk; a CRC that is
wrong (a right one is computed again); and the bytes after the last chunk,
after IEND (MEND in an MNG) or from where the bytes stop being chunks, so a
file cut short keeps what it has.

The zlib streams of text and colour-profile chunks (zTXt, iTXt, iCCP) are
not modelled yet: they go as bytes.
