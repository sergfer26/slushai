# ADR 0003 — Primary LLM: GigaChat 3.1 Lightning now; GigaChat 4 37B remains the target

- **Status:** Accepted — provisional, confirmed by S1 (and S1b for the GigaChat 4 track)
- **Date:** 2026-12-03

## Context

**GigaChat 4 37B (`ai-sage/GigaChat4-37B-A4B`) is the user's preferred primary
model and remains so.** This ADR records why it is not the primary *today* and
what reopens the decision.

The machine has 24 GiB (25.77 GB) of unified memory [M]. With macOS, Zoom, a
browser, the app, ASR, TTS and the wake word, about **12–14 GB** is left for the
LLM including KV cache and runtime [E].

GigaChat 4 37B is a mixture-of-experts model (37B total, 4B active) [P]:

| Build | File size | Russian perplexity (ru-wiki) |
|---|---|---|
| Q4_K_M (official) | 23.3 GB | 9.51 |
| IQ3_M (community) | 17.4 GB | 9.81 |
| IQ3_XXS (community) | 15.5 GB | 10.84 |
| IQ2_M (community) | 13.3 GB | 12.26 (+29%) |

Sizes [P]/[C]; perplexities [C].

Three blockers:

1. **Memory.** The 4-bit build exceeds available RAM. Only the 2-bit build fits
   the budget, with essentially no headroom and measurably worse Russian.
2. **Runtime.** Its hybrid attention is not in upstream llama.cpp (PR #32767 is
   an open draft with build failures and no Metal testing) and needs a
   third-party model file with `--trust-remote-code` on MLX.
3. **No data.** Nobody has published a measurement of it on any Mac.

## Decision

- **Primary: GigaChat 3.1 Lightning** (`GigaChat3.1-10B-A1.8B`): same family,
  MIT licence, official GGUF, supported by upstream llama.cpp, tool calling.
  Q6_K is 8.78 GB (Q4_K_M 6.47 GB), leaving 3–4 GB of headroom [E].
- **Comparators in S1:** T-lite-it-2.1 (8B, Apache-2.0) and Qwen3-14B 4-bit.
  S1 picks the primary among the three on measured quality, speed and memory.
- **GigaChat 4 37B is kept as the tracked target behind `LLMPort`.** S1b
  (time-boxed, one day) builds the draft PR and tries IQ2_M and IQ3_XXS as an
  *offline batch mode* — Zoom closed, other models unloaded.

**Gates (plan section 6).** S1: ≥ 20 tok/s decode and ≤ 11 GB peak, plus
schema-valid output and blind-rated quality on 30 Russian↔Spanish tasks.
S1b: report only — does it load, tokens/s, swap.

## Conditions that reopen this decision in favour of GigaChat 4 37B

Any one of:

1. S1b shows a GigaChat 4 build loading without swap and running at a usable
   speed in batch mode, with output quality rated above Lightning's.
2. GigaChat 4 support merges into upstream llama.cpp or MLX-LM with Metal
   coverage of its attention operators.
3. A 3–4-bit build of ≤ ~12 GB appears with perplexity close to Q4_K_M.
4. The hardware changes (≥ 48 GB unified memory).
5. Lightning fails the S1 quality bar and no comparator passes.

## Alternatives considered

| Alternative | Why rejected (for now) |
|---|---|
| GigaChat 4 Q4_K_M / MLX 4-bit | 22–23 GB: does not fit. |
| GigaChat 4 IQ2_M as primary | Fits on paper only; +29% perplexity; unmerged runtime; non-commercial licence. |
| T-pro-it-2.1 (32B) | 19.8 GB at Q4_K_M. |
| Gemma 4 26B-A4B | ≈ 17 GB at Q4_K_M. |
| Pruning / distilling GigaChat 4 | Not practical for one person; derivative stays non-commercial. |

## Consequences

**Positive:** fits with headroom; permissive licence; standard runtime; the port
makes swapping models a configuration change.

**Negative:** a 10B model may be weaker at nuanced grammar explanations — the
main quality risk, measured in S1. The user's preferred model is deferred.

## Evidence

- [P] GigaChat 4 card — https://huggingface.co/ai-sage/GigaChat4-37B-A4B
- [P] Official GGUF sizes — https://huggingface.co/ai-sage/GigaChat4-37B-A4B-GGUF
- [C] Community quants and perplexity — https://huggingface.co/skyzer4ever/GigaChat4-37B-A4B-imatrix-GGUF
- [P] llama.cpp draft PR — https://github.com/ggml-org/llama.cpp/pull/32767
- [P] GigaChat 3.1 Lightning GGUF — https://huggingface.co/ai-sage/GigaChat3.1-10B-A1.8B-GGUF
- [P] T-lite-it-2.1 — https://huggingface.co/t-tech/T-lite-it-2.1
- [P] Apple M5 24 GB MLX test (17.3 GB peak for a 30B MoE, nothing else running; Qwen3-14B 4-bit 9.16 GB) — https://machinelearning.apple.com/research/exploring-llms-mlx-m5
- [P] Low-bit quantisation and non-Latin scripts — https://arxiv.org/abs/2508.20893 · https://arxiv.org/abs/2407.03211
- [E] Memory budget and throughput estimates: see `memory-budget.md`.

## Related

- [ADR 0004](0004-llama-cpp-runtime.md), [ADR 0012](0012-deterministic-lexicon-before-llm.md)
- [`../02-feasibility/llm.md`](../02-feasibility/llm.md), [`../02-feasibility/memory-budget.md`](../02-feasibility/memory-budget.md)
- [`../benchmarks/s1-llm.md`](../benchmarks/s1-llm.md), [`../benchmarks/s1b-gigachat4.md`](../benchmarks/s1b-gigachat4.md)
