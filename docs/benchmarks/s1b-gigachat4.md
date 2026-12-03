# S1b — GigaChat 4 37B experiment (time-boxed)

Conventions: [README.md](README.md). Background: [../02-feasibility/llm.md](../02-feasibility/llm.md).

## Purpose and gate

GigaChat 4 37B is your preferred model and remains the tracked target behind `LLMPort`.
This experiment finds out whether a low-bit build can serve as an **offline batch mode**
(Zoom closed, every other model unloaded), and records the facts that nobody has
published: does it load on Apple Silicon, how fast is it, does it swap.

**Gate (plan section 6):** report only. There is no pass/fail; the result informs
decision D1 and the "revisit" conditions in ADR 0003.

**Time box: one working day.** When the box ends, write down the state reached and stop.

## Hypotheses

- H1. The llama.cpp draft PR #32767 [P] builds on macOS 26 with Metal.
- H2. IQ2_M (13.3 GB [C]) loads and generates without swap in the Quiet condition.
- H3. IQ3_XXS (15.5 GB [C]) loads within the default GPU wired limit
  (roughly 16–18 GB [C]) and generates without sustained swap.
- H4. Decode reaches 15–35 tok/s [E] if the new attention operators have Metal kernels;
  far less if they fall back to CPU.

## Candidates

| ID | Build | Size (GB) | Russian perplexity [C] |
|---|---|---|---|
| G1 | IQ2_M (community imatrix) | 13.3 | 12.26 |
| G2 | IQ3_XXS (community imatrix) | 15.5 | 10.84 |

Reference perplexity for Q4_K_M is 9.51 [C]. Q4_K_M (23.3 GB) is not attempted.

Runtime: llama.cpp built from the PR branch at a recorded commit, in a separate
directory from the build used for S1. Server flags from the model card:
`--jinja --reasoning-format deepseek`, `-np 1`, reasoning switched off via
`chat_template_kwargs.reasoning=false` [P].

Fallback if the PR does not build: the community MLX 4-bit route is too large (22.3 GB);
there is no smaller MLX build, so the experiment ends with "runtime not available".

Downloads: about 29 GB. Licence: Noncommercial 1.0 — personal use only.
Community quantisations are third-party files; verify SHA-256 against the repository
listing and run them only through llama.cpp (GGUF is data, not code). Do not use
`--trust-remote-code` routes in this experiment.

## Datasets

The S1 performance prompts (1 k and 8 k tokens) and the S1 task set T30.
Nothing new is needed from you.

## Procedure

1. Record the starting state of the PR (commit, open review comments, CI status).
2. Build with Metal. Log every build failure and the fix applied. If it does not build
   within two hours, stop and report.
3. Condition **Quiet**, and additionally quit the browser and any other large app.
   Record `vm.swapusage` and memory pressure.
4. Load G1. Record load time, footprint, and whether layers report as GPU-offloaded.
5. Generate 256 tokens from the 1 k and 8 k prompts, three repetitions each. Record
   prefill and decode tok/s, footprint peak, swap delta, memory-pressure level.
6. Watch for CPU fallback: if GPU utilisation in `powermetrics` is near zero while CPU
   is saturated, note which operators fell back (from the llama.cpp log).
7. Run T30 once with JSON schema enforced. Record schema validity and any crashes
   (the PR has a known multi-token-prediction crash [P]; disable MTP drafting).
8. Repeat steps 4–7 for G2. If G2 does not load under the default wired limit, record
   that; do **not** raise `iogpu.wired_limit_mb` without asking you first, because it is
   a system setting.
9. Compare T30 answers of the best GigaChat 4 build against the S1 winner on the ten
   grammar and example-sentence tasks, blind, rated by you.

## Metrics

| Metric | Definition |
|---|---|
| Builds | yes / no, with the commit and patches needed |
| Loads | yes / no per build |
| Decode, prefill throughput | as in S1 |
| Peak footprint | as in S1 |
| Swap delta | `vm.swapusage` used after − before (GB) |
| Memory pressure | worst level reached: normal / warn / critical |
| GPU offload | fraction of layers on Metal as reported by llama.cpp |
| Schema validity | valid / total on T30 |
| Preference | of the 10 compared tasks, how many you prefer from GigaChat 4 |

Effective bits per weight for the record: b = file size × 8 / N with N = 37×10⁹
(IQ2_M → 2.88, IQ3_XXS → 3.35).

## Sample-size reasoning

This is an existence test. Three repetitions are enough to tell 2 tok/s from 20 tok/s.
Ten preference comparisons cannot show a small quality difference; only a strong
preference (9 or 10 of 10, p ≈ 0.01–0.02 by sign test) counts as evidence.

## Outcome categories (not a gate)

| Outcome | Meaning for D1 |
|---|---|
| Does not build or load | GigaChat 4 stays a tracked target; revisit when the PR merges |
| Loads, decode < 5 tok/s or swaps | Not usable; revisit on upstream Metal support |
| Loads, ≥ 10 tok/s, no swap, quality not preferred | Keep Lightning; no batch mode |
| Loads, ≥ 10 tok/s, no swap, quality clearly preferred | Propose an optional offline batch mode for post-session summaries, for your decision |

## Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S1b.1` build and load status per build
- `S1b.2` decode and prefill tok/s
- `S1b.3` peak footprint, swap delta, memory pressure
- `S1b.4` schema validity and preference result

## Threats to validity

- A draft PR is a moving target; results describe one commit on one day.
- Community quantisations and their perplexity figures are not from the publisher.
- Perplexity on Wikipedia is a weak proxy for translation and explanation quality.
- The recurrent-state memory of the 24 linear-attention layers is unpublished, so
  footprint may exceed file size by more than expected.
- A result obtained with every other app closed says nothing about use during a class.
