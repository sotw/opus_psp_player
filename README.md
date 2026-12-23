## OPUS PSP Player v0.5
===========================

This is my side project to promote the .opus format.
(Multiple AI assistants, not 100% human-crafted)

Target :
1. Besides PSP's original support, add only 1 new format: .opus
2. Make it support portrait display so I can use a lanyard to "wear" PSPGo and see the cover naturally.
3. Make sure the device font can be reused.

Current core playback mechanism:

Opus: existing libopusfile implementation.
MP3: existing libmad implementation (to do: use hardware)
M4A: hardware supported.

## How to use
- Use ARC-5 CFW (I only test on ARC-5)
- 7z x and put the folder under /PSP/GAME/ (for example `ms0:/PSP/GAME/opus_psp_player/EBOOT`)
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

