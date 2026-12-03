# Test strategy

Slushai is a signed Swift app (panel, capture, wake word, engine supervisor) plus a
Python engine (orchestration, models, vault, index) talking over a Unix socket. See
[03-architecture/overview.md](03-architecture/overview.md) and the ports in
[03-architecture/interfaces.md](03-architecture/interfaces.md).

This document covers testing of the application (Phase 1 onwards). Phase 0 measurement
protocols are in [benchmarks/](benchmarks/README.md); several of their datasets become
regression sets here.

## Principles

1. **The domain is pure and tested without models.** Anything that needs a model, a
   microphone or the file system is behind a port and tested separately.
2. **Every adapter of a port passes the same contract suite**, so models and back ends
   can be swapped (a core requirement) without rewriting tests.
3. **Model outputs are tested as regressions against pinned versions**, not as
   correctness proofs. Quality thresholds come from Phase 0 measurements.
4. **Tests that need private recordings run only locally**; the repository holds
   manifests and hashes, never the recordings.
5. **Privacy properties are tested, not assumed** — including "no network egress" and
   "microphone released when voice activation is off".
6. **Fast tests run on every change; slow tests run on a schedule or before a phase is
   accepted.** No test downloads a model implicitly.

## Test levels

| Level | Scope | Needs models | Needs hardware | When |
|---|---|---|---|---|
| L1 Unit | Pure domain and application services (Python); view models and pure logic (Swift) | No | No | Every change |
| L2 Contract | Each adapter against its port's contract suite | Fakes: no; real adapters: yes | Some | Every change (fakes); nightly/on demand (real) |
| L3 Golden-set regression | ASR, OCR, LLM, TTS, stress, wake word outputs against pinned references | Yes | No | On model/prompt/runtime change; before phase acceptance |
| L4 Integration | Engine pipeline end to end from recorded inputs; Swift ↔ engine JSON-RPC | Small or fake | No | Every change (fake models); on demand (real) |
| L5 Vault round-trip | Markdown writer, index, concurrent edits | No | No | Every change |
| L6 Capture soak | Recorder for long sessions with device changes | No | Yes | Before Phase 2 acceptance; after OS updates |
| L7 Failure injection | Crashes, kills, disk full, permission loss | Fakes | Partly | Before phase acceptance |
| L8 Privacy and security | Network egress, socket permissions, microphone lifecycle, data retention | Yes | Yes | Before phase acceptance; after dependency updates |
| L9 Performance budget | Memory, latency and throughput budgets from Phase 0 | Yes | Yes | Before phase acceptance |
| L10 Manual acceptance | User-story acceptance criteria that need a human | Yes | Yes | Phase acceptance |

Tooling: `pytest` (+ `hypothesis` for property tests, `jsonschema` for schemas) for the
engine; Swift Testing / XCTest for the app. Both test suites run from one top-level
command documented in `AGENTS.md`.

## L1 — Unit tests on the pure domain

The domain layer (Session, Track, TranscriptSegment, Screenshot, OcrBlock, Summary,
VocabularyEntry, GrammarNote, ExampleSentence, ProcessingRun) has no I/O.

- **Invariants:** stable identifiers (ULIDs) never change; a transcript segment's time
  range lies within its track; a vocabulary entry has exactly one lemma and a stress
  position within the word; a processing run always records model id, version,
  quantisation and parameters.
- **Property tests:** timeline merge of two tracks is order-preserving and idempotent;
  attaching OCR blocks to transcript positions by timestamp is stable under reordering
  of inputs; map-reduce chunking covers every token exactly once with the configured
  overlap; text normalisation (NFC, «ё» handling) is idempotent.
- **Job state machine:** `SessionStopped → Transcribe → AssembleContext → Summarise →
  ExtractVocabulary → WriteVault` — every state has defined transitions for success,
  failure and resume; no transition loses provenance.
