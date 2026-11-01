# Building

Needs FreePascal 3.2.2 and Python 3 (for the tests). No libraries.

```sh
git clone https://github.com/YadeWira/PPA
cd PPA
fpc -O3 -dPPA_FAST -Fupas -Fipas -FUbuild -obuild/ppa pas/ppacli.pas   # the command
pas/run_tests.sh                                  # every layer's tests
PNG_CORPUS=dir1:dir2 pas/run_tests.sh             # plus the round trip over those directories
```

The tests' samples are in `tests/png/`, all synthetic and small;
`python3 tests/mkpng.py tests/png` makes them again, the same bytes (it
needs ImageMagick's `convert`).
