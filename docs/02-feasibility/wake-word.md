# Feasibility: voice activation (wake word and VAD)

Evidence tags: **[M]** measured on this machine · **[P]** primary source ·
**[C]** community report · **[E]** estimate. No wake-word model has been trained or run yet.

## Verdict

A fully local, "Hey Siri"-style activation with a Russian phrase is feasible, but only
with a **custom-trained keyword model, a two-word phrase, and a second verification
stage**. No usable pretrained Russian wake-word model exists, and Picovoice Porcupine is
ruled out because it validates an access key online and has no personal licence. The
recommended pipeline is a tiny keyword spotter (KWS) running continuously on the CPU with
a permissive threshold, followed by verification with the command ASR on buffered audio.
Voice-activity detection (VAD) is used for endpointing and false-accept suppression, not
for energy saving, because it costs about as much as the keyword model. Whether an
English-trained embedding backbone transfers to a Russian phrase is unproven; this is the
highest-uncertainty item in the project and spike S6 exists to settle it.

Related: [asr.md](asr.md) · [desktop-audio.md](desktop-audio.md) ·
[ADR 0009](../adr/0009-wake-word-pipeline.md) ·
[S6 protocol](../benchmarks/s6-wake-word.md)

---

## 1. Two different problems

| | Voice-activity detection (VAD) | Wake-word detection (KWS) |
|---|---|---|
| Question answered | Is someone speaking? | Was *this phrase* spoken? |
| Output | speech / non-speech per frame | detection score per window |
| Can recognise a phrase | **No** | Yes |
| Role in Slushai | Endpoint the command after activation; veto triggers with no speech | Activate the assistant |

A generic VAD cannot recognise a wake word. They are separate models in one pipeline.

## 2. Wake-word options

| Option | Russian phrase | Offline | Licence | Verdict | Evidence |
|---|---|---|---|---|---|
| openWakeWord, custom-trained | Plausible, unproven | Yes | Apache-2.0 code; pretrained models CC BY-NC-SA 4.0 | Baseline candidate | [P] https://github.com/dscripka/openWakeWord |
| livekit-wakeword | "any language and script" claimed; Russian not shown | Runtime yes; training needs LiveKit Cloud TTS | Apache-2.0 | Strong candidate; Swift/macOS ONNX runtime; 89% recall at 0.5 FA/h, self-benchmarked | [P] https://github.com/livekit/livekit-wakeword |
| Porcupine | Unclear (sources conflict) | **No** — key validation | Enterprise only | Reject | [P] https://picovoice.ai/docs/faq/general |
| microWakeWord | Via Piper samples | Yes | Not confirmed | Microcontroller-oriented (MixConv, 40 features per 10 ms, 30 ms stride) | [P] https://github.com/kahrendt/microWakeWord |
| sherpa-onnx KWS | No: models are zh, en, zh-en only | Yes | Not checked | Needs a Russian transducer you train | [P] https://k2-fsa.github.io/sherpa/onnx/kws/pretrained_models/index.html |
| Vosk grammar + `[unk]` | Yes (small streaming ru, WER 13.7 on Common Voice) | Yes | Not checked | Better as verifier than always-on stage | [P] https://huggingface.co/alphacep/vosk-model-small-streaming-ru/blob/main/README.md |
| Mycroft Precise | Needs real recordings | Yes | Apache-2.0 | GRU; stale | [P] https://github.com/MycroftAI/mycroft-precise |
| EfficientWord-Net | Few-shot | Yes | Apache-2.0 | Python 3.6–3.9; authors admit it is well below Porcupine | [P] https://github.com/Ant-Brain/EfficientWord-Net |
| DaVoice | Unknown | Key-gated | Unclear | Reject | [C] https://github.com/frymanofer/Python_WakeWordDetection |
| Own BC-ResNet / CRNN on log-mel | Yes, with own data | Yes | Yours | Viable for one speaker; 98.7% on Speech Commands v2 | [P] https://arxiv.org/abs/2106.04140 |

