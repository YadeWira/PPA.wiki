# Reporting bugs

PPA checks everything it writes, so a bug usually shows as a file stored
as it is that should have been recompressed, a `.ppa` that does not
extract, or a run that ends with **"This is a bug in PPA"** (exit status 3).
Any of those is worth an issue. This page says how to make one that can be
acted on, and what it does and does not send.

## The short way

```sh
ppa report image.png -o report.txt
```

That writes a plain-text report and prints a link. Open the link: it is a
[new issue](https://github.com/YadeWira/PPA/issues/new?template=bug_report.yml)
with the report already pasted in. Add what you ran, what it printed and
what you expected, and submit. A report too long for a link (about 6,000
characters) keeps its start (PPA, the system, the command) and its end (the
image streams, the problems, what PPA does), with a line in place of the
rest saying how many lines were cut (the line before the link says so too):
paste the whole `report.txt` into the issue as well.

No file to blame? `ppa report` alone gives the part about PPA and the
machine.

## What a report contains

- **PPA**: version, stream and format versions, the commit it was built
  from, the build date, the FreePascal version, the C compiler and the
  vector code of its C loops (`c_simd`), the target.
- **The machine**: the system and its version, the processor's name, the
  code path (`c` or `pascal`), the SIMD of PJA's JPEG model (used for a
  JNG's JPEG), how many processors, how many threads.
- **The command line**, with every path cut to the file's name (an
  option's value too).
- **The file**: its BLAKE3-128 hash, its size, and its structure as
  `ppa info` gives it: the chunks by type (how many, their bytes), the
  image's header, each image stream (its bytes, its chunks, its zlib
  header), the bytes after the end, the problems (CRCs that do not match,
  no `IEND`); then what PPA does with it, by doing it in memory with `a`'s
  verification (`takes it: 1 image stream modelled (1 fast model), 5869 B
  -> 5432 B (92.55%)`, or why it stores it as it is). Above 64 MB there is
  no dry run, only the structure. For a `.ppa`: its descriptor, its stream
  and whether it extracts and verifies.

## What it does not contain

- **No image**: not a pixel.
- **No metadata contents**: text chunks (`tEXt`, `zTXt`, `iTXt`), ICC
  profiles (`iCCP`), EXIF (`eXIf`), `tIME` and `caBX` are counted and
  sized, never shown (`metadata_bytes`).
- **No folder names**: every path on the command line is cut to the
  file's name.

Read the report before sending it: it is plain text.

## Sharing the file

Most bugs need the file itself, but only you decide that:

```sh
ppa report --with-file image.png -o report.txt
```

puts a copy of the file beside the report as `ppa-report-image.png` (never
over an existing file), ready to drag into the issue. GitHub takes `.png`
files as they are; zip a `.mng`, `.jng` or `.ppa` first. If the file is
private, say so in the issue: the structure in the report is often
enough, and a maintainer may ask for a file that shows the same problem.

## Before reporting

- `ppa selftest` compresses and extracts the eleven samples built into the
  binary (PNG of several kinds, Adam7, 16 bits, APNG, MNG, JNG), on both
  code paths, with one thread and with two, and compares each `.ppa` with
  the one it must give. If it fails, that alone is the bug: report it with
  `ppa report`. The issue form asks whether it passes.
- `ppa --path=pascal a image.png` runs the Pascal reference instead of the
  C loops (`PPA_NOC=1` does the same). Both must write the same bytes: a
  problem that goes away with it narrows things down a lot; say so.
- `ppa info image.png` shows what the report will say about the file.
- `ppa t *.ppa` checks `.ppa` files without writing anything.

## Exit codes

| code | meaning |
|---|---|
| 0 | everything went through |
| 1 | a file failed (damaged, unreadable, unwritable), or the output could not be written |
| 2 | the command line was wrong |
| 3 | **a bug in PPA**: please report it |
| 130, 143, 129, 141 | ended by Ctrl-C or a signal (not a bug) |

Exit 3 covers an exception that is not about the file or the system (a
range check, an access violation), and `a`'s own check finding that the
stream does not give the file back; in that case the file is stored in the
`.ppa` as it is, whole, so nothing is lost.

## Speed problems

`ppa bench image.png` prints the system part of the report, then the best
of three runs (`-r N` for more) of `a`, `a --no-verify` and `x`, in
milliseconds and MB/s, with where the time goes; it writes nothing beside
the inputs. Paste it into the issue. `--stats` on `a`, `x` or `t` gives the
same breakdown for a real run (read, parse, encode, verify, decode,
rebuild, hash, write).

The details of `report`, `bench` and `selftest` are in
[doc/CLI.md](https://github.com/YadeWira/PPA/blob/main/doc/CLI.md#checking-and-reporting).
