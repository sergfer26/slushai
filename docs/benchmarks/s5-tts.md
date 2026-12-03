# S5 — Text-to-speech and Russian stress

Conventions: [README.md](README.md). Background: [../02-feasibility/tts.md](../02-feasibility/tts.md).

## Purpose and gate

Confirm ADR 0008: Silero v5 for Russian, fed explicit stress marks from a
dictionary-first pipeline. For a learner, a wrongly stressed word is worse than a
robotic voice, so the gate is on stress, not naturalness.

**Gate (plan section 6):** ≥ 98% word stress.

## Hypotheses

- H1. The stress pipeline (dictionary → neural tool for unknown words and homographs)
  places stress correctly on ≥ 98% of single words.
- H2. Silero pronounces the stress where the `+` mark tells it to, in ≥ 99% of words
  (the synthesiser obeys its input).
- H3. Homographs in sentences («за́мок»/«замо́к», «больша́я»/«бо́льшая») are resolved
  correctly in ≥ 90% of cases by the neural tool.
- H4. Silero synthesises faster than real time on the M5 CPU and peaks below 1 GB.
- H5. silero-stress runs on arm64 (its README lists x86-64 with AVX [P]; unconfirmed).

## Candidates

**Stress placement**

| ID | Pipeline |
|---|---|
| ST1 | Dictionary only (OpenRussian + Wiktionary/Kaikki), no fallback |
| ST2 | Dictionary → RUAccent for misses and homographs |
| ST3 | Dictionary → silero-stress for misses and homographs |
| ST4 | Silero's built-in automatic stress (no explicit marks) |

**Synthesis**

| ID | Engine | Use |
|---|---|---|
| T1 | Silero `v5_6_ru`, all five voices | Russian primary |
| T2 | `AVSpeechSynthesizer`, Milena | Russian fallback |
| T3 | Kokoro (Spanish voices) via mlx-audio | Spanish |
| T4 | `AVSpeechSynthesizer`, Mónica / Paulina | Spanish fallback |

Downloads: under 2 GB. Silero is CC BY-NC-SA (personal use; decision D4).

## Datasets

**W200 — 200 Russian words** with reference stress, built before any system is run:

| Group | n | Source of reference |
|---|---|---|
| Frequent nouns, verbs, adjectives (dictionary forms) | 60 | Wiktionary |
| Inflected forms with mobile stress (рука́ → ру́ки, пишу́ → пи́шешь) | 50 | Wiktionary paradigm tables |
| Words with «ё» written as «е» | 15 | Wiktionary |
| Homographs in isolation (both readings listed) | 15 | Wiktionary |
| Words from your own class vocabulary | 40 | Wiktionary, checked by you |
| Rare words, names, recent loanwords (likely dictionary misses) | 20 | Wiktionary where present, otherwise your teacher |

The reference is taken from a source different from the pipeline's lookup tables where
possible; where it is the same source, the word counts as "dictionary coverage", not as
independent verification, and is flagged.

**S30 — 30 sentences**, each containing one homograph whose reading is fixed by context
(15 homograph pairs × 2 readings), plus natural stress on all other words.

**Spanish set — 20 words and 10 sentences**, for a listen-through only.

**You provide (D8):** listening judgements, and optionally your teacher's check of the
40 class-vocabulary references and of the S30 audio.

## Procedure

1. Capture environment. Condition: **Quiet**. Record whether silero-stress imports and
   runs on arm64.
2. **Text-level stress test (automatic).** Run ST1–ST3 on W200 and on S30. Compare the
   stressed vowel position with the reference for every word. No audio involved.
   ST4 cannot be scored at text level; it is scored in step 4.
3. **Synthesis.** For T1 (one default voice plus a spot check of the others) synthesise
   W200 and S30 from the reference stress marks, and again from ST4. For T2 synthesise
   the same text without marks (its stress control is unverified).
