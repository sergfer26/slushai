# S2 — Two-track audio capture

Conventions: [README.md](README.md). Background: [../02-feasibility/desktop-audio.md](../02-feasibility/desktop-audio.md).

## Purpose and gate

Prove the capture design of ADR 0005: Zoom audio through a Core Audio process tap,
microphone through a separate capture, each written to its own crash-safe CAF with a
host-time log. Measure what research could not confirm: drift between the two tracks,
the silent-zero failure [P], behaviour on device changes, and whether teacher bleed can
be removed from the microphone track offline.

**Gate (plan section 6):** no lost audio; drift correctable to < 20 ms.

## Hypotheses

- H1. A process tap on Zoom's processes captures the remote participant only, with no
  Screen Recording permission, for 60 minutes without gaps.
- H2. Tap and microphone buffers carry host-time stamps that allow alignment to a
  common zero within one buffer period.
- H3. Clock drift between the output device and the input device is approximately
  linear over a session and is corrected to < 20 ms residual by resampling one track.
- H4. Connecting or disconnecting AirPods, or a sample-rate change, is detected and
  recovered by rebuilding the tap, with the gap logged.
- H5. With laptop speakers, teacher bleed in the microphone track can be attenuated
  offline by ≥ 20 dB using the system track as reference.
- H6. A `kill -9` of the recorder loses < 5 s of audio (Phase 2 acceptance criterion,
  tested early here).

## Candidates

| ID | System audio | Microphone |
|---|---|---|
| C1 (primary) | Core Audio process tap + aggregate device, IOProc | `AVAudioEngine` input tap, voice processing **off** |
| C2 (fallback) | ScreenCaptureKit `SCStream` `.audio`, filtered to Zoom | ScreenCaptureKit `.microphone` output (macOS 15+) |

C2 is run only for a 15-minute comparison, to know the fallback works and whether it
shows the reported microphone-format problems [C].

The spike is a small signed Swift command-line tool inside an app bundle (so the
permission prompt has a stable identity). It must be signed with an Apple Development
certificate (decision D3); ad-hoc signing re-prompts after each rebuild [P].

## Datasets and inputs

- **Synthetic reference call.** A second device (phone) joins a Zoom meeting and plays a
  prepared stimulus: a 1 kHz tone burst every 60 s (sync markers), linear sweeps, and
  recorded Russian speech from a public corpus. Because the stimulus is known, drift
  and gaps can be measured exactly.
- **Loopback marker for the microphone.** A click played from an external speaker near
  the laptop at the start and end of the session, also played into the call, gives a
  common acoustic event on both tracks.
- **Real class (you provide, D8).** One 60–90 minute class recorded with C1, with your
  teacher's agreement. This recording is reused by S3, S6 and S7.
- **Bleed set.** Ten minutes of the synthetic call played through the laptop speakers at
  your normal listening volume while you speak over it at intervals.

## Procedure

1. Capture environment. Note input and output devices, their nominal sample rates and
   whether Zoom's "original sound" is on.
2. Enumerate Core Audio process objects; list every process belonging to the Zoom
   bundle and which of them is producing output. Record the finding (research could
   not name the emitting process).
3. Permission behaviour: first run, observe when the System Audio Recording prompt
   appears; deny it once and confirm the failure mode (expect `noErr` with zero buffers
   [C]); grant it; rebuild the tool and confirm the grant persists.
4. **Run A, 60 minutes, headphones (wired or built-in output), built-in microphone.**
   Synthetic reference call. Write one CAF per track in rotating 5-minute chunks plus a
   JSONL sync log with (host time, first sample index, frame count, device ID,
   sample rate) for every buffer.
5. **Run B, 30 minutes, device changes.** At scripted times: connect AirPods as output;
   switch input to the AirPods microphone; disconnect AirPods; change the output
   device's sample rate in Audio MIDI Setup; sleep and wake the display.
6. **Run C, 10 minutes, speakers.** The bleed set.
7. **Run D, crash recovery.** Start recording, `kill -9` the tool at a random time
   between 2 and 4 minutes, five times. Open the unfinalised CAF files and measure how
   much audio is readable.
