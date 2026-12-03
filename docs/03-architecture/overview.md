# System Architecture — Overview

Status: approved 2026-12-03. Decisions are recorded in [../adr/](../adr/).

## 1. Shape

Slushai is two cooperating processes on one machine, structured as a hexagonal
(ports-and-adapters) system around a pure domain model.

```mermaid
flowchart LR
  subgraph APP["Slushai.app — Swift, signed"]
    UI["Floating panel · menu bar · hotkeys · knowledge browser"]
    CAP["Audio capture: Zoom tap + mic → CAF + sync log"]
    SHOT["Screenshot + Apple Vision OCR"]
    WAKE["Wake word: ring buffer → KWS (ONNX)"]
    SUP["Engine supervisor"]
  end
  subgraph ENG["slushai-engine — Python (uv), Unix socket only"]
    ORCH["Application services / orchestration"]
    ASR["ASRPort"]
    LLM["LLMPort → llama-server (child, loaded on demand)"]
    TTS["TTSPort + StressPort"]
    LING["LexiconPort: pymorphy3 · OpenRussian · Kaikki"]
    KN["KnowledgePort · KnowledgeGraphPort · IndexPort"]
    REV["ReviewerPort (external, off by default)"]
  end
  RAW[("Raw store")]
  VAULT[("Obsidian vault")]
  IDX[("SQLite index — rebuildable")]
  UI <--> SUP <-->|"JSON-RPC over Unix socket"| ORCH
  CAP --> RAW
  SHOT --> RAW
  WAKE -->|"trigger + buffered audio"| ORCH
  ORCH --> ASR & LLM & TTS & LING & KN & REV
  KN --> VAULT
  KN --> IDX
  ORCH --> RAW
  OBS["Obsidian"] <--> VAULT
```

## 2. Why two processes

| Concern | Swift app | Python engine |
|---|---|---|
| macOS permissions (microphone, system audio, screen) | Owns all of them; one signed identity | Never touches capture APIs |
| Must survive an ML crash | Yes: recording continues if the engine dies | Restarted by the supervisor |
| Ecosystem | AppKit/SwiftUI, Core Audio, ScreenCaptureKit, Vision | llama.cpp, ONNX, PyTorch, MLX, pymorphy3, SQLite |
| Memory profile | Small and constant | Large and bursty; models loaded on demand |

The rule that follows: **anything that must not be lost is written by the Swift app
before any model sees it.** Audio and screenshots land in the raw store first; the engine
only reads them. See ADR 0002.

## 3. Layers inside the engine

```mermaid
flowchart TB
  subgraph Interface["Inbound adapters"]
    RPC["JSON-RPC server (Unix socket)"]
    FSW["Vault file watcher"]
  end
  subgraph Application["Application services"]
    SP["SessionPipeline"]
    DS["DictionaryService"]
    VS["VoiceCommandService"]
    KS["KnowledgeService"]
    MS["ModelScheduler"]
    JQ["JobQueue (SQLite-backed)"]
  end
  subgraph Domain["Domain — pure, no I/O"]
    ENT["Session · Track · TranscriptSegment · Screenshot · OcrBlock · Summary · VocabularyEntry · GrammarNote · ExampleSentence · ProcessingRun"]
    POL["Policies: context assembly · language routing · entry validation · merge rules"]
  end
  subgraph Ports["Outbound ports"]
    P["LLM · ASR · OCR · TTS · Stress · VAD · Lexicon · Knowledge · KnowledgeGraph · Index · RawStore · Reviewer · Clock"]
  end
  subgraph Adapters["Outbound adapters"]
    AD["llama-server · Parakeet / GigaAM / Whisper · PaddleOCR-VL · Silero / Kokoro · RUAccent · Silero VAD · pymorphy3 + OpenRussian + Kaikki · Markdown vault · SQLite FTS5 + sqlite-vec · filesystem · Claude API"]
  end
  Interface --> Application --> Domain
  Application --> Ports
  Adapters -. implement .-> Ports
```

Dependencies point inward only. The domain imports nothing but the standard library.
Adapters are selected in one composition root from a configuration file, so replacing
GigaChat 3.1 Lightning with GigaChat 4, or Parakeet with GigaAM, is a config change plus
(at most) one new adapter.

## 4. Module boundaries (logical, not processes)

