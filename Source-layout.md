# Source layout

| path | what |
|---|---|
| `pas/ppa.inc` | options every unit includes; range and overflow checks are mandatory |
| `pas/ppacrc.pas` | CRC-32 and Adler-32 |
| `pas/ppapng.pas` | layer 1: the file ↔ chunks and image streams |
| `pas/ppadeflate.pas` | layer 2a: a zlib stream ↔ its bytes and its encoder's choices |
| `pas/ppazlib.pas` | layer 2b's predictor: zlib's deflate |
| `pas/tests/` | one test program per layer, and the damage tests |
| `pas/run_tests.sh` | the whole suite |
| `pas/collisions.py` | catches identifiers that clash ignoring case (from PJA) |
| `tests/png/`, `tests/mkpng.py` | the synthetic samples and what makes them |
| `doc/CODEC.md` | the codec, layer by layer, and every measurement |

Pascal is the reference language: C is allowed only where it clearly pays
(a hot loop), and x86-64 assembly only tested against its Pascal version.
