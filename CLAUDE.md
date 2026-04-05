# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

My Life — a personal documentary generator. Takes a folder of mixed media (photos, videos, audio, documents) from someone's life and assembles them into a 5–90 minute video documentary. Includes a web UI for reviewing, curating, and sequencing material before rendering.

## Architecture (Planned)

Pipeline stages, each a standalone module:

1. **Ingest** (`ingest/`) — Scan folders, catalog files by type, extract raw metadata (EXIF, file dates, duration, dimensions)
2. **Analyze** (`analyze/`) — Deep metadata extraction: face detection/recognition, audio transcription (Whisper), OCR on documents/photos, GPS geocoding, date normalization. Optional Google Sheets timeline import.
3. **Curate** (`curate/`) — Flask web UI. Browse organized timeline, mark include/discard, add captions, adjust sequence, group by era/theme.
4. **Assemble** (`assemble/`) — Video generation with FFmpeg. Ken Burns on photos, trimmed video clips, narration audio, chapter titles, date overlays, background music, transitions.
5. **Output** (`output/`) — Final MP4 with chapter markers, optional subtitles, companion web page.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run the web UI
python3 app.py
# Opens at http://localhost:5050

# CLI: ingest a folder
python3 -m ingest /path/to/media/folder

# CLI: render the documentary
python3 -m assemble --duration 30  # target 30 minutes
```

## Key Dependencies

- FFmpeg (must be installed system-wide: `brew install ffmpeg`)
- Python packages: flask, whisper (openai-whisper), insightface, deepface, Pillow, google-api-python-client

## Prior Work

Techniques borrowed from Ted's other projects — see README for details. Key patterns:
- Apple timestamp conversion and EXIF date parsing from Growing Up
- Whisper transcription and DeepFace recognition from Home Movies
- Google Sheets integration from Digital Twins
- Ken Burns pan/zoom and morph rendering from Growing Up

## Data

- User media stays in place (referenced by path, not copied) unless explicitly exported
- Project state stored in a local SQLite database
- Face embeddings cached to avoid reprocessing
