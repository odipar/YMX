# YMX - Atari ST chiptunes

Write a tune in the **[RhYMe](https://rhyme.st/)** tracker and play it
on an Atari ST or in the Hatari emulator.

RhYMe exports the tune as a **YMXS** file. **YMXR** turns that file into
an ST program, or into music for [your game or demo][game]. The music
stays packed in memory and is unpacked as it plays.

<a id="play-a-tune"></a>
<a id="what-can-i-do-with-the-music"></a>

## Where to start

1. [Play *Hydrophobic Sealant*][play] by Steen. The RhYMe export is
   supplied.
2. [Make a copy that loops][edit].
3. [Put both in one program][set] and switch between them on the ST.

For a YM3, YM5 or YM6 file, see [where the import sets the loop][import].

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

On the PC a tune goes down through the projects into a file with the
packed tune and the player. On the ST it comes back up to the chips.

| Project | What it adds |
|---|---|
| [YMXS](https://github.com/odipar/YMXS) | The tune as text, and the rules of its playback |
| [YMXR](https://github.com/odipar/YMXR) | The encoder and the 68000 player |
| [DTX](https://github.com/odipar/DTX) | The tables in the file, and their 68000 reader |
| [MAAT](https://github.com/odipar/MAAT) | The default packing of the changing columns |
| [ST4](https://github.com/odipar/ST4) | The packing for `-dtx3`, the default until YMXR 0.45.0 |

<a id="version-10"></a>

### Version 1.0

The five projects have the number 1.0.0 together, and these releases
work with each other:

| Project | Release | What it contains |
|---|---|---|
| [MAAT](https://github.com/odipar/MAAT) | [`go/v1.0.0`](https://github.com/odipar/MAAT/releases/tag/go/v1.0.0) | The packer, and its decoders for the 68000 |
| [DTX](https://github.com/odipar/DTX) | [`v1.0.0`](https://github.com/odipar/DTX/releases/tag/v1.0.0) | The tables, and their readers for the 68000 |
| [YMXS](https://github.com/odipar/YMXS) | [`v1.0.0`](https://github.com/odipar/YMXS/releases/tag/v1.0.0) | The tune as text, and the rules of its playback |
| [YMXR](https://github.com/odipar/YMXR) | [`v1.0.0`](https://github.com/odipar/YMXR/releases/tag/v1.0.0) | The encoder, and the 68000 player |
| [YMX](https://github.com/odipar/YMX) | [`v1.0.0`](https://github.com/odipar/YMX/releases/tag/v1.0.0) | The overview of the projects |

The formats are complete. Every later release 1.x reads the files that
1.0.0 writes. ST4 keeps a separate number, and DTX 1.0.0 uses its
release 0.1.11.

The player was tested on an emulated 68000 and in Hatari, and not yet on
an Atari ST.

**When does the player run?** Once a frame, and at each interrupt of a
timer that plays a source. A game makes the call for each frame. A
program uses Timer C for it, or Timer D if the tune uses Timer C. For a
50 Hz tune on Timer C, it uses the vertical blank in place of Timer D on a
50 Hz colour display. A tune on Timers C and D needs a rate of 50 Hz and
such a display.

**Does a game need a player for each tune?** No. Make one player for the
tunes of the game, and load [each tune from a separate file][game].

<a id="why-does-one-tune-use-two-table-formats"></a>

<details>
<summary>How the player stores music</summary>

The player unpacks the columns that change into ring buffers, ahead of
time. A column with one value throughout is stored once. A timer tick
reads its samples from an unpacked DTX1 table, or
[copies register values from the frame][copy].

[copy]: https://github.com/odipar/YMXS/blob/main/doc/SPEC.md#38-copy-from-frame

[DTX](https://github.com/odipar/DTX) defines the tables and their
[68000 readers](https://github.com/odipar/DTX/tree/main/68k).
The [encoder][enc] packs the table of frames, and the [binder][bind]
adds the matching decoder to the SNDH file.

| Option | Format | Encoder | 68000 decoder |
|---|---|---|---|
| `-dtx7` (default) | DTX7 | [MAAT](https://github.com/odipar/MAAT) | MAAT for all columns together, with the fewest cycles on average |
| `-dtx3` | DTX3 | [ST4](https://github.com/odipar/ST4) | ST4 |
| `-dtx4` | DTX4 | MAAT | MAAT without nested calls |
| `-dtx5` | DTX5 | MAAT | MAAT with support for nested calls |
| `-dtx6` | DTX6 | MAAT | MAAT in its jump form, for fewer cycles |

With `-dtx7` ten tunes needed 17.7% less memory than with `-dtx3`, and a
play call 25.0% fewer cycles on average ([measured][dtx7]). It is the
default since YMXR 0.46.0. The pages on [DTX4][dtx4], [DTX5][dtx5] and
[DTX6][dtx6] compare the other formats, and a [diagram][choice] leads
from a few questions to an output and its options.

DTX2 is the older format, with ST4 for every column. To replace a DTX2
file, convert its YMXS tune or YM dump again.

</details>

[enc]: https://github.com/odipar/YMXR/blob/main/go/ymxr/tune.go
[choice]: https://github.com/odipar/YMXR#choice
[bind]: https://github.com/odipar/YMXR/blob/main/go/sndh/bound.go
[dtx7]: https://github.com/odipar/YMXR/blob/main/doc/dtx7.md#summary
[dtx4]: https://github.com/odipar/YMXR/blob/main/doc/dtx4.md
[dtx5]: https://github.com/odipar/YMXR/blob/main/doc/dtx5.md
[dtx6]: https://github.com/odipar/YMXR/blob/main/doc/dtx6.md

<a id="building-another-player"></a>

<details>
<summary>Building another player</summary>

Start from the [YMXS playback rules and examples][rules]. Load every row
first, or [stream the table][packing] as YMXR does. Keep the source rows
in memory, because the ticks read them.

A game effect on a free timer can still write a register the music uses.
Decide which voices it may interrupt and what to restore afterwards.

</details>

[rules]: https://github.com/odipar/YMXS#implementing-a-player-or-a-reader
[packing]: https://github.com/odipar/YMXR/blob/main/doc/writing.md#frame-rings

<a id="where-the-code-went"></a>
<a id="older-files-and-releases"></a>

<details>
<summary>Older files and releases</summary>

**Where is the manual of my version?** At the release tag, in the
repository of the tool.

**Which release reads my file?** That depends on the version of the file.
Look for `version` in a [YMXS file][s], or for the version word in a
[YMXR header][r]. For a `.ymx` file of format 0.9, from YMX 0.10.0 or
0.10.1, use [YMXR 0.3.12][old], the last release that reads it. The word
at offset 4 of such a file is `$0009`. For a file of format 0.4 to 0.8,
convert the YM dump of the tune again. For a new conversion, start from
the YMXS file or the YM dump.

**Where is the earlier work?** The
[Silly Venture talk](doc/presentations/silly_venture/ymx-storyline.md)
has the history up to November 2026. The `.yx6` player began in
[ST1](https://github.com/odipar/ST1) and moved to ST4. For the earlier
format, players and tools, see the [YMX sources][src], the
[release notes][notes] and the tags `binaries-v0.4.1` to
`binaries-v0.10.1`.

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
