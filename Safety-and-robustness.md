# Safety and robustness

PPA's first rule: the original comes back byte for byte, or nothing is written. This page measures what that means against the other byte-exact PNG recompressors: packPNG 2.0l (the binary installed as `/usr/bin/packPNG`, which prints v2.0l; the benchmarks use 2.0b) and precomp 0.4.7, with PPA 0.1.1 (a local build that prints `ppa 0.1.1`, codec stream 2, format 1). Measured on 07/11/2026 with PJA's method and harness ([PJA's page](https://github.com/YadeWira/PJA/wiki/Safety-and-robustness)); one tool thread each, a 60 s timeout, `ulimit -v 8000000`.

## What PPA does

- **Verifies before writing.** Compressing decompresses the result and compares it with the input; extracting checks the stored size and BLAKE3-128 hash. On a mismatch nothing is written ([doc/CLI.md](https://github.com/YadeWira/PPA/blob/main/doc/CLI.md#nothing-written-that-did-not-verify)).
- **Writes atomically and durably.** An output goes to a temporary `.ppa-tmp-PID-N` in the same directory, is flushed to the disk (`fsync`; `FlushFileBuffers` on Windows), and only then takes its name without replacing anything; on Unix the directory is flushed after. With `-f` the temporary is renamed over the old entry, never written through a link. The file layer is PJA's (`pas/ppafs.pas` is its `pjafs.pas`).
- **Cleans up after a signal.** SIGINT, SIGTERM, SIGHUP and SIGPIPE (on Windows Ctrl-C, Ctrl-Break, closing the console) delete the temporaries being written; the exit status is the signal's (130, 143, 129, 141). What a `kill -9` leaves is named by the next run in that directory and deleted only with `--clean-temps`.
- **Refuses bombs before decoding.** The `.ppa` declares the original's size: at most 65,536 times the payload, and `--max-output` (256 MB by default) caps it ([doc/FORMAT.md](https://github.com/YadeWira/PPA/blob/main/doc/FORMAT.md#limits)). Inside the codec, each image's size is checked before it is allocated (an image stream of L bytes holds at most 1,100 L), and all of a file's images together are capped at 2 GiB.
- **Refuses what it does not know.** A `.ppa`, codec stream, filter stream or filter record from a newer PPA is a clean "newer PPA" error, never a misread ([doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md)).
- **Fails safely inside.** The Pascal units are compiled with range and overflow checks, mandatory (`pas/ppa.inc`; a unit without them does not compile). The release build turns them off in the five hot units (`-dPPA_FAST`: the arithmetic coder, the three pixel models, zlib's predictor), so the suite and CI run the damaged `.ppa` files through the release build too.

## The comparison

The sample: 20 files of 14.9 to 266 KB (2.33 MB in all): 10 from the generated benchmark set (zlib levels and filters, optipng, a 256-colour palette, 16 bits, Adam7) and 10 from the shared corpus (PNG, an iPhone CgBI PNG, two MNG, a JNG, an odd PNG whose IDAT PPA keeps as bytes). All 60 round trips (20 files, 3 tools) were byte-exact before damaging anything. The disk-full, symbolic-link and kill rows used one bigger file, a 432,315 B photo.

| test | PPA 0.1.1 | packPNG 2.0l | precomp 0.4.7 |
|---|---|---|---|
| Single-bit flips in the compressed file: 4,000 per tool (20 files x 200). Error / silent wrong output (exit 0) / crash / timeout / identical | **4000 / 0 / 0 / 0 / 0**. All exited 1 with a message; none left an output | 3061 / 406 / 527 / 0 / 6. 400 of the silent ones are in the 2 files it stored raw, 6 in the JNG. The 527 crashes are SIGABRT from a Rust panic in preflate that cannot unwind across FFI; no output left | 3723 / 269 / 5 / 0 / 3. 200 silent in the 1 file it stored, 69 in coded files; 65 of the 269 printed an error but exited 0. The 5 crashes: 4 SIGSEGV (the JNG), 1 SIGABRT (`std::bad_alloc`) |
| Silent wrong output in the files the tool coded (not stored) | 0 of 4000 | 6 of 3600 | 69 of 3800 |
| Output file left on disk after a reported error | No (0 of 4000) | No | Yes, in all 3723 error cases (partial or empty); the 5 crashes left 0-byte files |
| Hash of the original stored in the file | Yes: BLAKE3-128 and the size ([FORMAT.md](https://github.com/YadeWira/PPA/blob/main/doc/FORMAT.md)). It caught 204 of the 4000 flips: 200 in the file whose IDAT goes as bytes (any flip there decodes), 4 in the hash field itself | No (source read: header with magic, version, flags, name, sizes) | No (source read). The default LZMA2 layer has xz's CRC32 of precomp's intermediate stream, not of the original; 200 of 200 flips in the stored file came back wrong with exit 0 |
| Compressor decodes and compares before writing, by default | Yes (`--no-verify` turns it off) | No (`-ver` turns it on) | No (`-pfverify` re-encodes each deflate stream; the whole file is not checked) |
| Compressor fuzz (1,000 mutated inputs, the same for all three): taken but not restored | **0** of 1000 taken (901 coded, 99 stored) | 7 of 899 taken (all from the JNG seed; `a` and `x` exit 0, different bytes; `-ver` refuses the one re-run) | 0 of 1000 taken |
| Disk full (tmpfs at 50% of the output), `a` and `x` | rc 1 "No space left on device", nothing left; an old file under the output name is kept (`-f`) | rc 1, nothing left; an old file is kept (`-o`) | rc 3, output deleted; an old file under the name is lost |
| Output name is a symbolic link (to a victim file, or dangling) | Refuses without `-f`. With `-f`, the link is replaced by a regular file: the victim is untouched and no dangling target is created | Replaces the link with a regular file (`.tmp` and rename), victim untouched; it also replaces an existing plain output without `-o` | Asks before replacing an existing target; a dangling link's target is created without asking. Answering "y", it writes through the link and overwrites the victim |
| Killed during the write (SIGKILL, 80 trials per tool: at 20%, 50% and 90% of the median time, and as soon as a new entry appears) | 73 killed: final name absent in all 73 (20 left a hidden `.ppa-tmp-PID-N`); the 7 not killed complete | 59 killed: absent in 51, complete in 8 (killed after the rename); never partial | 75 killed: **empty in 65, partial in 10** under the final name; it also leaves `~temp*.dat` |
| Format: version; a newer file read by an older decoder | Format version and codec stream version; a newer one is refused before decoding (0.1.0 refuses 0.1.1's files: "stream version 2 not known"). Written promise in [doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md); formats frozen from 0.9.0 | README: "every 2.0x release decodes any other 2.0x's output"; pre-2.0 files not read | Refuses any `.pcf` whose version is not exactly its own; no promise |

"Silent" means exit code 0 with output that is not the original. Most of the others' silent outputs are in files they keep as they are, where nothing but a hash of the original can see a flip; both splits are in the table.

## Damaged files in the release build (0.1.1)

The table above measures 0.1.1. Before it, a fuzzing audit of the release build (about 109,000 cases, each finding reproduced on its own) found that **0.1.0 crashed (SIGSEGV) on 719 of about 54,900 damaged variants** of a sample. The checked build refused them; the release build, without range checks in its hot units, did not. The causes, all fixed in 0.1.1 (commit `2bdd3c7`):

- a decoded line filter of 5 to 7 indexed past the six-entry filter table (slow and fast models);
- a static model rANS state below 2^23 (a zeroed stream) looped forever;
- a few hundred bytes could make the decoder allocate gigabytes: image sizes are now checked before allocating, a file's images capped at 2 GiB together (the compressor keeps the images past that as bytes, so it never writes what it would refuse), and chunk and stream counts bounded by the declared size.

Upgrade from 0.1.0 if you extract files you did not make. Since 0.1.1 `pas/run_tests.sh` and CI (on six platforms) run the damaged `.ppa` variants through a release build as well as the checked one.

## The test suite under damage

`pas/run_tests.sh` damages the repository's 14 samples layer by layer, on every run. The counts are [doc/CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md#measurements)'s, measured on 31/10/2026; layer 2a then flipped the first 512 bytes of each stream, and the suite now flips the first 256:

| layer | what is damaged | variants | result |
|---|---|---|---|
| 1, file ↔ chunks | every bit of the first 512 bytes, and cuts | 64,568 | each comes back byte for byte or is not of the family; no exception |
| 2a, zlib streams | every bit of the first 512 bytes of each stream, and cuts | 68,264 (51,275 decode) | what decodes comes back bit for bit; no exception |
| 7, the `.ppa` file | every bit of header and descriptor, the payload's first bytes, one byte in 499 of the rest, cuts | 20,062 | every one refused, none another file, no exception |

Each test demands a minimum number of cases, so one that runs none is not green.

## Coverage-guided fuzzing

`pas/tests/fuzz/` runs libFuzzer (ASan, UBSan) and AFL++ in qemu (a guard
page after every heap block) on the decoders, the filter and, since
0.7.1, the library's `ppa_deflate_*`: any stream analyzed (its recipe
must rebuild it bit for bit), any recipe rebuilt. Their first campaign
(17/11/2026) found reads of up to 3 bytes past an array in six places:
FreePascal compiles `w[i] and $1F` on an array of Word, or `b[i] and $20`
on bytes, to a 4-byte load. FreePascal's heap (and `ppaheap` on Windows)
leaves room after a block, so none failed in practice, but one read the
caller's memory (`ppa_deflate_analyze`'s FDICT check on a 2-byte
stream). All fixed in 0.7.1; a second campaign of 30 minutes a target:
nothing.

## How it was measured

Everything is in `/mnt/IA_LAB/agentes/ppa/safety` (`RESULTS.md` has the method and the raw counts); the repository and the sets were not written to. The harness is PJA's (`harness.py`, `fuzz.py`'s `mutate()`, `killtest.sh`, `full.sh`, the symlink tests).

1. **Bit flips** (`harness.py flip 200`, `flip.tsv`): for each tool and file, 200 (position, bit) pairs drawn with `random.Random(f'{tool}/{file}/2026-11-07')`; each flipped file decompressed in a fresh directory (`ppa x -q -th 1`, `packPNG x -np -th1`, `precomp -r -lt1`) and compared with the original's SHA-256. `python3 -I rep.py TOOL FILE POS BIT` re-runs one case.
2. **Hash**: PPA from `doc/FORMAT.md` and row 1; packPNG and precomp from their sources (`packpng.cpp`, `precomp.cpp` `write_header`).
3. **Verify by default**: from the sources (`static bool verify = false;` in packPNG, `bool preflate_verify = false;` in precomp).
4. **Compressor fuzz** (`harness.py fuzz 1000`): 1,000 inputs mutated with PJA's `mutate()`, seeded with `random.Random('ppa-fuzz-2026-11-07')`, kept in `fuzz_in/`. "Taken" = exit 0 and an output; a taken input is decompressed and compared. precomp's exit 2 with a `.pcf` ("Recompressed streams: 0/N") counts as taken.
5. **Disk full** (`full.sh`): `unshare -rm` mounts a tmpfs at 50% of the output, without sudo; each tool with nothing at the name and with an old file holding `OLDCONTENT`.
6. **Symbolic links** (`symlink.sh`): the output name a link to a file holding `VICTIM`, or dangling; `a` and `x`, without and with each tool's replace switch.
7. **Kill** (`killtest.sh TOOL`): PJA's script, 80 trials per tool.
8. **Format promise**: `doc/STABILITY.md` and `tests/ppa1/` (files 0.1.0 wrote, extracted by every build); packPNG's README; precomp's source.

## Limits and caveats

- Only 20 files, all under 270 KB: no big photos in the flip and fuzz rows.
- The silent counts for packPNG and precomp are dominated by the files they stored raw; the split is given.
- Fuzz effort was a fixed 1,000 inputs per tool; the fuzzer is not coverage-guided and ran without ASan.
- Unlike in PJA's run, the hash did a real share of the work here (204 of 4,000): a flip inside image data PPA keeps as bytes decodes without complaint, and only the hash sees it.
- Disk full was tested on tmpfs in a user namespace; ext4 was not tested.
- The kill trials show what a SIGKILL leaves under the output's name; behaviour after a real power cut was not measured.
- The cost of flushing each output: `doc/CLI.md` gives about 16 ms a file on a SATA SSD, hidden by a thread that writes and flushes beside the next file's work; `--no-sync` turns it off. A whole-run comparison with and without it was not measured for PPA.
- One person ran these tests; no second pass re-ran them.
- On whether this is thanks to Pascal: no. Every advantage here comes from design choices any language could make: a stored hash and size, decode-and-compare before writing, a temporary that takes the name only when complete and on the disk, no writing through links, and refusing versions it does not know.

## What PPA does not do

- **Repair.** A damaged `.ppa` is detected, not repaired: keep backups, or store `.ppa` files in an archiver with recovery records (RAR, par2).
- **Authenticate.** The hash catches accidents (a disk, a network, a hand), not someone who rewrites a `.ppa` and its hash on purpose. There is no signature and no encryption, by design.
- **Survive `kill -9` without leftovers.** A temporary can stay; the next run in that directory names it on stderr and `--clean-temps` deletes it, only if it matches PPA's pattern, is a regular file, is older than an hour, and its process (the PID in its name) is no longer running. On a directory shared with another machine or container the hour of age is the only guard.
- **Flush a directory on Windows.** Windows has no call for it, so the name is left to the file system's journal: a power cut just after a run can lose a name there, but not leave a partial file under it.
