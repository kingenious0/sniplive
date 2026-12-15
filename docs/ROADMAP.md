# SnipLive — Roadmap

> **Current status: planning only. No code yet.** UI screens pending (see `UI-NOTES.md`).

## Phase 0 — 7-Point Validation Spike (mandatory before UI)

Barebones unpacked MV3 extension, zero React/Tailwind. All 7 must pass before Phase 1 UI work.

- [ ] **0.1 Tab Audio PCM** — `chrome.tabCapture` → Offscreen → AudioWorklet outputs non-zero 16kHz mono Float32 PCM; audio stays audible via `source.connect(audioCtx.destination)`.
- [ ] **0.2 MSE Video Capture** — MAIN-world `SourceBuffer.prototype.appendBuffer` patch on Kick + TikTok; init + sliced chunks concatenate to a playable `.mp4`.
- [ ] **0.3 Chat DOM Observer (Kick + TikTok)** — MutationObserver + 100-item ring-buffer dedupe (`#chatroom-messages` / `[data-e2e="chat-message"]`), 30 min, zero duplicate counting. *(TikTok Beta → Full gate.)*
- [ ] **0.4 Silero VAD Worker** — `@ricky0123/vad-web` with local ONNX/WASM; clean `onSpeechEnd` events at <2% CPU.
- [ ] **0.5 Bundle CDN Audit** — `grep -rE "https?://|cdn|unpkg|jsdelivr" dist/` returns zero external runtime fetches.
- [ ] **0.6 Streaming VOD Export Prototype** — `showSaveFilePicker()` streams OPFS chunks to local `.mp4` with progress, zero RAM spike.
- [ ] **0.7 Transcription Feasibility Probe** — `webkitSpeechRecognition` in Offscreen Document? Else whisper-tiny.en worker fallback (V1.1).

## Phase 1 — Core Engine & Side Panel MVP

Stack: Vite + React + TypeScript + Tailwind CSS, MV3.

- [ ] Scaffold extension (`manifest.json`: `tabCapture`, `offscreen`, `sidePanel`, `storage`, `scripting`)
- [ ] `opfs-dvr.worker.ts` — fMP4 disk streaming, <50ms 45s slicer, streaming export + progress
- [ ] `scorer.worker.ts` — 60-pt engine, IndexedDB EMA baselines, Gaussian peak detector, ±20s debounce
- [ ] Side Panel UI *(awaiting screens — `UI-NOTES.md`)*: score pulse, Kick (Full) / TikTok (Beta) status, Auto-Clips feed, `Alt+S` quick-snip, Sponsor/Tip bar, signal kill switches

## Phase 2 — Tuning, Evaluation & V1.1 Echo Launch

- [ ] 5 real Kick/TikTok VODs hand-labeled; tune weights/thresholds (45/60) to ≥80% precision
- [ ] V1.1: Opt-In Speech–Chat Echo (+30 pts → 90-pt scale, ≥68 auto-clip)
- [ ] V1.1: YouTube Live `#chatframe` adapter

## Success metrics

| Metric | Target |
|---|---|
| CPU overhead | <2% V1 core · <20% V1.1 Echo (30-min live, 8GB laptop) |
| Memory | <80 MB over 3h+ streams |
| 45s clip assembly | <50 ms |
| 3-hr VOD export | 10–30s streaming, progress %, zero RAM spike |
| Precision | ≥80% valid clips (5-VOD labeled benchmark) |

## Distribution ($0 launch)

GitHub Releases (unpacked `.zip` + 15s install guide) → Edge Add-ons → Firefox Add-ons → landing page (`sniplive.kingenious.xyz` / `sniplive.app`) → Chrome Web Store ($5 from first tip). Revenue: sponsor slots + Buy Me a Coffee / Paystack + Pro.