### 2.1 openWakeWord in detail
- **Architecture:** mel-spectrogram → shared Google speech-embedding backbone → small
  fully-connected or 2-layer RNN head, processing 80 ms frames. [P] README
- **Windows:** embedding window (~0.76 s) and classifier context (~1.3–2 s) are recalled
  from memory, not verified. [E]
- **Targets:** "<5% false-reject rates and <0.5/hour false-accept rates"; default
  threshold 0.5. [P] README
- **CPU:** one Raspberry Pi 3 core runs 15–20 models in real time [P] README. LiveKit
  measured it at 29.5 ms of CPU per second of audio, about 3% of one core, hardware
  unspecified [P, vendor benchmark] livekit-wakeword repo.
- **Training:** 100% synthetic positives. The notebook uses Piper TTS, MIT room impulse
  responses, AudioSet, FMA, ~2,000 h of precomputed ACAV100M negative features and an
  ~11 h false-positive validation set, default target ≤ 0.2 FP/h.
  [P] https://raw.githubusercontent.com/dscripka/openWakeWord/main/notebooks/automatic_model_training.ipynb
- **Basis for synthetic data:** a head trained only on synthetic speech over these
  embeddings matched one trained on 500+ real examples. [P] https://arxiv.org/abs/2002.01322
- **Russian:** "Currently, openWakeWord only supports English." [P] README. Russian Piper
  voices exist (denis, dmitri, irina, ruslan)
  [P] https://huggingface.co/rhasspy/piper-voices/tree/main/ru/ru_RU, but the
  multi-speaker sample generator has no Russian model
  [P] https://github.com/dscripka/piper-sample-generator.
- **Non-English in practice:** community French and "any Piper language" notebooks exist
  [C] https://community.home-assistant.io/t/guide-train-a-custom-french-wake-word-for-home-assistant-with-openwakeword-colab/943111.
  No Russian result was found.
- **Custom verifier:** logistic regression on the shared features, needing ≥ 3 positive
  clips plus ~10 s of the user's other speech; "not intended" as true speaker verification.
  [P] https://github.com/dscripka/openWakeWord/blob/main/docs/custom_verifier_models.md
- **Maintenance:** low. Last release v0.6.0 (Feb 2024); a few commits Sep–Dec 2025; 116
  open issues. [P] https://github.com/dscripka/openWakeWord/commits/main
- **macOS:** ONNX is the path on Mac; tflite is Linux-only in the docs.
  [C] https://deepwiki.com/dscripka/openWakeWord/2-installation-and-setup

### 2.2 Porcupine in detail
- **Russian:** sources conflict. The docs list nine languages without Russian
  [P] https://picovoice.ai/docs/porcupine/; the CocoaPods listing and a Russian Arduino
  package include it [P] https://cocoapods.org/pods/Porcupine-iOS.
- **Not truly offline:** an AccessKey is mandatory and engines "call home" to validate it
  and check plan limits. [P] https://picovoice.ai/docs/faq/general
- **No personal tier:** "no dedicated free or paid plans for personal or non-commercial
  use." [P] same
- **Free tier ended** 2026-06-30, existing keys disabled.
  [C] https://community.home-assistant.io/t/fyi-picovoice-confirmed-free-tier-accesskeys-will-stop-working-after-june-30-2026/1012744

This violates the "no microphone-related network dependency" requirement regardless of
quality.

## 3. VAD options

