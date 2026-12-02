# 08 — Tech Stack

| Layer    | Technology                                       |
| -------- | ------------------------------------------------ |
| Core     | Rust (Cargo workspace `crates/transcribers-*`)   |
| STT      | whisper.cpp (compiled into binary at build time) |
| Audio    | ffmpeg/ffprobe + yt-dlp (URL inputs)             |
| Models   | whisper models tiny→large-v3, auto-download      |
| CLI      | `transcribers-cli` — clap                        |
| Outputs  | txt, SRT, WebVTT, JSON                           |
| Landing  | Next.js static export → GitHub Pages             |
| License  | GPL-3.0                                          |
| Releases | macOS arm64 + Linux x86_64 prebuilt binaries     |
