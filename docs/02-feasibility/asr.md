# Feasibility: local speech recognition (Russian and Spanish)

Evidence tags: **[M]** measured on this machine · **[P]** primary source ·
**[C]** community report · **[E]** estimate. No ASR model has been run on the target M5.

## Verdict

Local bilingual transcription is feasible. Two candidates lead for different reasons:
**Parakeet TDT v3** is the only option verified to run fast on Apple Silicon while
covering Russian and Spanish with automatic language detection, punctuation and word
timestamps in a ~480 MB model; **GigaAM Multilingual-v2** (Sber) publishes clearly better
Russian accuracy (2.30% WER) but has no Mac speed or memory measurement and ships only as
ONNX. Whisper large-v3-turbo is the fallback. Apple's SpeechTranscriber is excluded
because it does not support Russian. No model publishes results on Russian/Spanish
code-switching or on accented learner Russian, so the choice is made in spike S3 on a
hand-labelled excerpt of a real class. Diarization is not needed, because the two tracks
already separate the speakers.

Related: [desktop-audio.md](desktop-audio.md) · [wake-word.md](wake-word.md) ·
[memory-budget.md](memory-budget.md) · [ADR 0006](../adr/0006-asr-selection-method.md) ·
[S3 protocol](../benchmarks/s3-asr.md)

---

## 1. Requirements recap

- Two separate tracks per class: system audio (teacher) and microphone (student), 60–90 minutes.
- Mostly Russian with Spanish explanations and intra-sentence switching; the student
  speaks accented, non-native Russian.
- Batch transcription after the session is acceptable; near-real-time is a bonus.
- Short voice commands in Russian or Spanish need low latency.
- Everything local, sharing memory with an LLM.

## 2. Comparison

Benchmark sets differ between rows and sources, so cross-row comparison is indicative only.

