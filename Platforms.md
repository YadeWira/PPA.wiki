# Platforms

| OS | Architectures | State |
|---|---|---|
| Linux | x86-64 | built and tested in CI, the full suite (`pas/run_tests.sh`) and the 7-Zip plugin included; developed here |
| Linux | arm64 | built and tested in CI on real ARM runners; streams byte-identical to x86-64 |
| Linux | x86 (32-bit) | built and tested in CI; streams byte-identical to x86-64 |
| macOS | arm64 (Apple silicon) | built and tested in CI; streams byte-identical to x86-64 |
| Windows | x64 | built and tested in CI, the 7-Zip plugin included; 0.1.1 also checked in Windows 7 SP1 and Windows 10 VMs |
| Windows (XP and later) | x86 | built and tested in CI; 0.1.1 also checked in Windows XP SP3, Windows 7 SP1 and Windows 10 VMs |

On every platform CI (`.github/workflows/ci.yml`, running
`.github/test.sh`) builds the C part, the command, the layer tests and
libppa, and:

- takes every sample of `tests/png` through `ppa a` and `ppa x`
  (`pas/tests/cli.sh`), extracts the `.ppa` files 0.1.0 wrote
  (`tests/ppa1/`), and runs `ppa selftest`;
- runs the layer tests on the samples (every file and zlib stream back
  bit for bit, zlib's parameters found, every image unfiltered and
  filtered again, bands, the deflate streams rebuilt on 4 threads);
- checks that the C loops and their Pascal references give the same bits;
- takes damaged `.ppa` variants through the release build, each one to be
  refused;
- runs libppa's C test (`pas/lib/test_lib.c`), and on Linux x86-64 and
  Windows x64 an archive through 7-Zip with the plugin;
- on Linux, checks with `nm` that the C objects call no library.

Each platform writes a hash of what it found (the zlib parameters, the
models' output, the SHA-256 of every `.ppa`); the last job, `determinism`,
fails unless the six hashes are the same: a `.ppa` made on one decodes on
any other, with any number of threads.

On 2026-11-07, before 0.1.1 was published, the Windows binaries CI built
(commit a7f664f, then all of them again with 6016415, whose code the
release's tag keeps: only comments and documents changed after it; Windows
10 on 2026-11-08) were
run in VMs with 7-Zip 25.01: Windows XP SP3 (x86), Windows 7 SP1
(x86 and x64) and Windows 10 (x86 and x64). On each, `ppa selftest`,
`ppa a`, `t` and `x` of 40 sample files (every one back), `-th 1` giving
the same `.ppa`, libppa's `test_lib` (98 checks, 0 failures), and a 7-Zip
archive written, tested and extracted with the plugin (every file back).
The 40 `.ppa` files were byte-identical to Linux's on Windows 10 x64 and
Windows 7 x86. That run found the Windows XP heap fault fixed in 0.1.1
([[Releases]]).

Every [release](https://github.com/YadeWira/PPA/releases/latest) carries,
for each of the six, the command (`ppa-VERSION-PLATFORM`) and, since
0.1.1, libppa with the 7-Zip codec (`ppa-VERSION-lib-PLATFORM`), built and
checked by `.github/test.sh` on that platform
(`.github/workflows/release.yml`, which repeats the determinism check
before publishing), with `SHA256SUMS`. The Linux builds need glibc 2.34
or later. The macOS ones are not signed: after unpacking,
`xattr -d com.apple.quarantine ppa` lets Gatekeeper run it.