- **Model scheduler policy** (pure logic): never plans batch ASR and LLM loaded
  together; unloads after idle; refuses a load that would exceed the configured budget.
- **Swift:** panel state reducers, recording state machine (idle / recording / paused /
  recovering), sync-log arithmetic (host time ↔ sample index), ring-buffer read/write
  indices under wrap-around, wake-word refractory and trigger logic with synthetic
  score streams.

## L2 — Contract tests for ports

Each port has one contract suite, parameterised over its adapters. A fake adapter for
every port lives in the test tree and must pass the same suite; it is what L1 and L4 use.

| Port | Contract (every adapter must satisfy) |
|---|---|
| `LLMPort` | Returns output valid against the supplied JSON schema or a typed error; honours max tokens and cancellation; reports token counts and timings; identical request + seed + temperature 0 → identical output; load/unload are idempotent and unload frees memory |
| `ASRPort` | Accepts 16 kHz mono PCM; returns segments with monotonic, non-overlapping timestamps within the audio duration; language tag per segment from the allowed set; empty or silent audio → empty result, not an error and not invented text; handles a 90-minute file |
| `OCRPort` | Returns blocks with text and bounding boxes inside the image bounds; reading order index is a permutation; blank image → no blocks; Cyrillic and Latin both returned in their own script |
| `TTSPort` | Returns audio at the declared sample rate; duration > 0 for non-empty text; accepts text with explicit stress marks; rejects unsupported language with a typed error |
| `StressPort` | Output equals input when stress marks are stripped; at most one stress per word; words given with a mark are left unchanged |
| `LexiconPort` | Lookup of a known form returns lemma, part of speech and paradigm; unknown word returns "not found", never a guess; results carry source and licence |
| `WakeWordPort` | Consumes fixed-size frames; emits a score per frame in [0, 1]; stop() halts consumption within one frame; no file writes |
| `VADPort` | Frame-wise probability in [0, 1]; silence fixture → inactive; speech fixture → active |
| `KnowledgePort` | Write-then-read returns the same entity; writes are atomic; never modifies bytes outside regions it owns; identifiers survive file rename |
| `KnowledgeGraphPort` | Edges derived from wikilinks; neighbours query is symmetric where the relation is; deleting a note removes its edges |
| `IndexPort` | Rebuild from the vault alone reproduces the same query results; incremental update equals full rebuild |
| `ReviewerPort` | Disabled by default; never called without an explicit per-item approval token; payload equals the previewed payload byte for byte |
| `AudioCapturePort` (Swift) | Delivers buffers with host-time stamps; reports device changes; start/stop idempotent; fake adapter replays files |
| `ScreenshotPort` (Swift) | Returns image at pixel resolution plus window metadata; cancellation by the user is a normal outcome |

Real adapters run the same suites with the real model or API; those runs are tagged
slow and require the model to be present locally.

## L3 — Golden-set regression tests

Purpose: detect when a change of model, quantisation, runtime version, prompt or
normalisation makes outputs worse. Each golden set has a manifest (item hashes), a
pinned configuration (model revision and SHA-256, runtime commit, parameters, seed) and
stored reference metrics.

| Component | Golden set | Assertion |
|---|---|---|
| ASR | The hand-labelled class excerpt from [S3](benchmarks/s3-asr.md) (local only) + 100 public utterances per language | WER per track and per language not worse than the stored value by more than 1 point absolute; hallucinated words on the silence set ≤ stored value |
| OCR | The 30 screenshots (local) + the synthetic control set from [S4](benchmarks/s4-ocr.md) (in repo) | CER not worse than stored + 0.5 point; look-alike confusion rate not worse; synthetic set must be exact where it was exact |
| LLM | Task set T30 from [S1](benchmarks/s1-llm.md) (in repo) | 100% schema-valid; required inflected forms confirmed by pymorphy3 at the stored rate or better; a small set of exact-answer items (translations of unambiguous words) unchanged; free-text items compared by a rubric checklist, flagged for human review on change, not auto-failed |
| Stress | W200 and S30 from [S5](benchmarks/s5-tts.md) (in repo) | Text-level stress accuracy ≥ stored value; homograph accuracy ≥ stored value |
| TTS | 20 words with marked stress | Audio non-empty, duration within ±20% of stored; acoustic stress check (longest/loudest vowel is the marked one) passes at the stored rate |
| Wake word | Held-out positives and a fixed 6-hour negative subset from [S6](benchmarks/s6-wake-word.md) (local) | Misses ≤ stored count + 2; false accepts ≤ stored count + 1 at the operating threshold |

