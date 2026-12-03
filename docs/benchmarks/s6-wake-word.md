# S6 — Wake word and voice activation

Conventions: [README.md](README.md). Background: [../02-feasibility/wake-word.md](../02-feasibility/wake-word.md).

## 1. Purpose and gate

Decide the voice-activation architecture (ADR 0009) and answer three questions from the
brief:

1. Does a custom-trained detector for a two-word Russian phrase work at all?
2. Does adding VAD gating or ASR verification improve it enough to be worth it?
3. Is custom training justified compared with a pretrained model?

This is the highest-uncertainty item in Phase 0: no published result exists for a
Russian phrase on any open wake-word toolkit, and the embedding backbone used by the
leading open toolkit was trained on English [P].

**Gate (plan section 6):** feasible if system (c) reaches ≤ 0.5 FA/h at ≤ 10% FRR.
The product target for Phase 6 is stricter: ≤ 0.2 FA/h over ≥ 30 h, FRR ≤ 10% at
0.5 m and 1.5 m, detection latency ≤ 600 ms.

## 2. Definitions

- **VAD** (voice activity detection) decides whether speech is present. It cannot
  recognise a phrase.
- **KWS** (keyword spotting, the wake-word detector) outputs a score s(t) ∈ [0, 1] per
  80 ms frame for "the phrase just ended here".
- **Trigger:** s(t) ≥ θ for threshold θ, followed by a refractory period of 2 s during
  which further triggers are merged into one.
- **Positive trial:** an audio clip containing exactly one utterance of the phrase.
- **Negative audio:** audio in which the phrase is never spoken.

## 3. Hypotheses

- H1. A classifier head trained on synthetic Russian positives over the English-trained
  speech-embedding backbone separates the phrase from Russian and Spanish speech
  (the transfer works).
- H2. Adding 50–200 of your own recordings lowers your FRR substantially compared with
  synthetic-only training, because synthetic voices do not have your accent.
- H3. ASR verification (c) cuts false accepts by at least 5× relative to (a) at the
  same KWS threshold, for an FRR increase of at most 3 percentage points.
- H4. VAD gating (b) does not reduce energy materially, because the VAD costs about as
  much as the KWS [E]; its effect on false accepts is small.
- H5. The always-on detector uses < 5% of one efficiency core and < 200 MB, and adds
  no dropped buffers to the class recorder.
- H6. A pretrained English wake-word model (d) meets its published operating point on
  its own English phrase in your environment, which gives a reference for how a
  well-trained detector behaves on this hardware and microphone.

## 4. Systems compared

| ID | System | Description |
|---|---|---|
| (a) | KWS alone | Custom Russian KWS runs on every 80 ms frame; trigger at θ |
| (b) | VAD-gated KWS | Silero VAD runs on every frame; KWS runs only while VAD is active (plus 0.5 s hangover); trigger at θ |
| (c) | KWS + ASR verification | As (a) with a permissive θ₁; on trigger, the buffered last 3 s are transcribed by the command ASR (the S3 winner) and the trigger is accepted only if the normalised transcript contains both words of the phrase in order (edit distance ≤ 1 per word) |
| (d) | Pretrained English reference | An openWakeWord pretrained model (for example "hey jarvis") on its own phrase. Its pretrained weights are CC BY-NC-SA [P]: reference only, never shipped |

"Baseline without VAD" in the brief is system (a). "Baseline using an existing
pretrained model" is system (d); since no pretrained *Russian* model exists, (d) is
evaluated on its English phrase, and additionally its score stream is run over the
Russian positives to record (as expected) that it cannot detect them.

Variants of the custom KWS, all evaluated as system (a) first:

| Variant | Training positives |
|---|---|
| K0 | Synthetic only |
| K1 | Synthetic + your real recordings |
| K2 | K1 + hard negatives mined from your class audio (second round) |
| K3 (optional) | Small BC-ResNet on log-mel features trained from scratch on the same data, in case H1 fails |
| V (optional add-on) | Per-user verifier (logistic regression on the shared embeddings, trained on ≥ 3 of your positives and ~10 s of your other speech) applied after K1 |

Runtime for all: ONNX Runtime on CPU, 16 kHz mono, 80 ms hop.

