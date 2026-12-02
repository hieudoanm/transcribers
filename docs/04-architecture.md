# 04 — Architecture

See [`architecture.md`](architecture.md) for details.

- **`crates/transcribers-cli`** — `transcribers` binary (clap): arg
  parsing, orchestration, output formatting.
- **`crates/transcribers-ffmpeg`** — audio extraction via ffmpeg.
- **`crates/transcribers-models`** — model registry: name → file,
  auto-download to `~/.cache/transcribers/models/`.
- **`crates/transcribers-whisper`** — whisper.cpp FFI/bindings, compiled
  into the binary at build time.
- **`packages/landing`** — Next.js static site → GitHub Pages.
- **`examples/`** — usage examples.

## Data flow

```
media file ──► transcribers-ffmpeg (extract audio)
                  │
                  ▼
        transcribers-whisper (whisper.cpp inference)
                  │ model resolved by transcribers-models
                  ▼
        segments → txt / SRT / VTT / JSON output
```
