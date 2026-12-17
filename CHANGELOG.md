# Changelog

## 1.9.10
- Display cleaned up: the level meter is gone, and NORM is no longer shown (REP / SHUF still are; the corner still cycles modes).

## 1.9.9
- LIB > DISC (was LABEL): disc look in one place. CLEAR / WHITE and IRIS moved here from SET, next to the label styles and ART cover.

## 1.9.8
- Lid gloss lightened: blur filter removed, updates throttled to one per frame. New SET option GLOSS: LIVE (lid + tilt) / LITE (lid only) / OFF.

## 1.9.7
- Varispeed: the buffer engine no longer sends a playback-rate automation event on every frame (iOS dropped the sound while the pitch was moving); the rate is written only when it really changes.

## 1.9.6
- Fix (iPhone): a disc with cover art was clipped to a ragged polygon while spinning; the cover is now a circle filled with the picture.

## 1.9.5
- Disc cover (ART label) is back to how it was in 1.9.3: the cover under a thin veil, with the iris ring around it.

## 1.9.3
- The lid gloss is alive: a single soft highlight that slides as the lid moves and follows the tilt of the phone (the mouse on a computer). The old static sheen is gone.

## 1.9.2
- A soft diagonal gloss on the glass of the lid.

## 1.9.1
- Power-off sound: hold the PWR lamp (or let the sleep timer run out) and the deck switches off with the new sound; tap the card to power on again.
- Landscape: a bigger digits-only display in the left corner, LIB under it.

## 1.9.0
- Horizontal mode is the classic viewing layout again: big disc on the right, a small digits-only display and LIB in the left corner, and a fading bar of plain buttons (transport, CUE, FX, LOOP) with no encoders. A tap wakes the bar. The sliding lid now works inside it too.

## 1.8.0
- Horizontal mode is now a space mode: a huge disc under its sliding lid fills the screen (cropped by the edges), the display stays faintly lit, and a tap brings up the controls on frosted glass; they fall asleep after a few seconds. Lid, scratching, library, tour and sounds all work.

## 1.7.0
- Horizontal mode is the same player now: the whole chassis on a wide stage, controls on the left, disc under the sliding lid on the right. Lid, lamps, tour, library, sounds and scratching all work in landscape. The old fading-keys viewing mode is gone.

## 1.6.1
- FILTER and CRUSH knobs click into their default position like VARISPEED does.

## 1.6.0
- New sound set: lid open and close, disc load and eject, motor spin, key clicks, library open and close, knob detent and effect switch tick.
- Sounds that repeat now pick one of several takes at random (load, spin, key clicks, detent).
- The lid sound is lined up so its stop lands exactly when the lid arrives.

## 1.5.3
- New power-on sound.

## 1.5.2
- Lamps: FILTER and CRUSH on-lamps over the knobs (tap a lamp to switch the effect), DISC lamp (steady: disc in and lid closed, blinking: lid open), PWR lamp.

## 1.5.1
- Bigger disc (scale 1.16) and a matching lid window; smaller grip button on the lid.

## 1.5.0
- The row under the lid is gone: HELP, JOG, IRIS, CRUSH and FILTER moved into the library (LIB > SET / HELP). Knobs and keys moved up to use the space.
- First-run step-by-step tour (9 cards with a spotlight, English and Russian); LIB > TOUR repeats it.
- HELP is now started from LIB and left with an EXIT HELP button.

## 1.4.4
- Lid sound: scrape along the rails, then a soft thud and latch tick when it closes (lighter stop when it opens). Follows the click setting.
- Lid parking slot is now light, not a black hole.

## 1.4.3
- Lid is now a slider: it moves right/left on chassis rails and parks in a slot at the right edge (no more flip, no hinges, never disappears).
- Ribbed grip on the lid, tap toggles it, state is remembered.

## 1.4.2
- The display moved up to the top; HELP, JOG, IRIS and the CRUSH / FILTER switches moved under the lid. The lid no longer opens over the controls.
- Hinges are real: two brackets with screws on the body, and two knuckles on the lid.
- The lid has an inside: a gasket ring around the window, ribs, standoff screws and a latch. It follows the finger in 3D and flips over to show it.

## 1.4.0
- Lid: a frosted glass plate with a clear window and two chrome clamps covers the disc, edge to edge. Swipe it up to take it off, swipe the hinge down to put it back. While it is closed the disc, jog and ring cues are out of reach. The state is remembered.
- VARISPEED is now an encoder in the knob row next to FILTER and CRUSH, with a click at zero. The fader is gone.
- A bigger disc, centred; the display and the function row moved to make room.

