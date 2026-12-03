# Choir Score Writer

A one-page app for writing choral music: SATB and piano. Type what you want in plain words, such as "8 bars of a choral intro, outlining a melody" or "16 bars of a blues piano part in F". Claude writes it into the score, and asks questions first when something is missing.

- Score drawn with VexFlow, with lyrics, dynamics, ties, triplets and a tenor clef with the 8 below.
- Write an accompaniment for a melody: pick the melody staff, piano or choir harmony, a style and the bars.
- Lyrics on one straight line per staff with hyphens, in a Times-style text face (Tinos).
- Play in from a MIDI keyboard: Record / Play / Stop, one-bar count-in, a metronome you can switch on and off mid-take, a Quantise button that snaps notes neatly onto a grid (semiquavers to minims) or keeps them as played, and re-snaps the last take when switched (Chrome or Edge; MIDI does not work inside Claude or on iPad).
- Drag notes to change them; note input mode (click on a staff, or type A–G). Drag a box around notes on empty paper to select them, then Delete.
- Select bars, then copy, paste, insert, clear or delete them.
- Section labels (Intro, Verse 1, Chorus, A, B…) with a colour of your choice: press 🏷 Label… on a selected bar, or click a label to change it. Each colour shades its section's bars up to the next label. Labels travel with the bars, Claude can add them, and they save in MusicXML (rehearsal marks) and MIDI (markers).
- 🎲 Random fills the idea prompts with suggestions that suit the score's parts, key, time and speed.
- Playback with seven piano sounds and seven voice sounds (choir aahs, oohs, humming, bright choir, choir pad, strings, clear tone for learning); mute parts to make rehearsal tracks.
- Save as project (.json), MusicXML, MIDI, WAV or MP3. Open .json, MIDI, MusicXML/.mxl, or a WAV/MP3 of a single melody. MIDI files are tidied for reading: key guessed when the file has none, wide piano parts split onto two staves, lyrics kept, drum tracks left out.
- Open a PDF or photo of a score (PDF, PNG, JPG). In the Claude version, Claude reads each page and writes it into the editor.

Play with it on the web: https://deepspace000.github.io/choir-score-writer/. Editing, playback and files work everywhere. For the Claude features, press “Connect Claude” in the app: open the Claude version, or paste your own Anthropic API key (kept only in that browser; each request is paid from your API credit).

## Running it

`index.html` is the whole app. The written requests to Claude work only when the page is open as a Claude artifact, because they use the artifact's `sample` capability. Everything else (editing, playback, saving and opening files) also works when the file is served from any web server:

```
python -m http.server 8083
```

Then open http://localhost:8083/.
