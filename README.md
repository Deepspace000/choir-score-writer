# Choir Score Writer

A one-page app for writing choral music: SATB and piano. Type what you want in plain words, such as "8 bars of a choral intro, outlining a melody" or "16 bars of a blues piano part in F". Claude writes it into the score, and asks questions first when something is missing.

- Score drawn with VexFlow, with lyrics, dynamics, ties, triplets and a tenor clef with the 8 below.
- Write an accompaniment for a melody: pick the melody staff, piano or choir harmony, a style and the bars.
- Lyrics on one straight line per staff with hyphens, in a Times-style text face (Tinos).
- Play in from a MIDI keyboard: Record / Play / Stop, one-bar count-in, a metronome you can switch on and off mid-take, a Quantise button that snaps notes neatly onto a grid (semiquavers to minims) or keeps them as played, and re-snaps the last take when switched (Chrome or Edge; MIDI does not work inside Claude or on iPad).
- Drag notes to change them; note input mode (click on a staff, or type A–G).
- Select bars, then copy, paste, insert, clear or delete them.
- Playback with seven piano sounds and soft choir voices; mute parts to make rehearsal tracks.
- Save as project (.json), MusicXML, MIDI, WAV or MP3. Open .json, MIDI, MusicXML/.mxl, or a WAV/MP3 of a single melody.
- Open a PDF or photo of a score (PDF, PNG, JPG). In the Claude version, Claude reads each page and writes it into the editor.

Play with it on the web: https://deepspace000.github.io/choir-score-writer/ (there, the editing, playback and file features work; typed requests to Claude need the Claude artifact version).

## Running it

`index.html` is the whole app. The written requests to Claude work only when the page is open as a Claude artifact, because they use the artifact's `sample` capability. Everything else (editing, playback, saving and opening files) also works when the file is served from any web server:

```
python -m http.server 8083
```

Then open http://localhost:8083/.
