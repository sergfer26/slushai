# Measurements register

This file is the ledger that turns estimates into measurements. Every figure tagged
**[E]** in the approved plan has a row here, with the Phase 0 spike that measures it.
Only the hardware rows in section 1 were measured on 2026-12-03; every other "Measured"
cell is intentionally blank until its spike runs.

Rules:

- A value enters the "Measured" column only if a script under `spikes/` reproduces it
  from raw logs. Record the date and the script path in the notes.
- Never overwrite an estimate; the estimate column stays so the error can be seen.
- If a gate fails, record the measured value anyway and open or amend the relevant ADR.

Related: [llm.md](llm.md) · [memory-budget.md](memory-budget.md) · [asr.md](asr.md) ·
[ocr.md](ocr.md) · [tts.md](tts.md) · [wake-word.md](wake-word.md) ·
[desktop-audio.md](desktop-audio.md) · [knowledge.md](knowledge.md)

---

## 1. Hardware (measured)

| Quantity | Measured value | Date | Method |
|---|---|---|---|
| Chip | Apple M5 | 2026-12-03 | `sysctl machdep.cpu.brand_string` |
| CPU cores | 10 (4 performance + 6 efficiency) | 2026-12-03 | `sysctl hw.ncpu hw.perflevel0.physicalcpu hw.perflevel1.physicalcpu` |
| Unified memory | 25,769,803,776 bytes (24 GiB, 25.77 GB) | 2026-12-03 | `sysctl hw.memsize` |
| macOS version | 26.5.1 (build 25F80) | 2026-12-03 | `sw_vers` |
| `iogpu.wired_limit_mb` | 0 (system default) | 2026-12-03 | `sysctl iogpu.wired_limit_mb` |
| VM page size | 16,384 bytes | 2026-12-03 | `vm_stat` |
| Wired memory at measurement time | 191,050 pages = 3.13 GB | 2026-12-03 | `vm_stat` |
| Active memory at measurement time | 373,620 pages = 6.12 GB | 2026-12-03 | `vm_stat` |
| Free disk | 804 GiB | 2026-12-03 | `df -h ~` |
| Toolchain present | Xcode (`swift`, `xcodebuild`), `uv`, Homebrew, `ffmpeg`, system `python3` | 2026-12-03 | `which` |
| Toolchain absent | Rust, Node, Ollama, llama.cpp | 2026-12-03 | `which` |
| Vision OCR languages | `ru-RU`, `uk-UA`, `es-ES` in accurate and document paths; fast path Latin-only | 2026-12-03 | read-only Swift query |
| Installed Russian system voice | Milena (compact) only | 2026-12-03 | `say -v ?` |
| Installed Spanish system voices | Mónica, Paulina | 2026-12-03 | `say -v ?` |

## 2. Memory budget

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| macOS + background services | 4.5–5.5 GB | S7 | | |
| Zoom in a call | 0.6–1.0 GB | S7 | | |
| Browser / editor / Obsidian | 2.0–3.0 GB | S7 | | |
| Slushai shell + Python engine, no models | 0.5–0.7 GB | S7 | | |
| ASR model loaded | 1.0–2.0 GB | S3 | | |
| TTS + stress model + embedder | 0.8–1.2 GB | S5 / S7 | | |
| Wake word + VAD process footprint | < 0.2 GB | S6 | | |
| Non-LLM subtotal | 9.4–13.6 GB | S7 | | |
| Memory left for the LLM | ≈ 12–14 GB | S7 | | |
| Headroom kept free | ≈ 1.5 GB | S7 | | |
| Default GPU wired limit on this machine | ≈ 16–18 GB (community figure) | S1 | | |
| Slushai footprint, Idle / LiveClass | < 1 GB | S7 | | |
| Slushai footprint, BatchASR | 2–3 GB | S7 | | |
| Slushai footprint, BatchLLM | 10–11 GB | S7 | | |
| Slushai footprint, Interactive | 11–13 GB | S7 | | |
| Swap during a live class | none | S7 | | |

