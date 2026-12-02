# 01 — Requirements

## Functional requirements

- **FR-1** Transcribe video/audio files with a single Rust binary.
- **FR-2** whisper.cpp compiled into the binary at build time — no
  separate whisper install.
- **FR-3** ffmpeg-based audio extraction (`transcribers-ffmpeg`).
- **FR-4** whisper models (`tiny`→`large-v3`, multilingual + `.en`)
  resolved by name; auto-download on first use to
  `~/.cache/transcribers/models/`.
- **FR-5** Language auto-detection or explicit language codes.
- **FR-6** Outputs: plain text, SRT, WebVTT subtitles, JSON with
  timestamps.
- **FR-7** Prebuilt releases for macOS (arm64) + Linux (x86_64) via
  `install.sh`.
- **FR-8** URL inputs via the `yt-dlp` crate (binary on PATH preferred,
  else auto-installed to `~/.cache/transcribers/dlp`).
- **FR-9** `--audio` writes wav/mp3/m4a via a second ffmpeg pass;
  `--audio-only` skips transcription.
- **FR-10** MCP stdio JSON-RPC server (`src/mcp.rs`) shelling out to the CLI.
- **FR-11** Landing site → GitHub Pages.

## Non-functional requirements

- **NFR-1** Fully offline at inference; media never leaves the machine.
- **NFR-2** Single static binary (~1.6 MB).
- **NFR-3** `cargo test --workspace` + clippy/fmt clean.
- **NFR-4** Focused crates: cli / ffmpeg / models / whisper — keep
  boundaries clean; lib names stay `ffmpeg`/`models`/`whisper`.
- **NFR-5** Pipeline contract: `ffprobe` audio check (skipped if absent)
  → 16 kHz mono PCM16 WAV → whisper; `read_wav_f32` enforces the format.
- **NFR-6** Diagnostics → stderr; stdout carries only transcript data.
  `--version` format is parsed by install scripts — do not change it.
