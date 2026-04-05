# My Life

A personal documentary generator. Drop in a folder of photos, videos, audio recordings, documents, and other files from your life — and it assembles them into a coherent 5–90 minute video documentary.

## The Idea

Everyone has boxes of photos, old videos, voice memos, scanned documents, and digital files scattered across drives and cloud storage. Turning that into something watchable is a massive manual effort — sorting, curating, sequencing, editing, adding narration, choosing music.

This project automates that pipeline:

1. **Ingest** — Point it at a folder (or multiple folders). It scans and catalogs everything it finds: photos, videos, audio clips, PDFs, text files, spreadsheets, etc.
2. **Analyze** — Extract metadata (dates, GPS, faces, text/OCR, audio transcription). Sort everything chronologically. Identify people, places, and events. Cross-reference with a Google Sheet timeline if provided.
3. **Curate** — Present the organized material in a web UI. You review what's there, mark items to include or discard, add context or captions, and adjust the sequence. The system suggests groupings by era/theme/event.
4. **Assemble** — Generate a documentary video:
   - Ken Burns–style pan/zoom on photos
   - Video clips trimmed to highlights
   - Audio recordings as narration or background
   - Auto-generated chapter titles and date overlays
   - Background music with proper timing and crossfades
   - Transitions between eras/chapters
5. **Iterate** — Throw in more files anytime. The system merges new material into the existing timeline and regenerates the video. No need to start over.

## Target Output

- A single MP4 video, 5–90 minutes depending on source material and settings
- Chapter markers for navigation
- Optional subtitle track from transcribed audio
- A companion web page with the full timeline and all source materials organized

## Prior Art

This builds on techniques from several of Ted's existing projects:
- **Growing Up** — face detection, chronological photo sorting, morphing, video encoding with FFmpeg
- **Home Movies** — video transcription (Whisper), face recognition (DeepFace), scene detection, web UI
- **Digital Twins** — life history recording, Google Sheets timeline, OBS/Rodecaster capture, Premiere assembly
- **Boswell** — voice-based life story interviewing

The goal is to unify these capabilities into a single pipeline that takes raw life material in and produces a finished documentary out.

## Tech Stack

- **Python 3** — core pipeline
- **FFmpeg** — video/audio encoding
- **Whisper** — audio/video transcription
- **insightface / DeepFace** — face detection and recognition
- **Flask** — local web UI for curation and review
- **Google Sheets API** — optional timeline import

## Status

Early development. Project structure and pipeline design in progress.
