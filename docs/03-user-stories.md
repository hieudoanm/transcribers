# 03 — User Stories

- **As a content creator**, I want `transcribers video.mp4` to produce a
  transcript offline. _Acceptance:_ text output, no network at inference.
- **As a subtitle editor**, I want SRT/VTT output. _Acceptance:_
  `-o subs.srt` writes a valid subtitle file.
- **As a developer**, I want JSON with timestamps. _Acceptance:_ JSON
  output carries segment timings.
- **As a user**, I want models to just work. _Acceptance:_ first run
  auto-downloads the resolved model.
- **As a privacy-conscious user**, I want media to stay local.
  _Acceptance:_ no uploads; only model downloads on first use.