4. **Audio-level stress test (listening).** For each clip you hear the word and choose
   which syllable is stressed, from the list of the word's syllables, without seeing
   the reference. 10% of clips are repeated to measure your consistency. Clips where
   you are unsure are marked and, if possible, judged by your teacher.
   Objective cross-check: for each clip compute per-vowel duration and energy from a
   forced alignment and flag clips where the longest/loudest vowel is not the marked one.
5. **Performance.** Synthesise 50 words and 20 sentences, three repetitions; record
   time to first audio, total time, audio duration, peak footprint, model load time.
6. **Spanish listen-through** of T3 and T4; note mispronunciations.
7. Play ten Russian clips to your teacher (optional) for a naturalness opinion.

## Metrics

| Metric | Definition |
|---|---|
| Dictionary coverage | W200 words found with stress in the lookup tables / 200 |
| Stress accuracy (text) | words whose predicted stressed vowel equals the reference / words; reported for W200 overall and per group |
| Homograph accuracy | S30 target homographs stressed correctly / 30 |
| Sentence stress accuracy | all words in S30 stressed correctly / all words |
| Synthesis obedience | clips judged stressed on the marked syllable / clips synthesised from reference marks |
| End-to-end stress accuracy | stress accuracy (text) × synthesis obedience, and directly: clips judged correct against the reference when synthesised from the pipeline's own marks |
| «ё» restoration | «е»-written words correctly output with «ё» / 15 |
| RTF | synthesis time / audio duration |
| Time to first audio | request → first samples (ms), median and 95th percentile |
| Peak footprint, load time | per [README.md](README.md) |
| Rater consistency | repeated clips given the same judgement / repeated clips |

The gate is evaluated on **end-to-end stress accuracy for W200** with the best pipeline.

## Sample-size reasoning

With n = 200, observing 196 or more correct (≥ 98%) gives a 95% lower bound of about
95% (exact binomial); observing 200 of 200 gives a lower bound of 98.5% (rule of three:
3/200 = 1.5% upper bound on the error rate). So the gate as written shows "about 98%,
certainly above 95%", which is the honest strength of this test. The text-level test is
automatic and can be extended to thousands of dictionary words cheaply; do that for
ST2 and ST3 on a random sample of 2 000 Wiktionary forms to tighten the estimate, and
keep W200 for the audio-level check, which costs your time.
Thirty homograph sentences give ±15 points at 90%; the result is indicative.

## Pass / fail

- **Pass:** end-to-end stress accuracy ≥ 98% on W200 (≥ 196 of 200 clips) with the best
  of ST2 / ST3 feeding T1.
- Additionally reported, not gated: homograph accuracy (target ≥ 90%), RTF < 1,
  time to first audio < 500 ms for a single word.
- **Fail:** identify whether errors come from the text stage or the synthesiser. Text
  errors → widen dictionaries, add a user-correctable stress field in the vocabulary
  entry. Synthesiser errors → test another Silero voice, then Qwen3-TTS 0.6B.
- In every case the product shows the stressed text before speaking, so that a wrong
  stress is visible and correctable.

## Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S5.1` dictionary coverage
- `S5.2` stress accuracy (text) per pipeline and group
- `S5.3` homograph accuracy
- `S5.4` synthesis obedience and end-to-end stress accuracy
- `S5.5` RTF, time to first audio, peak footprint, load time
- `S5.6` arm64 status of silero-stress; Spanish notes

## Threats to validity

- Your ear is the measuring instrument for audio-level stress and you are a learner.
  Mitigations: forced choice among syllables, repeated clips, acoustic cross-check,
  teacher review of doubtful clips.
- Dictionary sources overlap (OpenRussian and Wiktionary share data), so "reference"
  and "pipeline" are not fully independent for dictionary words.
- W200 is hand-picked and weighted towards hard cases; real vocabulary will be easier,
  so the figure is conservative for typical use and optimistic for none.
- The self-reported accuracies of RUAccent and silero-stress come from their authors
  and from different test sets [P]; this protocol is the first common comparison.
- Naturalness is not measured rigorously; it is a matter of your preference.
