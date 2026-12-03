# Risk register

Living document. Reviewed at the end of each phase and whenever a Phase 0 measurement
lands in [02-feasibility/measurements.md](02-feasibility/measurements.md).

- **Likelihood / Impact:** L (low), M (medium), H (high). Likelihood is a judgement
  before measurement [E] unless a source is cited.
- **Owner:** *user* = needs your decision, data or action; *agent* = engineering work.
- **Status:** Open (not yet measured or mitigated), Mitigating (work planned in a named
  spike or phase), Accepted (known and tolerated), Closed.
- Evidence tags as in the feasibility report: [M] measured, [P] primary source,
  [C] community report, [E] estimate.
- Phases as in [07-roadmap.md](07-roadmap.md); spikes as in [benchmarks/](benchmarks/README.md).

## LLM and inference

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-01 | GigaChat 4 37B, your preferred model, cannot run at usable quality in 24 GB (4-bit is 23.3 GB [P]; only 2-bit fits, with +29% Russian perplexity [C]) | 0, 4 | H | M | S1b: does not load, swaps, or < 10 tok/s | GigaChat 3.1 Lightning as primary behind `LLMPort`; S1b time-boxed experiment; revisit on upstream support or new hardware (ADR 0003) | user | Mitigating |
| R-02 | GigaChat 4 runtime support never lands upstream (llama.cpp PR is a 7 000-line draft with build failures and reviewer objections [P]; MLX needs a third-party model file) | 0, later | M | L | PR closed or stale; no MLX-LM upstream PR | Treat as tracked target only; no product dependency on it | agent | Accepted |
| R-03 | A 10B model gives wrong or shallow grammar explanations and translations | 0, 4, 5 | M | H | S1 grammar error rate; your teacher disagrees with explanations | Deterministic lexicon before LLM (ADR 0012); S1 comparison with T-lite-it-2.1 and Qwen3-14B; optional external reviewer; show sources; let you correct entries | agent | Mitigating |
| R-04 | No LLM throughput or memory figure exists for any candidate on a Mac; 30–60 tok/s and ~10 GB are estimates [E] | 0 | M | H | S1 below 20 tok/s or above 11 GB | S1 gate; fall back to Q4_K_M (6.47 GB [P]) or a smaller model; shorter contexts | agent | Mitigating |
| R-05 | Spanish quality of the Russian-focused candidates is unknown (not researched) | 0, 5 | M | M | S1 Spanish-side ratings low | T30 includes both directions; Qwen3-14B as multilingual comparator | agent | Open |
| R-06 | Russian benchmark standing (MERA) could not be retrieved; model ranking rests on vendor cards | 0 | M | L | — | Decide on S1 results from your own task set, not on leaderboards | agent | Accepted |
| R-07 | Structured output fails or is slow with the chosen model's chat template (custom tool-call format, reasoning on by default for GigaChat 4 [P]) | 0, 4 | L | M | S1 schema validity < 100% | llama.cpp JSON-schema constraint [P] plus engine-side validation and retry; reasoning disabled | agent | Mitigating |
| R-08 | Default GPU wired-memory limit is undocumented (≈ 66–75% of RAM [C]); a model near the limit degrades sharply | 0, 4 | M | M | S7 memory pressure at warn/critical with headroom apparently available | Stay ≤ 11 GB for the LLM; do not change `iogpu.wired_limit_mb` without your approval | agent | Mitigating |
| R-09 | Long transcripts (20–30 k tokens [E]) make prefill slow and summaries lossy | 4 | M | M | Batch time > 10 min in S7 P1 | Map-reduce over ~4 k-token chunks; cache chunk summaries | agent | Mitigating |
| R-10 | Qwen3-14B licence was not confirmed in research | 0 | L | L | Model card states otherwise | Confirm on the model card before adoption | agent | Open |

## Memory and concurrency

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-11 | Memory budget is built from estimates: no published RAM figure for any ASR, TTS or diarization model; non-LLM subtotal 9.4–13.6 GB [E] | 0 | M | H | S7 swap during class | S7 gate; scheduler loads LLM on demand; batch ASR and LLM never together | agent | Mitigating |
| R-12 | Your real usage (more browser tabs, other apps) exceeds the "Class" condition | 2–6 | M | M | Memory-pressure warnings in daily use | In-app memory status; guidance; smaller quantisation as a setting | user | Open |
| R-13 | Model unload does not return memory (runtime keeps caches) | 4 | L | M | S7 unload residue > 200 MB | Run the model server as a child process and terminate it to unload | agent | Mitigating |

