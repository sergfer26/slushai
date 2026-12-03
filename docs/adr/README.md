# Architecture Decision Records

Each record captures one decision: its context, the alternatives rejected, the
consequences, and the evidence behind it. The plan as a whole was approved on
2026-12-03. Decisions that depend on a Phase 0 measurement are marked
**provisional** and name the spike gate that confirms or overturns them.

Evidence tags used throughout:

- **[M]** measured on the target machine (MacBook Pro M5, 24 GB, macOS 26.5.1)
- **[P]** primary source or published benchmark
- **[C]** community report
- **[E]** estimate or extrapolation, not yet measured

| ADR | Decision | Status | Confirmed by |
|---|---|---|---|
| [0001](0001-local-first-opt-in-external.md) | Local-first execution; external services opt-in only | Accepted | — |
| [0002](0002-swift-shell-python-engine.md) | Native Swift shell + Python ML engine | Accepted | — |
| [0003](0003-primary-llm.md) | GigaChat 3.1 Lightning as primary LLM; GigaChat 4 37B as tracked target | Accepted — provisional | S1, S1b |
| [0004](0004-llama-cpp-runtime.md) | llama.cpp `llama-server` as LLM runtime | Accepted — provisional | S1 |
| [0005](0005-core-audio-taps-separate-mic.md) | Core Audio process tap + separate microphone capture, no voice processing | Accepted | — (validated in S2) |
| [0006](0006-asr-selection-method.md) | ASR chosen by benchmark on the user's own audio | Accepted — provisional | S3 |
| [0007](0007-apple-vision-ocr.md) | Apple Vision as primary OCR | Accepted — provisional | S4 |
| [0008](0008-silero-tts-explicit-stress.md) | Silero TTS fed explicit stress marks | Accepted — provisional | S5 |
| [0009](0009-wake-word-pipeline.md) | Custom keyword model + ASR verification | Accepted — provisional | S6 |
| [0010](0010-markdown-truth-sqlite-index.md) | Markdown vault as source of truth; SQLite index derived | Accepted | — |
| [0011](0011-atlaskv-not-adopted-graph-port.md) | AtlasKV not adopted; `KnowledgeGraphPort` instead | Accepted | — |
| [0012](0012-deterministic-lexicon-before-llm.md) | Deterministic lexicon data before the LLM | Accepted | — |
| [0013](0013-raw-store-and-provenance.md) | Raw store separate from the vault, with provenance | Accepted | — |

## Conventions

- File name: `NNNN-short-slug.md`, numbered in order of creation.
- A decision is never edited to reverse it. Write a new ADR and mark the old one
  `Superseded by NNNN`.
- When a provisional ADR's spike completes, update its status to `Accepted` (or
  supersede it) and link the row in
  [`../02-feasibility/measurements.md`](../02-feasibility/measurements.md).