## 1.2.0
- Sleep timer: tap the track number on the display to cycle OFF, 15, 30 and 60 minutes. The remaining time shows on the display, the sound fades over the last 15 seconds and the disc stops.
- Disc history: each disc counts its plays (20 s or more) and hours, printed on the label as PLAYS n · x H.

## 1.1.7
- Tips: an empty deck rotates NO DISC with short hints; the first three discs add two tips after the table of contents (set a cue on the ring, change the play mode).
- Code tidy: dead variables removed, stale comments fixed. Screenshots and README refreshed.

## 1.1.6
- Display with manners: messages type themselves in, waiting messages (READING, DECODING) keep a blinking block cursor, NO DISC pulses TAP LIB.
- Haptic tick on key presses and when the varispeed fader snaps to centre (follows the CLICKS setting; vibrate where supported, otherwise the iOS switch trick).

## 1.1.5
- The red square is gone from the panel and the app icon (a plain pad ring takes its place on the icon).

## 1.1.4
- Key click is one fixed sound (no left/right alternation, no pitch jitter), so it no longer sounds doubled.

## 1.1.3
- Disc load, eject and spin clips go through a gentle high-pass and the load is a little quieter: less low-end rumble.

## 1.1.2
- A new disc is read: READING, then the table of contents (track count and total time) on the display.
- Output limiter has a soft knee, so peaks round off instead of clipping.

## 1.1.1
- Function row slimmed to four wide buttons: CUE, LOOP, SYNC, LOCK. LOOP is one button: tap sets the in point, tap again sets the out and starts the loop, tap switches it off and on; hold without a loop is a loop roll, hold with a loop clears it.
- Play mode (NORM, REP 1, REP ALL, SHUF) is changed by tapping its name at the top right of the display.

## 1.1.0
- One screen: the pad page, the page dots and the swipe between pages are gone. FX knobs sit centred under the disc, one row of functions (CUE, A, B, LOOP, SYNC, LOCK, MODE) and the transport below it.
- Hot cues live on the ring around the disc: tap an empty spot to store a cue at the playhead, tap a mark to jump to it, hold a mark to clear it. Up to 8 marks. (Portrait only; landscape is a viewing mode.)
- Beat jump removed; QUANTIZE stays on a long press of SYNC.

## 1.0.49
- Automix is gone (crossfade, next-disc prefetch, AUTOMIX lamps, MODE long-press). Changing disc is a plain change; nothing is decoded or analysed in the background for another disc.

## 1.0.48
- Tempo analysis of a new disc runs in smaller slices and pauses while a finger is on the screen, so changing speed no longer competes with it for the main thread.

## 1.0.47
- If iOS parks the audio engine (call, notification, route change) the player now wakes it again by itself, and any touch does too; a TAP TO RESUME message shows if it stays parked. This is the likely cause of a frozen disc with no sound.

## 1.0.46
- Output level +4 dB (the limiter still guards the peaks).

## 1.0.45
- Drive and key sounds are on by default (hold LIB still switches them off).
- Pausing plays a short spin-down; storing a cue or a loop point gives a small tick.

## 1.0.44
- Portrait: the player sits lower on the screen (most of the spare room goes above it, clear of the notch).

## 1.0.43
- Varispeed fader has weight: the cap travels a little less than the finger and trails it slightly, so small moves are easy and it feels like a real slider.

## 1.0.42
- Notch / Dynamic Island: the top row keeps clear of it. The safe area is re-read after load and on return to the app, and an installed app never reads it as zero.

## 1.0.41
- The drive hum fades out a few seconds after play starts, so it no longer sits under the music; spin-up and stop sounds stay.

## 1.0.40
- The disc's centre ring is now vector-drawn (crisp, no stepped edges) and turns with the disc; it carries faint moulded marks so the rotation is visible.
- Double-tap and pinch zoom are blocked everywhere on the player (landscape double-tap on buttons zoomed the page).

## 1.0.39
- Power-on sound on the splash screen (plays even while the clicks are off).
- The white disc is now solid and covers the drive deck; the deck stays underneath it.
- Varispeed fader stays put when the disc style changes.

