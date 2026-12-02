# 09 — Testing Strategy

- **Rust tests** — `cargo test --workspace`; unit tests per crate
  (model resolution, ffmpeg args, output formatting).
- **Fixtures** — `examples/` media for manual/integration checks.
- **Gates** — clippy `-D warnings`, fmt clean (`rustfmt.toml`).
- **Acceptance:** `cargo test` green; `transcribers` produces correct
  SRT/VTT/JSON on a fixture clip; model auto-download works on first
  use.
