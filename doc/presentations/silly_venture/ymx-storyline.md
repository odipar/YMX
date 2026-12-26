# Streaming chiptunes on the Atari ST

A tracker can calculate every note and volume before export. How can
the ST play the result without unpacking the whole tune into RAM?

The slides and the numbers are of November 2026. The slides were last
changed on 14 November, when the latest releases were YMXR 0.15.0, YMXS
0.7.1 and DTX 0.12.0. The four SVG figures are of 19 December 2026 (YMXR
0.41.1). For the current formats see the
[project guide](../../../README.md#projects).

## YM5 and YM6

Arnaud Carré's [YM formats][ym] record register values once per frame.
YM6 uses spare bits to identify effects and their timing between
frames. [YMXS import][import] turns those bits into timer operations.

## Tat's minymiser

Steven Tattersall's [minymiser][minymiser] groups values by register.
It compresses each stream and decodes a few values at a time into a
rolling buffer. Each frame reads across the buffers. The player can
discard earlier values as it plays.

## From ZX0 to ST4

[ZX0][zx0] set the compression target. The decoder in the first
experiment unpacked the whole stream in one pass. [ST1][st1] added
pause and resume on the 68000 for [ZX1][zx1], Einar Saukas's successor
to ZX0. Playback could now spread the work across frames.

ZX1 interleaves bytes. [ST4][st4] separates bits, literals and two
kinds of offsets into four streams. Units of one, two or four bytes
let the 68000 refill a bit buffer by the word and copy aligned literals
as words or longwords. [YMX][history] began with ST4's `.yx6` player.

## A row per frame, a row per tick

A **frame** applies a tune row's timer operations, then writes the listed
registers. The tune sets the frame rate.

The tick rate is the MFP clock rate divided by the prescaler and then by
the count. At each **tick**, the player reads one source row, applies
either the identity mapping or a lookup, and writes the target YM2149
registers.

In the [digidrum example][drum], SID alternates voice A's volume between a
level and zero. One frame stops SID and starts the drum on the same
register. Each tick writes one sample level until the drum ends.

## Instrument data

A source can have a tone period (two columns, low and high) and a volume
(one column), so one tick of an arpeggio or vibrato sets both. A lookup
table changes the volume without a change to the source. In the [fade
example][fade] a square has a new lookup at each frame, and a chord of
three columns plays through one lookup.

## How the four projects fit

[YMXS][ymxs] defines the rows and playback rules. [YMXR][ymxr] encodes
the tune for the 68000 and packages it as SNDH or a TOS program.

During [export](YMX%20architecture.svg), YMXR packs the tune rows with
[ST4][st4] in DTX3. The [tune file][ymxr-format] also contains DTX1
source tables. During [playback](YMX%20architecture%20-%20playback.svg)
the [DTX][dtx] reader refills the frame buffers. Timer interrupts use
the uncompressed sources. Follow [Timer A](YMXR%20and%20RhYMe%20architecture.svg)
as it changes voice A's volume between frames.

The talk uses DTX3. The [decoder comparison](DTX.svg) also covers
historical DTX2 and the [MAAT](https://github.com/odipar/MAAT) options,
DTX4 and DTX5. See the [current project guide](../../../README.md#projects).

## Development timeline

- **Before ST1.** I tried ZX0 and looked for a way to pause decoding
  between frames.
- **12 August 2026.** ST1 added a resumable ZX1 decoder for the 68000.
  [ST1 commit][st1-resume]
- **16 August 2026.** YX6 played YM register dumps through ST1.
  [First YX6 commit][yx6-first]
- **18 August 2026.** ST4 split from ST1 with a format for the 68000.
  [First ST4 commit][st4-first] · [ST4 v0.2][st4-release]
- **19 August 2026.** YX6 added timer playback for SID voices,
  digidrums and the sync buzzer. [YX6 timer playback][yx6-effects]
- **22 August 2026.** The first YMX format adopted `.yx6`. Its
  converter prepared the timer operations during packing.
  [First YMX commit][ymx-first] · [YMX binaries v0.4.1][ymx-release]
- **29 August 2026.** The design split the tune file into two layers.
  YMXR defined what each column did and DTX defined its storage.
  [YMXR and DTX design][ymxr-dtx]
- **5 September 2026.** The first DTX release packaged tables with
  68000 readers. [DTX v0.1.0][dtx-first]
- **10 September 2026.** YMXS defined the common tune model and its
  text encodings. YMXR conversion began to pass through YMXS.
  [YMXS v0.1.0][ymxs-first] · [YMXR converter commit][ymxr-converter]
- **15 September 2026.** YMX became the design document for the four
  repositories. [YMX repository split][ymx-split]
- **17 September 2026.** YMXS added sources with several columns.
  YMXR could then write several registers at a tick.
  [YMXS commit][ymxs-targets] · [YMXR v0.4.1][ymxr-targets]
- **21 October 2026.** DTX3 stored each constant column as one value.
  YMXR adopted DTX3 for the frame table.
  [DTX v0.12.0][dtx-constant] · [YMXR v0.5.0][ymxr-dtx3]
- **29 October 2026.** A deferred start let the current source finish
  before the next one began. [YMXR v0.6.0][ymxr-deferred]
- **1 November 2026.** YMXS added optional transformations and remaps.
  [YMXS v0.7.0][ymxs-mapping]
- **3 November 2026.** YMXR added playback with lookup tables.
  [YMXR v0.8.0][ymxr-mapping]
- **5 November 2026.** YMXR began including only the player code
  needed by the tunes it packages. [YMXR v0.11.0][ymxr-link]

### GitHub activity

Counts as of 8 November 2026. Each commit count covers the
history reachable from `main`. The release counts cover published
GitHub releases.

| Repository | Commits on main | Published releases |
|---|---:|---:|
| [ST4][stats-st4] | [280][stats-st4-commits] | [25][stats-st4-releases] |
| [YMX][stats-ymx] | [185][stats-ymx-commits] | [9][stats-ymx-releases] |
| [YMXR][stats-ymxr] | [389][stats-ymxr-commits] | [67][stats-ymxr-releases] |
| [YMXS][stats-ymxs] | [110][stats-ymxs-commits] | [24][stats-ymxs-releases] |
| [DTX][stats-dtx] | [143][stats-dtx-commits] | [25][stats-dtx-releases] |

Claude Code wrote most of the suite under my direction. I used
Claude Opus 5 and 5.5 for most of that work.
[YMX attribution][credits] · [Claude Opus][claude-opus]

[ym]: https://www.lynn3686.com/ym3456_tidy.html
[import]: https://github.com/odipar/YMXS/blob/main/doc/ym.md
[minymiser]: https://clarets.org/steve/projects/minymiser.html
[zx0]: https://github.com/einar-saukas/ZX0
[zx1]: https://github.com/einar-saukas/ZX1
[st1]: https://github.com/odipar/ST1
[st4]: https://github.com/odipar/ST4
[history]: https://github.com/odipar/YMX#where-the-code-went
[ymxs]: https://github.com/odipar/YMXS/blob/main/doc/SPEC.md
[drum]: https://github.com/odipar/YMXS/blob/main/doc/tunes/digidrum.json
[fade]: https://github.com/odipar/YMXS/blob/main/doc/tunes/fade.json
[ymxr]: https://github.com/odipar/YMXR
[dtx]: https://github.com/odipar/DTX
[ymxr-format]: https://github.com/odipar/YMXR/blob/main/doc/SPEC.md#33-the-tune-file
[st1-resume]: https://github.com/odipar/ST1/commit/d2ecb8f
[yx6-first]: https://github.com/odipar/ST1/commit/f03dad8
[st4-first]: https://github.com/odipar/ST4/commit/c8816ae
[st4-release]: https://github.com/odipar/ST4/releases/tag/v0.2
[yx6-effects]: https://github.com/odipar/ST4/commit/dc93647
[ymx-first]: https://github.com/odipar/YMX/commit/f2c2f74
[ymx-release]: https://github.com/odipar/YMX/releases/tag/binaries-v0.4.1
[ymxr-dtx]: https://github.com/odipar/YMXR/commit/2d0c914
[dtx-first]: https://github.com/odipar/DTX/releases/tag/v0.1.0
[ymxs-first]: https://github.com/odipar/YMXS/releases/tag/v0.1.0
[ymxr-converter]: https://github.com/odipar/YMXR/commit/4e97902
[ymx-split]: https://github.com/odipar/YMX/commit/f008877
[ymxs-targets]: https://github.com/odipar/YMXS/commit/51f9546
[ymxr-targets]: https://github.com/odipar/YMXR/releases/tag/v0.4.1
[dtx-constant]: https://github.com/odipar/DTX/releases/tag/v0.12.0
[ymxr-dtx3]: https://github.com/odipar/YMXR/releases/tag/v0.5.0
[ymxr-deferred]: https://github.com/odipar/YMXR/releases/tag/v0.6.0
[ymxs-mapping]: https://github.com/odipar/YMXS/releases/tag/v0.7.0
[ymxr-mapping]: https://github.com/odipar/YMXR/releases/tag/v0.8.0
[ymxr-link]: https://github.com/odipar/YMXR/blob/e89556f/doc/RELEASES.md#0110-2026-11-05
[credits]: https://github.com/odipar/YMX#license-and-attribution

[stats-st4]: https://github.com/odipar/ST4
[stats-ymx]: https://github.com/odipar/YMX
[stats-ymxr]: https://github.com/odipar/YMXR
[stats-ymxs]: https://github.com/odipar/YMXS
[stats-dtx]: https://github.com/odipar/DTX
[stats-st4-commits]: https://github.com/odipar/ST4/commits/fbf323480cef55126d55673f75b58e9e4d03138c/
[stats-st4-releases]: https://github.com/odipar/ST4/releases
[stats-ymx-commits]: https://github.com/odipar/YMX/commits/f6c149451c30eeb5b72923fc3ab23710e3de7af3/
[stats-ymx-releases]: https://github.com/odipar/YMX/releases
[stats-ymxr-commits]: https://github.com/odipar/YMXR/commits/67b7b455c4ada737f74f852e01c1fa3efa3e9e31/
[stats-ymxr-releases]: https://github.com/odipar/YMXR/releases
[stats-ymxs-commits]: https://github.com/odipar/YMXS/commits/aa54377ad0bfa392f6f685e43510fda2106f02ab/
[stats-ymxs-releases]: https://github.com/odipar/YMXS/releases
[stats-dtx-commits]: https://github.com/odipar/DTX/commits/5decf29407aee02b79b66b7375af03aa7580b787/
[stats-dtx-releases]: https://github.com/odipar/DTX/releases
[claude-opus]: https://www.anthropic.com/claude/opus
