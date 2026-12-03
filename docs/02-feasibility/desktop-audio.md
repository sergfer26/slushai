# Feasibility: desktop framework, audio capture and screenshots

Evidence tags: **[M]** measured on this machine (2026-12-03) · **[P]** primary source ·
**[C]** community report · **[E]** estimate. No capture code has been run yet.

## Verdict

The required macOS behaviour is achievable with native APIs and no virtual audio driver.
The recommended shape is a **native Swift shell** (SwiftUI + AppKit `NSPanel`) that owns
the floating window, every capture path and every permission, with the ML models in a
separate **Python engine** reached over a Unix socket. System audio comes from a **Core
Audio process tap** on Zoom, the microphone from a separate capture in the same app, and
each track is written to its own crash-safe CAF file with a host-time log for alignment.
The main risks are in the tap API: denial yields silent zeros, and there is an unanswered
report of minutes of zero buffers after device changes on macOS 26.5 beta. Clock drift
between devices and teacher bleed into the microphone when speakers are used are both
unmeasured. Spike S2 tests all of it for 60 minutes with device switches.

Related: [asr.md](asr.md) · [wake-word.md](wake-word.md) · [ocr.md](ocr.md) ·
[ADR 0002](../adr/0002-swift-shell-python-engine.md) ·
[ADR 0005](../adr/0005-core-audio-taps-separate-mic.md) · [S2 protocol](../benchmarks/s2-capture.md)

---

## Part A — Capture

### A.1 ScreenCaptureKit (SCK) audio

- **Configuration:** `capturesAudio`, `sampleRate`, `channelCount`,
  `excludesCurrentProcessAudio` exist on `SCStreamConfiguration`
  [P] https://developer.apple.com/documentation/screencapturekit/scstreamconfiguration.
  Supported values (commonly 48 kHz, 2 channels) are not stated there [E].
- **Per-app filtering:** audio is filtered at application level; a single-window filter
  captures all audio from the owning app, so a Zoom filter yields Zoom-only audio
  [P] https://developer.apple.com/videos/play/wwdc2022/10155/.
- **Microphone (macOS 15+):** `captureMicrophone`, `microphoneCaptureDeviceID`, and a
  separate `.microphone` output type alongside `.audio`
  [P] https://developer.apple.com/videos/play/wwdc2024/10088/.
- **Microphone pitfalls:** mic and app-audio buffers have different format descriptions;
  developers report corrupted `SCRecordingOutput` files and failed PCM conversion with the
  mic enabled, with no fix from Apple
  [P] https://developer.apple.com/forums/thread/805892,
  [C] https://developer.apple.com/forums/thread/785046.
- **`SCRecordingOutput`:** writes one .mov/.mp4 with a video codec [P] WWDC24 10088. It
  targets screen video, a poor fit for two separate audio tracks [E].
- **Timestamps:** that buffer presentation timestamps are on the host-time clock is
  widely assumed and was not confirmed from a primary source [E].
- **Audio-only:** developers report a `.screen` output is still required, throttled to a
  very low frame rate [C] https://developer.apple.com/forums/thread/718279. Apple's
  engineer points audio-only apps to Core Audio taps
  [P] https://developer.apple.com/forums/thread/832345.
- **Re-authorisation:** on macOS 15, direct SCK capture triggers a "bypass the system
  private window picker" alert with "Allow for one month". The avoidances Apple DTS lists
  are `SCContentSharingPicker` or a screen-sharing-only entitlement
  [P] https://developer.apple.com/forums/thread/765103. The interval on macOS 26 is not
  confirmed
  [C] https://macos-tahoe.com/blog/mac-screen-recording-full-disk-access-permission-keeps-asking-fix-2026/.

### A.2 Core Audio process taps

- **API:** build a `CATapDescription` (process list, mute behaviour, mono/stereo mixdown,
  private, exclusive), call `AudioHardwareCreateProcessTap`, add the tap to an aggregate
  device, read with an IOProc. macOS 14.2+.
  [P] https://developer.apple.com/documentation/coreaudio/capturing-system-audio-with-core-audio-taps
- **Permission:** `NSAudioCaptureUsageDescription`; the prompt appears on first start of
  IO, not on tap creation [P] same. No public API checks or requests it (AudioCap uses
  private TCC calls) [P] https://github.com/insidegui/AudioCap. Settings lists it as
  "System Audio Recording Only" [C] https://developer.apple.com/forums/thread/839069.
- **Advantages over SCK:** no Screen Recording permission, no dummy video stream, a
  lighter prompt, and it also catches audio from background daemons
  [C] https://dev.to/nickdelv/2000-buffers-of-nothing-3i8. Whether taps are exempt from
  the monthly re-prompt is not confirmed [E].
