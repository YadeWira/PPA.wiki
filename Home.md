# PPA

PPA recompresses the **PNG family** (PNG, APNG, MNG and JNG) without loss:
`ppa x` will give back the original **byte for byte**. It is written in
FreePascal, with the hot loops in C and some x86-64 assembly, and no
libraries. It is the successor of [packPNG](https://github.com/YadeWira/packPNG),
with a format of its own, the way [PJA](https://github.com/YadeWira/PJA)
followed packJPG.

```sh
ppa a image.png          # -> image.ppa
ppa x image.ppa          # -> image.png, the same file byte for byte
```

**Work in progress: there is no `ppa` command yet.** The codec is being
built bottom up, one layer at a time, each with its tests; see
[[Status]].

Nothing will be written under an output's name unless it verified: `a`
will decompress its own result and compare it with the input first.

## Pages

- [[Status]]: what is done, what is next, and what was measured
- [[What PPA handles|What-PPA-handles]]: the formats, and what is kept as bytes
- [[How it works|How-it-works]]: the layers of the codec
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]]: for contributors

The repository's own [CODEC.md](https://github.com/YadeWira/PPA/blob/main/doc/CODEC.md)
goes deeper: every layer, and everything measured, with its date.
