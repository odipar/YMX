# YMX - Atari ST chiptunes

To play a YM dump, download [YMXR](https://github.com/odipar/YMXR/releases).
Unzip the tools for your platform, put them on your path and run

```bash
ym-to-ymxs < tune.ym | ymxs-to-prg > TUNE.PRG
```

Run `TUNE.PRG` on an Atari ST or in Hatari. Press SPACE or ESC to stop.
For an SNDH music file, use `ymxs-to-sndh` in place of `ymxs-to-prg` and
save the output as `tune.sndh`.

This repository is the guide to the projects. **AI wrote most of YMX.**
See [credits and terms](#license-and-attribution).

<a id="the-four-repositories"></a>

## Projects

| Task | Start here |
|---|---|
| Play a tune or build an ST program | [YMXR tools](https://github.com/odipar/YMXR/blob/main/doc/tools.md) |
| Write a tracker, converter or player | [YMXS tune data and playback](https://github.com/odipar/YMXS/blob/main/doc/SPEC.md) |
| Store tables and read rows on a 68000 | [DTX](https://github.com/odipar/DTX) |
| Compress DTX3 columns | [ST4](https://github.com/odipar/ST4) |
| Compress DTX4 and DTX5 columns | [MAAT](https://github.com/odipar/MAAT) |

## How a tune reaches the chips

A YM dump records sound registers one frame at a time. A tracker can
produce the same tune data directly. YMXS defines that data and how to
play it. YMXR encodes it in [DTX tables](https://github.com/odipar/YMXR/blob/main/doc/SPEC.md)
and combines the tables with a Motorola 68000 player.

```mermaid
flowchart TD
    dump["YM3, YM5 or YM6 dump"] -->|ym-to-ymxs| tune["YMXS JSON"]
    tracker["Tracker"] -->|export| tune
    tune -->|ymxs-to-ymxr| data["Tune data (.ymxr)"]
    data -->|ymxr-sndh| music["Music with player (.sndh)"]
    music -->|ymxr-prg| program["TOS program (.prg)"]
```

Stop at the file you need. The command above builds the program in one
pipeline. To edit the tune, save the JSON from `ym-to-ymxs` and check
your changes with [`ymxs-check`](https://github.com/odipar/YMXS/blob/main/doc/tools.md).

The Atari ST has three voices, A, B and C, on its Yamaha YM2149. Two
events can change a voice's volume.

- **Frame.** The host calls the player at the tune's rate. The player
  reads a tune row, applies timer operations, then writes the sound
  registers set by that row.
- **Tick.** An MC68901 (MFP) timer interrupts at the effect's rate.
  The player reads a source row, applies the mapping and writes the
  target registers. A drum sample can change volume many times between
  frames.

See the [Silly Venture talk](doc/presentations/silly_venture/ymx-storyline.md)
for a worked example and the development timeline.

## Building another player

Start with a [YMXS example](https://github.com/odipar/YMXS/blob/main/doc/tunes/example.json).
Use the [conformance kit](https://github.com/odipar/YMXS/tree/main/doc/conformance)
to compare frame records. Test timer interrupts separately.

Choose a storage layout for the host. A player with enough RAM can
load all the rows before playback. YMXR streams the tune table and
keeps source rows available for ticks. The [packing options](https://github.com/odipar/YMXR/blob/main/doc/tools.md#4-the-packers-flags-the-padding-and-the-fill)
select how DTX stores changing columns. The default, DTX3, uses ST4.
DTX4 uses MAAT. DTX5 also uses MAAT and permits nested calls in the
compressed stream.

For a game, specify which voices a sound effect can interrupt and what
to restore when it ends. Timer ownership and voice selection are
separate. A free timer can still write a register the music uses.

## Where the code went

For an old `.ymx` file, use [YMXR 0.3.12](https://github.com/odipar/YMXR/releases/tag/v0.3.12),
the last release with that reader. For new conversions, start with a
YM dump or YMXS JSON.

| Former YMX component | Current location |
|---|---|
| Tune structure | [YMXS](https://github.com/odipar/YMXS) |
| YM reader | [YM import](https://github.com/odipar/YMXS/blob/main/doc/ym.md) |
| File format | [YMXR specification](https://github.com/odipar/YMXR/blob/main/doc/SPEC.md) |
| Binary layouts | [YMXR binaries](https://github.com/odipar/YMXR/blob/main/doc/BINARIES.md) |
| Player | [YMXR assembly](https://github.com/odipar/YMXR/tree/main/68k) |
| Stream decoders | [DTX readers](https://github.com/odipar/DTX/tree/main/68k) |
| Compressor | [ST4](https://github.com/odipar/ST4) |
| Experiments | [YMXR experiments](https://github.com/odipar/YMXR/blob/main/doc/experiments.md) |
| Playback costs | [YMXR performance](https://github.com/odipar/YMXR/blob/main/doc/performance.md) |
| Reader tests | [YMXR conformance kit](https://github.com/odipar/YMXR/tree/main/doc/conformance) |

The original `.yx6` player came from ST4. See [the old YMX sources](https://github.com/odipar/YMX/tree/0cab58a)
and release tags `binaries-v0.4.1` through `binaries-v0.10.1` for the
earlier format, players, converters and emulation rigs.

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