## 5. The phrase

You choose a two-word Russian phrase (decision D8), for example «Эй, Слушай» or
«Слушай, ‹name›». Guidance [P]: at least six phonemes, varied sounds, not a phrase
that occurs in ordinary speech. Bare «слушай» is a common discourse word and will
appear in class audio, which is exactly why the second word and the verification stage
exist. Before training, count occurrences of each candidate phrase and of «слушай»
alone in the S3 transcript and in a Russian text corpus; prefer the phrase with zero
natural occurrences.

## 6. Data

### 6.1 Training data recipe

| Set | Content | Amount | Source |
|---|---|---|---|
| Synthetic positives | The phrase spoken by local TTS: Piper Russian voices (denis, dmitri, irina, ruslan), Silero v5 voices, with varied speed (0.8–1.3×), pitch, and phrase-internal pause | 5 000–20 000 clips | Generated locally. Check each voice's licence before use; training data is not redistributed |
| Your real positives | You saying the phrase: near and far, quiet and normal voice, sitting and standing, with and without headphones, built-in and AirPods microphone, across at least three days | 50–200 clips, of which **30% are held out for testing and never used in training** | You (D8) |
| Adversarial negatives | Synthetic near-misses: each word alone, the words reversed, phonetically close phrases («слушаю», «послушай», «скушай», «эй, слышишь») | 2 000–5 000 clips | Generated locally |
| General negatives (features) | Precomputed embedding features of general speech and audio (the ACAV100M-derived set used by the openWakeWord training notebook, ≈ 2 000 h) | as provided | Public [P] |
| Russian / Spanish negatives | Common Voice Russian and Spanish (train split) | 50–100 h each | Public |
| Your class negatives | Your recorded class from S2, train portion | first 60% of the recording | You |
| Noise | MUSAN (noise, music), DNS Challenge noise set | as needed | Public |
| Room impulse responses | MIT IR Survey, OpenSLR SLR28 (simulated and real RIRs) | as needed | Public |

Augmentation applied on the fly to positives and negatives: convolution with a random
impulse response; additive noise at a random SNR from 0 to 30 dB; gain ±12 dB; random
time shift within the model window; mild band-limiting (to imitate Bluetooth 16 kHz
mode); for positives, mixing with background Russian or Spanish speech at 5–20 dB SNR.

Training target during model selection: ≤ 0.2 false positives per hour on the
validation negatives, then maximise recall (the default of the openWakeWord
pipeline [P]).

Splits are by source, not by clip: no speaker, TTS voice, recording day or class
appears in both training and test sets. One TTS voice is held out entirely.

### 6.2 Test data

| Set | Content | Amount | Purpose |
|---|---|---|---|
| P-real | Your held-out real positives, recorded as described in 6.3 | 180 trials (see section 9) | FRR, latency, distance |
| P-voice | The phrase by a held-out TTS voice and, if available, one other person | 50 trials | Speaker dependence |
| N-class | Your class audio, held-out portion, plus any further classes recorded during Phase 0 | as many hours as exist, ≥ 2 h | False accepts in the real target setting |
| N-ru | Russian conversation: Common Voice Russian test split, Golos test set, and Russian podcast audio | ≥ 15 h | False accepts in Russian speech |
| N-es | Spanish conversation: Common Voice Spanish test split and Spanish podcast audio | ≥ 10 h | False accepts in Spanish speech |
| N-you | You speaking normally without the phrase (reading, a call), including «слушай» used naturally at least 30 times | ≥ 1 h | Same-speaker false accepts |
| N-home | Room recordings from your own microphone during ordinary work: typing, music, video | ≥ 4 h | Non-speech false accepts |

Total negative audio target: **≥ 32 hours**, which is what the statistics in section 9
require. Podcast audio is used only locally for evaluation and is not redistributed.
Public sets are played as files through the detector (not through the room), except
for the played-back subset in 6.3.

### 6.3 Recording protocol for positives (distance and noise)

Record with the laptop's built-in microphone in the room where you study, lid open at
your normal angle. Mark 0.5 m, 1.5 m and 3 m from the laptop on the floor.

