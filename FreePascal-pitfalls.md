# FreePascal pitfalls

The traps met while writing PPA, each with how it showed up and the fix.
Several were found first in PJA and came with its code; they are marked so.
PJA's own list is on [its wiki](https://github.com/YadeWira/PJA/wiki/FreePascal-pitfalls).

## In PPA's code

- **A release build without range checks trusts every index.** `-dPPA_FAST`
  turns off `{$R+}` and `{$Q+}` in the five hot units, where they cost the
  most. In 0.1.0 a damaged `.ppa` could decode a line filter of 5 to 7,
  which indexed past the six-entry filter table: the checked build raised
  and refused the file, the release build crashed (SIGSEGV on 719 of about
  54,900 damaged variants). Fixed in 0.1.1: a decoded filter above 4 is refused before it is
  used, and the suite and CI run the damaged `.ppa` files through a
  release build as well as the checked one.
- **`{$R+}` does not check pointer accesses** (from PJA, in `pas/ppa.inc`).
  `p[i]` with `p: PByte` is never checked, so all validation works on
  arrays, never on pointers. The static encoder kept each sample's context
  number in bytes reached through a pointer (`rctx: PByte`): when the
  contexts went from 64 to 320 it hung with more than 256 contexts. Fixed
  before 0.1.1 (commit `b5355e3`: `rctx` became `PWord`), and a symbol
  without a frequency now raises.
- **Pascal is case-insensitive.** A parameter named `base` clashed with
  `ppacrc`'s constant `BASE`; the compiler does not warn. `pas/collisions.py`
  (from PJA, where a variable `version` had shadowed the constant `VERSION`
  and no future version was rejected) caught it and stopped the suite.
- **The `Windows` unit hides SysUtils' `GetEnvironmentVariable`.** The
  unit named last wins: in `ppasysinfo`, `SysUtils` is in the interface's
  `uses` and `Windows` in the implementation's, so there the name meant the
  Win32 API function, not SysUtils' one. Fixed by writing `SysUtils.GetEnvironmentVariable` wherever it is called (or
  name `Windows` before `SysUtils` in the same `uses`).
- **FreePascal reads a little past the end of an array.** On 32-bit x86,
  `clenSeq[i] and $1F` on an array of `Word` compiles to a 4-byte load,
  2 bytes past the last element. FreePascal's own heap always leaves room
  after a block, so this is harmless there; Windows XP's process heap could
  end a block exactly where its memory ended, and a 32-bit `ppa.dll` in
  7-Zip failed now and then with "Data Error" (an access violation in
  `ppadeflate`). Found testing 0.1.1 in a Windows XP VM; fixed by giving
  every block of `pas/ppaheap.pas` 16 bytes after it.
- **In a DLL, FreePascal 3.2.2's heap can delete its own lock** (from PJA).
  It counts the threads using it and deletes `heap_lock` when the count
  returns to zero; 7-Zip's file manager loads codecs from a short-lived
  thread, and PJA's plugin crashed in 7zFM. The Windows library uses the
  process heap (`pas/ppaheap.pas`, first in its `uses`).
- **Out of memory in a library must be nil, not a runtime error.**
  `ppaheap` returns nil when the memory is gone, never a runtime error, so
  the host gets `PPA_E_MEMORY` (since 0.1.1 the filter's decode no longer
  reports a failed allocation as damaged data).
- **A `threadvar` is not freed when a thread ends.** PJA's codec (a JNG's
  JPEG) keeps its models, about 18 MB, in threadvars. A host that calls
  the library from many short-lived threads would run out of memory:
  every library call gives them back before returning, `ppathreads` runs
  `pjamodel.ReleaseThreadModels` as each of its threads ends, and
  `test_lib` runs 40 short-lived threads to check it.
- **`TThread.WaitFor` naps 100 ms at a time on Unix** when called from the
  main thread (from PJA, where `pja a -th 2` on a 15 KB photo took 110 ms
  instead of 33). `pas/ppajoin.pas` joins threads through an event.
- **`TThread.ProcessorCount` is 1 on Unix** in FreePascal 3.2.2 (from PJA):
  the command's default of every processor up to 8 would be one thread.
  `pas/ppacpu.pas` counts them (Linux: the process's affinity mask).

## Not FreePascal, but linked with it

- **No 64-bit builtins in the C on 32-bit x86.** `__builtin_ctzll` became
  a call to libgcc's `__ctzdi2`, which FreePascal does not link, and CI's
  `linux-x86` job failed to link. `ppazlibc.c` uses a 32-bit count; CI runs
  `nm` on the objects and fails on any undefined symbol (PJA met the same
  with `__divdi3` for a 64-bit division).
- **A C compiler turns loops into `memset` calls.** The objects have no C
  runtime, so `build_c.sh` gives clang `-fno-builtin` and gcc
  `-fno-tree-loop-distribute-patterns`, and the 32-bit build `-fno-pic`.
- **MSYS rewrites FreePascal's arguments.** On Windows under Git Bash,
  `-Fud:/...` looks like a path list and is converted; `pas/lib/build.sh`
  passes `MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'` and gives folders in
  Windows' `d:/` form.
- **git checks text out with CRLF on Windows.** CI compares the `.ppa` of
  every sample across platforms; the one of `README.md` differed on Windows
  because its input did. The comparison now leaves it out.
