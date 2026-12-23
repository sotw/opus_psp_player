OPUS PSP Player v0.5
===========================

This is my side project to promote .opus format. 
(Multiple AI assistant, not 100% human hand craft)

Target :
1. Besides psp original support plus only 1 new format .opus
2. Make it can do portrait display so I can use lanyard to "wear" PSPGo and see the cover naturelly.
3. Make sure the device font can be reused.

So basically, I just want a .opus + cover display.

Current core playback mechanism:

Opus: existing libopusfile implementation.
MP3: existing libmad implementation (to do: use hardware)
M4A: hardware supported.

## How to use

- Build (PSPDEV toolchain): `./build.sh` (or `make clean && make`) to generate `EBOOT.PBP`.
- Copy `EBOOT.PBP` to your PSP game folder (for example `ms0:/PSP/GAME/PSPPLAYER/`).
- Launch the app on PSP/PSP Go, then browse to your music folder.
- Controls:
  - `Up/Down`: move selection
  - `Cross (X)`: enter folder / play selected track
  - `Circle (O)`: go up one folder
  - `Square`: pause / resume
  - `Triangle`: stop
  - `L/R Trigger`: seek backward / forward (5 seconds)
  - `SELECT`: cycle display mode (1 / 2 / 3)
- Supported formats: MP3, Opus, M4A (AAC-LC).
- Cover art is read from embedded tags when available (MP3 APIC / Opus picture / M4A covr).  
  Mode 3 also shows tag metadata (artist/title) when available.

## Demo (3 display modes)

### Mode 1 - Browser (horizontal, no cover)

<img src="mode1.jpg" alt="Mode 1 - Browser (horizontal, no cover)" width="360" />

### Mode 2 - Browser + cover (horizontal)

<img src="mode2.jpg" alt="Mode 2 - Browser + cover (horizontal)" width="360" />

### Mode 3 - Portrait view (cover + time/metadata)

<img src="mode3.jpg" alt="Mode 3 - Portrait view" width="200" />
