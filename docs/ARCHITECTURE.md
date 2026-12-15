# SnipLive — Architecture

100% local. Zero servers, zero re-encode, zero remote code.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ ACTIVE STREAM TAB (Kick / TikTok Live)                                  │
│  ├─ MAIN World Hook: SourceBuffer.prototype.appendBuffer()              │
│  │   └─ Clones fMP4 init + media segments ──► OPFS Disk Worker          │
│  └─ Content Script: MutationObserver (Platform Chat Adapters)           │
│      └─ 100-item ring-buffer dedupe ────────► Scorer Worker             │
└───────────────────────────────────────┬─────────────────────────────────┘
                                        │ chrome.tabCapture.getMediaStreamId()
                                        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ MV3 OFFSCREEN DOCUMENT (Hidden Audio & VAD Host)                        │
│  ├─ MediaStream ──► audioCtx.destination (keeps tab audio audible!)     │
│  ├─ AudioWorklet ──► 16kHz Mono Float32 PCM                             │
│  │   ├─ RMS Energy / Pitch Spike Detector ──► Scorer Worker             │
│  │   └─ Silero VAD (@ricky0123/vad-web, local ONNX/WASM) ─► Pause Signal│
│  └─ [V1.1 Opt-In] Live Transcript Engine (Speech–Chat Echo Module)      │
└───────────────────────────────────────┬─────────────────────────────────┘
                                        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ SCORER WORKER (2s Sliding Window + Gaussian Peak Engine)                │
│  ├─ Computes 60-pt V1 Core Score relative to per-streamer EMA baseline  │
│  ├─ Gaussian smoothing + Local Maxima Peak Finder (±20s debounce)       │
│  └─ Score >= 45/60 ──► Triggers OPFS Worker to slice [t_peak-30s, +15s] │
│     Score 24–44/60 ──► Drops "Possible Moment" marker on timeline       │
└───────────────────────────────────────┬─────────────────────────────────┘
                                        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ CHROME SIDE PANEL UI (React + TypeScript + Tailwind CSS)                │
│  ├─ Live Viral Score Pulse + Platform Status (Kick / TikTok Beta)       │
│  ├─ Auto-Clips Feed (Signal badges, inline preview, <50ms .mp4 export)  │
│  └─ Full Session DVR Export (showSaveFilePicker streaming + progress %) │
└───────────────────────────────────────┬─────────────────────────────────┘
                                        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ OPFS-on-DISK + FILE SYSTEM ACCESS (showSaveFilePicker streaming)        │
└─────────────────────────────────────────────────────────────────────────┘
```

## Components & responsibilities

| Component | Runs in | Responsibility |
|---|---|---|
| `stream-hook.ts` | MAIN world (page) | Patch `SourceBuffer.prototype.appendBuffer`; clone init + media segments → OPFS worker |
| `chat-observer.ts` + `adapters/{kick,tiktok}.ts` | Content script | MutationObserver on platform chat; 100-item ring-buffer dedupe → scorer |
| Offscreen document (`offscreen.ts`) | Offscreen doc | `tabCapture` MediaStream → `audioCtx.destination` (audible!) + AudioWorklet PCM |
| `pcm-worklet.ts` | AudioWorklet | 16kHz mono downsample + RMS energy |
| Silero VAD (`@ricky0123/vad-web`) | Worker (local ONNX/WASM) | Speech→silence pause signal for deadpan detection |
| `scorer.worker.ts` | Worker | 2s sliding window, EMA baselines (IndexedDB), Gaussian peak finder, ±20s debounce |
| `opfs-dvr.worker.ts` | Worker | Continuous fMP4 disk streaming, <50ms clip slicer, streaming VOD export |
| `service-worker.ts` | Background SW | `tabCapture` streamId → Offscreen & SidePanel lifecycle |
| Side Panel UI | `chrome.sidePanel` | Score pulse, platform status, clips feed, DVR export, sponsor/tip bar, signal kill switches |

## Key invariants

- **No re-encode:** clips = byte-range concatenation of fMP4 init + media segments (<50ms).
- **Disk-first:** OPFS streaming keeps RAM <60MB over 3h; VOD export streams to file handle with progress %.
- **Audible tabs:** offscreen source always connects to `audioCtx.destination`.
- **Offline bundle:** all JS/WASM/ONNX local in `dist/`; audited via grep for `https?://|cdn|unpkg|jsdelivr`.

## Open technical questions (Phase 0 resolves)

1. Does `webkitSpeechRecognition` run in an Offscreen Document, or is whisper-tiny.en WASM fallback required? (V1.1 gate)
2. TikTok MSE segment shapes vs Kick — init-segment handling parity?
3. Chat dedupe stability over 30 min on TikTok (Beta → Full gate).
