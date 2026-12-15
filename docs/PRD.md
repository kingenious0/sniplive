# SnipLive — Product Requirements Document (V1)

## 1. Executive Summary

- **Product:** SnipLive — "Catch every viral drop automatically — zero cloud lag, zero missed moments."
- **Form factor:** Chrome & Chromium Extension (Manifest V3) with native `chrome.sidePanel` UI.
- **Audience:** Livestream clippers, fan accounts, creators on **Kick (V1 full)** and **TikTok Live (V1 beta)**; **YouTube Live in V1.1**.
- **Value prop:** Automatically detects and slices 45-second viral moments (loud hype *and* deadpan pauses followed by chat spikes) in real time via a 100% local, zero-server-cost browser pipeline, while continuously recording the full stream to local disk (OPFS) for streaming `.mp4` export.
- **TikTok Beta rule:** Beta badge remains until a 30-minute zero-duplicate chat stress-test passes.

### Zero-budget distribution & monetization ($0 launch)

- **Channels:** GitHub Releases (unpacked `.zip` + 15-second install guide), Microsoft Edge Add-ons ($0), Firefox Add-ons ($0), landing page `sniplive.kingenious.xyz` (or `sniplive.app`).
- **Chrome Web Store ($5):** funded from the first Buy Me a Coffee / Paystack tip after initial X launch ("livestream clippers thank me later [link]").
- **Revenue:** side-panel sponsor banner slots ("Sponsor SnipLive") + tip jar + V1.1/Pro features.

## 2. System Architecture (100% local, zero re-encode)

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the diagram and data flow.

### Non-negotiable engineering constraints

1. **No video re-encoding.** Never run FFmpeg WASM encoding on live streams. Capture fMP4 init + media segments via `SourceBuffer.prototype.appendBuffer` and concatenate byte ranges into valid `.mp4` files in <50ms.
2. **No RAM blowup (recording & export).**
   - Stream all incoming video segments directly to disk via OPFS (<60MB RAM for a 3-hour stream).
   - Full-session VOD export streams segments directly to a user-selected file handle via `window.showSaveFilePicker()` with a live progress bar (0%–100%), never assembling a multi-gigabyte Blob in RAM.
3. **No muted tabs.** Always connect `MediaStreamAudioSourceNode` to `audioCtx.destination` in the Offscreen Document so `chrome.tabCapture` never silences the user's speakers.
4. **Strict offline bundle (zero remote code).** Every JS, WASM, and ONNX asset (including `@ricky0123/vad-web`) packaged locally inside `dist/`. Zero external CDN fetches at runtime (required for Edge/Chrome Store "No Remote Code" compliance).

## 3. Multi-Signal Highlight Scoring Engine

Evaluates every 2 seconds over a sliding window, normalizing raw values against a per-streamer Exponential Moving Average (EMA) baseline stored in IndexedDB (`platform:streamerHandle`).

### 3.1 V1 Core — 60-point deterministic scale (<2% CPU budget)

| # | Signal | Max | Detection logic |
|---|---|---|---|
| 1 | Chat Velocity Spike | 30 | Messages/sec over last 4s vs rolling EMA baseline. Scales to 30 pts at ≥3.0× baseline velocity (incl. reaction bursts: W, L, 💀, CLIP, AYOOO, WHAT). |
| 2 | Audio RMS / Pitch Spike | 20 | 16kHz PCM RMS energy in AudioWorklet vs baseline volume; catches screaming, laughter, sudden hype. |
| 3 | Silero VAD Deadpan Pause | 10 | Local `@ricky0123/vad-web`: sudden speech→silence drop (1.5s–3.5s pause after a sentence) immediately followed by chat uptick within 6s — deadpan comedy/controversy without transcription. |
| | **Total** | **60** | **Auto-clip ≥45 · Timeline "Possible Moment" pin 24–44** |

### 3.2 V1.1 Opt-In — Speech–Chat Echo (+30 → 90-point scale)

- **Why opt-in:** live transcription (`webkitSpeechRecognition` or whisper-tiny.en WASM) costs ~15–25% CPU on low-end laptops. Toggle ("Enable Quiet-Quote Echo Mode") protects V1's <2% CPU guarantee.
- **Logic:** normalize streamer speech (last 8s); split chat into Reaction Tokens (W, L, 💀, 😂, CLIP, AYOOO, BRO, WHAT) vs Content Tokens (nouns, verbs, names). Trigram fuzzy match ≥0.75 on content tokens + reaction-token presence → up to +30 pts. Auto-clip threshold scales to ≥68/90.

### 3.3 Peak detection, debouncing & dedupe