## Audio capture

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-14 | Core Audio tap delivers all-zero buffers mid-session (open report on macOS 26.5 beta, linked to sample-rate or Bluetooth changes; only a full rebuild fixes it [P]) | 0, 2 | M | H | S2 zero-buffer events; silent stretches in a recorded class | Zero-buffer watchdog that rebuilds tap and aggregate; ScreenCaptureKit audio as fallback path; visible "system audio lost" status | agent | Mitigating |
| R-15 | System-audio permission denial is silent (`noErr`, zeros) and there is no public API to query it [P][C] | 1, 2 | M | M | First-run recording is silent | Start-of-session level check with a clear message; onboarding walks through the permission | agent | Mitigating |
| R-16 | Clock drift between input and output devices misaligns the tracks; magnitude unmeasured, correction method extrapolated [E] | 0, 2 | H | M | S2 drift > tens of ppm; transcript turns out of order | Per-buffer host-time log; offline resampling; S2 gate < 20 ms | agent | Mitigating |
| R-17 | Tap and microphone timestamps may not share a clock (host-time semantics unconfirmed in research) | 0 | L | H | S2 acoustic marker disagrees with timestamp alignment | Acoustic sync marker as ground truth in S2; fall back to cross-correlation alignment | agent | Open |
| R-18 | Teacher's voice bleeds into the microphone track when you use speakers (you said usage varies) | 0, 2 | H | M | S2 Run C; duplicated text in both tracks' transcripts | Keep raw tracks; offline reference-based cancellation; flag speaker sessions; recommend headphones; never enable voice-processing I/O (reported to duck audio and cut Zoom's input [C]) | user | Mitigating |
| R-19 | Device changes mid-session (AirPods connect/disconnect; Bluetooth microphone drops to 16 kHz [C]) break or degrade recording | 2 | H | M | S2 Run B | Listen for device and sample-rate changes; rebuild; log gaps; prefer built-in microphone for capture | agent | Mitigating |
| R-20 | Which Zoom process emits audio is unknown; a Zoom update may change it | 0, 2 | M | M | Empty system track after a Zoom update | Tap all processes of the Zoom bundle, discovered at runtime; fallback to global tap excluding own process; soak test after Zoom updates | agent | Mitigating |
| R-21 | Recurring re-authorisation prompts on macOS 26: unconfirmed whether taps or the system picker are exempt [C] | 1–3 | M | L | Monthly prompt appears | Use Core Audio tap (lighter permission) and `SCContentSharingPicker`; document the prompt | agent | Open |
| R-22 | ScreenCaptureKit fallback has reported microphone-format corruption and needs a dummy video stream [P][C] | 2 | M | L | S2 Run E shows corrupt mic track | Fallback uses SCK only for system audio; microphone always via separate capture | agent | Mitigating |
| R-23 | Crash or power loss loses the recording | 2 | L | H | S2 Run D loss > 5 s | PCM CAF (valid when unfinalised [C]) in rotating chunks; recovery on relaunch | agent | Mitigating |
| R-24 | Recording a class without the teacher's agreement | 0 onwards | M | H | — | You obtain agreement; reminder in onboarding and PRD; recording is always user-initiated and visible | user | Open |

## Speech recognition

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-25 | No model has published accuracy on accented learner Russian; your own speech is transcribed badly | 0, 2 | H | M | S3 microphone-track WER ≫ teacher-track | S3 on your audio; transcripts editable; summaries weight the teacher track; ending-error metric tracked | agent | Mitigating |
| R-26 | Russian/Spanish code-switching: Whisper conditions on one language and tends to translate switches [P]; no model publishes results for this pair | 0, 2 | H | H | S3 script-swap rate; Spanish written in Cyrillic or vice versa | VAD utterance segmentation + per-utterance language detection; re-decode low-confidence utterances; two-model routing | agent | Mitigating |
| R-27 | Best-on-paper Russian model (GigaAM) has no measured speed or memory on a Mac and no Core ML/MLX build [P] | 0 | M | M | S3 RTF > 0.1 or footprint > 2 GB | Parakeet v3 baseline is proven on Apple Silicon [P]; choose by S3 | agent | Mitigating |
| R-28 | Published WERs come from different test sets; cross-model comparison is indicative only | 0 | H | L | — | Decide only on S3 | agent | Accepted |
| R-29 | ASR invents text on silence or music (reported for Whisper large-v3 [C]) | 2 | M | M | S3 hallucination rate > 0 | VAD segmentation; silence-set regression test | agent | Mitigating |
| R-30 | More than one remote speaker on the system track (group class) breaks the "no diarization" assumption | 2 | L | M | You join a group class | `ASRPort` output carries optional speaker labels; diarizer can be added behind a port (FluidAudio / pyannote) | user | Accepted |
| R-31 | Parakeet cannot be forced to a language [C] | 2, 5 | M | L | Short commands decoded in the wrong language | Language check by script; router to a second model | agent | Open |

## OCR

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-32 | No Russian accuracy figure exists for Apple Vision against other engines; ≤ 3% CER is a hope [E] | 0, 3 | M | M | S4 CER > 3% | S4 gate; PaddleOCR-VL fallback | agent | Mitigating |
| R-33 | Stress marks over vowels are dropped or corrupt the word (no evidence for any engine) | 0, 3 | H | M | S4 stress-mark recall | Take stress from the lexicon pipeline, never from OCR; keep the image linked | agent | Mitigating |
| R-34 | Cyrillic/Latin look-alike confusion on mixed lines; an OS recogniser change reportedly introduced such leaks on a later OS [C] | 3, later | M | M | S4 look-alike confusion rate; regression after macOS update | Synthetic control set as regression test on every OS update; script-consistency post-check per word | agent | Mitigating |
| R-35 | No math or handwriting support in Vision; fallback's MLX route verified by its authors only on M4, no speed data [P] | 3 | M | L | S4 fallback fails to install or is too slow | On-demand fallback only; Surya as second fallback (personal-use licence) | agent | Accepted |

## TTS and stress

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-36 | Wrong lexical stress taught to a learner, especially homographs and unknown words (tools self-report 60–70% on unknown words, 0.82–0.96 on homographs [P][C]) | 0, 5 | M | H | S5 stress accuracy < 98%; homograph accuracy < 90% | Dictionary first; show stressed text before speaking; user-correctable stress field; mark low-confidence stress visibly | agent | Mitigating |
| R-37 | Silero TTS is CC BY-NC-SA: blocks any paid distribution [P] | 5, later | L | M | You decide to share or sell the app | Accepted for personal use (D4); `TTSPort` allows Qwen3-TTS (Apache-2.0) later | user | Accepted |
| R-38 | No Apple Silicon speed or memory figure for any Russian TTS | 0 | L | M | S5 RTF ≥ 1 | S5; Apple system voice as zero-footprint fallback | agent | Mitigating |
| R-39 | silero-stress may not run on arm64 (README lists x86-64 with AVX [P]) | 0 | M | L | Import fails in S5 | RUAccent (ONNX) as the alternative | agent | Open |
| R-40 | Apple fallback voice: only the compact Russian voice is installed [M]; stress control unverified; premium voice availability unknown | 5 | M | L | S5 obedience on T2 poor | Fallback only; documented limitation | agent | Accepted |
| R-41 | You (a learner) are the judge of stress in S5; errors go unnoticed | 0 | M | M | Low rater consistency on repeated clips | Forced-choice test; acoustic cross-check; teacher review of doubtful items | user | Open |

## Wake word and voice activation

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-42 | English-trained embedding backbone does not transfer to a Russian phrase; no published Russian result on any open toolkit [P] | 0, 6 | M | H | S6 K0 recall < 50% at 1 FA/h | Train with your recordings (K1, K2); from-scratch log-mel model (K3); phrase in another language as last resort | agent | Mitigating |
| R-43 | False activations during class: «слушай» is common in Russian speech | 0, 6 | H | M | S6 FAR on class audio | Two-word phrase (decided); ASR verification requiring both words; hard negatives from your classes; option to suspend detection during recording | agent | Mitigating |
| R-44 | Synthetic training voices do not cover your accent → high false-reject rate | 0, 6 | H | M | S6 FRR on your held-out positives with K0 | 50–200 of your recordings (D8); enrolment step; per-user verifier | user | Mitigating |
| R-45 | Too few hours of class audio to bound the false-accept rate (0 FA in 3 h only shows < 1/h) | 0, 6 | H | M | N-class < 6 h at decision time | Add every recorded class to the negative set; report intervals; Phase 6 requires ≥ 30 h | user | Open |
| R-46 | Always-on detection costs more energy than estimated; no Apple-silicon measurement exists [E] | 0, 6 | L | M | S6 Δ mW large relative to idle | Measure in S6; CPU-only tiny model; setting to disable on battery | agent | Mitigating |
| R-47 | Voice activation disturbs the class recorder or Zoom (shared microphone; voice-processing I/O side effects [C]) | 0, 6 | L | H | S6 recorder-impact test shows drops; remote side reports audio change | One raw tap fanned out through a ring buffer; no voice processing; independent toggles | agent | Mitigating |
| R-48 | macOS limits: no listening with lid closed [P]; recording indicator always visible; locked-screen behaviour unconfirmed; no public low-power wake API found | 6 | H | L | — | Documented limitations; App Nap activity assertion; test lock behaviour in S6 | agent | Accepted |
| R-49 | Wake-word toolkit maintenance is low (last release Feb 2024 [P]); the alternative toolkit's training needs a cloud TTS | 6, later | M | L | Dependency breaks on a Python or ONNX update | Runtime is a plain ONNX model behind `WakeWordPort`; training scripts pinned and vendored; local TTS for synthesis | agent | Accepted |
| R-50 | ASR verification adds latency beyond 600 ms or rejects true activations because the ASR mishears your accent | 0, 6 | M | M | S6 latency and v⁺ | Permit edit distance in phrase match; per-user verifier as alternative second stage | agent | Mitigating |
| R-51 | Licences of TTS voices used to synthesise training positives (some reportedly non-commercial [C]) and of the reference pretrained models (CC BY-NC-SA [P]) | 0 | M | L | — | Check per-voice licences; reference models never shipped; personal use only | agent | Open |

## Desktop shell and platform

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-52 | Limited Swift experience: the shell becomes hard for you to maintain | 1 onwards | M | M | You cannot follow or review Swift changes | Keep Swift thin (UI, capture, supervisor); logic in Python; documented ports; AGENTS.md conventions | user | Accepted |
| R-53 | Floating panel does not stay above full-screen Zoom on all displays (recipe is a community report; source could not be fetched [C]) | 1 | L | M | Phase 1 manual check fails | Verify first in Phase 1; alternative window levels; menu-bar fallback | agent | Open |
| R-54 | Ad-hoc signing makes permissions re-prompt on every rebuild [P] | 0, 1 | H | M | Prompts during S2 | Apple Development certificate (D3) | user | Open |
| R-55 | Capture attempted from the Python process: plain executables do not appear in the Screen Recording list on macOS 26.1 (Apple calls it a bug [P]) | 1 | L | H | — | All capture in the signed app; test asserts the engine never requests access | agent | Mitigating |
| R-56 | Packaging and supervising a Python engine from a Swift app has no well-documented path (no primary source found) | 1 | M | M | Engine fails to start on a clean login; orphan processes | `uv`-managed environment outside the bundle; supervisor with health checks and back-off; process-group cleanup | agent | Open |
| R-57 | macOS, Zoom or Obsidian updates change behaviour of capture, Vision OCR, or file merging | all | H | M | Regression after an update | Soak, OCR control set and vault tests re-run after updates; pin and note versions | agent | Accepted |
| R-58 | Native idle memory footprint not measured (no source found) | 1 | L | L | App idle footprint > 300 MB | Measure at Phase 1 acceptance; models dominate regardless | agent | Open |

## Knowledge layer

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-59 | Concurrent edits with Obsidian lose text: Obsidian's external-change merge is undocumented and reported unreliable [C] | 1 | M | H | Vault round-trip test or manual check loses a line | App writes only files/regions it owns; atomic rename; mtime/hash check; conflict copies; manual check with real Obsidian | agent | Mitigating |
| R-60 | AtlasKV expectation: it is a research method (one base model, 48 GB GPU, no API, no GGUF/MLX path [P]), not a component you can adopt | 7 | H | L | — | Not adopted (D5, ADR 0011); `KnowledgeGraphPort` keeps the door open | user | Accepted |
| R-61 | sqlite-vec is pre-1.0 with breaking changes expected [P] | 7 | M | L | Index fails after upgrade | Index is derived and rebuildable; version pinned | agent | Accepted |
| R-62 | Russian full-text search quality: FTS5 has no Russian stemming by default [P] | 1, 7 | M | M | Searches miss inflected forms | Lemmatised shadow column via pymorphy3; trigram index for substrings | agent | Mitigating |
| R-63 | Embedding model choice unverified for this pair: live ruMTEB could not be loaded; Russian-only models have no stated Spanish quality | 7 | M | L | Retrieval test on your vault poor | BGE-M3 as conservative default; evaluate on your own query set | agent | Open |
| R-64 | Lexicon data gaps or errors: pymorphy3 has no stress data and its dictionaries date from 2022 [P]; OpenRussian CSVs are "a bit outdated" [P]; Kaikki per-language file deprecated and licence not stated on the page | 5 | M | M | S5 dictionary coverage low; wrong paradigm for a common word | Multiple sources with provenance per field; LLM only for glosses; user corrections stored and preferred | agent | Mitigating |
| R-65 | Share-alike licences (CC BY-SA) on dictionary data constrain redistribution of derived vocabulary notes | 5, later | L | L | You decide to publish the vault | Personal use is fine; record source and licence per entry | user | Accepted |
| R-66 | Vault placed in a synced folder (iCloud offloading makes files unreadable; mixing sync services is unsupported [P]) | 1 | M | M | Missing or placeholder files | Default vault under `~/Documents/Slushai Vault` with guidance; detect placeholder files | user | Open |

## Process, privacy and scope

| ID | Risk | Phase | Likelihood | Impact | Early signal | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| R-67 | A dependency phones home (model hub checks, telemetry), breaking the local-first guarantee | 1 onwards | M | H | Egress test fails | Offline mode for model libraries; sandboxed no-network test in CI; explicit download command only | agent | Mitigating |
| R-68 | Private recordings or transcripts end up in git or in logs | 0 onwards | L | H | Large or audio files staged; transcript text in logs | Data outside the repo; ignore rules; log redaction; review before commit | agent | Mitigating |
| R-69 | External reviewer sends private data without intent | 4 | L | H | — | Off by default; per-item approval with exact preview; tests on the port | agent | Mitigating |
| R-70 | Phase 0 depends on your time: labelling 10 minutes of audio, 30 screenshots, 180+ wake-phrase recordings, ratings | 0 | M | M | Spikes blocked waiting for data | Draft-then-correct labelling; spikes ordered so S1/S2 need little from you; batch the recording sessions | user | Open |
| R-71 | You are the only rater and a learner, so quality judgements of Russian output are weak evidence | 0, 4, 5 | H | M | Low self-consistency on repeated items | Automatic checks where possible (pymorphy3, dictionaries); teacher review of a sample | user | Open |
| R-72 | Phase 0 results are single-machine, single-speaker, single-class; they may not hold later | 0 | M | M | Later regressions against Phase 0 figures | Golden sets and budgets re-run per phase; add classes to datasets over time | agent | Accepted |
| R-73 | Scope growth before the capture-to-summary path works | 1–5 | M | M | Phases started out of order | MVP compromises listed in the plan; phase acceptance criteria as gates; application code only after your review of Phase 0 | user | Open |
| R-74 | Non-commercial licences (GigaChat 4, Silero, Surya weights, reference wake-word models) prevent any later commercial or public release | later | L | M | Intent to distribute | Every such component sits behind a port with a permissively licensed alternative named | user | Accepted |
| R-75 | Third-party model files or code run with elevated trust (community quantisations, `--trust-remote-code` routes) | 0 | L | H | A route requires executing downloaded Python | Prefer publisher files; verify hashes; GGUF through llama.cpp only; no remote-code execution without your explicit approval | agent | Mitigating |

## Coverage check

Every "Main risks" cell of the feasibility matrix maps to at least one entry:

| Matrix row | Main risks | Entries |
|---|---|---|
| LLM | Quality of a 10B model; no Mac measurements | R-03, R-04, R-01 |
| Inference | Throughput unmeasured | R-04, R-07 |
| ASR | Code-switching, learner accent | R-26, R-25 |
| OCR | Stress marks, math, handwriting | R-33, R-35 |
| TTS | NC licence; homograph stress | R-37, R-36 |
| Wake word | Russian transfer unproven; false accepts in class | R-42, R-43 |
| VAD | Low-SNR babble | R-43, R-50 (VAD is used for endpointing; noise sweep in S6) |
| Desktop | Limited Swift experience | R-52 |
| Audio capture | Silent-zero bug, drift, speaker bleed | R-14, R-16, R-18 |
| Knowledge | Concurrent edits with Obsidian | R-59 |
