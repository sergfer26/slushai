# S1 — Local LLM benchmark

Conventions: [README.md](README.md). Background: [../02-feasibility/llm.md](../02-feasibility/llm.md).

## Purpose and gate

Choose the primary LLM and quantisation (decision D1, ADR 0003) and confirm the runtime
(ADR 0004). Replace the throughput estimate of 30–60 tok/s [E] and the memory estimate
of about 10 GB [E] with measurements.

**Gate (plan section 6):** decode ≥ 20 tok/s and peak footprint ≤ 11 GB.

## Hypotheses

- H1. GigaChat 3.1 Lightning at Q6_K decodes at ≥ 20 tok/s on the M5 and peaks at
  ≤ 11 GB including a 32 k-token context.
- H2. Q6_K is not measurably better than Q4_K_M on the Russian↔Spanish task set; if
  true, Q4_K_M is preferred for the 2.3 GB it saves.
- H3. JSON-schema-constrained decoding in `llama-server` yields 100% schema-valid
  outputs for every candidate.
- H4. A 10B mixture-of-experts model gives grammar explanations of acceptable quality
  compared with an 8B and a 14B dense model.

## Candidates

| ID | Model | Build | Size (GB) | Licence |
|---|---|---|---|---|
| L1 | GigaChat3.1-10B-A1.8B (Lightning) | Q4_K_M | 6.47 [P] | MIT |
| L2 | GigaChat3.1-10B-A1.8B (Lightning) | Q6_K | 8.78 [P] | MIT |
| L3 | T-lite-it-2.1 (8B) | Q4_K_M | ≈ 5 [E] | Apache-2.0 |
| L4 | Qwen3-14B | Q4_K_M (GGUF) | ≈ 9 [E]; 9.16 GB in memory as MLX 4-bit [P] | Apache-2.0 [unconfirmed] |

Runtime: llama.cpp `llama-server`, Metal, one slot (`-np 1`), all layers on GPU,
KV cache at f16 and at q8_0. Lightning needs llama.cpp build ≥ 8495 [P].
Downloads: about 30 GB in total, from Hugging Face.

Optional, only if time allows: L2 under MLX-LM to compare engines.

## Datasets

**Performance prompts (synthetic, public text).** Three prompts of 1 k, 8 k and 32 k
tokens built by concatenating Russian Wikipedia paragraphs, measured with each model's
own tokenizer. Fixed output length of 256 tokens.

**Task set T30 (written for this project, committed to the repo).** 30 tasks, each with
a JSON schema for the answer:

| Group | n | Example |
|---|---|---|
| Russian → Spanish translation of single words with ambiguity | 5 | «замок» |
| Spanish → Russian translation | 5 | "echar de menos" |
| Sentence translation, both directions | 4 | — |
| Grammar explanation in Spanish (aspect, case, motion verbs) | 6 | "¿por qué «в школу» y no «в школе»?" |
| Example sentence using a given lemma in a required form | 5 | genitive plural of «день» |
| Vocabulary extraction from a transcript chunk | 3 | — |
| Summary of a transcript chunk | 2 | — |

Transcript chunks come from the S3 hand-labelled excerpt once it exists; until then,
from a synthetic dialogue. Tasks with a checkable answer (inflected forms) are verified
with pymorphy3; the rest are rated by you.

**You provide:** blind ratings (see procedure step 6).

## Procedure

1. Capture the environment. Condition: **Quiet**.
2. For each candidate, start `llama-server`, wait for load, record load time and
   footprint at idle.
3. Performance: for each context size (1 k, 8 k, 32 k) and each KV type (f16, q8_0),
   send the prompt with caching disabled, request 256 tokens at temperature 0.
   One warm-up, then five repetitions. Read `prompt_per_second` and
   `predicted_per_second` from the server timings and cross-check with wall-clock time.
4. Sample footprint at 1 Hz throughout; record the peak per configuration.
5. Structured output: run T30 three times per candidate with the JSON schema enforced
   (temperature 0.2, fixed seeds). Validate each output against its schema.
6. Quality: for each task, show you the candidates' answers in random order without
   labels. You rate each on a 1–5 scale for correctness and for usefulness to a
   learner, and mark any factual grammar error. Rate once; 20% of items are shown twice
   to estimate your own consistency.
7. Repeat steps 3–4 for the chosen candidate under condition **Class** as a sanity
   check (the full concurrency test is S7).
8. Stop the server; confirm footprint returns to baseline (unload works).

## Metrics

| Metric | Definition |
|---|---|
| Decode throughput | tokens generated / generation time (tok/s), median of 5 |
| Prefill throughput | prompt tokens / prompt evaluation time (tok/s), median of 5 |
| Time to first token | wall-clock from request to first streamed token (s) |
| Load time | process start to first successful health check (s) |
| Peak footprint | max `phys_footprint` of the server process tree (GB, 10⁹ bytes) |
| Bandwidth efficiency | measured decode tok/s ÷ (153 GB/s ÷ active bytes per token), where active bytes ≈ (active params / total params) × file size |
| Schema validity | valid outputs / total outputs |
| Form correctness | tasks whose required inflected form is confirmed by pymorphy3 / tasks with a required form |
| Quality score | mean rating per candidate, with a paired comparison against L2 |
| Grammar error rate | answers you marked as containing a grammar error / answers |

The measured KV cost per token is derived as
(peak footprint at 32 k − peak footprint at 1 k) / (31 × 1024) and compared with
M_KV = 2 · L · n_kv · d_head · T · bytes for the dense candidates.

## Sample-size reasoning

- Throughput varies by a few percent between runs; five repetitions give a stable
  median, and the gate (20 tok/s) is far from the estimate (30–60), so more are not needed.
- 30 tasks × 3 runs = 90 outputs per candidate. If all 90 are schema-valid, the 95%
  upper bound on the failure rate is 3/90 ≈ 3.3% (rule of three). That supports
  "works", not "never fails"; the application still validates every output.
- With 30 paired ratings, a sign test detects a preference only if one model wins
  roughly 21 or more of 30 comparisons (p < 0.05). Smaller differences are reported as
  "no detectable difference", which is itself an answer to H2.

## Pass / fail

- **Pass:** at least one candidate meets decode ≥ 20 tok/s **and** peak footprint
  ≤ 11 GB at 32 k context.
- Among passing candidates, choose by: grammar error rate, then quality score, then
  footprint. Ties go to GigaChat 3.1 Lightning (your stated family preference).
- **Fail:** no candidate passes → re-run with 16 k context and Q4 builds, then escalate
  to a decision (smaller model or shorter contexts).

## Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S1.1` decode tok/s per candidate × context
- `S1.2` prefill tok/s per candidate × context
- `S1.3` peak footprint per candidate × context × KV type
- `S1.4` load time and time to first token
- `S1.5` schema validity
- `S1.6` quality score, grammar error rate, form correctness
- `S1.7` measured KV bytes per token

## Threats to validity

- You are the only rater and are a learner, not a native speaker; subtle Russian errors
  may go unnoticed. Mitigation: pymorphy3 checks where possible; optionally ask your
  teacher to review the grammar-explanation items.
- T30 is small and written by the same agent that will write the prompts; it can
  flatter the chosen prompt style.
- Wikipedia text is not class dialogue; prefill speed is content-independent but
  quality on real transcripts is only sampled by five tasks.
- Quiet-condition throughput overstates what you get with Zoom running; S7 covers that.
- No Spanish-quality benchmark was found for any candidate [unconfirmed in research].
- The Qwen3-14B licence was not confirmed in research; confirm before adopting it.
