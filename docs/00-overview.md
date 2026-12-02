# 00 — Overview

Product vision and scope for `transcribers`.

- **What it is:** local audio/video transcription — a single static Rust
  binary with whisper.cpp linked in at build time; ffmpeg extracts audio,
  whisper.cpp transcribes, output is text/SRT/WebVTT/JSON.
- **Why it exists:** transcription should be offline, private, and a
  single binary — no Python env, no cloud API.
- **Surfaces:** `crates/transcribers-{cli,ffmpeg,models,whisper}`,
  `packages/landing`, `examples/`, `docs/`.
- **Scope boundary:** media never leaves the machine; models download
  once into `~/.cache/transcribers/models/`; GPL-3.0 licensed.
