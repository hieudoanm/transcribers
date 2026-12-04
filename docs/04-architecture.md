# 04 — Architecture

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

---

## Crates

| Crate                  | Role                                     |
| ---------------------- | ---------------------------------------- |
| `transcribers-cli`     | `transcribers` binary (clap)             |
| `transcribers-ffmpeg`  | Audio extraction via ffmpeg              |
| `transcribers-models`  | Model resolution + auto-download         |
| `transcribers-whisper` | whisper.cpp bindings (statically linked) |

## Data flow

```
media ──► ffmpeg extract ──► whisper.cpp infer ──► segments
                              │ model via models crate
                              ▼
                    txt / SRT / VTT / JSON output
```

## Key decisions

- **Single static binary:** whisper.cpp linked at build time — no
  runtime whisper install, ~1.6 MB output.
- **Offline inference:** only first-use model downloads touch the
  network.
- **Focused crates:** ffmpeg/models/whisper are separate so the CLI
  stays thin and each concern is testable.
- **GPL-3.0:** consistent with whisper.cpp licensing.
