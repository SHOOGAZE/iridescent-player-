# IRIDESCENT

**[▶ Open the app](https://shoogaze.github.io/iridescent-player-/)**  ·  works in the browser, installs to the Home Screen

[ZIIION](https://github.com/SHOOGAZE/ziiion-synth) &nbsp;·&nbsp; **IRIDESCENT**

An analog-digital CD player in a single file. Load your own audio, spin it on a jog disc, scratch, drop hot cues, loop, match the tempo and crunch it with a bit-crusher and a filter. The look is frosted plastic over a visible PCB, a dot-matrix display, white ringed knobs and one red accent.

It plays your files and nothing leaves the device: no account, no upload, no build step, no dependencies.

## Features

- **The disc**: it turns at a CD's speed, fast near the hub and slower toward the rim. Grab it to hold it still, move it both ways to scratch, let go and it spins back up. Use LIB > DISC to flip between COLOR (a hue per disc) and a solid WHITE disc
- **Printed labels**: every disc gets a face generated from its file (title, artist, length, format) in one of eight layouts, a numbered tracklist, ART from the cover embedded in the file, or blank. Edit two lines and a note in LIBRARY → LABEL
- **Drive**: PLAY spins the disc up first, then the sound starts at full speed. PAUSE cuts the sound at once. Clear discs show the moulded deck underneath with a slider that travels from the hub to the rim
- **Tempo**: BPM and beat grid are detected on load. **SYNC** locks the deck to a master tempo through varispeed (±16 %), **QUANTIZE** (hold SYNC) snaps cues and loops to the beat, tap tempo fixes a wrong BPM
- **Cues and loops**: 8 hot cues live on the ring around the disc (tap an empty spot to store one at the playhead, tap a mark to jump, hold a mark to clear), one-button loop (in, out, off), loop roll; play mode on the display
- **Varispeed** with a clicking encoder (detent at zero), **LOCK** to keep the pitch (own time-stretch, so tempo changes stay in tune)
- **FX**: CRUSH (bit depth and sample rate) and FILTER (one knob: low-pass left, high-pass right), both with detent clicks and a lamp you can tap to switch the effect. A limiter guards the output
- **Sounds**: power on and off, key clicks (two takes, picked at random), a drive that spins up, a searching whirr on FF / REW, the lid sliding, a case sound for the library, detent clicks on the knobs. On by default, hold LIB to switch them off. Hold the PWR lamp to switch the deck off
- **Sleep timer**: tap the track number on the display for 15, 30 or 60 minutes; the sound fades out and the disc stops
- **Disc history**: every disc counts its plays and hours, printed on its label
- **Display**: dot-matrix, with typed-in messages, a table of contents when a disc is read (tracks and total time), tips on an empty deck and on the first discs. Tap the mode name (top right) to switch NORM / REP 1 / REP ALL / SHUF; tap the time to flip elapsed and remaining; tap the BPM along with the music for tap tempo
- **Touch**: a light haptic tick on key presses and when the varispeed encoder clicks into zero (follows the clicks switch; on iPhone it relies on a system trick and is untested)
- **Library**: your files stay in the browser as a shelf of discs; a number pad jumps to a track
- **Lid** — a frosted glass plate on two rails. Slide it right to open, pull it left by the ribbed grip to close; it parks in a slot on the right and never leaves the chassis. While it is closed the disc and ring cues are out of reach. A soft highlight on the glass moves with the lid and follows the phone tilt; LIB > SET > GLOSS switches it to LITE (lid only) or OFF.
- **Landscape**: turn the phone for a viewing mode: a big disc on the right under the sliding lid, a small digits-only display and LIB in the left corner, and a bar of plain buttons (transport, CUE, FX, LOOP, no knobs) that fades out; tap to wake it.
- **Tour and help**: a step-by-step tour runs on first launch (LIB > TOUR repeats it). LIB > HELP is a touch-to-learn mode: tap any control and the display names it and scrolls what it does (English and Russian). The panel switches (JOG, IRIS, DISC, CRUSH, FILTER, language) live in LIB > SET
- **Lock screen**: keeps playing with the screen locked, with lock-screen controls
- **Installable**: add to the Home Screen and it works offline (PWA)

Keyboard: `Space` play / pause, `←` `→` seek 5 s, `N` / `P` next / previous.

## Screenshots

<p align="center">
  <img src="screens/iris.jpg" alt="Iris disc" width="30%">
  <img src="screens/white.jpg" alt="White disc" width="30%">
  <img src="screens/lid-closed.png" alt="Lid closed" width="30%">
</p>
<p align="center"><sub>Iris disc &nbsp;·&nbsp; White disc &nbsp;·&nbsp; Cover art, lid closed</sub></p>

### Library, settings, tour

<p align="center">
  <img src="screens/library.png" alt="Library" width="30%">
  <img src="screens/settings.png" alt="Settings" width="30%">
  <img src="screens/tour.png" alt="First-run tour" width="30%">
</p>
<p align="center"><sub>Library with SET / TOUR / HELP &nbsp;·&nbsp; Settings &nbsp;·&nbsp; First-run tour</sub></p>

### Labels

<p align="center">
  <img src="screens/label.jpg" alt="Disc label" width="25%">
  <img src="screens/discs.jpg" alt="Label styles" width="46%">
</p>
<p align="center"><sub>A disc with its label &nbsp;·&nbsp; Styles A–H and the tracklist</sub></p>

### Landscape

<p align="center">
  <img src="screens/landscape-controls.png" alt="Landscape, bar awake" width="48%">
  <img src="screens/landscape.png" alt="Landscape, at rest" width="48%">
</p>
<p align="center"><sub>Tap wakes the button bar &nbsp;·&nbsp; At rest, only the disc and the display</sub></p>

## The nano-tech family

Two single-file instruments in one design language: frosted plastic over a faint circuit board, a dot-matrix display, raised white controls and one muted red accent.

| App | What it is | Live |
|---|---|---|
| [ZIIION](https://github.com/SHOOGAZE/ziiion-synth) | A pocket acid bass-line synth and step sequencer; it defines the look | [open](https://shoogaze.github.io/ziiion-synth/) |
| **IRIDESCENT** (this one) | A CD player with a jog disc and tempo tools built for a disc | [open](https://shoogaze.github.io/iridescent-player-/) |

IRIDESCENT reuses the ZIIION design system (knobs, buttons, switches, LEDs, PCB traces, 5×7 dot-matrix font) and adds a disc, a transport and its own FX. The apps do not exchange data: each one works on its own.

## Run

Live build: https://shoogaze.github.io/iridescent-player-/

Open `index.html` in a browser, tap to power on, press **LIB** and add audio files (mp3, m4a, wav, flac, ogg and anything else the browser can decode). No build step. For GitHub Pages: Settings → Pages → deploy from branch `main`, root.

**Install on iPhone:** open the site in Safari → Share → Add to Home Screen. It then runs full-screen and offline. Keep `manifest.webmanifest`, `sw.js` and the `icons/` folder next to `index.html`.

Without hosting (a plain file) it still plays, only without the offline cache.

## Notes

- Files stay on your device. Waveform peaks are computed for files up to 110 MB.
- A built-in demo disc plays with nothing loaded.
- Tested in headless Chromium. Sound, haptics, pitch lock, the lock screen and the silent switch on iOS Safari still need confirming on a real phone.

## License

[MIT](LICENSE) © 2026 Kirill Kinderhart
