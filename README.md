# SongScreen Studio — Shareable Web App

Improved version of rrbrick123/songscreen, built from the README spec.

## What's inside this zip
- `SongScreen-Studio.html` — Shareable web app (open in browser, no server needed)
- `index.html` — Same app, named index.html if you want it as the homepage (overwrite old index.html)
- `scene1.webp` — Scene 1: neon city street at dusk in rain
- `scene2.webp` — Scene 2: rain drops on window at night
- `scene3.webp` — Scene 3: train window at sunset
- `scene4.webp` — Scene 4: sunrise over small town

## Use it
1. Unzip.
2. Open `SongScreen-Studio.html` in browser (phone or desktop).
3. Upload song/audio, paste YOUR lyrics / voiceover script.
4. Pick a fresh hook, edit scenes, durations, image prompts, motion.
5. Preview in 9:16 / 16:9 / 1:1, 30/60 FPS, with Ken Burns + cross-dissolve, karaoke word-highlight subtitles.
6. Export Project JSON + .SRT for rendering in the Python app or any editor.

## Update GitHub (rrbrick123/songscreen)
Option A - Keep both versions:
- GitHub repo → Add file → Upload files → Drop ALL files from this zip → Commit.
- Keep `SongScreen-Studio.html` + `scene*.webp`. Do NOT upload the `index.html` in this zip if you want to keep the old index.

Option B - Make this the homepage:
- Rename `SongScreen-Studio.html` to `index.html` (already included as index.html in this zip) and upload it to overwrite the old `index.html`, plus the 4 scene images.

## How it maps to the original Python app
Original: Whisper transcribes + timing → Claude directs storyboard → gpt-image-1 paints scenes → FFmpeg adds zoom/pan, dissolves, subtitles + original audio.
This web version: Build + time + preview the whole storyboard in browser, then export Project JSON + SRT to render.

## Improvements vs original MVP
- Paste your own script (no auto-generated script)
- Fresh hook rotator every time
- Scene duration editing (2-8s), re-time evenly
- Replace image per scene (upload your own)
- Title & end credits cards
- Subtitle size, sync offset, speed (sync to voice / slower)
- Character consistency field
- Shareable single-file web app + Project JSON / SRT export
