# Anvira Notes 1.2.46

Live text while you record, recording that holds up through a whole working day, and fixes for updating Anvira Runtime.

## New
- **Live text:** while you record, the words appear on screen as they are spoken, in grey, a second or two behind. A small, quick speech model writes them. When the speech model you chose has read a part, its text replaces the grey text, so the transcript you keep has the same quality as before. Live text is on by default. You can switch it off in the recorder. The first time, it downloads the Fast model once (148 MB), unless you already have it.

## Made for long days
- **Recording keeps going for hours:** the PC is kept from going to sleep while a lecture is recorded or transcribed, the transcript shows the most recent 300 lines (everything is kept), and the draft is saved every 15 seconds instead of after every line.
- **Smaller recordings:** the audio is saved at 32 kbps, which is plenty for speech and halves the file size.
- **It never ends the day hours behind:** if the chosen model falls 20 parts behind during a recording, the Fast model takes over for the rest of it.

## Fixed
- **Lecture recording keeps up again:** on many PCs, **Record a lecture** showed "Catching up…" and no text, from PC audio and from the microphone. The app judged the PC's speed from a test sound that the speech detector skips, so every PC looked very fast. It then cut the audio into 2-second parts and read each one with the slowest, most careful settings. On a mid-range laptop, one part of "Most accurate" in Taglish took over a minute. Now the speed is measured on real speech and remembered. The careful settings are used only when the PC has time to spare, and Taglish is read once instead of twice until the PC shows it can do both.
- **"Detect automatically" is up to 3 times faster:** a part sent without a language made the engine read it twice, once to guess the language and once to write it down. Now the language is worked out once, early (live text helps), and every part after that is read once.
- **Use Fast now:** if the PC still falls behind, one click switches to the Fast speech model for the rest of the recording (it downloads first if needed). Nothing recorded is lost.
- **Speech on the graphics card:** the graphics card download (CUDA 11.8) is missing a part from NVIDIA (cuBLAS), so it never used the card. It quietly fell back to a slower processor engine. The app now says so and uses the faster processor engine instead. **Remove** frees the 600 MB it takes.
- **Graphics card memory:** before speech to text runs on the graphics card, the app checks that the card has room next to the AI model. If it does not, the processor handles that recording, so the card never spills into the PC's memory and slows everything down.
- **Spaces in notebook names:** renaming a notebook in the sidebar ignored the space bar, because the notebook row took Space as "open". Now Space types a space while you rename a notebook.
- **Lesson preparation waits while you record**, so it never competes with the speech engine during a long lecture.
- **The Anvira Runtime update really finishes:** after updating to 1.0.4 the runtime could still say 1.0.3, because Python kept running an old cached copy of one file. So the same update was offered again and again. The update now clears those cached copies. If the runtime still reports an old version, the app says so instead of "up to date".

Your notes, recordings, models and settings are kept.
