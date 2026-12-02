# transcribers — Product Specification

Product strategy · Functional requirements · Architecture · Data model ·
Delivery roadmap

> This document is the product-strategy source. The normative implementation set
> is [`00`–`12`](#normative-documents). Where this document and the numbered
> documents disagree on implementation detail, the numbered documents govern.
> Existing flat docs (`usage.md`, `development.md`) remain detailed references.

## Normative documents

| #   | Document                                                 | Governs                                                     |
| --- | -------------------------------------------------------- | ----------------------------------------------------------- |
| 00  | [`00-overview.md`](00-overview.md)                       | Product vision and scope                                    |
| 01  | [`01-requirements.md`](01-requirements.md)               | Functional/non-functional requirements                      |
| 02  | [`02-features.md`](02-features.md)                       | User-visible behaviour                                      |
| 03  | [`03-user-stories.md`](03-user-stories.md)               | User goals and acceptance scenarios                         |
| 04  | [`04-architecture.md`](04-architecture.md)               | Crate boundaries, whisper.cpp integration, model resolution |
| 05  | [`05-data-model.md`](05-data-model.md)                   | Models, transcripts, subtitle formats                       |
| 06  | [`06-api-specification.md`](06-api-specification.md)     | CLI commands, outputs, site routes                          |
| 07  | [`07-ui-ux-design.md`](07-ui-ux-design.md)               | CLI UX, landing site                                        |
| 08  | [`08-tech-stack.md`](08-tech-stack.md)                   | Allowed technologies and dependency policy                  |
| 09  | [`09-testing-strategy.md`](09-testing-strategy.md)       | Test layers, fixtures, acceptance criteria                  |
| 10  | [`10-implementation-plan.md`](10-implementation-plan.md) | Phased delivery plan                                        |
| 11  | [`11-deployment.md`](11-deployment.md)                   | CI, releases, GitHub Pages                                  |
| 12  | [`12-operations.md`](12-operations.md)                   | Operations: monitoring, security, rollback                  |

---

## 1. Product vision

Video and audio to text, locally: a single static Rust binary (~1.6 MB)
with whisper.cpp linked in — extract transcripts from media files
offline, outputting text, SRT, WebVTT, or JSON with timestamps.

## 2. Target users

| Persona         | Primary need              | Desired outcome                  |
| --------------- | ------------------------- | -------------------------------- |
| Content creator | Transcribe videos offline | `transcribers in.mp4 -o out.srt` |
| Developer       | Scriptable transcription  | Single static binary, JSON out   |

## 3. Scope and priorities

- **P0** — `transcribers` CLI (ffmpeg audio extraction + whisper.cpp
  transcription), model resolution/download, text/SRT/VTT/JSON outputs,
  landing site, prebuilt releases.
- **P1** — Additional formats, batch modes.

## 4. Functional requirements

See [`01-requirements.md`](01-requirements.md).

## 5. User journeys

### Journey A — Transcribe a video

1. `transcribers video.mp4` → model auto-resolves/downloads →
   transcript printed or written (`-o`).

### Journey B — Subtitles

1. `transcribers audio.mp3 -o subs.srt` → SRT/VTT subtitle file.

## 6. Application surface

| Surface                       | Purpose                     |
| ----------------------------- | --------------------------- |
| `crates/transcribers-cli`     | `transcribers` binary       |
| `crates/transcribers-ffmpeg`  | Audio extraction via ffmpeg |
| `crates/transcribers-models`  | Model resolution + download |
| `crates/transcribers-whisper` | whisper.cpp bindings        |
| `packages/landing`            | Next.js site → GitHub Pages |
| `examples/`                   | Usage examples              |
| `docs/`                       | Flat docs + this spec set   |

## 7. Technical architecture

See [`04-architecture.md`](04-architecture.md) and [`architecture.md`](architecture.md).

## 8. Current implementation status

Full crate suite + landing implemented; whisper.cpp compiled into the
binary at build time; models auto-download to
`~/.cache/transcribers/models/`; prebuilt macOS/Linux releases.

## 9. Non-functional requirements

See [`01-requirements.md`](01-requirements.md).

## 10. Design and UX

See [`07-ui-ux-design.md`](07-ui-ux-design.md).

## 11. Testing strategy

See [`09-testing-strategy.md`](09-testing-strategy.md).

## 12. Deployment

See [`11-deployment.md`](11-deployment.md) and [`12-operations.md`](12-operations.md).

## 13. Contributing

See [`CONTRIBUTING.md`](../CONTRIBUTING.md) and [`AGENTS.md`](../AGENTS.md).

## 14. License

See [LICENSE](../LICENSE) (GPL-3.0).