| # | Module | Lives in | Responsibility |
|---|---|---|---|
| 1 | Desktop UI | Swift | Panel, menu bar, hotkeys, browser, settings |
| 2 | Session management | Swift (recording lifecycle) + engine (pipeline) | Start/pause/stop, recovery; post-session job chain |
| 3 | Audio capture | Swift | Process tap, mic, CAF writer, sync log, watchdog |
| 4 | Voice activation | Swift | Toggle, mic fan-out, ring buffer, state indicator |
| 5 | VAD and wake word | Swift (KWS), engine (verification) | Detection, endpointing, verification |
| 6 | ASR | engine | Batch and short-utterance transcription |
| 7 | Screenshot capture | Swift | Picker, capture, metadata |
| 8 | OCR | Swift (Vision) / engine (fallback) | Text and layout extraction |
| 9 | LLM inference | engine → `llama-server` | Constrained generation |
| 10 | AI orchestration | engine | Pipelines, prompts, schemas, validation, scheduling |
| 11 | TTS | engine | Stress resolution and synthesis |
| 12 | Knowledge management | engine | Vault read/write, schemas, links |
| 13 | Persistent storage | engine + Swift | Raw store, index, job table |
| 14 | Dataset management | engine | Provenance, corrections, export of eval/fine-tuning sets |

## 5. Events and jobs

Workflows are event-driven inside the engine only — no broker, no microservices.

```mermaid
flowchart LR
  E1["SessionStopped"] --> J1["AlignTracks"] --> J2["Transcribe(track) ×2"] --> J3["MergeTranscript"]
  J3 --> J4["AssembleContext (+OCR)"] --> J5["Summarise (map-reduce)"] --> J6["ExtractVocabulary"]
  J6 --> J7["EnrichEntries (lexicon)"] --> J8["WriteVault"] --> J9["Reindex"]
```

Each job is a row in a SQLite table (`pending → running → done | failed`), idempotent,
keyed by session id and input hash. After a crash the queue resumes from the first
unfinished job. Jobs declare the model they need; the scheduler decides load order.

## 6. Memory policy (ModelScheduler)

The 24 GB budget is the binding constraint ([memory budget](../02-feasibility/memory-budget.md)).

| State | Loaded | Rule |
|---|---|---|
| Idle | nothing heavy | LLM and ASR unloaded after an idle timeout |
| Live class | capture, wake word (if enabled) | No model loads above a small ceiling; OCR via Vision only |
| Post-session batch | ASR, then LLM | Never both at once; ASR unloaded before the LLM loads |
| Interactive | LLM (+ TTS, small ASR for commands) | LLM kept warm while the panel is in use |

A request that would exceed the ceiling is queued, not attempted. The scheduler reads
actual footprint from the OS, not just declared sizes.

## 7. Context assembly

The LLM never receives images, and never the whole class in one prompt.

1. OCR blocks are de-duplicated (consecutive screenshots of the same slide collapse).
2. Each OCR block is anchored to the transcript at its capture timestamp.
3. The transcript is cut into ~4 k-token chunks at utterance boundaries.
4. Map: per-chunk structured notes. Reduce: session summary, takeaways, vocabulary.
5. Voice/“ask about this class” queries retrieve chunks through the index rather than
   loading the full transcript.

## 8. Storage

Three stores with different guarantees ([schemas](schemas.md)):

- **Raw store** (`~/Library/Application Support/Slushai/`): append-only originals and
  every model output with provenance. Never edited, only added to.
- **Vault** (`~/Documents/Slushai Vault/`): curated Markdown, the source of truth for
  knowledge, shared with Obsidian.
- **Index** (SQLite: FTS5 + sqlite-vec + link edges + job table): derived; can be deleted
  and rebuilt.

## 9. Cross-cutting

- **Privacy:** see [security and privacy](../04-security-privacy.md).
- **Observability:** structured local logs per process; per-job timing and memory; no
  telemetry leaves the machine.
- **Configuration:** one TOML file (adapters, model paths, thresholds), plus per-model
  manifests pinning revision and checksum.
- **Failure handling:** engine crash → supervisor restart with back-off, UI shows degraded
  state, recording unaffected; tap failure → watchdog rebuild and a logged gap marker.

## 10. Related

[Data flows](data-flows.md) · [Interfaces](interfaces.md) · [Schemas](schemas.md) ·
[ADRs](../adr/) · [Roadmap](../07-roadmap.md)