## 3. LLM

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| KV + runtime overhead per model | ≈ 1 GB | S1 | | |
| GigaChat 3.1 Lightning Q6_K, peak footprint | ≈ 9.8 GB (8.78 + ~1) | S1 | | |
| GigaChat 3.1 Lightning Q4_K_M, peak footprint | ≈ 7.5 GB (6.47 + ~1) | S1 | | |
| GigaChat 3.1 Lightning headroom in budget | 3–4 GB | S1 / S7 | | |
| GigaChat 3.1 Lightning Q6_K decode speed | 30–60 tok/s (bound ≈ 97) | S1 | | |
| GigaChat 3.1 Lightning prefill speed at 1 k / 8 k / 32 k | not estimated | S1 | | |
| GigaChat 3.1 Lightning KV bytes per token | unknown (architecture numbers not found) | S1 | | |
| T-lite-it-2.1 Q4 file size | ≈ 5 GB | S1 | | |
| T-lite-it-2.1 decode speed and footprint | not estimated | S1 | | |
| Qwen3-14B 4-bit decode speed | not estimated (9.16 GB memory is published) | S1 | | |
| JSON-schema validity rate | 100% target | S1 | | |
| GigaChat 4 IQ2_M: loads with PR #32767 on Metal | unknown | S1b | | |
| GigaChat 4 IQ2_M decode speed | 15–35 tok/s (bound ≈ 106) | S1b | | |
| GigaChat 4 IQ2_M peak footprint | ≈ 14.3 GB (13.3 + ~1) | S1b | | |
| GigaChat 4 IQ3_XXS peak footprint, other apps closed | ≈ 16.5 GB (15.5 + ~1) | S1b | | |
| GigaChat 4 KV at 32,768 tokens, q8_0 | 0.21 GB (from 6.4 KB/token, community) | S1b | | |
| Transcript size of a 90-minute class | 20–30 k tokens | S3 / S1 | | |
| Time to summarise a 90-minute class (map-reduce) | < 10 min target | S1 | | |

## 4. ASR

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| Parakeet v3 Russian WER on your class audio | unknown (FLEURS 5.5 published) | S3 | | |
| GigaAM Multilingual-v2 Russian WER on your class audio | unknown (2.30 published, datasets unnamed) | S3 | | |
| Whisper large-v3-turbo Russian WER on your class audio | unknown | S3 | | |
| Spanish WER per model on your class audio | unknown | S3 | | |
| Error rate on code-switched utterances | unknown | S3 | | |
| Best-model WER gate | ≤ 10% | S3 | | |
| Real-time factor per model on the M5 | unknown (M2 Pro / M4 figures only) | S3 | | |
| Peak RAM per model, 90-minute track | 1.0–2.0 GB | S3 | | |
| Whisper turbo RAM | 0.4–3.2 GB (conflicting reports) | S3 | | |
| Command ASR latency on a 2–3 s clip | ≈ 0.2 s (Parakeet v2 on M4, community) | S3 / S6 | | |

## 5. OCR

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| Apple Vision latency per screenshot | sub-second | S4 | | |
| Apple Vision CER on printed Russian | unknown; gate ≤ 3% | S4 | | |
| Vision preserves stress marks over vowels | expected no | S4 | | |
| Vision table-structure fidelity | unknown | S4 | | |
| Mixed Russian/Spanish line: script confusion rate | unknown | S4 | | |
| PaddleOCR-VL 4-bit latency per screenshot | unknown | S4 | | |
| PaddleOCR-VL 4-bit peak RSS | unknown (0.68 GB on disk, community) | S4 | | |
| Screenshot + OCR stored end to end | < 2 s target | S4 | | |