| Condition | Distance | Background | Trials |
|---|---|---|---|
| D1 | 0.5 m | quiet | 30 |
| D2 | 1.5 m | quiet | 30 |
| D3 | 3 m | quiet | 30 |
| D4 | 0.5 m | Russian speech from a loudspeaker 1 m from the laptop | 30 |
| D5 | 1.5 m | Russian speech from a loudspeaker | 30 |
| D6 | 0.5 m | you wearing headphones, Zoom call active | 30 |

A script prompts you at random intervals of 4–10 s and logs the prompt time; each
trial is one utterance. Record the ambient level for each condition with a phone
sound-level app (approximate) and the level of your speech at the laptop.

### 6.4 Noise robustness sweep

Take the D1 (0.5 m, quiet) and D2 clips as clean positives and mix each digitally with
noise at fixed signal-to-noise ratios, where
SNR = 10·log₁₀(P_speech / P_noise) and P_speech is measured over the VAD-active part
of the clip only.

| Noise type | Source |
|---|---|
| Stationary and household noise | MUSAN `noise` |
| Music | MUSAN `music` |
| Babble (competing talkers) | DNS Challenge noise set, and overlapped Common Voice Russian |
| Keyboard typing and fan | Recorded on this laptop |

SNR levels: clean, 20, 15, 10, 5, 0 dB. That is 4 noise types × 5 levels + clean,
each over 60 clips. Digital mixing complements, and does not replace, the real
conditions D4–D5.

## 7. Procedure

1. Capture environment. Choose the phrase (section 5).
2. Collect data: generate synthetic sets; you record real positives over at least three
   days; assemble negatives. Freeze the test manifests **before** training anything.
3. Train K0. Evaluate as system (a) on all test sets, sweeping θ from 0.05 to 0.95 in
   steps of 0.01. If recall on P-real at 1 FA/h is below 50%, H1 is in doubt: train K3
   in parallel from here on.
4. Train K1 (add your real training positives). Evaluate as in step 3.
5. Mine hard negatives: run K1 over the *training* portion of your class audio and the
   Common Voice train split at a low threshold; add the triggering segments as
   negatives; train K2. Evaluate.
6. Choose the best variant by FRR at 0.5 FA/h on a validation split (not the test set).
7. Evaluate systems (a), (b), (c) with the chosen KWS on the frozen test sets:
   - (a): sweep θ.
   - (b): fix the VAD threshold at its default, sweep θ; then repeat for VAD thresholds
     0.3 and 0.7.
   - (c): sweep θ₁ over the permissive range; the verification rule is fixed in advance
     (section 4). Record the ASR decode time for each trigger.
8. Evaluate (d) on its English phrase: you record 30 positives at 0.5 m; negatives are
   the same N sets. Record its FAR and FRR at the default threshold 0.5 and its score
   stream over P-real (expected: no detections).
9. Latency: for each detected positive, compute detection latency against the
   hand-verified end of the phrase (from forced alignment of the positive clip).
10. Resource measurements, each 10 minutes × 3, alternating with idle baselines, on
    battery: (i) microphone tap only; (ii) + KWS (system a); (iii) + VAD and KWS always
    (to cost the VAD); (iv) VAD-gated KWS (system b) in silence and in continuous
    speech; (v) system (c) with a trigger forced every 60 s.
