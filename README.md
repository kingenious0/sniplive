# SnipLive

**Catch every viral drop automatically — zero cloud lag, zero missed moments.**

SnipLive is a Chrome / Chromium extension (Manifest V3, `chrome.sidePanel` UI) that
automatically detects and slices 45-second viral moments from livestreams, then
exports them as `.mp4` clips — 100% locally, with zero servers and zero re-encoding.

- **V1 (Full Support):** Kick
- **V1 (Beta):** TikTok Live — badge stays until a 30-min zero-dupe chat stress-test passes
- **V1.1:** YouTube Live + opt-in Speech–Chat Echo mode

> **Status: Docs / planning only.** No code yet. UI screens are pending and will
> drive Phase 1 implementation. See [`docs/ROADMAP.md`](docs/ROADMAP.md).

## How it works (one paragraph)

A MAIN-world hook clones the stream's fMP4 segments (via
`SourceBuffer.prototype.appendBuffer`) straight to disk (OPFS), while an
offscreen document captures tab audio (never muted) for RMS/pitch scoring and
local Silero VAD. A content script watches platform chat with ring-buffer
dedupe. A scorer worker combines chat velocity, audio spikes, and deadpan
pauses into a 60-point score every 2 seconds; on a confirmed peak ≥ 45/60 it
slices `[peak − 30s, peak + 15s]` from disk in <50ms — no FFmpeg, no re-encode,
no RAM blowup.

## Non-negotiables

1. **No re-encoding** — concatenate fMP4 init + media segments; never FFmpeg on live streams.
2. **Stream to disk** — OPFS recording (<60MB RAM for 3h); VOD export streams via `showSaveFilePicker()` with progress, never a giant in-RAM Blob.
3. **No muted tabs** — offscreen audio always connects to `audioCtx.destination`.
4. **Strictly offline bundle** — every JS/WASM/ONNX asset (incl. `@ricky0123/vad-web`) packaged locally in `dist/`; zero CDN fetches at runtime.

## Docs

| Doc | What |
|---|---|
| [`docs/PRD.md`](docs/PRD.md) | Full product requirements (V1) |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | System architecture & data flow |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Phase 0 → 1 → 2 plan & validation checklist |
| [`docs/UI-NOTES.md`](docs/UI-NOTES.md) | Intake log for UI screens (pending) |

## Distribution & monetization ($0 launch)

GitHub Releases (unpacked `.zip` + install guide) → Microsoft Edge Add-ons +
Firefox Add-ons (free) → Chrome Web Store ($5, funded by first tip) →
landing page at `sniplive.kingenious.xyz` / `sniplive.app`. Revenue: side-panel
sponsor slots + Buy Me a Coffee / Paystack tip jar + V1.1/Pro features.