8. **Run E, 15 minutes, fallback C2**, headphones.
9. **Run F, the real class** with C1, in whatever listening setup you actually use.
10. Offline analysis:
    - Gaps: compare expected sample index (from host time and nominal rate) with the
      actual index for every buffer.
    - Zero runs: find runs of all-zero buffers longer than 200 ms in the system track
      while the reference stimulus is non-silent.
    - Offset and drift: cross-correlate each tone burst between the tracks' known
      stimulus positions; fit offset(t) = a + b·t.
    - Correction: resample the microphone track by (1 + b) and shift by a; recompute
      the residual at every marker.
    - Bleed: run reference-based echo cancellation offline (an adaptive filter such as
      the WebRTC AEC3 or Speex canceller, fed the aligned system track) and a simpler
      correlation gate; measure attenuation in intervals where only the teacher speaks.
11. Monitor Zoom during every run: confirm the remote side hears you normally and that
    Zoom's own audio is not ducked or interrupted.

## Metrics

| Metric | Definition |
|---|---|
| Lost audio | Σ over gaps of (expected − received samples) / sample rate, per track (ms) |
| Dropped buffers | count of IOProc or tap callbacks with a discontinuity in sample time |
| Zero-buffer events | count and total duration of all-zero runs > 200 ms while the source is active |
| Recovery time | time from a device-change event to the first valid buffer after rebuild (ms) |
| Initial offset | a in offset(t) = a + b·t (ms) |
| Drift rate | b, reported in parts per million and in ms per hour (1 ppm = 3.6 ms/h) |
| Residual misalignment | max over markers of \|offset after correction\| (ms) |
| Crash loss | (kill time − end of last readable sample) (s), max of five trials |
| Bleed attenuation | ERLE = 10·log₁₀(P_before / P_after) over teacher-only intervals (dB) |
| Speech distortion | change in S3 word error rate on your own speech before vs after cancellation |
| Recorder CPU and footprint | per [README.md](README.md) |

## Sample-size reasoning

- 60 tone-burst markers in Run A give a tight linear fit: with marker timing error
  around 0.1 ms, the slope is known to well under 1 ppm.
- Typical consumer audio clocks differ by tens of ppm [E]; at 50 ppm the uncorrected
  drift is 180 ms per hour, so 60 minutes is long enough to see it clearly and to check
  linearity.
- Five kill trials bound only the common case; the worst case is bounded by design
  (chunk rotation and flush interval), which the trial confirms.
- One real class is a single sample of real conditions; it validates plumbing, not
  statistics.

## Pass / fail

- **Pass:** Runs A and F show zero lost audio outside deliberate device changes; every
  device change in Run B is detected, recovered, and its gap logged with correct
  duration; residual misalignment after correction < 20 ms at every marker.
- **Fail on zero-buffer events:** if unexplained zero runs occur and the watchdog
  rebuild does not recover within 2 s, evaluate C2 as primary.
- H5 and H6 are reported, not gated: if ERLE < 20 dB or cancellation harms your speech,
  the product recommends headphones and flags speaker sessions as "mixed" tracks.

## Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S2.1` lost audio and dropped buffers, Runs A and F
- `S2.2` zero-buffer events and recovery time
- `S2.3` drift rate and initial offset per device pair
- `S2.4` residual misalignment after correction
- `S2.5` crash loss
- `S2.6` bleed attenuation and effect on ASR
- `S2.7` recorder CPU and footprint
- `S2.8` findings: Zoom emitting process, permission prompt behaviour, C2 comparison

## Threats to validity

- A phone playing a stimulus through Zoom passes through Zoom's codec and noise
  suppression, which can smear the tone bursts; use bursts long enough (50 ms) and
  check marker sharpness.
- Drift depends on the device pair; results for built-in devices do not transfer to
  AirPods or USB interfaces. Run A is repeated briefly for each device pair you use.
- The zero-buffer report concerns a 26.5 beta [P]; absence in one hour does not prove
  absence. The watchdog stays regardless.
- Whether host-time stamps from the tap and from the input engine share a clock is
  assumed [unconfirmed in research]; the acoustic marker in step 4 is the check.
- Bluetooth microphone mode drops to 16 kHz [C], which changes both quality and timing.
- Whether process taps are exempt from the periodic re-authorisation prompt on
  macOS 26 is unconfirmed; note any prompt that appears during the weeks of Phase 0.
