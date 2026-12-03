# ADR 0006 — ASR model is chosen by benchmark on the user's own audio

- **Status:** Accepted — provisional, confirmed by S3
- **Date:** 2026-12-03

## Context

Class audio is mostly Russian with Spanish explanations and switches between the
two inside sentences. One speaker (the student) has accented, non-native Russian.
Published benchmarks do not cover this:

- No model publishes Russian/Spanish code-switching results.
- No model publishes accuracy on learner Russian.
- Published figures use different test sets, so they are not comparable.
- No peak-memory figures exist for any candidate on Apple Silicon.

| Candidate | Published Russian WER | Spanish | Status on Mac |
|---|---|---|---|
| GigaAM Multilingual-v2 (776M, MIT) | 2.30 | 3.06 | ONNX only; speed and memory unmeasured |
| Parakeet TDT v3 (600M, CC-BY-4.0) | 5.5 (FLEURS) | 3.45 | FluidAudio / parakeet-mlx; RTFx ≈ 210 on M4 Pro |
| Whisper large-v3-turbo (MIT) | 4.6 (FLEURS) | 2.5 | mlx-whisper, whisper.cpp |

GigaAM and Parakeet figures [P]; Whisper turbo figures [C].

## Decision

The decision is the **method**, not a model:

1. Define `ASRPort` (audio segment in; text, language, word timestamps and
   confidence out). All candidates implement it.
2. **Baseline:** Parakeet TDT v3. **Challenger:** GigaAM Multilingual-v2.
   **Fallback:** Whisper large-v3-turbo.
3. Spike S3 runs all three on **10 minutes of the user's own class,
   hand-labelled**, per track, and reports WER per language, code-switch errors,
   real-time factor and peak memory.
4. The winner becomes the default adapter. The same model serves short voice
   commands unless latency demands a second one.
5. Pipeline regardless of model: VAD-segment each track into utterances; detect
   language per utterance; re-decode low-confidence utterances in the other
   language.
6. No diarization: the microphone track is the student, the system track the
   teacher.

**Gate (plan section 6, S3):** the best model reaches **≤ 10% WER on the user's
audio**.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Pick GigaAM on published WER alone | Unmeasured on Mac; no evidence on Spanish segments mixed into Russian. |
| Pick Whisper large-v3 as the default | Conditions on one language per window and tends to translate switches; hallucinates on silence; slower. |
| Apple `SpeechTranscriber` | Does not support Russian. |
| faster-whisper | CPU on Apple Silicon in practice; several times slower than MLX or whisper.cpp. |
| T-one, Vosk | Telephony-oriented or lower accuracy; Russian only. |
| Diarization on the system track | Unnecessary with one remote speaker; adds memory and a gated model. |

## Consequences

**Positive:** the choice rests on the only data that matters; swapping models
later is an adapter change; the labelled excerpt becomes a permanent regression
set.

**Negative:** requires the user to record and hand-label 10 minutes before
Phase 2; two adapters must be built before one is chosen.

**Revisit if** no model passes the gate (then: two-model routing by language, or
a fine-tune on the user's corrections), or a new release changes the field.

## Evidence

- [P] GigaAM Multilingual-v2 — https://huggingface.co/ai-sage/GigaAM-Multilingual-v2
- [P] GigaAM evaluation tables — https://github.com/salute-developers/GigaAM/blob/main/evaluation.md
- [P] Parakeet TDT v3 — https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3
- [P] FluidAudio benchmarks — https://github.com/FluidInference/FluidAudio/blob/main/Documentation/Benchmarks.md
- [P] Whisper and code-switching — https://arxiv.org/pdf/2311.17382 · https://arxiv.org/pdf/2410.04527
- [C] On-device ASR benchmark incl. Apple's transcriber — https://github.com/founden-bot/on-device-asr-benchmark
- [C] Mac Whisper runtime timings — https://github.com/anvanvan/mac-whisper-speedtest

## Related

- [ADR 0005](0005-core-audio-taps-separate-mic.md), [ADR 0009](0009-wake-word-pipeline.md)
- [`../02-feasibility/asr.md`](../02-feasibility/asr.md)
- [`../benchmarks/s3-asr.md`](../benchmarks/s3-asr.md)
