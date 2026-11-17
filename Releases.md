# Releases

Every release, its binaries and their checksums are on the
[releases page](https://github.com/YadeWira/PPA/releases). Newest first:

| version | date | what changed |
|---|---|---|
| [0.5.0](https://github.com/YadeWira/PPA/releases/tag/v0.5.0) | 2026-11-16 | zopfli's PNGs (zopflipng, advpng -z4) rebuilt by zopfli's own deflate with their iterations (zopfli 1.0.3 vendored unmodified; deflate recipe kind 2, encoder 3, about 12 bytes an image), the same bits on every platform (SSE2 doubles on 32-bit x86, PPA's own correctly rounded log), in codec stream version 5, written only for a file with such an image; by level: `-2` images of up to 64 KiB of bytes, `-3` every image (its rebuild is a zopfli run, about 0.2 MB/s): png-synth's zopfli PNGs under 400 KB at `-3` 1,515,618 -> 1,344,434 B (-11.3%); the benchmark's sets the same `.ppa` as 0.4.0; 81 golden vectors. 0.4.0 refuses a version 5 `.ppa` cleanly and reads every other file 0.5.0 writes; a version 5 file does not extract on a 32-bit x86 processor without SSE2; `ppa1` unchanged |
| [0.4.0](https://github.com/YadeWira/PPA/releases/tag/v0.4.0) | 2026-11-16 | libdeflate's and oxipng's PNGs rebuilt by libdeflate's own compressor at their level (libdeflate 1.26 vendored unmodified; deflate recipe kind 2, encoder 2, about 10 bytes an image), in codec stream version 4, written only for a file with such an image: generated 57.52% -> 57.10%, oxipng's photo 316,583 -> 285,331 B, and they compress and extract faster; three levels, `-1` (`--fast`: no slow model where the fast or the static one takes the image), `-2` (the default), `-3` (`--max`), in the command, libppa (`ppa_compress_level`, `ppa_filter_encode_level`) and 7-Zip (`-mx`), none written in the file; PJA 0.9.13 for a JNG's JPEG (the same `.ppa`); BLAKE3 from pBLAKE3; 73 golden vectors. 0.3.0 refuses a version 4 `.ppa` cleanly and reads every other file 0.4.0 writes; `ppa1` unchanged |
| [0.3.0](https://github.com/YadeWira/PPA/releases/tag/v0.3.0) | 2026-11-15 | every deflate stream rebuilt, not only zlib's: deflate recipes ([doc/PREFLATE.md](https://github.com/YadeWira/PPA/blob/main/doc/PREFLATE.md)) of zlib with its flushes and parameter changes (zlib 1.3.1, 1.2.5, 1.2.3), of miniz by its flags (1.x and 3.x ported exactly, about 11 bytes an image), and of any other encoder (zopfli, libdeflate and oxipng, advpng, 7-Zip) through a predictor and its corrections; codec stream version 3, written only for a file that needs it (a file whose images are all zlib's alone is still version 2, the same bytes as 0.2.1); recipe format 2 frozen, 59 golden vectors checked on the six platforms; faster analysis of non-zlib images. 0.2.1 refuses a version 3 `.ppa` cleanly ("made by a newer PPA"); `ppa1` unchanged |
| [0.2.1](https://github.com/YadeWira/PPA/releases/tag/v0.2.1) | 2026-11-13 | faster, the same bytes: 20 photos extract on one thread in 11.5 s (15.5 s in 0.2.0), compress in 29.4 s (34.2 s); the 7-Zip plugin follows `-mmt` when extracting; `ppa1` no longer enlarges animations of many small frames (its stream and ZPAQL unchanged). The same codec stream as 0.2.0 (version 2) |
| [0.2.0](https://github.com/YadeWira/PPA/releases/tag/v0.2.0) | 2026-11-12 | the zpaq-std plugin, codec `ppa1` (PPA's static model, a 19 KB ZPAQL decoder: any zpaq extracts it; 20 photos with `-m5` 65.35% against 96.31%), frozen; the sources to vendor in every release (`ppa-<tag>-zpaqstd.tar.gz`); PJA 0.9.8 for a JNG's JPEG; two reads past an array's end fixed at their source (0.1.1's XP fault) and a guard-page heap for the tests; coverage-guided fuzzing (one slow damaged input fixed); no temporary left on a full ext4 disk; CI runs the 7-Zip plugin in a 32-bit 7-Zip; `cpu:` on 32-bit builds. The same codec stream as 0.1.1 (version 2) |
| [0.1.1](https://github.com/YadeWira/PPA/releases/tag/v0.1.1) | 2026-11-08 | damaged or hostile `.ppa` files refused cleanly in the release build (0.1.0 could crash on 719 of about 54,900 damaged variants; now about 109,000 cases, none out of bounds); the static model with 320 contexts, codec stream version 2 (20 photos 62.29% -> 60.51%, corpus 56.79% -> 56.30%, generated 61.91% -> 58.86%); the fast model 15% fewer instructions, the same bits; one file's zlib streams rebuilt on several threads (a 1920x1080 photo extracts in 0.31 s on 8 threads, 0.80 s in 0.1.0); libppa, a C library and a 7-Zip / 7-Zip-zstd plugin (method `PPA`, experimental ID `03 7F 11`), with 16 bytes kept after each heap block on Windows (an intermittent "Data Error" in 32-bit 7-Zip on XP); `doc/STABILITY.md`. The `.ppa` file is still format 1; 0.1.0's files are read, but 0.1.0 refuses 0.1.1's ("stream version 2 not known") |
| [0.1.0](https://github.com/YadeWira/PPA/releases/tag/v0.1.0) | 2026-11-07 | the first release: the `.ppa` file (format version 1) and codec stream version 1, three pixel models chosen image by image (static, fast, slow), a JNG's JPEG through PJA's stream 7; the command shaped as PJA 0.9.7's (`a`, `x`, `list`, `t`, `info`, `report`, `bench`, `selftest`); binaries for six platforms |

0.1.1's tag was made on 2026-11-07 (local time); the release was
published on 2026-11-08 UTC.

The formats freeze at 0.9.0 (decided on 2026-11-07, as PJA's). Until then
a release may write a newer format, but every `.ppa` and 7-Zip archive a
published release wrote opens in every later one: `tests/ppa1/` keeps
files 0.1.0 wrote, and CI extracts them on the six platforms. A release
meeting a newer version refuses it before decoding, never reads it as
something else. 1.0.0 is the release that brings a 7-Zip method ID of
PPA's own, once 7-Zip gives one; archives with the experimental ID keep
opening after it. Details in
[doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md).

Before 0.1.0 PPA was built layer by layer from 2026-10-31, with no
release; that history is in the git log and in
[doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md).
