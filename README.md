# YMX - Atari ST chiptunes

Play your favourite Atari ST game music without loading the game.
Starting with a `.ym` file, YMX builds a standalone program that
plays the tune through the ST's sound chip.

You can edit the tune even if you no longer have the original
tracker files. If you're making a game or demo, you can use the
included player instead of writing one.

<a id="play-a-tune"></a>
<a id="the-four-repositories"></a>
<a id="projects"></a>
<a id="how-a-tune-reaches-the-chips"></a>
<a id="what-can-i-do-with-the-music"></a>

## Where to start

[Download YMXR](https://github.com/odipar/YMXR/releases) for Windows,
macOS or Linux. It includes the player and the YMXS editing tools.

- [Try a sample tune][play] on the ST or in the Hatari emulator.
- [Set the loop in a spreadsheet][edit] so the intro plays only once.
- [Combine tunes into one program][set] or [add music to a game][game].

[play]: https://github.com/odipar/YMXR#getting-started
[edit]: https://github.com/odipar/YMXS#change-where-the-music-loops
[set]: https://github.com/odipar/YMXR#converting-and-playing
[game]: https://github.com/odipar/YMXR#music-in-a-game-or-demo

**AI wrote most of YMX.** See [credits and terms](#license-and-attribution).

<a id="why-does-one-tune-use-two-table-formats"></a>

<details>
<summary>How the player stores music</summary>

The player decodes changing columns ahead of time into circular
buffers and stores constants once. Between frames, timer effects
read uncompressed samples directly from DTX1 source tables.

[DTX](https://github.com/odipar/DTX) defines the tables and their
[68000 readers](https://github.com/odipar/DTX/tree/main/68k).
The [encoder][enc] packs the frame table. The [binder][bind] includes
the matching decoder in the SNDH file.

| Option | Format | Encoder | 68000 decoder |
|---|---|---|---|
| `-dtx3` (default) | DTX3 | [ST4](https://github.com/odipar/ST4) | ST4 |
| `-dtx4` | DTX4 | [MAAT](https://github.com/odipar/MAAT) | MAAT without nested calls |
| `-dtx5` | DTX5 | MAAT | MAAT with support for nested calls |

Older DTX2 files used ST4 for every column. Reconvert the original
YM dump or YMXS tune. See [experiments][experiments] and
[playback costs][costs] for comparisons.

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
[packing]: https://github.com/odipar/YMXR/blob/main/doc/tools.md#4-the-packers-flags-the-padding-and-the-fill

<a id="where-the-code-went"></a>

<a id="older-files-and-releases"></a>

<details>
<summary>Older files and releases</summary>

Check file versions in [YMXS releases][s] and [YMXR releases][r].
For old `.ymx` files, use [YMXR 0.3.12][old], the last reader. For new
conversions, start from a YM dump or YMXS JSON.

The [Silly Venture talk](doc/presentations/silly_venture/ymx-storyline.md)
covers the project history. The original `.yx6` player came from ST4.
See the [YMX sources][src], [release notes][notes] and tags
`binaries-v0.4.1` to `binaries-v0.10.1` for the earlier format,
players, converters and emulation rigs.

</details>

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
