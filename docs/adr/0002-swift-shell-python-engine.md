# ADR 0002 — Native Swift shell + Python ML engine

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

The app needs (a) a compact panel that floats above other apps, including
full-screen Zoom, on any display; (b) direct access to Core Audio process taps,
microphone capture, ScreenCaptureKit and Apple Vision; (c) stable macOS privacy
permissions (TCC); and (d) a host for ML models whose ecosystems are Python,
ONNX, MLX and C++. It targets one user on macOS 26 only. The developer has a
Python/ML background and limited Swift experience.

## Decision

Two processes:

- **`Slushai.app` (Swift: SwiftUI + AppKit), signed with an Apple Development
  certificate.** Owns the floating `NSPanel`, menu-bar item, global hotkeys,
  knowledge browser UI, **all capture** (system audio, microphone, screenshots),
  Apple Vision OCR, the wake-word detector, and supervision of the engine.
  Everything that touches a TCC permission, or must survive an ML crash, lives
  here.
- **`slushai-engine` (Python, managed with `uv`).** Owns everything after
  capture: ASR, LLM orchestration, TTS, stress, lexicon, vault writing, index.
  Spawned and restarted by the app; talks **JSON-RPC over a Unix socket**.

Recording never depends on the engine being alive.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Tauri v2 (Rust + WebView) | Needs a panel plugin for over-full-screen behaviour and Rust crates for capture: two bridges around the most fragile APIs, with no benefit on a single Mac. |
| Electron | Loopback audio only (no per-app tap); over-full-screen is a workaround; largest footprint. |
| Pure Swift, all models in-process (WhisperKit, FluidAudio, MLX Swift) | Russian-specialised models (GigaAM, Silero, pymorphy3, RUAccent) have no Swift ports; would force worse models. Individual models may still move in-process later. |
| Pure Python (PyObjC / PySide) | Hand-rolled bridging for panels and capture; a plain Python executable has TCC attribution problems for capture. |
| Capture inside the Python sidecar | On macOS 26.1 plain executables do not appear in the Screen Recording list; permissions attach to the responsible app. |

## Consequences

**Positive**
- Native panel behaviour and direct API access, no bridging.
- Permissions persist across rebuilds (with a development certificate).
- An engine crash or model out-of-memory cannot lose a recording.
- Python side stays in the developer's strongest ecosystem.

**Negative**
- Two languages and an IPC contract to maintain.
- The developer must read and maintain some Swift.
- Engine packaging (a `uv` environment outside the bundle) is a personal-use
  arrangement, not a distributable one.

**Revisit if**
- A model proves better or simpler in-process (e.g. Parakeet via FluidAudio wins
  [S3](../benchmarks/s3-asr.md)); then that adapter moves into the app behind the
  same port.
- The app is to be distributed (bundling and signing the Python runtime).

## Evidence

- [P] Ad-hoc signing has no stable designated requirement, so TCC re-prompts each build — https://developer.apple.com/forums/thread/795739
- [P] Sidecar executables missing from the Screen Recording list on macOS 26.1 — https://developer.apple.com/forums/thread/807898
- [C] Non-activating `NSPanel` with `.canJoinAllSpaces` + `.fullScreenAuxiliary` over full-screen apps — https://developer.apple.com/forums/thread/826308
- [C] Tauri always-on-top issues over full-screen apps — https://github.com/tauri-apps/tauri/issues/9556
- [P] Electron loopback uses the Core Audio tap, no per-app filter — https://www.electronjs.org/docs/latest/api/desktop-capturer
- [E] Idle memory of a native SwiftUI panel was not measured; model memory dominates either way.

## Related

- [ADR 0001](0001-local-first-opt-in-external.md), [ADR 0005](0005-core-audio-taps-separate-mic.md), [ADR 0007](0007-apple-vision-ocr.md), [ADR 0009](0009-wake-word-pipeline.md)
- [`../02-feasibility/desktop-audio.md`](../02-feasibility/desktop-audio.md), [`../03-architecture/overview.md`](../03-architecture/overview.md)
