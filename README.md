# Fretwise trainer (browser prototype)

A one-file browser game for learning guitar (or singing) with traditional, public-domain melodies.

- Listens through the microphone and detects the pitch you play or sing (YIN pitch detection, single notes, roughly 70 Hz to 1100 Hz).
- **Learn** mode waits on each note until you play it. **Play** mode scrolls at tempo and scores Perfect / Good / Miss with a combo multiplier.
- In Play mode, 90%+ accuracy raises that song's speed by 10%; under 60% eases it back. Every song is unlocked in this demo.
- **Hear it** plays the song and scrolls the notes along with it; your detected pitch still shows. **Lanes / Staff** switches between a note-lane view and standard notation (with tab underneath for guitar).
- **Voice** mode turns on "Any octave counts", so singers can sing in their own range.
- Progress (XP, stars, best score, speed per song) is kept in the browser's localStorage.

## Run it

Open `index.html` in Chrome, Edge or Firefox and allow the microphone. Live version (works on Android Chrome): https://jthefred.github.io/fretwise-trainer/

Chords are not detected yet: this version is for single notes.