- **Pitfalls:**
  - Permission denial is silent: calls return `noErr` and buffers are zeros. [C] same dev.to
  - Xcode's `INFOPLIST_KEY_*` build setting may not inject the key; add it to Info.plist
    directly. [C] same
  - An open, unanswered report on macOS 26.5 beta describes minutes of all-zero buffers
    mid-session, possibly tied to sample-rate or Bluetooth changes; only a full tap and
    aggregate rebuild fixes it. [P] https://developer.apple.com/forums/thread/825780
  - Level attenuation on multi-output devices is reported.
    [C] https://developer.apple.com/forums/thread/806799
- **Examples:** AudioCap (Swift, BSD-2) [P]; audiotee (CLI writing PCM to stdout,
  include/exclude PIDs, default output device only)
  [P] https://github.com/makeusabrew/audiotee; `catap` Python bindings
  [C] https://pypi.org/project/catap/.

### A.3 Virtual devices

BlackHole and Loopback are no longer needed on macOS 14.2+. They require a manual install
and audio routing, and are only a fallback for older systems.
[P] https://www.recall.ai/blog/core-audio-taps,
[P] https://www.electronjs.org/docs/latest/api/desktop-capturer

### A.4 Capture API comparison

| | ScreenCaptureKit | Core Audio tap | Virtual device |
|---|---|---|---|
| Zoom-only audio | Yes, app-level | Yes, by PID | Manual routing |
| Microphone | Built in (macOS 15+), reported quirks | Separate capture (AVAudioEngine / AVCapture) | Separate |
| Permission | Screen & System Audio Recording, monthly alert | System Audio Recording Only | None, but needs install |
| Main risk | Dummy video stream, mic format bugs | Silent zeros, device-change rebuilds | User setup |
| Screenshots | Yes | No | No |
| Role in Slushai | Screenshots; fallback audio path | **Primary system-audio path** | Not used |

### A.5 Zoom specifics (mostly unconfirmed)

- **Emitting process:** no source names which Zoom process plays meeting audio. Enumerate
  Core Audio process objects at runtime and tap every PID in the Zoom bundle, or use a
  global tap that excludes Slushai's own process. [E]
- **Own-voice leakage:** Zoom does not normally play your microphone back, so the system
  track should be remote-only [E]. Zoom's echo cancellation applies to what Zoom sends,
  not to Slushai's raw mic capture; "original sound" disables that processing
  [C] https://teamdynamix.umich.edu/TDClient/30/Portal/KB/Article/1316/Zoom-Enabling-Original-Sound-Music-and-Professional-Audio-Settings.
- **Speakers:** with laptop speakers the microphone track picks up the teacher
  acoustically [E]. **You stated that you use both headphones and speakers**, so the
  design must handle bleed (A.7).
- **Device changes:** using the AirPods microphone switches Bluetooth to a 16 kHz voice
  mode
  [C] https://www.jeffgeerling.com/blog/2018/airpods-get-stuck-low-quality-16-khz-audio-mode-when-starting-vm/.
  Prefer the built-in mic, anchor the aggregate on a stable device, start the mic before
  the aggregate [C] dev.to above. Listening for default-device and sample-rate changes
  and rebuilding is a recommendation, not a sourced fact [E].

### A.6 Synchronisation and drift

Each track is recorded independently, so alignment is reconstructed from timestamps.

- Per track, log pairs (host time h_i, cumulative sample index n_i) at every buffer.
- Offset: align both tracks to a common zero using the first logged host time of each.
- Drift: two devices without a shared clock always drift
  [C] https://lists.apple.com/archives/coreaudio-api/2017/Aug/msg00015.html. Fit the
  actual sample rate of each track by least squares over its log,

$$\hat f_s = \frac{\sum_i (h_i-\bar h)(n_i-\bar n)}{\sum_i (h_i-\bar h)^2},$$

  and resample one track offline by the ratio of the fitted rates. A relative clock error
  of ε accumulates ε·t of misalignment: 50 ppm over 90 minutes is 0.27 s, which would
  break transcript interleaving if left uncorrected. The 50 ppm figure is illustrative;
  the real magnitude is unmeasured [E].
- This recipe is an extrapolation; no tap-specific drift-compensation key was confirmed [E].

Target: tracks aligned within 20 ms after correction.

### A.7 Speaker bleed

Voice-processing I/O (system echo cancellation) is **not** used: it ducks other apps'
audio and reportedly cuts off Zoom's input (see [wake-word.md](wake-word.md)). Instead:

1. Always keep both raw tracks untouched.
2. Offline, use the clean system track as the reference signal for reference-based echo
   cancellation or correlation gating on the microphone track, after alignment.
3. Transcribe the teacher only from the system track; mic-track segments that match the
   system track are attributed to bleed, not to the student.

Feasibility and residual error are unmeasured [E] and are part of S2.

