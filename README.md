# oto — your tiny singing studio

A small, browser-based piano-roll song maker. Add notes, write lyrics/voicebank aliases, and play your melody with a locally loaded UTAU-style voicebank.

## Run it

Open `index.html` in a modern browser. No build step, account, server, or external dependencies are required. For best voicebank folder-import support, use a current Chromium-based browser (the folder picker uses `webkitdirectory`).

## Make a song

1. Click cells in the piano roll to add notes. Click a note to change its lyric/alias, pitch, or length.
2. Choose a voicebank folder containing `oto.ini` and its WAV samples. The app reads the oto aliases and uses the matching samples. If a lyric does not match an alias, it tries a partial match and then the first available sample.
3. Set the tempo and press play. Without a loaded bank, a simple built-in tone lets you preview the melody.
4. Save your arrangement as a JSON project and reopen it later. The voicebank itself is not copied into the project; load it again when reopening.

Audio is decoded and played locally in your browser. This is a lightweight melody editor, not a full UTAU resampler or phoneme/timing engine: sample playback is pitch-shifted to the selected note. Make sure you have permission to use any voicebank you load and follow its creator's license.
