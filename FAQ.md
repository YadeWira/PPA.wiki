# FAQ

**Is it really lossless?**
Yes, to the byte, not just the pixels. `ppa x` gives back the very file
you compressed: chunks, metadata, zlib streams and all. `ppa a` checks it
before writing, and `ppa x` checks the size and a BLAKE3 hash before
writing.

**Can I open a `.ppa` made on another computer?**
Yes. The streams are the same bytes on Linux, macOS and Windows, 32 or 64
bits, on either code path (C or Pascal) and with any number of threads;
CI compares them on all six platforms ([[Platforms]]).

**What if a file is not one PPA understands?**
It still goes through: a file that is not of the PNG family, or that the
codec does not make smaller, is stored in the `.ppa` as it is, 37 bytes
plus its extension larger than the original. Since 0.3.0 a deflate
stream of any encoder (zopfli, libdeflate, advpng) is rebuilt too, not
only zlib's; since 0.4.0 libdeflate's and oxipng's exactly, by
libdeflate's own compressor. `ppa info FILE`
says what PPA does with a file ([[What PPA handles|What-PPA-handles]]).

**What happens with a damaged `.ppa`?**
`ppa x` refuses it and writes nothing. With `--keep-corrupt` the output
that does not verify stays as `NAME.corrupt`. PPA does not repair a `.ppa`: keep
backups, or use an archiver with recovery records. 0.1.0 could crash on
some damaged or hostile files; 0.1.1 refuses them cleanly, so upgrade if
you extract files you did not make ([[Safety and robustness|Safety-and-robustness]]).

**Which level?**
`-2`, the default: a sample of each image picks its model, the static one
for photographs (quick to extract), the fast or the slow one where the
static one loses much (drawings). `-3` (`--max`) takes the slowest and
smallest model for every image: about a tenth smaller on photographs, and
ten to forty times slower to extract. `-1` (`--fast`, since 0.4.0) never
takes the slow model where another takes the image: drawings a little
larger, extracted about three times as fast on the corpus. Since 0.5.0
the level also says which zopfli images (zopflipng's) PPA rebuilds
exactly, a zopfli run each when extracting: none at `-1`, those of up to
64 KiB at `-2`, all at `-3`. The level is
not written in the `.ppa`: `ppa x` needs none. In 7-Zip, `-mx1` to `-mx3`
are PPA's `-1`, `-mx7` to `-mx9` its `-3`.

**How many threads does it use?**
All processors, up to 8, unless you pass `-th N`. Several files run at
once; a big image is also split into bands, and its zlib streams are
rebuilt in parallel when extracting. The `.ppa` is the same bytes whatever
the threads.

**Can 0.1.0 open what 0.1.1 writes?**
Not always: 0.1.1 writes codec stream version 2, which 0.1.0 refuses
("stream version 2 not known"). Every later release reads what every
published release wrote ([[Releases]]).

**Does it read packPNG's `.ppg` files?**
No. PPA is packPNG's successor, but with a codec and format of its own;
keep packPNG to extract old `.ppg` files. packPNG is also one of the
yardsticks PPA is measured against ([[Benchmarks]]).

**Can I use it inside 7-Zip or zpaq?**
7-Zip and 7-Zip-zstd: yes, since 0.1.1, with libppa as a codec
(`7z a -m0=PPA -m1=LZMA2`); the archive needs the plugin to be extracted
([[Library and 7-Zip|Library-and-7-Zip]]). zpaq-std: since its 2.9.0, codec `ppa1`, `-sa` ([[The zpaq-std plugin|The-zpaq-std-plugin]]).

**Something went wrong. How do I report it?**
`ppa report FILE -o report.txt` writes a report without pixels, metadata
contents or folder names, and prints a link that opens the issue filled
in ([[Reporting bugs|Reporting-bugs]]). A bug in PPA ends a run with exit
status 3.

**Does it encrypt?**
No. Use a tool made for that. The stored hash catches accidents, not
tampering.

**macOS says the program cannot be opened.**
The binaries are not signed: run `xattr -d com.apple.quarantine ppa` once
([[Installing]]).
