# 10 — Implementation Plan

Delivered phases:

1. **Crates** — `transcribers-whisper` (whisper.cpp bindings),
   `transcribers-ffmpeg`, `transcribers-models`, `transcribers-cli`.
2. **Outputs** — txt/SRT/VTT/JSON formatters.
3. **Distribution** — `install.sh`, prebuilt macOS/Linux releases,
   CI pipeline.
4. **Site** — landing → GitHub Pages.

Future candidates: batch transcription, additional output formats,
GPU acceleration paths.