## 6. TTS and stress

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| Silero v5 real-time factor on the M5 | ≈ 0.04 (community, non-Mac) | S5 | | |
| Silero v5 peak RSS | 0.3–0.5 GB (within the 0.8–1.2 GB TTS+stress+embedder row) | S5 | | |
| Word-stress accuracy, dictionary + accentor, 200 words | ≥ 98% target | S5 | | |
| Homograph accuracy in 30 sentences, RUAccent | 0.96 self-reported | S5 | | |
| Homograph accuracy in 30 sentences, silero-stress | 0.94 self-reported | S5 | | |
| silero-stress runs on arm64 | unknown | S5 | | |
| Lexicon stress coverage of class vocabulary | unknown | S5 | | |
| Dictionary answer latency, warm | < 3 s target | S5 / S1 | | |

## 7. Wake word and VAD

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| English embedding transfers to the Russian phrase | unproven | S6 | | |
| FAR, KWS alone | unknown | S6 | | |
| FAR, VAD-gated KWS | unknown | S6 | | |
| FAR, KWS + ASR verification | gate ≤ 0.5/h; target ≤ 0.2/h | S6 | | |
| FRR at 0.5 m | gate ≤ 10% | S6 | | |
| FRR at 1.5 m | gate ≤ 10% | S6 | | |
| FRR at 3 m | unknown | S6 | | |
| Detection latency including verification | ≤ 600 ms target | S6 | | |
| Detector CPU on the M5 | < 5% of one core (≈ 3% published on unspecified hardware) | S6 | | |
| Detector + VAD RSS | < 0.2 GB | S6 | | |
| Energy of continuous detection | unknown | S6 | | |
| Energy saved by VAD gating | little | S6 | | |
| Recorder drop-outs with detector enabled | zero | S6 / S2 | | |
| Hours of negative audio evaluated | ≥ 6 h for the gate, ≥ 30 h for the target | S6 | | |
| Number of real positive recordings | 50–200 | S6 | | |
| Microphone available with screen locked | unknown | S6 | | |

## 8. Capture and desktop

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| Zoom PIDs that emit meeting audio | unknown | S2 | | |
| Student's own voice present in the system track | expected no | S2 | | |
| Dropped or zeroed buffers in a 60-minute recording | zero | S2 | | |
| Zero-buffer tap events on device change (macOS 26.5.1) | unknown | S2 | | |
| Clock drift between tracks | unknown (50 ppm → 0.27 s per 90 min, illustrative) | S2 | | |
| Residual misalignment after correction | < 20 ms target | S2 | | |
| Audio lost on `kill -9` | < 5 s target | S2 | | |
| Teacher bleed removed from mic track (speakers) | unknown | S2 | | |
| Permissions persist across rebuilds with a development certificate | expected yes | S2 | | |
| Re-authorisation prompt interval for taps / picker on macOS 26 | unknown | S2 | | |
| Native panel idle memory | lowest of the options, not measured | S2 / S7 | | |
| Panel stays above full-screen Zoom on both displays | expected yes | S2 | | |

## 9. Knowledge layer

| Quantity | Estimate [E] | Spike | Measured | Date |
|---|---|---|---|---|
| Embedder footprint | part of the 0.8–1.2 GB row | S7 | | |
| Vault note round-trip with Obsidian open, no data loss | expected with safe-write protocol | Phase 1 | | |
| Retrieval quality on queries from your own vault | not estimated | Phase 7 | | |

## 10. Gate summary

| Spike | Gate | Result | Date |
|---|---|---|---|
| S1 LLM | ≥ 20 tok/s decode, ≤ 11 GB peak | | |
| S1b GigaChat 4 | report only | | |
| S2 Capture | no lost audio; drift correctable to < 20 ms | | |
| S3 ASR | best model ≤ 10% WER on your audio | | |
| S4 OCR | Vision CER ≤ 3% on printed Russian | | |
| S5 TTS | ≥ 98% word stress | | |
| S6 Wake word | KWS + ASR verification ≤ 0.5 FA/h at ≤ 10% FRR | | |
| S7 Concurrency | no swap during class; no red memory pressure in batch | | |
