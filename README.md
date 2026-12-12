# SongScreen Studio — FIXED: Different Pic Per Line

## What was fixed
OLD BUG: Same 4 demo pics reused for every lyric.
NEW: Every lyric line gets its OWN different pic.

## How it works - Upload Song OR Give Lyrics
1. Upload song + paste lyrics.
2. Click "Sync Lyrics + Generate Different Pics" OR "Generate Different Pic For Each Line".
3. App reads words in EACH line:
   rain -> rainy pic, neon/city -> neon city, train -> train, sunrise -> sunrise town, sea -> sea, love -> hearts, moon -> night sky, etc.
4. It paints a NEW canvas image per line with seed = line text. Different lines = different pics.
5. Per-scene "Regenerate Pic" gives a new variation of same line.
6. Optional: Add OpenAI key in app to generate real gpt-image-1 pics per line. Without key, built-in painter still gives different pic per line.

## Files
- SongScreen-Studio.html (main)
- index.html (same, for homepage)
- README.md (this file)

No separate scene images needed anymore — pics are generated from lyrics. You can still Replace Image per scene with your own upload.

## GitHub upload
Repo -> Add file -> Upload files -> drop this HTML -> Commit. If you want it as homepage, upload index.html to overwrite old index.html.