| VAD | Size / cost | Accuracy | Licence | Evidence |
|---|---|---|---|---|
| Silero VAD v6.3 | ~2 MB; under 1 ms per 30+ ms chunk on one thread | Beats WebRTC in noise [C] https://www.arxiv.org/pdf/2601.17270 | MIT | [P] https://github.com/snakers4/silero-vad |
| TEN VAD | RTF 0.016 on M1; 731 KB macOS library | Roughly equal to Silero at 32 ms frames; near chance in low-SNR babble [P] https://arxiv.org/abs/2610.14607 | "Apache 2.0 with additional conditions" | [P] https://github.com/TEN-framework/ten-vad |
| WebRTC VAD | Tiny, signal-processing based | Weaker than Silero in noise [C] | BSD-style [E] | — |
| Apple `SpeechDetector` | — | Works only alongside a transcriber; not a standalone VAD | system | [P] https://developer.apple.com/documentation/speech/speechdetector |

**Does VAD gating save energy?** No study isolating "VAD before a tiny KWS" was found.
Cascade savings of 87% are reported for hardware-aware microcontroller designs
[P] https://lirias.kuleuven.be/bitstream/123456789/650314/2/AICCSA_2019_efficient_keyword_spotting.pdf,
where the first stage is far cheaper than the second. Here Silero VAD costs about the
same as the keyword model, so gating saves little [E]. A continuously running KWS is the
simpler design and avoids missing the phrase onset; VAD is used to veto triggers with no
speech and to find the end of the command.

## 4. Phrase design

- Use at least six phonemes; shorter phrases are "harder to detect and more likely to
  produce false positives"; add a prefix and use varied sounds.
  [P] https://picovoice.ai/docs/tips/choosing-a-wake-word/
- Bare «Слушай» is about five phonemes and a common discourse word in everyday Russian,
  which makes it a poor choice in a Russian class. A two-word phrase such as
  «Эй, Слушай» or «Слушай, <rare name>» is safer. [E]
- **Decision already taken:** a two-word Russian phrase, kept configurable.
- Precedent for two stages: Apple runs a small always-on network, then a larger checker,
  with a "second chance" lower threshold.
  [P] https://machinelearning.apple.com/research/hey-siri
- A speaker-verification second stage cut false accepts 5–10× for under 1% extra false
  rejects. [C] https://arxiv.org/abs/1712.03603

## 5. Metrics

### 5.1 Definitions

Let the detector output a score s(t) and fire when s(t) ≥ θ.

- **False rejection rate** over N_pos true utterances of the phrase:

