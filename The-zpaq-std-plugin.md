# The zpaq-std plugin

**Not out yet.** No release of PPA has a plugin for
[zpaq-std](https://github.com/YadeWira/zpaq-std); it is being written.
This page says what it will be, so that the plan is on record before it
is published.

## What it will be

As PJA's ([its page](https://github.com/YadeWira/PJA/wiki/The-zpaq-std-plugin)),
a codec plugin that zpaq-std loads from its `codecs/` folder, so that the
PNG-family files inside a zpaq archive get PPA's compression. Each block
will carry its codec's decoder written in ZPAQL, zpaq's own decoding
language, so that any zpaq extracts the files
without the plugin.

## The plan: frozen, versioned codec names

From
[doc/STABILITY.md](https://github.com/YadeWira/PPA/blob/main/doc/STABILITY.md#the-zpaq-std-codecs-to-come):

- Each codec will carry a versioned name. A name keeps its index, its
  stream, what it takes and its ZPAQL decoder **byte for byte** from the
  release that publishes it, whatever PPA's own formats do later: a block
  is extracted through the decoder it carries, so that decoder cannot
  change under its name.
- A new stream, or a smaller or faster decoder for the same stream, comes
  as a new codec with a new name.
- Names never end in `z`, `o` or `8`, which zpaq-std's detection reads as
  other families'.

That freeze is separate from the one of PPA's own formats (the `.ppa`
file, the codec stream, the 7-Zip filter), which are fixed from 0.9.0.

## Until then

PPA inside an archive works today through 7-Zip and 7-Zip-zstd: see
[[Library and 7-Zip|Library-and-7-Zip]]. For reference, zpaq-std 2.0.3
without PPA left 85.45% of the corpus, 100.06% of the photos and 71.94% of
the generated set (01/11/2026; [[Benchmarks|Benchmarks]]); a
zpaq-std + PPA column will be added there when the plugin exists, and this
page will then list its codecs, what `-sa` uses, the sizes and speeds of
the ZPAQL decoders and which zpaq-std version ships it.
