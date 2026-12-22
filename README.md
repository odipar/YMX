# YMX - Atari ST chiptunes

Write a title theme in the **[RhYMe](https://rhyme.st/)** tracker and
hear it on an Atari ST or in Hatari before you've built the title screen.

Export the music as **YMXS**. **YMXR** turns that file into a
playable ST program. [Reuse the player in your game or demo][game]
to save memory by unpacking the music as it plays.

<a id="play-a-tune"></a>
<a id="what-can-i-do-with-the-music"></a>

## Where to start

[Play Steen's *Hydrophobic Sealant*][play] using the supplied
RhYMe export. Then [make a looping copy][edit] and
[switch between both versions on the ST][set].

For YM5 or YM6 files, check [where the import sets the loop][import].

[play]: https://github.com/odipar/YMXR#play-a-tune
[edit]: https://github.com/odipar/YMXS#edit-loop
[set]: https://github.com/odipar/YMXR#converting-and-playing
[game]: https://github.com/odipar/YMXR#game-player
[import]: https://github.com/odipar/YMXS/blob/main/doc/tools.md#9-ym-to-ymxs

**AI wrote most of YMX.** See [credits and terms](#license-and-attribution).

<a id="the-four-repositories"></a>
<a id="projects"></a>
<a id="how-a-tune-reaches-the-chips"></a>

## How the parts fit together

[![A tune goes down through YMXS, YMXR, DTX and ST4 or MAAT on the PC, across in the file, and up through the same projects on the Atari ST to the MFP timers and the YM2149](doc/architecture.svg)](doc/architecture.svg)

On the PC a tune goes down through the projects. The file has the
packed tune and the player. On the ST the tune comes back up through
the same projects to the chips.

| Project | What it adds |
|---|---|
| [YMXS](https://github.com/odipar/YMXS) | The tune as text, and the rules of its playback |
| [YMXR](https://github.com/odipar/YMXR) | The encoder and the 68000 player |
| [DTX](https://github.com/odipar/DTX) | The tables in the file, and their 68000 reader |
| [ST4](https://github.com/odipar/ST4) | The default packing of the changing columns |
| [MAAT](https://github.com/odipar/MAAT) | A packing for less memory or fewer cycles |

**When does the player run?** Once a frame, called from the vertical
blank or Timer C, and at each interrupt of a timer that plays a source.

**Does a game need a player for each tune?** No. Make one player for
the tunes of the game, and load [each tune from a separate file][game].

<a id="why-does-one-tune-use-two-table-formats"></a>

<details>
<summary>How the player stores music</summary>

The player decodes changing columns ahead of time into circular
buffers and stores constants once. Timer ticks read samples directly
from uncompressed DTX1 tables or [copy register values from the frame][copy].

[copy]: https://github.com/odipar/YMXS/blob/main/doc/SPEC.md#38-copy-from-frame

[DTX](https://github.com/odipar/DTX) defines the tables and their
[68000 readers](https://github.com/odipar/DTX/tree/main/68k).
The [encoder][enc] packs the frame table. The [binder][bind] includes
the matching decoder in the SNDH file.

| Option | Format | Encoder | 68000 decoder |
|---|---|---|---|
| `-dtx3` (default) | DTX3 | [ST4](https://github.com/odipar/ST4) | ST4 |
| `-dtx4` | DTX4 | [MAAT](https://github.com/odipar/MAAT) | MAAT without nested calls |
| `-dtx5` | DTX5 | MAAT | MAAT with support for nested calls |
| `-dtx6` | DTX6 | MAAT | MAAT in its jump form, for the fewest cycles |

DTX2 used ST4 for every column. Reconvert the YMXS tune or YM dump.
See [experiments][experiments] and [playback costs][costs].

</details>

[enc]: https://github.com/odipar/YMXR/blob/main/go/ymxr/tune.go
[bind]: https://github.com/odipar/YMXR/blob/main/go/sndh/bound.go
[experiments]: https://github.com/odipar/YMXR/blob/main/doc/experiments.md
[costs]: https://github.com/odipar/YMXR/blob/main/doc/performance.md

<a id="building-another-player"></a>

<details>
<summary>Building another player</summary>

See [YMXS playback rules and examples][rules] for implementing and
testing a player. Preload the rows or [stream the table][packing] as
YMXR does. Keep source rows available for ticks.

A spare timer can still write a register the music uses. Decide which
voices a game may interrupt and what to restore.

</details>

[rules]: https://github.com/odipar/YMXS#implementing-a-player-or-a-reader
[packing]: https://github.com/odipar/YMXR/blob/main/doc/writing.md#frame-rings

<a id="where-the-code-went"></a>
<a id="older-files-and-releases"></a>

<details>
<summary>Older files and releases</summary>

For the manual that matches your tools, open the release tag in
the corresponding repository. Choose a reader by the file version.
Check `version` in the [YMXS export][s] or the version word in
the [YMXR header][r].

For old `.ymx` files, use [YMXR 0.3.12][old], the last reader.
For new conversions, start from YMXS JSON or a YM dump.

The [Silly Venture talk](doc/presentations/silly_venture/ymx-storyline.md)
covers the project history up to November 2026. The original `.yx6`
player began in [ST1](https://github.com/odipar/ST1) and moved to ST4.
See the [YMX sources][src], [release notes][notes] and tags
`binaries-v0.4.1` to `binaries-v0.10.1` for the earlier format,
players, converters and emulation rigs.

</details>

[s]: https://github.com/odipar/YMXS/blob/main/doc/RELEASES.md#file-compatibility
[r]: https://github.com/odipar/YMXR/blob/main/doc/RELEASES.md#file-compatibility
[old]: https://github.com/odipar/YMXR/releases/tag/v0.3.12
[src]: https://github.com/odipar/YMX/tree/0cab58a3f726bbf0da8c859578dc2b761946ffc2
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
