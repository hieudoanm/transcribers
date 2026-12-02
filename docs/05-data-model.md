# 05 — Data Model

- **Model** — whisper model resolved by name (`tiny`…`large-v3`,
  multilingual/`.en`); stored under `~/.cache/transcribers/models/`.
- **Segment** — timed transcript unit (start, end, text) → drives SRT,
  VTT and JSON outputs.
- **Outputs** — plain text, SRT, WebVTT, JSON-with-timestamps.
- **Config** — CLI flags for model, language, output format/path;
  `TRANSCRIBERS_MODEL_DIR` overrides the model cache location
  (`$XDG_CACHE_HOME/transcribers/models` → `~/.cache/transcribers/models`).
- **Audio intermediate** — 16 kHz mono PCM16 WAV in a per-PID temp dir.
