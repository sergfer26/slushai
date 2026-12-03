# S3 — Speech recognition on your own class audio

Conventions: [README.md](README.md). Background: [../02-feasibility/asr.md](../02-feasibility/asr.md).

## Purpose and gate

Choose the ASR model (ADR 0006). Published word error rates come from different test
sets and none covers accented learner Russian or Russian/Spanish switching, so the
decision is made on a hand-labelled excerpt of your own class.

**Gate (plan section 6):** best model ≤ 10% WER on your audio.

## Hypotheses

- H1. GigaAM Multilingual-v2 has lower Russian WER than Parakeet TDT v3 on the teacher
  track (published: 2.30 [P] against about 5 [P], on different sets).
- H2. All models are markedly worse on the microphone track (learner Russian) than on
  the teacher track.
- H3. Segmenting into utterances with VAD and letting the model auto-detect language
  per utterance reduces code-switching errors compared with whole-file decoding.
- H4. Every candidate runs faster than 10× real time on the M5 and peaks below 2 GB.

## Candidates

| ID | Model | Runtime | Licence |
|---|---|---|---|
| A1 | Parakeet TDT 0.6B v3 | FluidAudio (Core ML) and parakeet-mlx | CC-BY-4.0 |
| A2 | GigaAM Multilingual-v2 RNNT (776M) | ONNX Runtime (CPU and Core ML provider) | MIT |
| A3 | Whisper large-v3-turbo | mlx-whisper, language unforced, VAD on | MIT |
| A4 (optional) | GigaAM v4 RNNT (Russian + English) | ONNX Runtime | MIT |

Each candidate is run in two modes: **whole-track** (the runtime's own long-form
chunking) and **utterance** (Silero VAD segments, 0.2 s padding, max 20 s).
Downloads: about 5 GB.

## Datasets

**Your class excerpt (you provide, D8).** From the S2 recording, choose 10 minutes that
include explanation in Spanish, Russian examples, and you answering in Russian. Both
tracks, time-aligned by S2.

**Reference transcript (you provide).** Produced by correcting a draft, not from
scratch: the draft is the output of one model chosen at random and not revealed, to
limit bias towards any candidate. Guidelines:

- Write what was said, in the script of the language spoken (Cyrillic for Russian,
  Latin for Spanish); do not translate.
- Keep learner errors as spoken (wrong endings stay wrong).
- Tag each word's language (`ru` / `es` / `other`) — done by script automatically and
  corrected by you for names and loanwords.
- Mark unintelligible stretches `[unk]` and overlapping speech `[overlap]`; these are
  excluded from scoring.
- If possible, ask your teacher to check the Russian of the teacher track.

**Public sanity set.** 100 utterances each from Common Voice Russian and Spanish test
splits, to confirm each runtime is installed correctly (results should land near the
published figures).

**Silence set.** Five minutes of the class with nobody speaking (or room tone), to
count hallucinated words.

## Procedure

1. Capture environment. Condition: **Quiet**.
2. Run the public sanity set through every candidate; stop and fix the setup if a
   result is far from the published figure.
3. For each candidate × mode × track, transcribe the 10-minute excerpt three times
   (first run discarded for timing). Record wall-clock time and peak footprint.
4. Normalise hypothesis and reference identically: lower-case, strip punctuation,
   map «ё» → «е», normalise digits to words per language, collapse whitespace.
5. Align hypothesis to reference with minimum edit distance; compute the metrics below
   overall, per track and per language tag.
6. Code-switch analysis: locate every switch point in the reference (adjacent words
   with different language tags). Score the window of ±3 words around each.
7. Timestamp check: hand-mark the start time of 50 words on a waveform; compare with
   each model's word timestamps (Parakeet and GigaAM natively; Whisper via its own
   word timestamps).
8. Run the silence set; count output words.
9. Short-command latency: 20 recorded commands of 2–4 s each (10 Russian, 10 Spanish)
   through the model already loaded; measure time from end of audio to final text.

## Metrics

| Metric | Definition |
|---|---|
| WER | (S + D + I) / N, with S substitutions, D deletions, I insertions, N reference words |
| CER | same at character level; reported because Russian inflection errors are often one character |
| WER_ru, WER_es | WER restricted to reference words tagged `ru` / `es` (insertions assigned to the language of the nearest aligned reference word) |
| Script-swap rate | reference words output in the wrong script or translated / words within ±3 of a switch point |
| Code-switch WER | WER over the ±3-word windows around switch points |
| Ending error rate | substitutions where hypothesis and reference share a pymorphy3 lemma but differ in form / Russian words (matters for a grammar learner) |
| Hallucination rate | words output on the silence set per minute |
| Timestamp error | median and 90th percentile of \|model start − hand start\| over 50 words (ms) |
| RTF, RTFx | per [README.md](README.md) |
| Peak footprint | per [README.md](README.md) |
| Command latency | end of audio → final text, median and 95th percentile (ms) |

Confidence intervals for WER use a bootstrap over utterances (1 000 resamples, 95%).

## Sample-size reasoning

Ten minutes of conversational speech is roughly 1 000–1 400 words. Treating word errors
as roughly binomial, the standard error at 10% WER with N = 1 200 is
√(0.1 × 0.9 / 1 200) ≈ 0.9 percentage points, so the 95% interval is about ±1.7 points.
That is enough to separate 5% from 10%, and not enough to separate 5% from 6%.
Per-language and per-track subsets are a few hundred words each (±3–4 points), and
code-switch windows fewer still, so those results are indicative. If two candidates are
within the interval, the tie is broken by ending error rate, then RTF, then footprint.

## Pass / fail

- **Pass:** the best candidate and mode has overall WER ≤ 10% on the excerpt.
- Report separately the teacher-track and microphone-track WER; a model that passes
  overall but exceeds 20% on the teacher track fails, since the teacher's speech is
  what the summaries depend on.
- **Fail:** try A4 for Russian utterances with a per-utterance language router, and the
  two-pass scheme (re-decode low-confidence utterances with a second model). If still
  failing, the product keeps transcripts as drafts requiring correction, and the
  summariser is told the transcript is noisy.

## Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S3.1` WER and CER per candidate × mode × track
- `S3.2` WER_ru, WER_es, code-switch WER, script-swap rate
- `S3.3` ending error rate
- `S3.4` hallucination rate
- `S3.5` timestamp error
- `S3.6` RTF and peak footprint
- `S3.7` command latency

## Threats to validity

- One class, one teacher, one microphone: the result may not hold for other sessions.
- Correcting a draft biases the reference towards the model that produced it, and
  towards your own hearing; the random hidden draft model limits but does not remove this.
- You are a learner; errors in the Russian reference are possible. Teacher review helps.
- Normalisation choices (numbers, «ё») move WER by a point or more; they are fixed
  before any scoring and applied to all candidates.
- If S2 found teacher bleed in the microphone track, microphone-track WER includes
  bleed effects; note which listening setup the excerpt used.
- Runtimes differ (Core ML, MLX, ONNX); speed comparisons are of model + runtime, not
  of models.