### A.8 Crash-safe recording

- **CAF:** the spec allows a data chunk size of −1 ("to end of file"), so an unfinalised
  CAF stays valid; WAV does not.
  [C] https://developer.apple.com/library/ios/documentation/MusicAudio/Reference/CAFSpec/CAF_spec/CAF_spec.html
- **Fragmented MP4:** partial data stays playable, but nothing is recoverable before the
  first fragment. [C] https://developer.apple.com/videos/play/wwdc2020/10011/
- **Design [E]:** PCM CAF per track in rotating 1–5 minute chunks, a sidecar JSON
  timestamp log, transcoding to FLAC after the session. On relaunch, an unfinished
  session directory is detected and offered for recovery.
- **Watchdog [E]:** count consecutive all-zero buffers on the system track while Zoom is
  in a call; past a threshold, tear down and rebuild tap and aggregate, and log the gap.

Target: `kill -9` mid-session loses under 5 s.

### A.9 Window screenshots

- **API:** `SCScreenshotManager.captureImage(contentFilter:configuration:)` returns a
  `CGImage`; `SCContentSharingPicker` supports window/app/display modes and exclusion
  lists. [P] https://developer.apple.com/videos/play/wwdc2023/10136/
- **Metadata:** `SCWindow` gives `windowID`, `title`, `owningApplication`, `frame`,
  `windowLayer`, `isOnScreen`
  [P] https://developer.apple.com/documentation/screencapturekit/scwindow. Bundle ID and
  PID come from the owning application object [E].
- **Retina:** setting sizes in points produces blurry output
  [C] https://developer.apple.com/forums/thread/739593; multiply the filter's
  `contentRect` by `pointPixelScale` [E].
- **Permission:** Screen Recording, with the recurring alert unless the system picker is
  used (A.1).

## Part B — Desktop framework

### B.1 Comparison

| | Swift (SwiftUI + AppKit) | Tauri v2 | Electron | PySide / PyObjC / Flutter / Wails |
|---|---|---|---|---|
| Panel over full-screen apps | Native recipe | Via `tauri-nspanel` plugin | `visibleOnFullScreen` workaround | Hand-rolled bridging [E] |
| Capture APIs | Direct | Rust crates | Loopback only; native addon needed for per-app | PyObjC possible; others need plugins [E] |
| Idle memory | Lowest [E], not measured | Roughly 110–430 MB | Roughly 130–330 MB | Not measured |
| Permissions / signing | First-class | Bundled sidecars signed inside-out | Standard | Varies |
| Fit | **Best** | Workable, two bridges | Poor | Poor |

### B.2 Evidence

- **Native panel:** a non-activating `NSPanel` with
  `[.canJoinAllSpaces, .fullScreenAuxiliary]`, floating or status-bar level, and an
  accessory activation policy is the reported working recipe
  [C] https://developer.apple.com/forums/thread/826308 (the fetch of that thread failed;
  the recipe is from the search summary). Menu-bar item and global hotkeys are standard
  APIs [E].
- **Tauri:** plain always-on-top windows have open issues over full-screen apps
  [C] https://github.com/tauri-apps/tauri/issues/9556. `tauri-nspanel` is maintained and
  installed from a git branch; its README does not document collection behaviours
  [P] https://github.com/ahkohd/tauri-nspanel. `screencapturekit-rs` advertises mic
  support behind a macOS 15 feature flag [C] https://docs.rs/crate/screencapturekit/8.0.1.
  Tap support in `cidre` is unconfirmed. Sidecars are bundled as `externalBin` and signed
  inside-out [C] https://v2.tauri.app/develop/sidecar.
- **Electron:** since v39, loopback audio uses the Core Audio tap, needs
  `NSAudioCaptureUsageDescription`, fails silently if denied, and has no SCK fallback
  [P] https://www.electronjs.org/docs/latest/api/desktop-capturer. It offers no per-app
  tap [E].
- **Memory measurements conflict:** Tauri's own issue shows Tauri 421–429 MB against
  Electron 332–337 MB on macOS for heavy pages
  [P] https://github.com/tauri-apps/tauri/issues/5889; another test shows ~109 MB against
  128 MB idle
  [C] https://betterstack.com/community/guides/scaling-nodejs/tauri-vs-electron-vs-deno-vs-electrobun/.
  No measurement for a native SwiftUI panel was found. Model memory dominates either way [E].
- **Signing and TCC:** ad-hoc signed builds have no stable designated requirement, so TCC
  re-prompts after every rebuild; Apple DTS says to sign with Apple Development or
  Developer ID [P] https://developer.apple.com/forums/thread/795739. Notarisation is
  unnecessary for personal use [E].
