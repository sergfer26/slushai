# Implementation Roadmap

Evidence-based and gated: a phase starts only when the phases it depends on have met
their acceptance criteria, and the owner has approved moving on.

## Changes from the original proposal, and why

| Change | Reason |
|---|---|
| Visual context (screenshots, OCR) before AI processing | It is cheap with Apple Vision and its output is an input to summarisation |
| Voice activation after interactive learning | Spoken commands need ASR + LLM + TTS first; the wake word only replaces a hotkey as the trigger, and it is the highest-uncertainty component |
| Hotkey push-to-talk introduced in the interactive phase | Delivers voice commands without waiting for the wake word |
| Wake-word data collection starts in Phase 0 | Training needs the user's recordings and many hours of negative audio, which accumulate with every class |
| AtlasKV removed as a component | It is a research method tied to one model, not a store (ADR 0011) |

```mermaid
flowchart LR
  P0["0 Feasibility"] --> P1["1 Foundation"] --> P2["2 Audio + ASR"] --> P4["4 AI processing"] --> P5["5 Interactive learning"] --> P6["6 Voice activation"]
  P1 --> P3["3 Visual context"] --> P4
  P5 --> P7["7 Knowledge evolution"]
```

---

## Phase 0 — Technical feasibility

- **Objective:** replace every estimate in the feasibility report with a measurement on
  the target machine, and confirm or overturn the provisional decisions.
- **Dependencies:** plan approval (given 2026-12-03); from the owner: one recorded class
  with 10 minutes hand-labelled, 50–200 wake-phrase recordings, the phrase itself.
- **Work:** spikes S1–S7 as specified in [benchmarks/](benchmarks/).
- **Risks:** GigaChat 3.1 Lightning too weak for grammar explanations; system-audio tap
  unreliable across device changes; no ASR model reaches 10% WER on learner Russian;
  Russian wake word does not train well on an English-trained embedding.
- **Deliverables:** `spikes/` code; filled
  [measurements](02-feasibility/measurements.md); updated ADR statuses; a go/no-go note
  per provisional decision.
- **Acceptance criteria:** all gates below pass, or a failed gate has an approved
  alternative.

| Spike | Gate |
|---|---|
| S1 LLM | ≥ 20 tok/s decode and ≤ 11 GB peak for the chosen model; 100% schema-valid output |
| S1b GigaChat 4 | Report only (loads? tok/s? swap?) — time-boxed to one day |
| S2 Capture | 60 min, no lost audio through device switches; drift correctable to < 20 ms |
| S3 ASR | Best model ≤ 10% WER on the owner's audio |
| S4 OCR | Apple Vision ≤ 3% CER on printed Russian |
| S5 TTS | ≥ 98% word-stress accuracy |
| S6 Wake word | KWS + verification reaches ≤ 0.5 FA/h at ≤ 10% FRR |
| S7 Concurrency | No swap during a simulated class; no red memory pressure in batch |

- **Testing:** each spike reproduces its result table from raw logs with one command.

---

## Phase 1 — Architecture and application foundation

- **Objective:** a running skeleton: the panel, the engine, the stores, and the vault,
  with no ML features yet.
- **Dependencies:** Phase 0 gates S2 (capture approach) and S7 (process model) at least.
- **Scope:** signed Swift app with non-activating floating panel, menu-bar item, global
  hotkeys; engine supervisor and JSON-RPC over a Unix socket; composition root and
  configuration; raw store and manifests; vault writer with owned regions and atomic
  writes; file watcher; SQLite index with morphology-aware full-text search; in-app
  knowledge browser and search; settings including voice-activation controls (present
  but inert); permission status screen.
- **Risks:** panel behaviour over full-screen apps and across Spaces; permission grants
  not persisting across builds; Obsidian merge behaviour on external writes.
- **Deliverables:** app + engine skeleton; port definitions with contract test suites;
  schema v1; vault with seeded example notes; developer setup doc.