Rules:

- Because generation is not perfectly deterministic across runtime versions, LLM
  assertions are on properties (schema, forms, checklist), not on exact strings, except
  for the designated exact-answer items.
- Updating a golden reference is a deliberate, reviewed change that states why outputs
  moved and which measurement justifies it.
- A model upgrade is accepted only with its golden-set diff attached.
- The synthetic OCR set is re-run after every macOS update (Vision changes with the OS).

## Schema validation of LLM outputs

- Every LLM task has a versioned JSON schema in the repository (summary, takeaways,
  vocabulary items, dictionary entry, example sentence, intent).
- Decoding is schema-constrained at the runtime; the engine **also** validates every
  output before use. A validation failure triggers one retry with the error, then a
  typed failure recorded in the processing run — never a silent partial write.
- Tests: schema files are themselves validated; fixtures of malformed outputs
  (truncated JSON, wrong enum, extra fields, Latin text in a Cyrillic field) exercise
  the failure path; a property test checks that any schema-valid object round-trips to
  Markdown and back without loss.
- Semantic validators beyond schema: example sentence contains a form of the selected
  lemma (pymorphy3); stress position refers to a vowel; translation language matches
  the requested language (script check).

## L5 — Vault round-trip and concurrent edits

The vault is the source of truth and Obsidian may have it open.

- **Round-trip:** entity → Markdown (flat YAML properties, wikilinks) → parse → equal
  entity, for every entity type; property test over generated entities including
  Cyrillic, combining stress marks, quotes and colons in YAML values.
- **Ownership:** given a note containing user prose around an app-owned fenced region,
  an app update changes only bytes inside the region.
- **Atomicity:** kill the writer at random points (fault-injected file layer); the note
  on disk is always either the old or the new version, never a mixture; no stray
  temporary files after recovery.
- **External modification:** simulate Obsidian-style edits between the app's read and
  write (changed mtime and hash): the app must detect, re-merge or write a sibling
  conflict copy, and never overwrite the external edit.
- **Rename and move:** rename a note file externally; the index still resolves it by
  its frontmatter `id`; links are re-derived.
- **Delete:** delete a note externally; the index drops it and its edges; raw data is
  untouched.
- **Watcher:** a burst of file events (save storms, sync tools) is debounced; the app's
  own writes are recognised by hash and do not trigger re-indexing loops.
- **Rebuild equivalence:** delete the SQLite index; rebuild from the vault; a fixed
  query set returns identical results.
- **Manual check with real Obsidian** (L10): with the note open in Obsidian's editor,
  let the app update its region; confirm Obsidian shows the change and no text is lost.
  Community reports of unreliable external-change merging [C] make this check mandatory
  for Phase 1 acceptance.

## L6 — Capture soak tests

Run on the real machine with the real recorder; based on [S2](benchmarks/s2-capture.md).

- 90-minute two-track recording during a Zoom call with a known stimulus: zero lost
  samples, zero unexplained zero-buffer runs, tracks aligned within 20 ms after
  correction.
- Scripted device changes mid-session (AirPods connect/disconnect, input switch,
  sample-rate change, display sleep/wake): each detected, recovered, and logged with
  the correct gap duration.
- Pause/resume cycles; start a session with voice activation on, toggle it during
  recording, confirm the microphone track is unaffected.