## 1.0.38
- Label style F is now a CD-R: the printed block of a blank on top, the title and artist in marker pen below, the note under them.
- New label style I (pick it by hand): a numbered tracklist of the queue with the playing disc marked.
- The drive deck under the disc stays when the disc is switched to white (it shows through, fainter).
- README: label styles, drive sounds (off by default, hold LIB).

## 1.0.37
- The clip of the deck details to the disc (1.0.36) is reverted; back to the 1.0.35 deck.
- The white ring around the hub while playing is removed, together with the offset shadows drawn under the hub (they turned with it and left a grey crescent that flickered against the disc) and the motor well around it.

## 1.0.35
- FF / REW now whirr like a drive searching; the pitch climbs while the button is held.
- New spin-up on PLAY, new disc loading sound (tray closing with a thud), and a case open / close sound for the library.

## 1.0.34
- Disc loading uses the new eject sound played backwards again (soft, no latch click at the end).

## 1.0.33
- Disc loading is back on the original insert sound; the new eject and the new clicks stay.

## 1.0.32
- New key clicks: left and right variants, alternating on each key press.
- New eject sound. Drive spin-up on PLAY and the hum are unchanged.

## 1.0.31
- Clean-up: the click helper is simplified now that pads, key release and the switches are silent; unused CSS removed (`.led.cuep`, `.led.loopp`, `#lib .lf`). No unused functions or variables found.

## 1.0.30
- CRUSH and FILTER switches no longer click.

## 1.0.29
- Landscape: the board packages are calmer (lighter bodies, softer marks, a slightly smaller main chip).

## 1.0.28
- Board packages sit under the frosted glass again, but stay solid (not see-through); the glass softens them.

## 1.0.27
- Board packages are solid now: drawn above the frosted glass in both layouts, with darker bodies, pins and markings.

## 1.0.26
- Board detail: drawn IC packages (bevelled body, pins on four sides, pin-1 dot, markings), test points TP1-TP3, a crystal can and resistor arrays. Landscape gets a QFP and test points on the left, a vertical MCU, crystal and resistors on the right; portrait gets the new packages and a row of test points. All faint, clear of the disc, display and buttons.

## 1.0.25
- Cue pads and key release no longer click (it was lost under the music). Keys, switches, disc and drive sounds stay.

## 1.0.24
- The old synthesised UI and disc sounds are removed; everything now plays from the recorded clips (pads and key release use the same click at other pitches). The clips are decoded as soon as audio starts.

## 1.0.23
- Lighter idle: while paused and nothing moves, the main loop runs about 20 steps a second instead of 60. A touch, a message, HELP, play or any motion wakes it at once.

## 1.0.22
- Accessibility: roles and labels on buttons, pads, transport, switches (CRUSH, FILTER), the VARISPEED slider and the display.
- Page zoom allowed again (`user-scalable=no` removed; the player itself still ignores touch gestures).
- Manifest: 192 px and maskable 512 px icons added.
- Read errors name the file and stay for 6 seconds.

## 1.0.21
- Screens refreshed; new screen with the white disc.

## 1.0.20
- The red line on the VARISPEED fader cap is removed.

## 1.0.19
- The red mark on the drive slider and the red stripe on the deck are removed.

## 1.0.18
- Recorded drive sounds: disc drop and spin-up, eject of the previous disc, spin-up on PLAY, a quiet drive hum while playing, and sampled key/switch clicks. All gated by the CLICKS toggle (long press LIB). The synthesised sounds stay as a fallback until the clips are decoded.
- Clips are short mono mp3 (about 45 KB in total) embedded in index.html.

## 1.0.17

- The drive under the clear disc is now a moulded deck instead of drawn parts: recessed wells for the spindle motor and the pivot, and a curved slot in which a small slider travels from the hub to the rim as the disc plays (it follows scratching and search). The swing arm of 1.0.16 is gone.

## 1.0.16

- The drive under the clear disc: a thin line-art plate (scale, screws, spindle motor) and a swing-arm pickup with an orange flex cable. The arm swings from the hub to the rim as the disc plays, and follows scratching and search. Hidden on the WHITE disc. Compositor-only motion.

## 1.0.15

- The rainbow sheen is only drawn on the clear (COLOR) disc. On the WHITE disc it hides itself; the IRIS switch keeps its setting and the sheen returns when you flip the disc back.

## 1.0.14

- Label editor: a bigger disc (340 px in portrait, 290 px in landscape) and the whole layout sits in the middle of the screen instead of hugging the top. In landscape the fields and styles are two columns next to the disc.

## 1.0.13