- **Acceptance criteria:**
  - Panel stays visible on both displays, over full-screen Zoom, on every Space, and
    does not take focus.
  - Killing the engine leads to automatic restart within 5 s and a visible degraded state.
  - 100 alternating edits (app and Obsidian) on the same notes lose no user text.
  - Deleting the index and rebuilding yields identical search results.
  - Zero outbound network connections.
- **Testing:** domain unit tests; vault round-trip and conflict tests; index rebuild
  equivalence; UI checks on two displays; privacy egress test.

---

## Phase 2 — Audio capture and transcription

- **Objective:** reliable two-track class recording and bilingual transcripts.
- **Dependencies:** Phase 1; S2 and S3 results.
- **Scope:** Zoom process tap + microphone capture; CAF chunk writer; sync log; device
  change handling; zero-buffer watchdog and tap rebuild; crash recovery; pause/resume;
  levels UI; offline alignment and drift correction; bleed reduction when speakers were
  used; ASR adapter(s); merged, speaker-labelled transcript; session persistence.
- **Risks:** silent-zero tap bug on macOS 26; Bluetooth sample-rate switches; clock drift;
  code-switching errors; accented speech.
- **Deliverables:** capture module; `ASRPort` adapter chosen by S3 plus one alternate;
  transcript viewer; recovery flow.
- **Acceptance criteria:**
  - 90-minute real class recorded with zero lost buffers.
  - AirPods connect and disconnect mid-session handled with a logged gap ≤ 1 s.
  - `kill -9` mid-session loses < 5 s after recovery.
  - Tracks aligned within 20 ms end to end.
  - WER on the labelled excerpt within 1 point of the S3 figure.
  - Denied system-audio permission is detected and reported, not recorded as silence.
- **Testing:** 3-hour soak; scripted device-switch matrix; failure injection (kill, disk
  full, engine down); golden-set ASR regression with pinned model revision.

---

## Phase 3 — Visual context

- **Objective:** screenshots with OCR tied to the session timeline.
- **Dependencies:** Phase 1 (can run in parallel with Phase 2); S4 result.
- **Scope:** system picker capture; hotkey; metadata; Apple Vision OCR with block
  structure; timeline association; downscaled vault copies; de-duplication of repeated
  slides.
- **Risks:** stress marks dropped by OCR; mixed-script confusions; recurring permission
  prompts.
- **Deliverables:** `ScreenshotPort`, Vision `OCRPort` adapter, timeline view.
- **Acceptance criteria:** screenshot + OCR stored and visible in < 2 s; CER on the S4
  set unchanged; each screenshot linked to a transcript position; no capture without an
  explicit user action.
- **Testing:** OCR golden set; multi-display and Retina scale checks; permission-denied path.

---

## Phase 4 — AI processing

- **Objective:** turn a recorded class into a session note, takeaways and vocabulary.
- **Dependencies:** Phases 2 and 3; S1 result.
- **Scope:** `llama-server` adapter and lifecycle; model scheduler; context assembly;
  map-reduce summarisation; vocabulary and grammar extraction; schema-constrained
  output; lexicon enrichment; vault writing; run provenance; corrections; optional
  external reviewer (off by default).
- **Risks:** output quality of a 10B model; hallucinated vocabulary or wrong glosses;
  long prefill times; memory contention between ASR and LLM.
- **Deliverables:** `SessionPipeline`; prompt and schema library with versions;
  evaluation set built from the owner's corrected sessions; reviewer adapter.
- **Acceptance criteria:**
  - 100% of pipeline runs produce schema-valid output (after at most one retry).
  - Summary of a 90-minute class in < 10 min; whole pipeline < 15 min.
  - Peak memory within budget; no swap growth.
  - Every vault artefact traceable to a `ProcessingRun`.
  - With the reviewer disabled: zero outbound connections; enabled: nothing sent
    without a per-item approval.
