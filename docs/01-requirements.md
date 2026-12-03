# Requirements

IDs are stable. "Phase" is the roadmap phase that delivers the requirement
([roadmap](07-roadmap.md)). Priority: M = must, S = should, C = could.

## 1. Functional requirements

### Sessions and audio
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-A1 | Start, pause, resume and stop a class session from the panel or a global hotkey | M | 2 |
| FR-A2 | Capture Zoom/system audio and microphone audio simultaneously as separate tracks | M | 2 |
| FR-A3 | Associate both tracks with one session id and a common time base | M | 2 |
| FR-A4 | Log (host time, sample index) per track so tracks can be aligned and drift corrected | M | 2 |
| FR-A5 | Detect and survive input/output device changes mid-session | M | 2 |
| FR-A6 | Detect capture interruptions (silent buffers, stalled callbacks) and recover automatically | M | 2 |
| FR-A7 | Recover a recording after an app or system crash, losing at most 5 s | M | 2 |
| FR-A8 | Store audio at the device's native rate without lossy processing; derive 16 kHz copies for models | M | 2 |
| FR-A9 | Reduce teacher-voice bleed in the microphone track when speakers are used | S | 2 |
| FR-A10 | Show recording state, elapsed time and input levels at all times during a session | M | 2 |

### Transcription
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-T1 | Transcribe each track with word- or segment-level timestamps | M | 2 |
| FR-T2 | Handle Russian and Spanish, including switches within a session | M | 2 |
| FR-T3 | Record language, confidence, model id and parameters per segment | M | 2 |
| FR-T4 | Merge both tracks into one time-ordered transcript labelled teacher / student | M | 2 |
| FR-T5 | Accept human corrections and keep both original and corrected text | S | 4 |

### Screenshots and OCR
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-S1 | Capture a user-selected window or display from the panel or a hotkey | M | 3 |
| FR-S2 | Preserve the original image, timestamp, window metadata and session id | M | 3 |
| FR-S3 | Extract Russian and Spanish text locally, keeping block structure where available | M | 3 |
| FR-S4 | Link each screenshot to the transcript position at capture time | M | 3 |
| FR-S5 | Fall back to a heavier OCR model on request for handwriting, tables or formulas | C | 7 |

### AI processing
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-L1 | Generate a session summary and key takeaways | M | 4 |
| FR-L2 | Extract vocabulary and grammar points with a reference to where they occurred | M | 4 |
| FR-L3 | Constrain all LLM output to a JSON schema and reject invalid output | M | 4 |
| FR-L4 | Assemble context from transcript and OCR text without sending images to the LLM | M | 4 |
| FR-L5 | Optionally send a selected output to an external reviewer after showing exactly what will be sent | C | 4 |
| FR-L6 | Record every LLM run (model, quantisation, prompt hash, parameters, output) | M | 4 |

### Dictionary, examples, pronunciation
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-D1 | Accept a word in Russian or Spanish and identify the language | M | 5 |
| FR-D2 | Return translation, meaning and usage | M | 5 |
| FR-D3 | For Russian: lemma, part of speech, gender, stress position, verb aspect and aspect partner, inflected forms | M | 5 |
| FR-D4 | Take FR-D3 fields from lexical resources; mark any field that came from the LLM | M | 5 |
| FR-D5 | Synthesize audio locally with the correct stress, and show the stressed form | M | 5 |
| FR-D6 | Generate an example sentence using the word in a grammatically valid form, with Spanish translation and optional explanation | M | 5 |
| FR-D7 | Save entries, examples and audio to the vault | M | 5 |

### Knowledge
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-K1 | Persist knowledge as Obsidian-compatible Markdown with explicit schemas and stable ids | M | 1 |
| FR-K2 | Browse, search and navigate the vault inside the app | M | 1 |
| FR-K3 | Operate on the same files as Obsidian with no second copy | M | 1 |
| FR-K4 | Detect external edits, re-index, and never overwrite user changes | M | 1 |
| FR-K5 | Full-text search aware of Russian morphology | M | 1 |
| FR-K6 | Semantic search and graph traversal over links | S | 7 |
| FR-K7 | Keep raw data separate from curated notes, linked by id | M | 1 |

### Voice activation and commands
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-V1 | Detect a configurable wake phrase locally while voice activation is enabled | M | 6 |
| FR-V2 | Enable/disable toggle with visible status; when disabled, the detector consumes no audio | M | 1 (control), 6 (function) |
| FR-V3 | Microphone selection, sensitivity threshold, permission status | M | 6 |
| FR-V4 | Audible or visual confirmation on activation | M | 6 |
| FR-V5 | Capture the following command, transcribe locally, resolve intent, answer in the panel and optionally by voice | M | 5 (hotkey), 6 (wake word) |
| FR-V6 | Supported intents: translate ru→es / es→ru, example sentence, pronounce, question about current class, short grammar explanation | M | 5 |
| FR-V7 | Diagnostics: activation log with scores; one-click "that was a false activation" | S | 6 |
| FR-V8 | Run independently of the LLM and without disturbing class recording | M | 6 |