- **Sidecar permissions:** TCC attributes to the responsible app, and on macOS 26.1 plain
  executables do not appear in the Screen Recording list (Apple calls it a bug)
  [P] https://developer.apple.com/forums/thread/807898. **All capture stays in the signed
  .app, never in the Python engine.**

### B.3 Hybrid shell and in-process Swift ML

Swift packages that can reduce the Python dependency later:

| Package | Purpose | Evidence |
|---|---|---|
| WhisperKit | Whisper ASR | [C] https://github.com/argmaxinc/WhisperKit |
| FluidAudio | Parakeet ASR, VAD, diarization; Kokoro TTS in a separate product with a GPL eSpeak-NG dependency | [C] https://github.com/FluidInference/FluidAudio |
| mlx-swift-lm | LLMs and VLMs on MLX | [C] https://github.com/ml-explore/mlx-swift-lm |
| llama.swift | Wraps the llama.cpp XCFramework | [C] https://github.com/mattt/llama.swift |
| Apple Vision | OCR | [E] |

Russian-language quality for these packages was not checked. No primary source was found
on packaging uv or python-build-standalone inside an app bundle; PyInstaller bundles are
reported to complicate signing
[C] https://timetobuildbob.github.io/blog/four-prs-to-sign-one-app. For one user, a
uv-managed virtualenv outside the bundle, spawned and restarted by the Swift app over a
Unix socket, is simplest; launchd is only needed if the engine must outlive the app [E].

### B.4 Process split

```mermaid
flowchart LR
  subgraph APP["Slushai.app (Swift, signed) — owns TCC"]
    P["NSPanel UI · menu bar · hotkeys"]
    T["Zoom process tap"] --> W1["system.caf + sync log"]
    M["Mic capture"] --> W2["mic.caf + sync log"]
    M --> K["Wake-word detector"]
    S["Screenshot + Vision OCR"]
    V["Engine supervisor"]
  end
  V <-->|"JSON-RPC, Unix socket"| E["slushai-engine (Python, uv)"]
  W1 & W2 & S --> R[("Raw store")]
  E --> R
```

Recording survives an engine crash because capture and file writing never leave the app.

### B.5 Installed toolchain [M]

Present: Xcode toolchain (`swift`, `xcodebuild`), `uv`, Homebrew, `ffmpeg`, system
`python3`. Absent: Rust, Node, Ollama, llama.cpp. A Tauri or Electron route would add a
toolchain; the Swift route adds none.

## Recommendation

- **Shell:** native Swift, signed with an Apple Development certificate (a free Apple ID
  is sufficient) so permissions persist across rebuilds.
- **Engine:** Python managed by uv, outside the bundle, supervised by the app, Unix
  socket only.
- **System audio:** Core Audio process tap on Zoom's PIDs, zero-buffer watchdog,
  SCK `.audio` as fallback path.
- **Microphone:** separate raw capture; one tap fanned out to recorder and wake-word
  detector; no voice-processing I/O.
- **Files:** PCM CAF per track, rotating chunks, host-time logs, FLAC after the session.
- **Screenshots:** `SCContentSharingPicker` + `SCScreenshotManager`.
- **Trade-off:** more Swift to write and two processes to supervise, in exchange for no
  bridging around the fragile APIs.

## Not confirmed

- SCK timestamp clock and supported sample rates.
- Which Zoom process emits meeting audio.
- Whether taps or the system picker escape re-authorisation prompts on macOS 26.
- Drift magnitude between the Zoom output device and the microphone.
- Whether the zero-buffer tap bug reproduces on 26.5.1 release.
- Native SwiftUI panel memory footprint.
- The NSPanel recipe against a primary source (thread fetch failed).
- Panel fidelity of Flutter, Wails and PySide.
- Effectiveness of offline bleed removal.
- Packaging a uv environment for a signed app.

## Open questions for Phase 0

| Question | Spike |
|---|---|
| Which PIDs must be tapped to capture Zoom meeting audio, and is the student's own voice absent from that track | S2 |
| Does a 60-minute two-track recording complete with zero dropped or zeroed buffers | S2 |
| Behaviour on AirPods connect/disconnect and sample-rate change; does the watchdog recover | S2 |
| Measured clock drift (ppm) between tracks; residual misalignment after correction (target < 20 ms) | S2 |
| Audio lost on `kill -9` mid-session (target < 5 s) | S2 |
| Does offline reference-based cancellation remove teacher bleed when speakers are used | S2 |
| Which permission prompts appear, and do they persist across rebuilds with a development certificate | S2 |
| Does the shared mic tap feed recorder and wake-word detector without drop-outs | S2 / S6 |
| Does an `NSPanel` stay above full-screen Zoom on both displays and across Spaces | S2 (panel stub) |
| Vision OCR and screenshot latency from the Swift side | S4 |
| Capture footprint and system memory pressure during a real call | S7 |
