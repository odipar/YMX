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

A YM dump records sound registers per frame. YMXR packs the tune in
DTX tables and adds a Motorola 68000 player.

```mermaid
flowchart TD
    dump["YM3, YM5 or YM6 dump"] -->|ym-to-ymxs| tune
    tracker["Tracker"] -->|export| tune["YMXS JSON"]
    tune -->|ymxs-to-ymxr| file["Tune file · .ymxr"]
    file --> frames["Frame rows<br/>DTX3, DTX4 or DTX5"]
    file --> ticks["Timer sources<br/>DTX1 rows"]
    frames --> bind["ymxr-sndh"]
    ticks --> bind
    player["68000 player"] --> bind
    bind --> music["Music and player · .sndh"]
    music -->|ymxr-prg| program["TOS program · .prg"]
```

**Where can I edit the music?** Save the JSON from `ym-to-ymxs`, edit it
and run
[`ymxs-check`](https://github.com/odipar/YMXS/blob/main/doc/tools.md).

**How can a drum change volume between frames?** A timer can trigger
several ticks per frame. Either event can change the volume of a Yamaha
YM2149 voice (A, B or C).

- **Frame.** The host calls the player at the tune's frame rate. The
  player reads a tune row, applies the timer operations and writes the
  listed registers.
- **Tick.** The MC68901 (MFP) timer interrupts at the effect rate. The
  player reads a source row, applies the mapping and writes the target
  registers.

Follow the
[export](doc/presentations/silly_venture/YMX%20architecture.svg)
and
[playback](doc/presentations/silly_venture/YMX%20architecture%20-%20playback.svg)
diagrams, then trace [Timer A across four
rows](doc/presentations/silly_venture/YMXR%20and%20RhYMe%20architecture.svg).
The [Silly Venture talk](doc/presentations/silly_venture/ymx-storyline.md)
includes the development timeline.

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

For an old `.ymx` file, use [YMXR 0.3.12](https://github.com/odipar/YMXR/releases/tag/v0.3.12),
the last release with that reader. For new conversions, start with a
YM dump or YMXS JSON.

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
