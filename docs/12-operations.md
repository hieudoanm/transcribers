# 12 — Operations

See `docs/usage.md` and `docs/development.md` for details.

- **Offline invariant:** inference must never add network calls — only
  first-use model downloads are allowed.
- **Model cache:** `~/.cache/transcribers/models/` — resolved by name;
  don't hardcode paths.
- **whisper.cpp:** compiled into the binary — build-time dep; keep the
  FFI boundary in `transcribers-whisper`.
- **ffmpeg:** required at runtime for extraction — document the dep.
- **License:** GPL-3.0 — derivative whisper.cpp linkage is consistent.
- **Rollback:** release binaries immutable; Pages redeploys from
  `master`.