### Interface
| ID | Requirement | Pri | Phase |
|---|---|---|---|
| FR-U1 | Compact floating window, always on top, visible over full-screen apps and on every Space | M | 1 |
| FR-U2 | Never take keyboard focus unless the user clicks into a text field | M | 1 |
| FR-U3 | Work across multiple displays; remember position per display arrangement | M | 1 |
| FR-U4 | Menu-bar item and global hotkeys for the main actions | M | 1 |

## 2. Non-functional requirements

| ID | Requirement | Target | Verified by |
|---|---|---|---|
| NFR-P1 | Privacy: no network egress in default configuration | 0 outbound connections | Privacy test, [test strategy](05-test-strategy.md) |
| NFR-P2 | Wake-word audio retention | RAM ring buffer only (≤ 3 s) unless diagnostics on | Code review + test |
| NFR-M1 | Memory during a live class (app + engine, no LLM loaded) | ≤ 1.5 GB | S7 |
| NFR-M2 | Peak memory of the LLM runtime | ≤ 11 GB | S1 |
| NFR-M3 | No swap growth during a class; no red memory pressure in batch | pass/fail | S7 |
| NFR-L1 | LLM decode throughput | ≥ 20 tok/s | S1 |
| NFR-L2 | Post-session processing of a 90-min class (ASR + LLM) | ≤ 15 min | Phase 4 |
| NFR-L3 | Dictionary lookup, warm | ≤ 3 s to text, ≤ 1 s more to audio | Phase 5 |
| NFR-L4 | Wake-word detection latency | ≤ 600 ms after phrase end | S6 |
| NFR-Q1 | ASR word error rate on the user's own class audio | ≤ 10% | S3 |
| NFR-Q2 | OCR character error rate on printed Russian | ≤ 3% | S4 |
| NFR-Q3 | Word-stress accuracy | ≥ 98% on a 200-word list | S5 |
| NFR-Q4 | Wake word | ≤ 0.2 false accepts/h, FRR ≤ 10% | S6, Phase 6 |
| NFR-R1 | Recording reliability | 0 lost buffers in 90 min; ≤ 5 s lost on crash | S2, Phase 2 |
| NFR-R2 | Track alignment | ≤ 20 ms after correction | S2 |
| NFR-E1 | Idle CPU with voice activation on | ≤ 5% of one efficiency core | S6 |
| NFR-X1 | Replaceability | Swapping any model = one new adapter, no domain change | Contract tests |
| NFR-X2 | Rebuildability | Index rebuilt from vault + raw store with identical search results | Test |
| NFR-D1 | Reproducibility | Every derived artefact traceable to inputs, model and parameters | Provenance audit |

## 3. User stories and acceptance criteria

**US-1 Record a class.** As a learner, I start a session before class and stop it after,
so the whole class is captured.
- Given Zoom is in a call, when I press Start, then both tracks record and the panel
  shows a timer and live levels.
- Given I connect AirPods mid-class, then recording continues and the event is logged.
- Given the app is killed, when I reopen it, then the session is offered for recovery
  with at most 5 s missing.

**US-2 Get notes after class.** As a learner, I get a summary and vocabulary shortly
after the class ends.
- When I press Stop, then within 15 minutes a session note exists in the vault with
  summary, takeaways, and links to vocabulary entries.
- Every vocabulary entry links to the transcript moment where the word appeared.

**US-3 Capture what is on screen.** As a learner, I capture the teacher's shared screen.
- When I press the screenshot hotkey and choose a window, then the image and its OCR
  text are stored and appear in the session timeline within 2 s.

**US-4 Look up a word.** As a learner, I type «писать» or "escribir".
- Then I see translation, lemma, part of speech, aspect and partner, stress, key forms,
  and can play audio with the correct stress.
- Fields from lexical resources are distinguishable from model-generated ones.

**US-5 Get an example.** As a learner, I ask for an example for a saved word.
- Then I get a Russian sentence using the word in a valid form, its Spanish translation,
  and audio; it is appended to the entry.

**US-6 Use it by voice.** As a learner, I say the wake phrase and then «как будет
"ventana"?».
- Then I hear a chime within 600 ms, the command is transcribed, and the answer appears
  and is spoken.
- When voice activation is off, saying the phrase does nothing and the microphone
  indicator is off (unless a session is recording).

**US-7 Edit in Obsidian.** As a learner, I fix a note in Obsidian while the app is open.
- Then the app shows my version within a few seconds, and never overwrites it.

**US-8 Stay private.** As a learner, I never have data uploaded without asking.
- With default settings, a network monitor shows no outbound connections from the app
  or engine during a full class-and-processing cycle.
- External review shows the exact text to be sent and needs a click per item.

**US-9 Trust the output.** As an ML practitioner, I can see where every result came from.
- For any summary or entry, I can open the run record: inputs, model, quantisation,
  parameters, time.

## 4. Traceability

Each FR maps to ports in [interfaces](03-architecture/interfaces.md) and to schemas in
[schemas](03-architecture/schemas.md); each NFR target maps to a spike or phase gate in
[benchmarks](benchmarks/) and the [roadmap](07-roadmap.md).
