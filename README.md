# ARPEGGIO — The Resonant Labyrinth
A standalone browser musical call-and-response dungeon crawler. V1 test.

## Play
Open the hosted game in Chrome or Edge. Connect any Web MIDI device (such as a Yamaha PSR-295), click Connect Yamaha / MIDI, allow access, and play a key. Sound check plays a tone. Click Enter the Labyrinth to start.

The guardian performs a generated phrase, then you reproduce its notes in order. Five guardians introduce motifs, intervals, arpeggios, Dorian phrases and extended harmony. Guided mode displays all notes; Echo Challenge tests recall; Virtuoso extends the phrases. Pitch-class or exact-octave modes are available. The player and the guardian use different live Web Audio synth voices. No external dependencies.

Use computer keys A W S E D F T G Y H U J K O L P ; as fallback. Z/X shift octave, Space repeats a phrase, and pointer keys work too. All game state is local. Actual hardware and audio latency depend on the browser and driver.

## Run locally
Download **ARPEGGIO v1.0 test.html**, open it in Chrome or Edge, or serve its containing folder with `python -m http.server 8000`. Open http://localhost:8000. Use Chrome or Edge for Web MIDI.
