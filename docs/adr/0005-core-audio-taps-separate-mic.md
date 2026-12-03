# ADR 0005 — Core Audio process tap + separate microphone capture, no voice processing

- **Status:** Accepted (implementation details validated by S2)
- **Date:** 2026-12-03

## Context

A class session needs two logically independent, time-aligned tracks: Zoom's
output (the teacher) and the microphone (the student). The microphone must also
feed an optional wake-word detector without disturbing the recording. The user
listens sometimes on headphones and sometimes on laptop speakers, and devices
can change mid-session.

## Decision

1. **System audio:** a Core Audio **process tap**
   (`AudioHardwareCreateProcessTap`, macOS 14.2+) on Zoom's process IDs, read
   through an aggregate device.
2. **Microphone:** a separate capture in the same signed app. One input tap
   writes to a ring buffer; the recorder and the wake-word detector are
   independent consumers, each switchable on its own.
3. **No voice-processing I/O** (echo cancellation unit) anywhere on the capture
   path.
4. **One PCM CAF file per track**, written in rotating chunks, plus a sidecar
   log of (host time, sample index) per track. Tracks are never mixed at
   capture. Transcode to FLAC after the session.
5. **Sync and drift** are corrected offline from the logs: align to a common
   zero, resample one track.
6. **Speaker bleed** is handled offline: the raw mic track is kept, and the
   clean system track is used as the reference to remove the teacher's voice.
7. **Resilience:** a watchdog detects runs of all-zero buffers and rebuilds the
   tap and aggregate; listeners rebuild on default-device and sample-rate
   changes. ScreenCaptureKit `.audio` is the fallback capture path.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| ScreenCaptureKit audio + `captureMicrophone` | Needs Screen Recording permission and a dummy video stream for audio-only use; developers report mic-format bugs and recurring re-authorisation prompts. Kept as fallback. |
| `SCRecordingOutput` | Writes one movie file; aimed at screen video, not two separate audio tracks. |
| Virtual device (BlackHole, Loopback) | Requires installation and manual routing; unnecessary since macOS 14.2. |
| Voice-processing I/O for echo cancellation | Ducks other apps' audio and is reported to cut off Zoom's input stream. |
| WAV files | An unfinalised WAV is invalid after a crash; CAF permits an open-ended data chunk. |
| Mixing to one stereo file at capture | Loses independence; a failure of one source corrupts both. |

## Consequences

**Positive**
- Lightest permission ("System Audio Recording Only"); no video stream.
- Speaker identity comes for free from the track, so no diarization is needed.
- A crash loses at most the last few seconds.

**Negative**
- Permission denial is silent (calls succeed, buffers are zeros), so the app
  must detect it itself.
- An open report on macOS 26.5 beta describes minutes of zero buffers after
  device changes; the watchdog is mandatory, not optional.
- Bleed removal and drift correction are extra offline steps of unproven quality.

**Revisit if** S2 fails its gate — **no lost audio over 60 minutes with device
switches, and drift correctable to < 20 ms** — in which case ScreenCaptureKit
becomes primary.

## Evidence

- [P] Core Audio taps API and permission — https://developer.apple.com/documentation/coreaudio/capturing-system-audio-with-core-audio-taps
- [P] Zero-buffer report on macOS 26.5 beta — https://developer.apple.com/forums/thread/825780
- [P] Apple engineer points audio-only apps to taps — https://developer.apple.com/forums/thread/832345
- [P] ScreenCaptureKit microphone format problems — https://developer.apple.com/forums/thread/805892
- [P] Reference implementations — https://github.com/insidegui/AudioCap · https://github.com/makeusabrew/audiotee
- [C] Silent-zero denial and Info.plist pitfalls — https://dev.to/nickdelv/2000-buffers-of-nothing-3i8
- [C] Voice processing cutting Zoom's input — https://developer.apple.com/forums/thread/751100
- [C] CAF open-ended data chunk — https://developer.apple.com/library/ios/documentation/MusicAudio/Reference/CAFSpec/CAF_spec/CAF_spec.html
- [E] Drift magnitude, the Zoom process that emits audio, and bleed-removal quality are unmeasured.

## Related

- [ADR 0002](0002-swift-shell-python-engine.md), [ADR 0009](0009-wake-word-pipeline.md), [ADR 0013](0013-raw-store-and-provenance.md)
- [`../02-feasibility/desktop-audio.md`](../02-feasibility/desktop-audio.md)
- [`../benchmarks/s2-capture.md`](../benchmarks/s2-capture.md)
