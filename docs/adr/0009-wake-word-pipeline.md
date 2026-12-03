# ADR 0009 — Wake word: custom keyword model + ASR verification

- **Status:** Accepted — provisional, confirmed by S6
- **Date:** 2026-12-03

## Context

The assistant should activate on a spoken phrase, fully locally, independent of
the LLM, at negligible CPU cost, while a class recorder may be using the same
microphone. The user chose a **two-word Russian phrase** (exact phrase
configurable, e.g. «Эй, Слушай»). The word «слушай» is common in ordinary
Russian, so class conversation is a false-accept hazard. The speaker is a native
Spanish speaker with accented Russian.

Two distinct functions: **VAD** detects that speech is present; **keyword
spotting (KWS)** detects that the phrase was said. A VAD cannot recognise a
phrase.

## Decision

Pipeline, hosted in the Swift app (the engine only verifies):

1. Raw microphone tap ([ADR 0005](0005-core-audio-taps-separate-mic.md)) →
   16 kHz mono → ≈ 3 s in-memory ring buffer.
2. A **custom-trained KWS model** runs continuously on CPU (ONNX) at a
   permissive threshold.
3. On trigger, the **command ASR transcribes the buffered audio and must find
   the full phrase**. Only then does the assistant activate.
4. Chime / visual confirmation → capture the command until **VAD** detects end
   of speech → ASR → intent → LLM → optional TTS.
5. VAD (Silero) is used for **endpointing and false-accept suppression, not as
   an energy gate**.
6. Controls: enable/disable, status indicator, microphone choice, threshold,
   diagnostics (timestamps, scores, user-reported false activations). Disabling
   stops the detector's consumption, and the microphone itself if no recording
   is running. Continuous audio is never stored.
7. `WakeWordPort` and `VADPort` keep both replaceable.

**Training:** synthetic positives from Russian TTS voices plus 50–200 real
recordings of the user; negatives from the user's own class recordings and
public Russian/Spanish speech; noise and room-response augmentation.

**Gate (plan section 6, S6):** the design is feasible if configuration (c)
KWS + ASR verification reaches **≤ 0.5 false accepts/hour at ≤ 10% false
rejects**, compared against (a) KWS alone, (b) VAD-gated KWS and (d) a
pretrained English model. Phase 6 acceptance is stricter: ≤ 0.2 FA/h over
≥ 30 h. With zero false accepts in T hours the 95% upper bound is 3/T per hour.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Porcupine | Access key validated online; no personal licence; free tier ended 2026-06-30. |
| Pretrained wake-word model | None exists for Russian; openWakeWord states English-only support and its pretrained models are CC BY-NC-SA. |
| VAD-gated KWS as the main design | Silero VAD costs about as much as the KWS model, so gating saves little. |
| Always-on streaming ASR | Far higher continuous CPU; the ASR is used only as the verifier. |
| sherpa-onnx open-vocabulary KWS | Models are Chinese/English only. |
| Single word «Слушай» | About five phonemes and a common discourse word: high false-accept risk. |
| Voice-processing input for robustness | Interferes with Zoom ([ADR 0005](0005-core-audio-taps-separate-mic.md)). |

## Consequences

**Positive:** fully offline; two stages allow a permissive first threshold (few
misses) with the verifier removing false accepts; the LLM is never loaded just
to listen.

**Negative**
- **Custom training is required**, including the user's own recordings.
- Whether an English-trained embedding backbone transfers to Russian is
  unproven — the highest-uncertainty item in the project.
- Verification adds latency after the phrase.
- macOS limits: the recording indicator is always visible while listening; the
  microphone is hardware-disconnected with the lid closed; no public low-power
  wake API was found.

**Revisit if** the gate fails — then train a small classifier on log-mel
features from the user's data, or keep hotkey push-to-talk as the only trigger.

## Evidence

- [P] openWakeWord (architecture, targets, licence, English-only) — https://github.com/dscripka/openWakeWord
- [P] Synthetic-speech training on speech embeddings — https://arxiv.org/abs/2002.01322
- [P] livekit-wakeword — https://github.com/livekit/livekit-wakeword
- [P] Picovoice licensing — https://picovoice.ai/docs/faq/general
- [C] Free tier discontinued — https://community.home-assistant.io/t/fyi-picovoice-confirmed-free-tier-accesskeys-will-stop-working-after-june-30-2026/1012744
- [P] Two-stage detection precedent — https://machinelearning.apple.com/research/hey-siri
- [P] Phrase length guidance — https://picovoice.ai/docs/tips/choosing-a-wake-word/
- [P] Silero VAD — https://github.com/snakers4/silero-vad
- [P] Hardware microphone disconnect — https://support.apple.com/guide/security/hardware-microphone-disconnect-secbbd20b00b/web
- [E] CPU cost of a few percent of one efficiency core; energy unmeasured.

## Related

- [ADR 0001](0001-local-first-opt-in-external.md), [ADR 0005](0005-core-audio-taps-separate-mic.md), [ADR 0006](0006-asr-selection-method.md)
- [`../02-feasibility/wake-word.md`](../02-feasibility/wake-word.md)
- [`../benchmarks/s6-wake-word.md`](../benchmarks/s6-wake-word.md)