- The CRUSH and FILTER switches have a taller invisible touch area (46 pt tall on a 390 pt wide phone, was about 34 pt). The look is unchanged.

## 1.0.12

- Label editor in landscape: RESET and OK sit right under the style buttons instead of at the bottom of the column.

## 1.0.11

- Fix: a disc longer than about 11 minutes never started playing (decode-first waited for a buffer that was never kept, and decoded again and again, up to 800 MB). Discs over 10 minutes are now never decoded: they play straight from the audio element (no waveform or BPM for them, no memory spike). A decoded buffer that is not kept no longer blocks play either.

## 1.0.10

- Label editor in landscape: three columns (disc, text lines, styles with RESET / OK) that fit a phone screen without scrolling.

## 1.0.9

- Label editor is bigger: larger preview disc, taller input lines with 18 px type (iOS no longer zooms the page when a line is focused), larger style buttons in four columns, bigger RESET / OK.

## 1.0.8

- Clean-up: the dead CSS of the old help overlay, the unused lite-mode and scale rules, and three unused JS leftovers are gone (about 3 KB). Nothing visible changes.
- Label style H also keeps its title clear of the printed rim text.
- All pictures in `screens/` are re-shot from this version.

## 1.0.7

- The white gloss band and its motion-permission prompt are gone; the rainbow sheen (IRIS) is the only reflection now.
- Label style H: the handwritten title and artist are placed by the disc's width at their height, so they no longer cross the rim.

## 1.0.6

- Rainbow sheen: a spectrum layer above the label that stays put against the light while the disc turns under it, drifts slowly with the spin and follows your finger. It is its own switch (IRIS, next to JOG), separate from the white gloss, needs no permission and moves on the compositor only.

## 1.0.5

- Labels: long titles and artists are squeezed instead of cut with an ellipsis; style H keeps clear of the hub; the bar in style C follows the artist block.
- Cover art: the picture embedded in MP3 / FLAC / M4A files is shown on the lock screen and in the media controls.
- New label style ART (in the label editor): the cover fills the disc. It is never chosen automatically; AUTO keeps the printed styles.

## 1.0.4

- The spindle is now a low, tidy motor cap: a thin metal rim, three small flush clamps and a centre pin.

## 1.0.3

- Loading a disc now works like a tape deck: the file is decoded first (DECODING), then it plays from the buffer. The sound no longer starts on the media element and gets handed over to the scratch engine in the middle of playback, which is where the freezes and the silent moments came from.
- A silent looping element keeps playback alive with the screen locked.
- Files over 110 MB still play straight from the media element.

## 1.0.2

- The centre of the disc is drawn like a real CD: a dark clamping band, a light rim, a clear zone with a stacking ring, and the three-claw spindle on top.

## 1.0.1

- Long artist names now wrap onto a second line on the disc labels instead of being cut.
- Loading a disc shows DECODING while the pitch / scratch engine prepares and READY when it is done; the heavy steps yield to the screen between each other.

## 1.0

First complete release.

**Player**
- Buffer engine with smooth VARISPEED, LOCK (WSOLA pitch lock), scratch and tape-style search; the plain `<audio>` path stays for long files and the locked screen.
- 8 hot cues per file, A-B loop with points that snap to the beat grid, MAIN CUE, beat jump, auto loops and loop roll.
- BPM and beat grid detection (cached), SYNC, QUANTIZE, tap tempo with a `?` mark when the detector is unsure.
- AUTOMIX (4 / 8 / 16 s): the next disc is decoded ahead and crossfades on the beat grid. Heavy track pairs skip it to protect memory on iPhone.
- Play modes: normal, repeat one, repeat all, shuffle. Hold PLAY to stop.
- FX: digital CRUSH and a one-knob FILTER; fixed output level and limiter.

**Disc and look**
- Translucent disc over a PCB, a recessed well, a three-claw spindle that turns with the disc.
- Eight printed label styles (classic, banner, technical, dotted, ruled card, rings, stripe, handwritten) plus blank, editable per disc.
- Disc change: a frosted shutter slides over the disc while the label changes; the sound fades out and back in.
- Group captions on the panel, a grouped top row with the AUTOMIX lamps, PADS / FX pages.
- Landscape mode with a frosted control bar and group captions; portrait, tablet and desktop layouts.

**Stability**
- Disc analysis runs in short slices, so the screen stays responsive after loading a disc.
- Next-disc prefetch is skipped for heavy tracks (iOS memory), the master level can no longer stay muted after a change.