$$\text{FRR}(\theta) = \frac{\#\{\text{positives not detected at } \theta\}}{N_{pos}}$$

- **False acceptance rate**, expressed per hour because negatives are a duration, not a
  count, over T_neg hours of audio that does not contain the phrase:

$$\text{FAR}(\theta) = \frac{\#\{\text{detections in negative audio at } \theta\}}{T_{neg}}\ \ [\text{h}^{-1}]$$

- **Detection latency:** time from the end of the phrase to the trigger.

### 5.2 Threshold trade-off

Raising θ lowers FAR and raises FRR; both are monotone in θ. The **DET curve** plots
FRR(θ) against FAR(θ) on (log) axes as θ sweeps, and the operating point is chosen on
that curve — there is no single "accuracy" number and an equal-error rate is not the
target [P] Apple link above. The open-source norm is < 0.5 FA/h at < 5% FRR [P]
openWakeWord README.

With two stages, a permissive first-stage threshold θ₁ and a verifier:

$$\text{FAR}_{total} = \text{FAR}_1(\theta_1)\cdot p_{fa\mid trigger}, \qquad
\text{FRR}_{total} = 1 - \bigl(1-\text{FRR}_1(\theta_1)\bigr)\bigl(1-\text{FRR}_2\bigr)$$

where p_{fa|trigger} is the probability that the verifier accepts a false first-stage
trigger. The design lowers θ₁ (small FRR₁, large FAR₁) and relies on the verifier to cut
FAR. This assumes the stages' errors are not strongly correlated, which S6 checks.

### 5.3 How much negative audio is needed (rule of three)

False accepts are rare events; model them as Poisson with rate λ per hour. Observing zero
false accepts in T hours gives a 95% upper confidence bound

$$\lambda_{95} = \frac{-\ln 0.05}{T} \approx \frac{3}{T}$$

| Claim to support | Clean hours needed (zero false accepts) |
|---|---|
| < 0.5 FA/h | ≥ 6 h |
| < 0.2 FA/h | ≥ 15 h |
| < 0.1 FA/h | ≥ 30 h |

With k > 0 observed false accepts the bound is looser, so more hours are needed. For FRR,
a 10% target with a ±5-point 95% interval needs on the order of 140 positive trials
(binomial, normal approximation); 50–200 recordings is the planned range.

### 5.4 Targets

| Metric | Target | Basis |
|---|---|---|
| FAR after verification | ≤ 0.2 per hour over ≥ 30 h including real classes | design target |
| FRR | ≤ 10% at 0.5 m and 1.5 m | design target |
| Detection latency | ≤ 600 ms | design target |
| Phase 0 feasibility gate | KWS + ASR verification reaches ≤ 0.5 FA/h at ≤ 10% FRR | plan, spike S6 |

Negative corpora: openWakeWord evaluates on the Dinner Party Corpus (~5.5 h) [P].
Common Voice ru/es, Golos, podcasts, MUSAN and DNS noise are standard practice that was
not individually sourced [E]. The most important negatives are your own class recordings
and real Russian conversation containing «слушай» [E].

## 6. Training data plan

| Set | Source | Purpose |
|---|---|---|
| Synthetic positives | Russian TTS voices (Piper denis/dmitri/irina/ruslan, Silero), varied speed and pitch | Volume and speaker variety |
| Real positives | 50–200 recordings of you, at 0.5 / 1.5 / 3 m, quiet and noisy | Cover the Spanish accent that synthetic Russian lacks |
| Hard negatives | Your class recordings; Russian speech containing «слушай» and near-phrases | The dominant false-accept source |
| General negatives | Common Voice ru/es, Golos, podcasts | Ordinary speech |
| Augmentation | Room impulse responses, MUSAN/DNS noise, gain and distance simulation | Robustness |

Fine-tuning *is* necessary: there is no pretrained Russian model to start from. What is
open is the approach — a head on the openWakeWord embedding (cheap, transfer unproven) or
a small BC-ResNet/CRNN trained from scratch on log-mel features (more data, no transfer
assumption). S6 tries the first and falls back to the second.

## 7. Pipeline

```mermaid
flowchart LR
  MIC["Raw mic tap\n(no voice processing)"] --> RS["16 kHz mono"]
  RS --> RB["Ring buffer ~3 s (RAM only)"]
  RS --> REC["Class recorder\n(independent consumer)"]
  RB --> KWS["Custom KWS, ONNX, CPU\npermissive threshold"]
  KWS -- trigger --> VER{"Command ASR on buffer:\nfull phrase present?"}
  VER -- no --> DROP["Discard, log score\n(diagnostics only)"]
  VER -- yes --> CHIME["Chime + visual state"]
  CHIME --> CMD["Capture command until\nVAD end-of-speech"]
  CMD --> ASR2["ASR"] --> INT["Intent"] --> LLM["LLM"] --> TTS["TTS / UI"]
```

- The detector lives **inside the signed Swift app**, next to the microphone tap. Audio
  for wake-word purposes never crosses a process boundary until a trigger occurs.
- The detector is **independent of the LLM**: it needs no model in the Python engine to
  be loaded in order to listen.
- **Disabling voice activation** stops the detector consuming buffers. If no recording
  session is running, the microphone is released entirely and the system recording
  indicator turns off.
- **Retention:** the ring buffer is RAM-only. Detection timestamps and scores are logged
  for diagnostics; audio of false activations is stored only when diagnostics are
  switched on. Command recordings are kept only when enabled or inside a recording session.
- Verification reuses the command ASR (see [asr.md](asr.md)), so no extra model such as
  Vosk is required.
- Optional third gate: an openWakeWord-style per-user verifier trained on your accented
  recordings and past false accepts.

## 8. macOS constraints

| Constraint | Detail | Evidence |
|---|---|---|
| Lid closed | Microphone is hardware-disconnected on all Apple-silicon laptops; no listening possible | [P] https://support.apple.com/guide/security/hardware-microphone-disconnect-secbbd20b00b/web |
| Privacy indicator | The recording indicator shows whenever the mic is in use | [P] https://support.apple.com/guide/mac-help/mchl7fa8e3cc/mac |
| Low-power wake | No public API for Siri-style coprocessor wake was found (unconfirmed, not proven absent). One macOS 26 app keeps an on-device recogniser running continuously instead | [P] https://docs.openclaw.ai/platforms/mac/voicewake |
| App Nap | `NSProcessInfo` activity assertions reportedly prevent throttling | [C] https://developer.apple.com/forums/thread/761418 |
| Screen locked | Behaviour not confirmed | — |
| Shared microphone | One tap per bus, fanned out to recorder and detector through a ring buffer, is the usual pattern; the Apple doc could not be loaded | [E] |
| Voice processing I/O | Ducks other apps' audio [C] https://developer.apple.com/forums/thread/93995; reportedly cuts off Zoom's input stream, no Apple reply [C] https://developer.apple.com/forums/thread/751100. **Never enabled on the always-on path** | [C] |
| CPU / ANE | No measured Apple-silicon energy figures found. Expect a few percent of one efficiency core; CPU is probably better than the Neural Engine for models this small | [E] |

## 9. Recommendation

1. Custom KWS (openWakeWord-style head first; small BC-ResNet as fallback), ONNX on CPU,
   running continuously in the Swift app with a permissive threshold.
2. Verification by the command ASR on the ~3 s ring buffer, requiring the full phrase.
3. Silero VAD for end-of-command detection and to veto no-speech triggers.
4. Calibrate θ on a DET curve built from real class audio; expose sensitivity in settings.
5. Offer "suspend during class" as a setting; it is the cheapest false-accept control.
6. Sequence: the wake word is built after hotkey push-to-talk works end to end, since it
   only replaces the trigger. Data collection starts in Phase 0.

## 10. Not confirmed

- Whether the English-trained embedding backbone transfers to a Russian phrase.
- Any Russian openWakeWord or livekit-wakeword result.
- Porcupine's current Russian status (moot given the licence).
- Apple-silicon CPU and energy numbers for continuous 16 kHz inference.
- Locked-screen microphone behaviour.
- The single-tap fan-out pattern against Apple's documentation.
- openWakeWord window sizes (recalled, not verified).
- Licences of microWakeWord and sherpa-onnx KWS.
- Picovoice pricing and blog pages (returned empty).

## 11. Open questions for Phase 0

| Question | Spike |
|---|---|
| Does a head on the English embedding detect the Russian phrase at all; FRR on your voice | S6 |
| DET curve: FAR vs FRR vs θ for (a) KWS alone, (b) VAD-gated KWS, (c) KWS + ASR verification, (d) a pretrained English model as reference | S6 |
| FAR during real Russian and Spanish conversation, including class audio | S6 |
| FRR at 0.5 / 1.5 / 3 m and under background noise | S6 |
| Detection latency end to end, including verification | S6 |
| CPU %, RSS and energy (`powermetrics`) of continuous detection, with and without VAD gating | S6 |
| Does the detector cause dropped buffers in the class recorder sharing the mic | S6 / S2 |
| Are the two stages' errors independent enough for the product formulas in 5.2 to hold | S6 |
| Is custom from-scratch training (BC-ResNet) needed, or is the embedding head sufficient | S6 |
| Command-ASR latency on the ring buffer (verification cost) | S3 / S6 |
| Microphone behaviour with the screen locked | S6 |
| Combined load with Zoom in a call | S7 |
