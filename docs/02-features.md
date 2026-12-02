# 02 — Features

| Feature       | Description                                  |
| ------------- | -------------------------------------------- |
| Transcription | Video/audio → text via whisper.cpp           |
| Audio extract | ffmpeg pipeline (`transcribers-ffmpeg`)      |
| Models        | tiny→large-v3, multilingual + `.en`, by name |
| Auto-download | First-use model fetch to `~/.cache/…`        |
| Language      | Auto-detect or explicit codes                |
| Outputs       | txt, SRT, WebVTT, JSON w/ timestamps         |
| Single binary | whisper.cpp statically linked (~1.6 MB)      |
| Releases      | macOS arm64 + Linux x86_64 prebuilt          |
| URL input     | yt-dlp download (crate or binary)            |
| Audio extract | `--audio` wav/mp3/m4a, `--audio-only`        |
| MCP           | stdio JSON-RPC server                        |
| Landing       | Next.js site → GitHub Pages                  |
