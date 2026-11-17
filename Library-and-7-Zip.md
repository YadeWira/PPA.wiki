# Library and 7-Zip

Since 0.1.1 every release has a `ppa-<version>-lib-<platform>` archive for
the six platforms (Linux x86-64, x86 and arm64, macOS arm64, Windows x64
and x86): `libppa` (`ppa.dll`, `ppa.so` or `ppa.dylib`), its header
`ppa.h`, `LIBRARY.md`, PPA's license, and PJA's license and notice (its
codec takes a JNG's JPEG). The one file is two things, shaped as PJA's `libpja`.

## A codec for 7-Zip and 7-Zip-zstd

Put the library in the `Codecs` folder next to 7-Zip (create it if it is
not there):

- Windows: next to `7z.exe`, for [7-Zip](https://7-zip.org) or
  [7-Zip-zstd](https://github.com/mcmilk/7-Zip-zstd); the x64 `ppa.dll`
  for 64-bit 7-Zip, the x86 one for 32-bit 7-Zip;
- Linux and macOS: next to `7z` and `7z.so`, 7-Zip 23 or later. p7zip (the
  old port, `7z` 16.02) builds its interfaces differently and does not load
  it.

`7z i` then lists `37F11 PPA`, and

```sh
7z a -m0=PPA -m1=LZMA2 images.7z images/     # 7-Zip
7z a -m0=PPA -m1=zstd  images.7z images/     # 7-Zip-zstd
7z x images.7z
```

**From 7-Zip's window:** in *Add to archive* (archive format `7z`), write
`0=PPA 1=LZMA2` in **Parameters** (7-Zip-zstd: `0=PPA 1=zstd`).

**The level** (since 0.4.0): 7-Zip's `-mx` (or *Compression level* in its
window, or `-m0=PPA:x9` for PPA alone) picks PPA's: `-mx1` to `-mx3` its
`-1` (no slow model where the fast or the static one takes the image:
quicker to extract), `-mx4` to `-mx6` (7-Zip's default is 5) its `-2`,
`-mx7` to `-mx9` its `-3` (the slow model for every image: smaller, ten
to forty times slower to extract; since 0.5.0 also every zopfli image
rebuilt exactly, a zopfli run each). Extracting needs nothing.

PPA works as a filter, first in the chain: it finds the PNG, MNG and JNG
files in the solid block (by their signature, then by walking their chunks
to `IEND` or `MEND`), recompresses each one that comes back byte for byte
and gets smaller, and passes every other byte through untouched to LZMA2
or zstd, which still find what repeats across files. A file whose chunks
do not add up, that PPA does not take, or that does not get smaller stays
among the raw bytes. **Extracting needs the plugin too**, in every 7-Zip
that opens the archive.

Measured on 16/11/2026 with 7-Zip 25.01 and PPA 0.5.0 on Linux (two Xeon
E5-2697A v4; `-m0=PPA -m1=LZMA2 -mmt=8`, one archive per set, every file
extracted and compared): the archive against the input, the times to write
and to extract it.

| set | files | 7-Zip + PPA | 7-Zip alone | `ppa` alone |
|---|---|---|---|---|
| photos as PNG | 20 | **60.51%**, 5.8 / 2.3 s | 99.11% | 60.51% |
| the PNG family of a sample corpus | 70 | **41.98%**, 61.5 / 27.7 s | 84.36% | 56.22% |
| generated | 75 | **25.71%**, 17.3 / 7.3 s | 70.69% | 57.10% |

Where files repeat an image (the corpus holds the same pictures in several
files, the generated set five images written many ways), LZMA2 after PPA
finds the repeats PPA alone cannot; on the photos, which repeat nothing,
the archive is the size of `ppa` alone. Against Aqueous, zpaq-std and the
rest: [[Benchmarks|Benchmarks]].

Threads: `-mmt` sets the filter's when compressing. When extracting, 7-Zip
gives its thread count only to the first coder that takes one (LZMA2), so
PPA uses the processors, up to 8 (2 in a 32-bit 7-Zip, whose memory the
slow model's tables would fill).

Checked on 07/11/2026 with 7-Zip 25.01 on Windows XP SP3 (x86), Windows 7
SP1 (x86 and x64) and Windows 10 (x86 and x64): an archive of 40 files
written, tested and extracted through the plugin, every file back. CI
builds the library on the six platforms and, on Linux and Windows x64,
writes and extracts an archive of every sample through a real 7-Zip
([[Platforms|Platforms]]).

### The method ID

`PPA`, one stream, under `03 7F 11`: the slot 7-Zip's `DOC/Methods.txt`
keeps for an experimental method, beside PJA's `03 7F 01` and `03 7F 02`,
so both plugins can sit in the same `Codecs` folder. PPA moves to an ID of
its own with 1.0.0, once 7-Zip gives one, and keeps reading archives
written with this one. Until the formats freeze at 0.9.0, an archive a
later release wrote may not open with an earlier plugin: 7-Zip then says
"Unsupported Method" for the block's files (damaged data gives "Data
Error"). What every later release keeps reading is in
[doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md).

## A C library

`ppa.h`, for any program:

```c
void *out; size_t n;
if (ppa_compress(png, size, &out, &n, 4) == PPA_OK) {   /* a .ppa */
  /* ... */
  ppa_free(out);
}
/* PPA_E_NOT_TAKEN: not a file PPA takes or makes smaller; store it as is */
```

- `ppa_compress` / `ppa_decompress`: one file in memory to a `.ppa` (the
  command's format, with size and BLAKE3 hash inside; no extension kept)
  and back, checked against that size and hash. `max_size` caps the
  original's size.
- `ppa_filter_encode` / `ppa_filter_decode`: the filter 7-Zip uses, over
  read and write callbacks, for an archiver that writes many files as one
  stream. Its format (`PPAF` version 1) is in LIBRARY.md.
- `ppa_compress_level` / `ppa_filter_encode_level` (since 0.4.0): the same
  at a level, `PPA_LEVEL_FAST`, `PPA_LEVEL_DEFAULT` (what the others do) or
  `PPA_LEVEL_MAX`; nothing records it, every release reads a file of any
  level.
- `ppa_deflate_ctx_new` / `ppa_deflate_analyze` / `ppa_deflate_rebuild` /
  `ppa_deflate_ctx_free` (since 0.7.0): one loose deflate stream at a
  time (a PDF's, a ZIP's; for PDA), raw or zlib, to the bytes it holds and
  a recipe (a version byte and PPA's recipe format), and back bit for bit.
  A context per thread keeps zlib's tables and the last stream's recipe,
  tried first; `consumed` says where the stream ended. LIBRARY.md has the
  details.
- `ppa_free` frees what the library returned (never `free()`);
  `ppa_version` gives `"ppa 0.7.0"`.

Every function can be called from several threads at once, no exception
leaves the library, and errors are return codes: `PPA_OK`,
`PPA_E_NOT_TAKEN`, `PPA_E_DATA`, `PPA_E_MEMORY`, `PPA_E_READ`,
`PPA_E_WRITE`, `PPA_E_ARG` and `PPA_E_VERSION` (written by a newer PPA).
More codes may come; treat one you do not know as an error.
`pas/lib/test_lib.c` is the test (98 checks) and an example.

## What it took on Windows

On Windows the library takes its memory from the process heap, not
FreePascal's own: FreePascal 3.2.2's heap, in a DLL, deletes its lock when
the thread that loaded the DLL ends, and 7-Zip's file manager loads codecs
from such a thread. Each block has 16 bytes to spare after it, because
FreePascal's code reads a few bytes past the end of an array; on Windows
XP that made a 32-bit 7-Zip fail now and then with "Data Error" (found
testing 0.1.1 in the VMs, fixed before it was published). These and the other traps are on
[[FreePascal pitfalls|FreePascal-pitfalls]].

Building it, the C interface in full, and the filter's stream:
[doc/LIBRARY.md](https://github.com/YadeWira/PPA/blob/main/doc/LIBRARY.md).