| Option | Russian WER | Spanish WER | Speed on Apple Silicon | Size / memory | Licence |
|---|---|---|---|---|---|
| Whisper large-v3 | CV 5.8–5.9, Golos 12–16, avg 16.0 across 9 Russian sets [P] [GigaAM eval](https://github.com/salute-developers/GigaAM/blob/main/evaluation.md), [T-one](https://huggingface.co/t-tech/T-one) | 3.55 [P] GigaAM eval | WhisperKit 2.2 s on an M4 24 GB test clip of unstated length [C] [speedtest](https://github.com/anvanvan/mac-whisper-speedtest) | 1.55B params; RAM not found | MIT [E] |
| Whisper large-v3-turbo | FLEURS 4.6 [C] [founden](https://github.com/founden-bot/on-device-asr-benchmark); 13.25 on 6 Russian sets [C] [Habr](https://habr.com/ru/articles/1042574/) | FLEURS 2.5 [C] founden | Same clip: mlx-whisper 1.02 s, whisper.cpp q5 + Core ML 1.23 s, faster-whisper CPU 6.96 s [C] speedtest; whisper.cpp Metal 13× real time on M2 Pro [C] founden | 809M [P] [card](https://huggingface.co/openai/whisper-large-v3-turbo); RAM reports conflict, 0.4–3.2 GB [E] | MIT [P] card |
| GigaAM v3 (CTC / RNNT / e2e) | CV 2.2–2.5, Golos 5–8, avg 9.5 [P] GigaAM eval | none (Russian only) | No Mac figure; ONNX RTFx 38–55 on an x86 CPU [P] [onnx-asr](https://github.com/istupakov/onnx-asr) | 220–240M | MIT [P] [card](https://huggingface.co/ai-sage/GigaAM-v3) |
| GigaAM v4 | avg 5.99 RNNT / 6.33 CTC; CV 2.29 [P] GigaAM eval | none (Russian + English) | as above | 234–238M [P] [card](https://huggingface.co/ai-sage/GigaAM-v4) | MIT |
| GigaAM Multilingual-v2 | 2.30 (3.38 streaming at 640 ms); datasets unnamed [P] [card](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2) | 3.06 (3.80 streaming) | not found | 776M | MIT |
| T-one | CV 5.32; call-centre 8.63 [P] T-one | none | not found | 71M, 300 ms chunks | Apache-2.0 |
| Vosk ru 0.54 | CV 6.22 (small streaming model 11.3) [P] T-one | n/a | not found | 65M / 20M | Apache-2.0 [E] |
| Parakeet TDT v3 | FLEURS 5.51, CoVoST 3.00 [P] [card](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3); 7.2 [P] [FluidAudio](https://github.com/FluidInference/FluidAudio/blob/main/Documentation/Benchmarks.md); 4.7 [C] founden | FLEURS 3.45 [P] card; 4.5 [P] FluidAudio; 2.8 [C] founden | RTFx ≈ 210 on M4 Pro [P] FluidAudio; 20× on M2 Pro [C] founden | 600M, ~480 MB download; RAM not published | CC-BY-4.0 |
| Canary-1b-v2 | per-language figure not visible; FLEURS-25 avg 8.40 [P] [card](https://huggingface.co/nvidia/canary-1b-v2) | not visible | no Mac figure; slower than Parakeet under ONNX [P] onnx-asr | 978M | CC-BY-4.0 |
| Apple SpeechTranscriber | **not supported** [C] founden (macOS 26.6.2), [addpipe](https://blog.addpipe.com/apple-speechanalyzer-api.md) | FLEURS 4.3 [C] founden | 64× on M2 Pro [C] founden | managed by the OS | system API |

## 3. Findings

### 3.1 Whisper runtimes
- **faster-whisper / CTranslate2:** CTranslate2 now has an experimental Metal backend,
  enabled only with `device="mps"`; `auto` still selects CPU
  [P] https://raw.githubusercontent.com/OpenNMT/CTranslate2/HEAD/README.md. Whether
  faster-whisper exposes it is not confirmed; community tests still run it on CPU.
- **Russian fine-tunes:** `antony66/whisper-large-v3-russian` takes Common Voice 17 from
  9.84 to 6.39 [P] https://huggingface.co/antony66/whisper-large-v3-russian.
  `coriollon/whisper-large-v3-turbo-russian` scores 9.43 against GigaAM v3's 10.38 on six
  Russian sets [C] Habr.
- **Hallucination:** Whisper's card warns of it [P]; a 2026 paper reports large-v3
  inventing text on silence [C] https://arxiv.org/pdf/2611.16919. whisper.cpp ships
  Silero VAD [C] https://huggingface.co/spaces/Xenobd/whisper.cpp/blob/main/README.md.
  VAD cutting can itself lose words at chunk joins [C] Habr.

### 3.2 Russian-specialised models
- **GigaAM** v4 and Multilingual-v2 (21 languages including Spanish) are the newest
  releases. The repo offers long-form transcription with its own VAD,
  `word_timestamps=True`, ONNX export and 160/320/640 ms streaming
  [P] https://github.com/salute-developers/GigaAM.
- **Punctuation:** the v3 e2e variants output punctuated, normalised text [P] v3 card.
  v4 and Multilingual-v2 return a "formatted" e2e head whose contents the cards do not
  spell out.
- **Mac ports:** no official Core ML or MLX build. Routes are ONNX (onnx-asr lists Core ML
  acceleration) and community GGUF ports
  [C] https://huggingface.co/handy-computer/gigaam-v3-rnnt-gguf.
- **T-one** targets telephone audio; poor fit here [P] T-one card.

### 3.3 Parakeet and Canary
- **Parakeet v3** covers Russian and Spanish, auto-detects language, and gives
  punctuation and word timestamps [P] card. It runs on Mac via
  [parakeet-mlx](https://github.com/senstella/parakeet-mlx) (Apache-2.0, 120 s chunks
  with 15 s overlap) and FluidAudio (Apache-2.0 SDK, sliding-window streaming) [P].
- **No language forcing:** the output language cannot be forced
  [C] https://github.com/NVIDIA-NeMo/Speech/discussions/14620.
- **Parakeet Ultra:** a post-training of v3, 1.3 points better on Russian FLEURS; licence
  not stated
  [P] https://github.com/FluidInference/FluidAudio/blob/main/Documentation/ASR/ParakeetUltra.md.

### 3.4 Apple SpeechAnalyzer
- On-device, no duration cap, word time ranges [C] addpipe,
  https://rohitraj.tech/notes/apple-speechanalyzer-vs-whisper-on-device-stt-2026.
  Russian is absent, so it suits Spanish only.
- Russian under `DictationTranscriber` is unconfirmed; `supportedLocales` must be checked
  on the device.

### 3.5 Other 2026 releases
- **Voxtral Mini 4B Realtime:** Apache-2.0, 13 languages including Russian and Spanish,
  MLX conversion exists
  [C] https://huggingface.co/mlx-community/Voxtral-Mini-4B-Realtime-2602-fp16. At 4B it is
  heavy next to an LLM [E].
- **Cohere Transcribe:** no Russian [C].
- **Qwen3-ASR:** 30 languages reportedly including Russian and Spanish, plus a forced
  aligner for 11 unnamed languages; licence unconfirmed
  [C] https://github.com/QwenLM/Qwen3-ASR.

### 3.6 Code-switching
- Whisper conditions on one language token; papers report it fails to identify per-word
  language and translates rather than transcribes switches
  [P] https://arxiv.org/pdf/2311.17382, https://arxiv.org/pdf/2410.04527.
- Passing two language tokens gave a 19% relative gain on SEAME (Mandarin–English)
  [P] https://arxiv.org/pdf/2312.08856.
- Per-segment language detection only happens when no language is forced
  [C] https://theneuralbase.com/faster-whisper/learn/intermediate/per-segment-language-in-code-switching/.
- No model card (GigaAM, Parakeet, Canary) addresses code-switching, and no
  Russian/Spanish code-switch benchmark was found.
- **Workaround [E]:** cut each track into short VAD utterances, detect language per
  utterance (or use an auto-detecting model), and re-decode low-confidence utterances in
  the other language. Disagreement between two models flags segments for the fallback.

### 3.7 Timestamps and alignment
- Parakeet and GigaAM give native word timestamps [P].
- WhisperX aligns Russian with `jonatasgrosman/wav2vec2-large-xlsr-53-russian` and
  Spanish with `VOXPOPULI_ASR_BASE_10K_ES`
  [P] https://raw.githubusercontent.com/m-bain/whisperX/main/whisperx/alignment.py.
  Mixed-language segments would need per-segment aligner selection [E].

### 3.8 Diarization
- Not needed for the microphone track, nor for the system track when the teacher is the
  only remote speaker [E]. The real issue is teacher audio bleeding into the microphone
  when speakers are used; see [desktop-audio.md](desktop-audio.md).
- If several remote speakers ever appear:

| Option | Figures | Licence | Evidence |
|---|---|---|---|
| FluidAudio offline community-1 | 10.6% DER on AMI at RTFx 323 on M5 Pro; LS-EEND streaming up to 10 speakers | Apache-2.0 SDK | [P] FluidAudio benchmarks |
| pyannote community-1 | ~2× faster than 3.1 on M2 Pro CPU | CC-BY-4.0, gated | [C] https://pyannote.ai/blog/community-1, https://foxnosetech.github.io/diarize/benchmarks/ |
| sherpa-onnx | pyannote segmentation-3.0 + 3D-Speaker or NeMo embeddings | segmentation model MIT | [P] https://k2-fsa.github.io/sherpa/onnx/speaker-diarization/index.html |

No RAM figures were found for any diarizer.

## 4. Recommendation

**(a) Batch class transcription.** Baseline: Parakeet TDT v3 per track. Challenger:
GigaAM Multilingual-v2 RNNT through ONNX (or v4 for Russian-only utterances). Fallback:
Whisper large-v3-turbo via mlx-whisper, VAD on, language unforced, for utterances where
the first two disagree. S3 decides on a hand-labelled 10-minute excerpt of a real class.

**(b) Voice commands.** Reuse the loaded command ASR with VAD endpointing; a short clip
took 0.19 s with Parakeet v2 on an M4 [C] speedtest. GigaAM Multilingual-v2 streaming at
160–640 ms is the alternative. The same model verifies the wake phrase on buffered audio
(see [wake-word.md](wake-word.md)).

**Integration.** `ASRPort` hides the engine. Parakeet can run in Swift (FluidAudio) or
Python (parakeet-mlx); GigaAM runs in Python via ONNX. The port is defined so either
placement works.

## 5. Not confirmed

- Any measurement on an M5; all speed figures are from M2 Pro, M4 or M4 Pro.
- Peak RAM for every engine and diarizer.
- Accuracy on accented learner Russian and on Russian/Spanish code-switching, for any model.
- WhisperKit turbo speed; anything specific to lightning-whisper-mlx beyond one timing.
- Canary per-language WER; Qwen3-ASR and Parakeet Ultra licences.
- Whether faster-whisper can use CTranslate2's Metal backend.
- Datasets behind the GigaAM Multilingual-v2 figures.
- Several model names in the FluidAudio README summary were not cross-checked.

## 6. Open questions for Phase 0

| Question | Spike |
|---|---|
| WER per language for Parakeet v3, GigaAM Multilingual-v2 and Whisper turbo on your own class audio | S3 |
| Error rate on code-switched utterances; does per-utterance language detection fix it | S3 |
| Accuracy on your accented Russian (microphone track) vs the teacher (system track) | S3 |
| Real-time factor and peak RAM of each model on the M5 for a 90-minute track | S3 |
| Does GigaAM via ONNX use Core ML acceleration on this machine, and at what speed | S3 |
| Word-timestamp accuracy good enough to link screenshots to transcript position | S3 |
| Latency of command ASR on a 2–3 s clip, cold and warm | S3 / S6 |
| Does batch ASR fit in memory with Zoom closed but a browser open | S7 |