- Long idle with voice activation on (4 h): no growth in footprint, no CPU creep.
- Re-run after every macOS update and Zoom major update.

## L7 — Failure injection and crash recovery

| Injected failure | Expected behaviour |
|---|---|
| `kill -9` of the app while recording | On relaunch, the session is offered for recovery; < 5 s of audio lost; CAF chunks readable |
| `kill -9` of the engine at any pipeline stage | Supervisor restarts it; the job table resumes from the last completed stage; no duplicate notes |
| `llama-server` crash or hang mid-generation | Typed error, one retry, then job marked failed with provenance; engine stays up |
| Engine not responding to health checks | Supervisor restarts with back-off; UI shows degraded state; recording continues |
| System audio permission revoked mid-session | Zero-buffer watchdog fires; user is told; microphone track continues |
| Microphone permission denied | Recording of the system track still possible; clear status in UI |
| Disk full during recording | Recording stops cleanly with what was written; user is told; no corrupt chunk |
| Power loss (simulated by kill of both processes) | Same guarantees as the two kill cases together |
| Corrupt or missing model file | Typed error naming the file and expected hash; no crash loop |
| Vault directory missing or read-only | Curated writes are queued in the raw store; nothing is lost; user is told |
| Malformed message on the Unix socket | Rejected with an error; neither side crashes |
| Clock change / sleep during session | Sync log uses host time; alignment unaffected or gap logged |

## L8 — Privacy and security tests

- **No network egress.** Run the engine and the model server under a sandbox profile
  that denies all network access (`sandbox-exec` deny-network, or an equivalent
  per-process firewall rule) and execute the full L4 pipeline: it must pass. In
  addition, a test monitors sockets opened by the process tree (`lsof -i`,
  `nettop`) during a full session and asserts none other than the Unix domain socket.
- **Dependency telemetry off.** Environment is asserted to disable model-hub access and
  telemetry (for example offline mode for Hugging Face libraries); a test fails if a
  library attempts DNS resolution.
- **Socket permissions.** The Unix socket lives in a user-only directory with mode
  0600; a second user account cannot connect.
- **External reviewer.** With default settings, any call path to `ReviewerPort` raises;
  with it enabled, a call without an approval token raises; the payload sent equals the
  payload previewed.
- **Wake-word audio is not persisted.** With diagnostics off, run the detector for 30
  minutes and assert that no audio file is created or grows anywhere under the app's
  directories; the ring buffer exists only in memory.
