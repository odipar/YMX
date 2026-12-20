# YMX - Atari ST chiptunes

To play a YM dump, download [YMXR](https://github.com/odipar/YMXR/releases).
Unzip the tools for your platform, put them on your path and run

```bash
ym-to-ymxs < tune.ym | ymxs-to-prg > TUNE.PRG
```

Run `TUNE.PRG` on an Atari ST or in Hatari. Press SPACE or ESC to stop.
For an SNDH music file, use `ymxs-to-sndh` in place of `ymxs-to-prg` and
save the output as `tune.sndh`.

**AI wrote most of YMX.** See [credits and terms](#license-and-attribution).

<a id="the-four-repositories"></a>

## Projects

| Project | Format and code |
|---|---|
| [YMXS](https://github.com/odipar/YMXS) | [Tune data and playback](https://github.com/odipar/YMXS/blob/main/doc/SPEC.md) · [YM import](https://github.com/odipar/YMXS/blob/main/doc/ym.md) |
| [YMXR tools](https://github.com/odipar/YMXR/blob/main/doc/tools.md) | [Tune files](https://github.com/odipar/YMXR/blob/main/doc/SPEC.md) · [Binary layouts](https://github.com/odipar/YMXR/blob/main/doc/BINARIES.md) · [68000 player](https://github.com/odipar/YMXR/tree/main/68k) · [Reader tests](https://github.com/odipar/YMXR/tree/main/doc/conformance) |
| [DTX](https://github.com/odipar/DTX) | Table storage and [68000 readers](https://github.com/odipar/DTX/tree/main/68k) |
| [ST4](https://github.com/odipar/ST4) | DTX3 compression (default) |
| [MAAT](https://github.com/odipar/MAAT) | DTX4 and DTX5 compression. DTX5 supports nested calls. |

See the [experiments](https://github.com/odipar/YMXR/blob/main/doc/experiments.md)
and [playback costs](https://github.com/odipar/YMXR/blob/main/doc/performance.md)
for comparisons.

## How a tune reaches the chips

Start with a tracker export or run `ym-to-ymxs` on a YM3, YM5 or YM6
register dump. Both routes produce **YMXS**, an editable description
of the music. Check the JSON with [`ymxs-check`](https://github.com/odipar/YMXS/blob/main/doc/tools.md).

**YMXR** turns that description into a file for the Atari ST. Choose
one command below. You can produce a program directly from JSON.

![Choose packed data, music with a player or a standalone program](doc/outputs.svg)

### Why does one tune use two table formats?

A **frame** is one call from the host. A frame can start a drum.
The drum may need several volume changes before the next frame, so
each **tick** of a hardware timer plays the next sample.

The frame data can be decoded ahead of time. Sample values must be
available as soon as the timer interrupts.

![Frame rows use a decoder. Timer sources use uncompressed DTX1.](doc/tables.svg)

**Which decoder runs on the ST?** The [encoder](https://github.com/odipar/YMXR/blob/main/go/ymxr/tune.go)
selects the format with `-dtx3` (default), `-dtx4` or `-dtx5`. The
[binder](https://github.com/odipar/YMXR/blob/main/go/sndh/bound.go)
includes the matching 68000 reader in the SNDH file.

Follow *Four rows, one square* in [YMXS](https://github.com/odipar/YMXS#reading-and-playback)
and [YMXR](https://github.com/odipar/YMXR#reading-and-playback).
The [Silly Venture talk](doc/presentations/silly_venture/ymx-storyline.md)
covers the development history.

## Building another player

Start with a [YMXS example](https://github.com/odipar/YMXS/blob/main/doc/tunes/example.json).
Use the [conformance kit](https://github.com/odipar/YMXS/tree/main/doc/conformance)
to compare frame records. Test timer interrupts separately.

**Must the whole tune fit in RAM?** Preload all rows or
[stream the table][packing] as YMXR does. Keep source rows available
for ticks.

**Can a game use a spare timer for sound effects?** Yes. Also choose which
voices it may interrupt and what to restore. A free timer can still write
a register the music uses.

[packing]: https://github.com/odipar/YMXR/blob/main/doc/tools.md#4-the-packers-flags-the-padding-and-the-fill

<a id="where-the-code-went"></a>

## Older files and releases

Check file versions in [YMXS releases][s] and [YMXR releases][r].
For old `.ymx` files, use [YMXR 0.3.12][old], the last reader. For new
conversions, start from a YM dump or YMXS JSON.

The original `.yx6` player came from ST4. See the [YMX sources][src],
[release notes][notes] and tags `binaries-v0.4.1` to `binaries-v0.10.1`
for the earlier format, players, converters and emulation rigs.

[s]: https://github.com/odipar/YMXS/blob/main/doc/RELEASES.md
[r]: https://github.com/odipar/YMXR/blob/main/doc/RELEASES.md
[old]: https://github.com/odipar/YMXR/releases/tag/v0.3.12
[src]: https://github.com/odipar/YMX/tree/0cab58a
[notes]: https://github.com/odipar/YMX/blob/0cab58a3f726bbf0da8c859578dc2b761946ffc2/doc/RELEASES.md

## License and attribution

YMX and this guide © 2026 Robbert van Dalen. Claude (Anthropic's Claude
Code) wrote the original guide, format, players and tools under his
direction. See [LICENSE](LICENSE) for this guide and the project
history. Each repository publishes the terms for its format.

Arnaud Carré (Leonard/Oxygene) developed YM and ST-Sound. GwEm created
maxYMiser. Steven Tattersall's minymiser inspired the player. ST4 derives
from Einar Saukas's [ZX1](https://github.com/einar-saukas/ZX1) through
[ST1](https://github.com/odipar/ST1).

Thanks to the Atari ST musicians and coders, Grazey for preserving the
music, and Sandor Drieënhuizen and Wietze Spijkerman for support,
proofreading and ideas.