- **Gaussian peak firing:** scores smoothed with a 5-sample Gaussian kernel; fire only on a confirmed local maximum (`score[t-1] > score[t-2] && score[t-1] >= score[t]`) so clips center on the climax.
- **Clip window:** `[t_peak − 30s, t_peak + 15s]` (45s total).
- **Cooldown debounce:** suppress new auto-triggers within ±20s of a fired clip.

## 4. Performance & Success Metrics

| Metric | Target | Verification |
|---|---|---|
| Sustained CPU overhead | <2% (V1 core) / <20% (V1.1 Echo) | Chrome Task Manager, 30-min live Kick/TikTok stream, 8GB RAM laptop |
| Memory footprint | <80 MB | OPFS disk streaming over 3-hour+ streams |
| 45s clip assembly latency | <50 ms | Byte-range slice of init + media fMP4 chunks from OPFS |
| Full-session VOD export | 10–30s for 3-hr VOD (streaming to disk) | `showSaveFilePicker()` with live % progress; zero RAM spike |
| Highlight precision | ≥80% valid clips | Phase 2 benchmark vs hand-labeled dataset of 5 real Kick/TikTok VODs |

## 5. Phased Implementation Plan

### Phase 0 — 7-Point Validation Spike (mandatory before UI)

Barebones unpacked MV3 extension, zero React/Tailwind, verify all 7 primitives:

1. **Tab Audio PCM** — `chrome.tabCapture` → Offscreen Document → AudioWorklet outputs non-zero 16kHz mono Float32 PCM while `source.connect(audioCtx.destination)` keeps tab audio audible.
2. **MSE Video Capture** — monkey-patch `SourceBuffer.prototype.appendBuffer` (MAIN world) on live Kick & TikTok; verify init + sliced chunks concatenate to a playable `.mp4`.
3. **Chat DOM Observer (Kick + TikTok)** — MutationObserver + 100-item ring-buffer dedupe on Kick (`#chatroom-messages`) and TikTok (`[data-e2e="chat-message"]`) over 30 min without duplicate counting.
4. **Silero VAD Worker** — `@ricky0123/vad-web` in a worker with locally bundled ONNX/WASM; clean `onSpeechEnd` pause events at <2% CPU.
5. **Bundle CDN Audit** — `grep -rE "https?://|cdn|unpkg|jsdelivr" dist/` → zero external runtime script/WASM fetches.
6. **Streaming VOD Export Prototype** — `window.showSaveFilePicker()` streams OPFS chunks directly to a local `.mp4` with progress events and zero RAM spike.
7. **Transcription Feasibility Probe** — does `webkitSpeechRecognition` work in the Offscreen Document, or is whisper-tiny.en worker fallback needed for V1.1?

### Phase 1 — Core Engine & Side Panel MVP

- Scaffold MV3 extension: Vite + React + TypeScript + Tailwind CSS.
- `opfs-dvr.worker.ts` — continuous fMP4 disk streaming, <50ms 45s clip slicer, `showSaveFilePicker` full-session streaming export with progress bar.
- `scorer.worker.ts` — 60-pt engine, IndexedDB per-streamer EMA baselines, 5-sample Gaussian peak detector, ±20s debounce.
- `chrome.sidePanel` UI — Kick (Full) & TikTok (Beta) status, Auto-Clips feed, manual `Alt+S` quick-snip, Sponsor/Tip bar, signal kill switches. *(UI screens pending — see `UI-NOTES.md`.)*

### Phase 2 — Tuning, Evaluation & V1.1 Echo Launch

- Record 5 real Kick/TikTok VODs, hand-label viral moments, tune weights/thresholds (45/60) to ≥80% precision.
- Ship V1.1: opt-in Speech–Chat Echo (+30 pts) + YouTube Live `#chatframe` adapter.

## 6. Planned Folder Structure (no code yet)

```text
sniplive-ext/
├── public/
│   └── manifest.json            # MV3: ["tabCapture","offscreen","sidePanel","storage","scripting"]
├── src/
│   ├── background/service-worker.ts
│   ├── offscreen/               # offscreen.html/.ts, pcm-worklet.ts (16kHz mono + RMS)
│   ├── content/                 # stream-hook.ts (MAIN world), chat-observer.ts, adapters/{kick,tiktok}.ts
│   ├── workers/                 # opfs-dvr.worker.ts, scorer.worker.ts
│   ├── sidepanel/               # App.tsx, components/{AutoClipsFeed,DvrExportBar,SignalSettings}.tsx
│   └── lib/gaussian-peak.ts     # 5-sample Gaussian kernel + local maxima detector
└── package.json
```