- **Testing:** schema validation; golden-set regression on summaries (rubric-scored);
  prompt-injection cases in transcripts and OCR; resume-after-crash for every job.

---

## Phase 5 — Interactive learning

- **Objective:** dictionary, examples and pronunciation, by typing or push-to-talk.
- **Dependencies:** Phase 4; S5 result.
- **Scope:** `LexiconPort` adapters (pymorphy3, OpenRussian, Kaikki); language
  detection; entry assembly with source tagging; stress resolution; `TTSPort` adapters
  (Russian and Spanish); example generation with form validation; saving to the vault;
  hotkey push-to-talk; short-utterance ASR; intent routing for the six initial intents.
- **Risks:** homograph stress; lexicon gaps for rare words; Spanish TTS quality; intent
  errors on code-switched commands.
- **Deliverables:** dictionary and example UI; voice command path without wake word;
  vocabulary Base view in the vault.
- **Acceptance criteria:**
  - Lookup < 3 s warm, audio < 1 s after.
  - ≥ 98% stress accuracy on the 200-word list; homograph cases shown as ambiguous
    rather than guessed silently.
  - Generated examples use the target lemma in a form the lexicon accepts, ≥ 95% first try.
  - ≥ 90% intent accuracy on a 100-command test set (ru and es).
- **Testing:** lexicon contract tests; TTS golden audio (stress positions checked from
  alignment); command set regression.

---

## Phase 6 — Voice activation

- **Objective:** hands-free activation with a custom Russian wake phrase.
- **Dependencies:** Phase 5; S6 result; accumulated class recordings as negatives.
- **Scope:** microphone fan-out; ring buffer; KWS runtime in the app; verification via
  short ASR; chime and visual state; VAD endpointing; threshold and microphone
  settings; diagnostics and false-activation reporting; optional per-user verifier;
  retraining loop from reported errors.
- **Risks:** false accepts during class; accent-driven false rejects; energy use;
  interference with the recorder.
- **Deliverables:** `WakeWordPort` implementation; trained model with its data card;
  benchmark report; settings UI now functional.
- **Acceptance criteria:**
  - ≤ 0.2 false accepts per hour over ≥ 30 hours including the owner's classes.
  - FRR ≤ 10% at 0.5 m and 1.5 m.
  - Latency ≤ 600 ms from phrase end to chime.
  - ≤ 5% of one efficiency core while listening.
  - Zero recorder buffer losses with voice activation on during a 90-minute session.
  - Off means off: no open input stream when disabled and not recording.
- **Testing:** the S6 protocol as a regression suite; privacy tests for retention;
  long-run energy measurement.

---

## Phase 7 — Knowledge evolution

- **Objective:** better retrieval and relationships over an accumulated vault.
- **Dependencies:** Phase 5, and enough real data to measure on.
- **Scope:** embeddings and semantic search; hybrid ranking; graph traversal over typed
  links; "ask about my classes" with retrieval; spaced-repetition scheduling (FSRS);
  heavier OCR fallback; re-evaluation of graph back ends and of the LLM choice
  (including GigaChat 4 if runtime support has landed).
- **Risks:** retrieval quality on morphology-rich queries; embedding model memory;
  scope creep.
- **Deliverables:** `IndexPort` semantic adapter; `KnowledgeGraphPort` traversal;
  review UI; an evaluation set of real queries with relevant notes.
- **Acceptance criteria:** measurable gain over full-text baseline on the owner's query
  set (recall@10); retrieval answers cite their source notes; review scheduling
  reproducible from the stored review log.
- **Testing:** retrieval evaluation harness; rebuild equivalence including vectors.

---

## Standing rules across phases

- A new model or back end enters through a port and its contract tests.
- Every phase ends with updated ADRs, risk register, and measurements.
- Nothing is sent off the machine by default — the egress test runs in every phase.
