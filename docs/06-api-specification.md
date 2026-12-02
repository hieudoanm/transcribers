# 06 — API Specification

See `docs/usage.md` for the full CLI reference.

## CLI (`transcribers`)

- `transcribers <media|url>` — transcribe to stdout or `-o` file.
- `--audio` / `--audio-only` — audio conversion without transcription.
- Model by name; format flags txt/SRT/VTT/JSON; language auto/explicit.
- MCP mode: stdio JSON-RPC server (see `docs/usage.md`).
- `--version` prints `transcribers <ver> (build <ts>)` — install scripts
  parse it.

## Site routes

`packages/landing` static export → GitHub Pages (`/transcribers`).