- **Microphone lifecycle.** Voice activation off and no recording → no input stream is
  open (the system recording indicator is off; the app's audio unit is stopped).
  Voice activation off during recording → detector consumes no frames, recording
  continues.
- **Voice commands** are stored only when the setting is on or a recording session is
  active.
- **Data location.** Raw data is written only under the app's support directory;
  curated notes only under the configured vault; nothing under temporary directories
  survives a session.
- **Secrets.** No credentials in the repository or logs; logs contain no transcript
  text at default log level.
- **Signing.** The app bundle is signed with a stable identity; a test checks that the
  capture code lives in the signed app and the Python engine never requests microphone
  or screen access.

## L9 — Performance budgets

Budgets are set from Phase 0 results ([measurements.md](02-feasibility/measurements.md))
and enforced as tests that fail on regression beyond a tolerance (default 15%).

| Budget | Source |
|---|---|
| LLM peak footprint, decode tok/s | S1 |
| ASR RTF and footprint | S3 |
| Screenshot + OCR latency | S4 |
| TTS time to first audio | S5 |
| Wake-word CPU per second of audio, footprint | S6 |
| No swap in class scenario; batch time for 90 min | S7 |
| App idle footprint and CPU | measured at Phase 1 acceptance |

## Test data management

- **In the repository:** synthetic fixtures, public-domain or self-written text, task
  set T30, W200/S30, the synthetic OCR set, JSON schemas, manifests with hashes.
- **Local only (`~/Library/Application Support/Slushai/testdata/`):** class recordings,
  screenshots, your voice samples, reference transcripts. Tests that need them are
  skipped with an explicit message when they are absent.
- **Public datasets** are fetched by an explicit command, never during a test run.
- Fixtures containing speech from other people (your teacher) are never committed.

## Definition of done for a change

1. L1, L2 (fakes), L4 (fake models), L5 and schema tests pass.
2. If the change touches a model, prompt, runtime version or normalisation: the
   relevant L3 golden set has been run and its diff is attached.
3. If the change touches capture, wake word or the supervisor: the relevant L6/L7
   scenario has been run on the machine.
4. If the change adds a dependency: L8 egress test re-run; licence recorded.

## Per-phase test requirements

Phases as in [07-roadmap.md](07-roadmap.md).

| Phase | Must exist and pass before the phase is accepted |
|---|---|
| **0 Feasibility spikes** | No application tests. Each spike has a script reproducing its table from raw logs; gates in [benchmarks/](benchmarks/README.md) evaluated as written |
| **1 Foundation** | L1 for domain and job state machine; L2 contract suites with fakes for all ports; L4 Swift ↔ engine JSON-RPC including malformed messages; L5 complete; L7 engine-kill → auto-restart; L8 socket permissions and no-egress harness in place; L10: panel visible on both displays and over full-screen Zoom, vault note round-trips with Obsidian open without data loss |
| **2 Audio + ASR** | L2 `AudioCapturePort` and `ASRPort` (real adapters); L3 ASR golden set meets the Phase 0 figure; L6 complete (90 min, zero dropped buffers, AirPods connect/disconnect survived, alignment within 20 ms); L7 `kill -9` mid-session loses < 5 s, permission revocation, disk full; L8 microphone lifecycle |
| **3 Visual context** | L2 `ScreenshotPort` and `OCRPort`; L3 OCR golden set; L4 screenshot → OCR → stored and linked to transcript position in < 2 s; L7 user cancels picker, permission denied; L8 screenshots stored only in the raw store |
| **4 AI processing** | L2 `LLMPort` (real adapter); schema validation suite with 100% valid outputs over the golden set; L3 LLM golden set; L4 full pipeline from recorded inputs to vault notes, resumable after engine kill at each stage; L9 summary of a 90-minute class in < 10 min, scheduler never loads ASR and LLM together; provenance present on every processing run; L8 reviewer disabled-by-default and approval tests |
| **5 Interactive learning** | L2 `TTSPort`, `StressPort`, `LexiconPort`; L3 stress set ≥ 98% on the 200-word list, TTS acoustic check; semantic validators (example uses a valid form of the lemma); L9 dictionary answer < 3 s warm; L4 hotkey push-to-talk command path with recorded commands in Russian and Spanish; L8 voice-command retention setting |
| **6 Voice activation** | L2 `WakeWordPort`, `VADPort`; L3 wake-word golden set; S6 protocol re-run on the shipped model: ≤ 0.2 FA/h over ≥ 30 h including your classes, FRR ≤ 10% at 0.5 m and 1.5 m; L6 recorder shows no dropped buffers with activation on; L8 no persisted wake-word audio, microphone released when off, visible status; L9 detector CPU and footprint budget; L10 sensitivity control and diagnostics behave as described |
| **7 Knowledge evolution** | L2 `IndexPort` and `KnowledgeGraphPort` with vector and graph queries; retrieval quality on a query set drawn from your own vault (recall@k and ranking against your relevance marks) not worse than the lexical baseline; rebuild equivalence including embeddings; FSRS scheduling unit tests against the reference implementation; L8 embeddings computed locally |

## What is deliberately not automated

- Naturalness of TTS voices and usefulness of explanations — judged by you.
- Real Obsidian UI behaviour — manual check per release of Obsidian that matters.
- macOS permission prompts — exercised manually on a clean user account when the
  signing identity or bundle identifier changes.
