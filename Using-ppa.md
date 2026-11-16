# Using ppa

```
ppa a [options] FILE...     compress:  image.png -> image.ppa, anim.mng -> anim.ppa
ppa x [options] FILE...     extract:   image.ppa -> image.png (the original's extension)
ppa list FILE...            what each .ppa holds: original size, stored size, extension, hash
ppa t FILE...               test each .ppa: extract and verify in memory, write nothing
ppa info FILE...            the structure of each file, and what PPA does with it
ppa report [FILE]           a bug report (no pixels, no metadata) and a link to open an issue
ppa bench FILE...           how fast this machine runs a, a --no-verify and x on them
ppa selftest                the samples inside the binary, on both code paths
ppa --version, ppa -V       the build, the compilers, the system and the code path
```

The command is shaped as PJA's: the same commands, switches, writes and
exit statuses, so a script for one works for the other.

## Examples

```sh
ppa a image.png                     # image.ppa next to it
ppa a *.png --output-dir=packed     # many files into a folder
ppa x packed/*.ppa -o restored/     # back, into another folder
ppa list packed/*.ppa               # sizes and hashes, without extracting
ppa t packed/*.ppa                  # check them without writing anything
ppa a -th 2 images/*.png            # at most two threads
ppa a -3 drawing.png                # the slow model for every image (--max)
ppa a -1 *.png                      # quicker to extract (--fast)
ppa info anim.png                   # what is inside, and what PPA does with it
ppa a --json *.png > out.jsonl      # one JSON object a file, then a summary
```

On Windows `ppa` expands `*` and `?` itself (`cmd` leaves that to each
program): `ppa a images\*.png` works there too. Only the file name may
hold them, not a folder's name; a pattern that matches nothing stays as
it is and fails as a file that cannot be read.

## Switches

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output (only with something that verified) |
| `-th N`, `--threads=N` | threads; by default the processors, up to 8; the `.ppa` is the same bytes whatever the threads |
| `-1`, `--fast` | `a`, `info`, `bench`: level 1 (since 0.4.0): no slow model where the static or the fast one takes the image; quicker to extract |
| `-2` | the default level |
| `-3`, `--max` | `a`, `info`, `bench`: level 3, every image with the slow model: smaller, ten to forty times slower to extract; `x` needs no level |
| `--no-verify` | `a`: skip decompressing the stream before writing (the `.ppa` is the same bytes) |
| `--max-output=SIZE` | `x`, `t`: refuse an original declared above SIZE (`256M` by default; `0` = no limit) |
| `--keep-corrupt` | `x`: keep an output that does not verify as `NAME.corrupt` |
| `-n`, `--dry-run` | do everything but write |
| `--no-sync` | `a`, `x`, `report`, `bench`: do not wait for each output to reach the disk before it takes its name (a few percent faster on a real disk; a power cut may then leave an output empty or missing) |
| `--clean-temps` | `a`, `x`: delete the temporaries an interrupted run left (only PPA's, older than an hour, whose process is gone) |
| `-q`, `--quiet` | only errors |
| `--stats` | `a`, `x`, `t`: where each file's time went, its threads and bands, and a line for the run |
| `--json` | `a`, `x`, `t`, `info`, `list`: one JSON object a line for each file, then a summary |
| `--path=PATH` | the hot loops in `c` (the default) or in `pascal`, the reference; both write the same bytes |
| `--` | everything after it is a file, even if it starts with a dash |

`report` also takes `-o REPORT` and `--with-file`, and `bench` takes `-r N`
(runs of each measure, the best counts): see
[[Reporting bugs|Reporting-bugs]].

By default an image of 8-bit samples takes the static model, or the fast
or the slow one where a sample of the image shows the static one loses
much (drawings); `-3` (`--max`) forces the slow one, `-1` (`--fast`)
never takes it where another model takes the image. The README's
[benchmarks](https://github.com/YadeWira/PPA#against-other-compressors)
give both, and [[Benchmarks|Benchmarks]] the details.

## What to expect

- **An existing output is never replaced without `-f`**, and with `-f`
  only by something that verified.
- **With several inputs, `-o` must be a directory**; two inputs with the
  same output, or an output that is another input, fail instead of
  overwriting each other.
- **The original's extension comes back as it was** (`image.PNG` stays
  `image.PNG`, `anim.mng` stays `anim.mng`).
- **A `.ppa` is never more than 37 bytes larger than its original**, plus
  the extension it keeps: a file PPA does not take, or does not make
  smaller, is stored as it is
  ([doc/FORMAT.md](https://github.com/YadeWira/PPA/blob/main/doc/FORMAT.md)).
  That is not an error; `ppa info` says why.
- **Nothing is written under an output's name until it is complete and on
  the disk**: a temporary (`.ppa-tmp-PID-N`) takes the name at the end;
  Ctrl-C deletes it. See [[Safety and robustness|Safety-and-robustness]].
- **A `.ppa` written by a newer PPA is refused** cleanly ("made by a newer
  PPA"), never read as something else; every later release reads what a
  published release wrote
  ([doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md)).

Exit status: 0 when every file went through, 1 when any failed (each with
its own line on stderr), 2 for a usage error, 3 for a bug in PPA (it says
so, and how to report it: [[Reporting bugs|Reporting-bugs]]), and 130, 143,
129 or 141 when SIGINT (Ctrl-C), SIGTERM, SIGHUP or SIGPIPE ended it (the
files being written are deleted first; `STATUS_CONTROL_C_EXIT` on
Windows).

The full manual, with `info`'s, `--stats`' and `--json`'s output and the
reasons behind each choice, is
[doc/CLI.md](https://github.com/YadeWira/PPA/blob/main/doc/CLI.md).
