# YMX - Atari ST chiptunes

A `.ym` file records the settings of the Atari ST sound chip as a
tune plays. YMX turns that file into a program you can run on the
ST without the original music software. You can also edit the tune
or use it in a game or demo.

**AI wrote most of YMX.** See [credits and terms](#license-and-attribution).

## Play a tune

[Download YMXR](https://github.com/odipar/YMXR/releases) for Windows,
macOS or Linux. It includes the YMXS tools. Unzip the package and
add its directory to your `PATH`.

Save a YM3, YM5 or YM6 file or [this sample][sample] as `tune.ym`.
Open a terminal in the same folder. On Windows, use Command Prompt.

```bash
ym-to-ymxs < tune.ym | ymxs-to-prg > TUNE.PRG
```

Run `TUNE.PRG` on an Atari ST or in the Hatari emulator. Press SPACE
or ESC to stop.

[sample]: https://github.com/odipar/YMXR/blob/adf66b1907b0dadc1b92d9577aa28b3ef643fa36/ym/test/Turrican%20-%20world%204-3.ym

<a id="the-four-repositories"></a>
<a id="projects"></a>
<a id="how-a-tune-reaches-the-chips"></a>

## What can I do with the music?

`ym-to-ymxs` converts the tune to editable JSON. To change the music
before adding the player, save the JSON to a file.

```bash
ym-to-ymxs < tune.ym > tune.json
```

- **[Edit with YMXS](https://github.com/odipar/YMXS).** Change a loop
  or adjust a drum in a spreadsheet. You can also start with a
  tracker that exports YMXS.
- **[Play with YMXR](https://github.com/odipar/YMXR).** Make a program,
  an SNDH music file or packed data for a separate player.

For a small example, see how [four rows start and stop a square wave][rows]
and [what the player writes to the sound chip][play].

[rows]: https://github.com/odipar/YMXS#reading-and-playback
[play]: https://github.com/odipar/YMXR#reading-and-playback

<a id="why-does-one-tune-use-two-table-formats"></a>

<details>
<summary>How the player stores music</summary>

The player reads one row per frame. Hardware timers can play several
drum samples between frames. The timer handler reads uncompressed
values directly from DTX1 source tables. The player decodes changing
frame columns ahead of time into circular buffers and stores constant
columns once.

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

Start with a [YMXS example][example] and the [playback rules][rules].
Compare frame records with the [conformance kit][kit]. Test timer
interrupts separately.

Preload the rows or [stream the table][packing] as YMXR does. Keep
source rows available for ticks. A spare timer can still write a
register the music uses. Decide which voices a game may interrupt
and what to restore.

</details>

[example]: https://github.com/odipar/YMXS/blob/main/doc/tunes/example.json
[rules]: https://github.com/odipar/YMXS/blob/main/doc/SPEC.md
[kit]: https://github.com/odipar/YMXS/tree/main/doc/conformance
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
