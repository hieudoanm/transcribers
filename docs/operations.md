# Operations — transcribers

## Build & test

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all -- --check
```

## Install

```bash
./scripts/install.sh   # prebuilt release → PATH (source-build fallback)
```

Requires `ffmpeg` on PATH for audio extraction; whisper.cpp is compiled
in. First run downloads the resolved model to
`~/.cache/transcribers/models/`.

## Releases & deploys

CI builds, tests, publishes the `latest` GitHub release (macOS arm64 +
Linux x86_64), and deploys `packages/landing` to GitHub Pages.

## Debugging

- No audio: verify `ffmpeg` on PATH and the input container.
- Wrong language: pass an explicit language code or check auto-detect.
- Model issues: inspect `~/.cache/transcribers/models/`; delete to
  re-download.
