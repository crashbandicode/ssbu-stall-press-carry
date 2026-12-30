# ssbu-stall-press-carry

In online and local wireless matches, Super Smash Bros. Ultimate sometimes throws away a button press or stick flick
that lasted only one frame. This plugin hands that input to the game on the next frame instead, so the move still
comes out.

In each GIF below, the press is Sephiroth's (on the right of each game). K. Rool (on the left) is the other
console's CPU and moves on its own. The other console is made to stall for 0.7 s right at the press. That makes the
game drop the press every time, which is what an online lag spike does.

**A Jump tap:** without the plugin (left half) the dropped tap never jumps; with it (right half) Sephiroth jumps.

<video src="https://git.syntaxbyexample.com/intpa/ssbu-stall-press-carry/media/blob/8f59bf26fe20c1530f561f220a3af366443ad30e" aria-label="A one-frame Jump tap: lost without the plugin, a jump with it" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/jump.mp4)

**Left stick + A toward the opponent:** without the plugin the dropped smash never comes out; with it, it does.

<video src="https://git.syntaxbyexample.com/intpa/ssbu-stall-press-carry/media/blob/11eda168b01f85396f5296960297ae72d0a12c09" aria-label="A one-frame left stick + A: lost without the plugin, a smash with it" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/left-stick.mp4)

**A C-stick smash toward the opponent:** without the plugin nothing happens; with it, the smash comes out.

<video src="https://git.syntaxbyexample.com/intpa/ssbu-stall-press-carry/media/blob/66a1b60b01214f731094610d49f0d48b646af11f" aria-label="A one-frame C-stick flick: lost without the plugin, a smash with it" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/c-stick.mp4)

*Eden, 2026-11-13. Each pair is two matches set up the same way: 0.6 s after GO, with both fighters on their spawn
points at 0%, one one-frame press toward the opponent. The press is Sephiroth's (right); K. Rool (left) is the other
console's CPU and moves on its own. The other console stalls for a moment (0.7 s, set up for this clip), so the game
drops the press. Left half: without the plugin. Right half: version 0.2.0 (diag build `89980fba`: the release
`749ed165` plus a log line). Under each game: what Sephiroth's console pressed, and what the game did with it. Half
speed after the press.*

## Install

**v0.2.1** (2026-12-29) is the current release. Maintenance release: rebuilt with a repaired Switch toolchain. It fixes a memory error that could cause crashes; nothing else changed. It behaves as v0.2.0, described below. Tested in Eden, not yet on a Switch. [Download](https://git.syntaxbyexample.com/intpa/ssbu-stall-press-carry/releases/tag/v0.2.1)

Stall Press Carry v0.2.0 (2026-11-14) recovers brief button presses and stick flicks during online and local wireless stalls.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.5.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a module fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline fork](https://git.syntaxbyexample.com/intpa/skyline) | Protects the logging queue when multiple threads write. |

### Install

1. Fully close Smash. Download `libssbu_stall_press_carry.nro` from [release v0.2.1](https://git.syntaxbyexample.com/intpa/ssbu-stall-press-carry/releases/tag/v0.2.1).
2. Copy it to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_stall_press_carry.nro` on the SD card. Replace the existing file if prompted.
3. Start Smash.

Keep `manifest.json` and `SHA256SUMS.txt` on your computer for checking the download.

**Update:** Close Smash and replace the same NRO.

**Uninstall:** Close Smash, delete the NRO from the path above and restart the game.

### What changed

| Feature | Change |
| --- | --- |
| Button and stick inputs | Carry a one-frame press or stick flick into the next accepted input. |
| C-stick | Keep the C-stick flag when carrying a flick. |
| Match counters | Count carried presses and carried or lost flicks. |
| Match summaries | Desync Detector 0.5 or later can include these counts in its match summary. |

[Read the Stall Press Carry guide](https://git.syntaxbyexample.com/intpa/ssbu-stall-press-carry/src/tag/v0.2.0/docs/TECHNICAL.md).

### Tested on

**Hardware tested:** The release ran on a Nintendo Switch across four boots in an 8.5-hour session on December 5, 2026, with no crash or hang.

<details>
<summary>Test results</summary>

| Feature | Hardware | Eden |
| --- | --- | --- |
| Button and stick inputs | No | Yes |
| C-stick carry | No | Yes |
| Match counters | No | Yes |
| Desync Detector summary | No | Yes |

</details>

### Known limits

- Works only in online and local wireless matches.
- With a neutral left stick, a dropped C-stick input can lose its C-stick flag.

How it works and how it was tested: [docs/TECHNICAL.md](docs/TECHNICAL.md), [docs/EDEN-RESULTS.md](docs/EDEN-RESULTS.md).
Build: `cargo skyline build --release`. License: MIT, see [LICENSE](LICENSE).

> **Disclaimer:** this project was developed with the assistance of AI
> (Claude) under the operator's direction and review.