11. Recorder impact: run the S2 recorder for 30 minutes in a Zoom call with voice
    activation off, then 30 minutes with it on, same devices. Compare dropped buffers,
    zero-buffer events, and audio identity (the recorded microphone track must be
    bit-identical in format and free of any gain or processing change; confirm that
    voice-processing I/O is not enabled, since it ducks audio and is reported to cut
    Zoom's input [C]).
12. Toggle test: with voice activation switched off and no recording running, confirm
    the microphone is released (the system recording indicator goes off) and the
    detector's CPU time stops increasing.
13. Calibrate: choose the operating thresholds (section 8.3) and write them down with
    the resulting FAR and FRR and their confidence intervals.

## 8. Metrics

### 8.1 Definitions

| Metric | Definition |
|---|---|
| False accepts (FA) | triggers in negative audio (after refractory merging; for (c), after verification) |
| **FAR** | FA / T, with T hours of negative audio; unit: false accepts per hour. Reported per negative set and pooled |
| **FRR** | 1 − (positive trials with a trigger whose time falls in [phrase start, phrase end + 1.0 s]) / (positive trials) |
| Recall | 1 − FRR |
| **Detection latency** | t_trigger − t_phrase-end, where t_trigger is the time the decision is available (for (c): after ASR verification completes). Median and 95th percentile (ms) |
| Accuracy at distance | recall at 0.5 m, 1.5 m, 3 m (conditions D1–D3) at the operating threshold |
| Noise robustness | recall as a function of SNR per noise type at the operating threshold; and SNR₅₀, the SNR at which recall falls to 50% |
| FAR in Russian conversation | FA / hours on N-ru and N-class |
| FAR in Spanish conversation | FA / hours on N-es |
| Same-speaker FAR | FA / hours on N-you, with a separate count of triggers on natural «слушай» |
| Verification rejection of true positives | positives passed by KWS and rejected by ASR / positives passed by KWS |
| Verification reduction factor | FAR of (a) at θ₁ ÷ FAR of (c) at θ₁ |
| CPU | ms of CPU per second of audio, and percent of one core (mean, 95th percentile) |
| Memory | peak physical footprint of the detector (MB) |
| Energy | Δ mW over idle baseline, per configuration in step 10; and Δ mWh per hour = Δ mW |
| VAD duty cycle | fraction of frames on which VAD is active, in silence, in class, in conversation |
| Recorder impact | dropped buffers, zero-buffer events and lost milliseconds with activation on minus off |

### 8.2 Threshold, FAR and FRR

Let S⁺ be the peak score in a positive trial and S⁻ the peak score in a negative
window. Then, as functions of the threshold θ:

- FRR(θ) = P(S⁺ < θ), which is non-decreasing in θ.
- FAR(θ) = (number of negative-audio triggers at θ) / T, which is non-increasing in θ.

Raising θ trades false accepts for false rejects. The trade-off is shown as a
**DET curve**: FRR on the vertical axis against FAR (false accepts per hour, log scale)
on the horizontal axis, one curve per system and per KWS variant, with the vertical
axis on a normal-deviate (probit) scale so that roughly Gaussian score distributions
plot as straight lines. Curves lower and further left are better.

There is no equal-error-rate for wake words because FAR is a rate per hour, not a
probability; the operating point is chosen on the curve by policy.

For (b), VAD gating multiplies both the opportunities for a false accept and, if VAD
misses speech, the detections: FRR_b(θ) ≥ FRR_a(θ) and FAR_b(θ) ≤ FAR_a(θ). The DET
curves show whether the trade is favourable.

For the cascade (c), with first-stage threshold θ₁ and verification pass rates
v⁺ (for true phrases) and v⁻ (for false triggers):

- FRR_c(θ₁) = 1 − (1 − FRR_a(θ₁)) · v⁺
- FAR_c(θ₁) = FAR_a(θ₁) · v⁻

So a permissive θ₁ (low FRR_a, high FAR_a) can be combined with a strict verifier
(v⁻ ≪ 1) as long as v⁺ stays near 1. v⁺ and v⁻ are measured, and v⁻ is reported
separately for N-class, N-ru, N-es and N-you because a Russian ASR will, correctly,
transcribe a naturally spoken «слушай»; only the two-word requirement rejects it.

Expected main-pipeline wake-ups per hour = FAR_a(θ₁) (each costs one short ASR decode),
which is the reason for reporting FAR_a at θ₁ even when FAR_c is excellent.

### 8.3 Threshold calibration

1. Plot the DET curves on a validation split.
2. For (a) and (b): the operating threshold is the lowest θ whose pooled validation FAR
   is ≤ 0.5/h.
3. For (c): choose θ₁ as the lowest threshold whose FAR_a is ≤ 6/h (at most one
   spurious ASR decode every ten minutes), then confirm FAR_c.
4. Report test-set FAR and FRR at those fixed thresholds. Thresholds are never tuned on
   the test sets.
5. Record a "sensitivity" mapping for the product's settings slider: five named
   positions mapped to thresholds, each with its measured FAR and FRR.

## 9. Sample-size reasoning and statistical bounds

### 9.1 Hours of negative audio

Model false accepts as a Poisson process with rate λ per hour. Observing k false
accepts in T hours:

- Point estimate: λ̂ = k / T.
- Exact two-sided 95% interval (Garwood):
  λ_low = χ²(0.025; 2k) / (2T), λ_high = χ²(0.975; 2k + 2) / (2T).
- One-sided 95% upper bound: λ_up = χ²(0.95; 2k + 2) / (2T).
- **Rule of three:** for k = 0, λ_up = −ln(0.05) / T ≈ 3 / T.

One-sided 95% upper bounds, as (bound × T):

| k observed | λ_up × T |
|---|---|
| 0 | 3.00 |
| 1 | 4.74 |
| 2 | 6.30 |
| 3 | 7.75 |
| 5 | 10.51 |

Hours needed to demonstrate a target rate with 95% confidence:

| Claim | With 0 FA | With 1 FA | With 2 FA |
|---|---|---|---|
| FAR < 0.5 / h (Phase 0 gate) | 6 h | 9.5 h | 12.6 h |
| FAR < 0.2 / h (Phase 6 target) | 15 h | 23.7 h | 31.5 h |
| FAR < 0.1 / h | 30 h | 47.4 h | 63 h |

The ≥ 32 h of negative audio in section 6.2 therefore lets the Phase 0 gate be decided
even with several false accepts, and lets the 0.2/h target be assessed if at most two
occur. Per-set rates (for example N-class with 2–4 h) have wide intervals — with zero
false accepts in 3 h the bound is only 1/h — so per-set results are reported with their
intervals and the gate is evaluated on the pooled rate **and** on the requirement that
N-class shows no more than its share. Class audio is the scarcest and most important
negative set; every class recorded during Phase 0 is added to it.

False accepts are not truly Poisson (they cluster by speaker and topic), so intervals
are also computed by bootstrap over recordings; the wider of the two is reported.

### 9.2 Number of positive trials

FRR is a binomial proportion. With n trials and x misses, report the Wilson 95%
interval. Examples at n = 180 pooled: x = 9 (5%) → about 2.7%–9.2%; x = 18 (10%) →
about 6.4%–15.3%. To claim FRR ≤ 10% with the one-sided 95% bound below 10% requires
about x ≤ 11 of 180 (6.1% observed). Per-condition cells of 30 trials have wide
intervals (3 misses of 30 → about 3.5%–25.6%); they show the *shape* of degradation
with distance and noise, not precise values. If the pooled result is near the gate,
record a second batch of 180 on other days.

Held-out real positives (30% of 50–200, i.e. 15–60 clips) come from the earlier data
collection; the 180 structured trials of section 6.3 are recorded separately, after
training data is frozen, and are never used for training.

### 9.3 Energy

Package power on an idle laptop fluctuates by tens of milliwatts. With the expected
detector cost of the same order, ten-minute windows repeated three times in
alternation with baselines are needed to see a difference; if the difference between
conditions is smaller than the spread between repetitions, report "not measurably
different", which is an acceptable answer to H4.

## 10. Pass / fail

**Phase 0 gate (plan section 6).** System (c) with the chosen KWS is **feasible** if,
at thresholds fixed on validation data:

- pooled FAR ≤ 0.5 false accepts per hour, with the one-sided 95% upper bound reported;
- FRR ≤ 10% pooled over conditions D1, D2, D4, D5, D6 (3 m is reported, not gated);
- no additional dropped buffers or zero-buffer events in the class recorder with
  activation on.

Reported against the Phase 6 targets, not gated now: FAR ≤ 0.2/h, FRR ≤ 10% at 0.5 m
and at 1.5 m separately, median latency ≤ 600 ms, detector CPU < 5% of one core.

**If the gate fails:**

1. H1 failed (K0–K2 cannot separate the phrase) → evaluate K3 (from-scratch log-mel
   model); if that passes, adopt it.
2. FAR passes but FRR fails → collect more real positives, add the per-user verifier V,
   reconsider the phrase (more phonemes).
3. FAR fails only on N-class → suspend detection while a class recording is active and
   use the hotkey in class; voice activation is offered outside class.
4. Nothing passes → Phase 6 is replaced by hotkey push-to-talk, with the wake word kept
   as an experimental setting. This does not block Phases 1–5.

## 11. Decision rules

### 11.1 Is custom training justified?

Research already established that no pretrained Russian wake-word model exists and the
only commercial option is not usable offline for personal use [P]; so for a Russian
phrase the alternative to custom training is *no wake word*. The benchmark decides the
following, in order:

| Observation | Decision |
|---|---|
| K0 (synthetic only) meets the gate as system (c) | Custom training is justified and cheap. Still record real positives for testing |
| K0 fails, K1 or K2 meets the gate | Custom training **with your recordings** is justified; the product needs an enrolment step (record the phrase N times) and the pipeline to retrain |
| Only K3 meets the gate | Custom training justified with a from-scratch model; drop the English embedding backbone |
| (d) meets its operating point on English, and no Russian variant meets the gate | The method works on this hardware but Russian transfer does not; offer an English or Spanish phrase (your decision) or stay with the hotkey |
| (d) also fails its published operating point here | The environment (microphone, room) is the problem; fix capture before blaming models |

Custom training is considered **not** justified only if no Russian variant reaches the
gate after rounds K0–K3.

### 11.2 Which system?

| Observation | Decision |
|---|---|
| (c) reduces FAR by ≥ 5× over (a) at equal FRR + 3 points (H3 holds) | Adopt (c) |
| (a) alone meets the Phase 6 targets | Adopt (a); keep verification as an optional setting |
| (b) lowers Δ energy by ≥ 20% relative to (a) without raising FRR by more than 1 point | Add VAD gating |
| (b) shows no measurable energy saving (H4 holds) | Do not gate; use VAD only for end-of-command detection and for suppressing triggers in non-speech |

## 12. Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S6.1` FAR (pooled and per negative set, with intervals) per system at operating threshold
- `S6.2` FRR (pooled and per condition D1–D6, with intervals) per system
- `S6.3` DET curves per system and KWS variant (figure + table of selected points)
- `S6.4` detection latency per system
- `S6.5` recall at 0.5 / 1.5 / 3 m
- `S6.6` recall against SNR per noise type; SNR₅₀
- `S6.7` FAR in Russian conversation, Spanish conversation, your own speech, class audio
- `S6.8` verification pass rates v⁺, v⁻ and reduction factor
- `S6.9` CPU, memory, Δ energy per configuration; VAD duty cycle
- `S6.10` recorder impact with activation on vs off; toggle test result
- `S6.11` operating thresholds and sensitivity mapping
- `S6.12` decisions under section 11

Diagnostic artefacts kept locally (not in git): score streams, false-accept audio
snippets with timestamps and scores. In the product, continuous microphone audio from
monitoring is not retained by default; this benchmark is an explicit, time-limited
exception on data you chose to record.

## 13. Threats to validity

- **One speaker.** The detector is tuned to you; results say nothing about other voices,
  which is acceptable for a personal app and is stated in the product.
- **Few class hours.** The negative set that matters most is the smallest. A teacher who
  says «слушай» often may produce a different FAR than the pooled figure suggests.
- **Played-file negatives** bypass the room and microphone; real far-field Russian
  speech may trigger differently. N-home and conditions D4–D5 partly cover this.
- **Synthetic positives** may teach the model TTS artefacts; the held-out TTS voice and
  your real positives detect this.
- **Recording-session effects.** Positives recorded in a few sittings share noise and
  mood; record across days and keep whole days out of training.
- **Read speech vs spontaneous use.** Saying the phrase on a prompt is not the same as
  saying it mid-task; add 20 unprompted uses over a week and score them separately.
- **Poisson assumption** for false accepts is approximate; bootstrap intervals are
  reported alongside.
- **ASR verifier dependence.** System (c) inherits the S3 model's errors on your accent;
  if S3 changes the ASR model, v⁺ and v⁻ must be re-measured.
- **Energy** measurements on a general-purpose OS are noisy; small effects may be
  unresolvable.
- **Lid closed:** the microphone is hardware-disconnected [P], so no measurement applies.
- **Locked-screen behaviour** of the microphone was not confirmed in research; record
  what happens when the screen locks during step 10.
- **Licences:** openWakeWord's pretrained models are non-commercial [P] and are used
  only as a reference; per-voice licences of TTS voices used for synthetic positives
  must be checked.
