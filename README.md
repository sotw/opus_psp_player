OPUS PSP Player v0.5
===========================

This is my side project to promote the **.opus audio format**.

(Multiple AI assistants were involved in development, so not everything was handcrafted by a human.)

### Targets

1. Keep the original PSP-supported audio formats and add only one new format: **.opus**.
2. Add portrait display support so I can wear my PSP Go with a lanyard and naturally view the album artwork.
3. Ensure the PSP's original system font can be reused.

**In short, This psp homebrew is doing original support format plus opus playback with album cover display. (portrait layout)**

### Current Playback Implementation

- **Opus:** Uses the existing libopus-based implementation.
- **MP3:** Uses the existing libmad implementation (hardware decoding is a future improvement).
- **M4A:** Uses PSP hardware-supported decoding.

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
  Mode 3 also shows tag metadata (artist/title) when available. (Cover art could take time to load)

## Demo (3 display modes 1 fashion demo)

### Mode 1 - Browser (horizontal, no cover)

<img src="mode1.jpg" alt="Mode 1 - Browser (horizontal, no cover)" width="360" />

### Mode 2 - Browser + cover (horizontal)

<img src="mode2.jpg" alt="Mode 2 - Browser + cover (horizontal)" width="360" />

### Mode 3 - Portrait view (cover + time/metadata)

<img src="mode3.jpg" alt="Mode 3 - Portrait view" width="200" />

### Fashion demo

<img src="GorillaDemo.jpeg" alt="Fashion demo" width="200"/> <img src="demo.jpeg" alt="Fashion demo" width="200"/> 

<img src="GothicDemo.jpeg" alt="Fashion demo" width="200"/> <img src="TanukiDemo.jpeg" alt="Fashion demo" width="200"/>

### Not to do

1. Extend support format.
2. Any feature involved internet.
