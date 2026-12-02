# 11 — Deployment

- **Binary:** CI builds + publishes the `latest` GitHub release with
  prebuilt macOS (arm64) + Linux (x86_64) binaries; `install.sh`
  installs them (falls back to source build).
- **Models:** downloaded on first use — not shipped in releases.
- **Landing:** `packages/landing` static export → GitHub Pages.
