# ADR 0004 — llama.cpp `llama-server` as the LLM runtime

- **Status:** Accepted — provisional, confirmed by S1
- **Date:** 2026-12-03

## Context

The LLM must produce **schema-valid structured output** (summaries, vocabulary
entries, intents) and support tool calling, on Apple Silicon, for a model that
must be loaded on demand and unloaded when idle to share 24 GB with other
components. The primary model ([ADR 0003](0003-primary-llm.md)) ships official
GGUF files.

## Decision

Run the model with **llama.cpp's `llama-server`** as a child process of the
engine, behind `LLMPort`:

- Started on demand and stopped when idle by the engine's model scheduler.
- Bound to a Unix socket or loopback only ([ADR 0001](0001-local-first-opt-in-external.md)).
- Structured output via JSON-schema-constrained decoding; tool calls via `--jinja`.
- Single slot (`-np 1`); KV cache quantised to `q8_0` where quality allows.
- Every call records model file hash, quantisation, sampling parameters and
  prompt hash ([ADR 0013](0013-raw-store-and-provenance.md)).

**Gate (plan section 6, S1):** ≥ 20 tok/s decode and ≤ 11 GB peak memory on the
chosen model, and 100% schema-valid output on the task set. S1 also measures
prefill and decode at 1 k / 8 k / 32 k context.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| MLX-LM (`mlx_lm.server`) | Its server documentation lists `logit_bias` only — no `tools` or `response_format`. Constrained decoding needs a third-party package. Kept as a comparison point because Apple reports M5-specific MLX gains. |
| Ollama | Wraps llama.cpp; adds a daemon and its own model store; less control over load/unload and flags. Structured-output support was not verified in research. |
| LM Studio | GUI application, not an embeddable runtime. |
| In-process llama.cpp via Swift bindings | Couples model crashes and memory to the app that owns recording ([ADR 0002](0002-swift-shell-python-engine.md)). |

## Consequences

**Positive**
- Documented JSON-schema and grammar constraints: the most reliable route to
  valid structured output today.
- Process isolation: killing the server reclaims all model memory immediately.
- GGUF is the format every candidate model publishes.

**Negative**
- A cold start costs model load time on each on-demand launch (to be measured).
- May be slower than MLX on M5 for some models.
- GigaChat 4 would require a custom build of an unmerged PR.

**Revisit if**
- S1 shows MLX is materially faster on this machine **and** a reliable
  constrained-decoding path exists for it.
- The gate fails on throughput for all candidate models.

## Evidence

- [P] llama.cpp server: `--json-schema`, GBNF grammars, function calling with `--jinja`, `-ctk/-ctv` cache types — https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- [P] `mlx_lm.server` documented parameters — https://raw.githubusercontent.com/ml-explore/mlx-lm/main/mlx_lm/SERVER.md
- [P] MLX on M5 (first-token and generation speed-ups vs M4) — https://machinelearning.apple.com/research/exploring-llms-mlx-m5
- [C] `llm-structured-output` for MLX — https://pypi.org/project/llm-structured-output/
- [E] Decode estimate 30–60 tok/s for Lightning Q6_K from the bandwidth bound; unmeasured.

## Related

- [ADR 0003](0003-primary-llm.md), [ADR 0013](0013-raw-store-and-provenance.md)
- [`../02-feasibility/llm.md`](../02-feasibility/llm.md)
- [`../benchmarks/s1-llm.md`](../benchmarks/s1-llm.md), [`../benchmarks/s7-concurrency.md`](../benchmarks/s7-concurrency.md)
