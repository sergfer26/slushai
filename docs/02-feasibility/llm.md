# Feasibility: local LLM (GigaChat 4 37B and alternatives)

Evidence tags: **[M]** measured on this machine (2026-12-03) · **[P]** primary source ·
**[C]** community report · **[E]** estimate or extrapolation. Nothing here has been
benchmarked on the target M5 except the hardware facts.

## Verdict

GigaChat 4 37B (`ai-sage/GigaChat4-37B-A4B`) is a real, downloadable model, but it does
not fit a 24 GB M5 at usable quality next to the other Slushai workloads. The official
4-bit build is 23.3 GB; the only build inside the 12–14 GB LLM budget is a community
2-bit quantisation whose Russian perplexity is 29% worse, running on an unmerged
llama.cpp draft PR with no published Apple Silicon measurement. The recommended primary
model is **GigaChat 3.1 Lightning** (same family, 10B MoE, MIT, 6.5–8.8 GB, upstream
llama.cpp). GigaChat 4 37B stays the tracked target behind `LLMPort` and gets a
time-boxed experiment in Phase 0 (spike S1b).

Related: [memory-budget.md](memory-budget.md) · [measurements.md](measurements.md) ·
[ADR 0003](../adr/0003-primary-llm.md) · [ADR 0004](../adr/0004-llama-cpp-runtime.md) ·
[S1 protocol](../benchmarks/s1-llm.md)

---

## 1. GigaChat 4 37B — facts

| Property | Value | Evidence |
|---|---|---|
| Exact name | `ai-sage/GigaChat4-37B-A4B`; siblings `-bf16`, `-base`, `-checkpoints`, `-GGUF`; flagship `GigaChat4-708B-A41B` | [P] https://huggingface.co/ai-sage |
| Release date | Not on the card. Secondary sites say 2026-11-26 | [C] https://labmemo.com/gigachat4-sber-open-weights-2026-11/ |
| Parameters | 37B total, 4B active per token (HF metadata says 38B) | [P] https://huggingface.co/ai-sage/GigaChat4-37B-A4B |
| Architecture | Mixture-of-experts: 32 layers, hidden size 2560, 192 routed experts, 8 active + 1 shared, one MTP layer | [P] same card |
| Attention | Hybrid: 24 linear-attention (GatedDeltaNet) layers with fixed-size recurrent state; 8 sparse-attention (DSA/MLA) layers selecting 2,048 earlier tokens per query | [P] same card |
| Config details | Vocab 128,256; 32 attention heads; low-rank KV (rank 512); full attention on layers 3, 7, …, 31. From a tool summary of `config.json`, not the verbatim file. No conventional KV-head/GQA figure; head dim not confirmed | [P, summarised] https://huggingface.co/ai-sage/GigaChat4-37B-A4B/raw/main/config.json |
| Native context | 1,048,576 tokens | [P] model card |
| Licence | "Noncommercial License 1.0": personal study and hobby use permitted, no territorial limits; commercial use prohibited, including generating outputs for commercial purposes | [P] https://huggingface.co/ai-sage/GigaChat4-37B-A4B/blob/main/LICENSE.txt |
| Benchmarks on card | BFCL 72, JSONSchemaBench results. No MERA score, no translation benchmark | [P] model card |

Licence notes: quantised versions likely count as derivatives under the same terms [E].
A community MLX card calls the licence "Noncommercial License for individuals 1.0", while
the licence text as summarised also allows organisations; the naming conflict is
unresolved. Personal use of Slushai is fine; a commercial product would not be.

## 2. Formats and runtime support

| Format | Quantisations and file size (GB) | Evidence |
|---|---|---|
| Official GGUF | Q4_K_M 23.3 · Q6_K 31.5 · Q8_0 40.7 · BF16 76.6 | [P] https://huggingface.co/ai-sage/GigaChat4-37B-A4B-GGUF |
| Community imatrix GGUF | IQ2_M 13.3 · IQ3_XXS 15.5 · IQ3_M 17.4 · IQ4_XS 20.6 · Q5_K_M 27.2 | [C] https://huggingface.co/skyzer4ever/GigaChat4-37B-A4B-imatrix-GGUF |
| Community MLX | 4-bit 22.3 · 8-bit 39.8 · BF16. No 3-bit or DWQ found | [C] https://huggingface.co/Xylolabs/GigaChat4-37B-A4B-MLX-4bit |

| Engine | Status | Evidence |
|---|---|---|
| llama.cpp | **Not upstream.** PR #32767 (opened 2026-11-21) is an open draft of over 7,000 lines that needs a rebase, has build failures and an MTP-drafting crash; reviewers objected to its size. Nobody in the PR mentions Metal or Apple Silicon | [P] https://github.com/ggml-org/llama.cpp/pull/32767 |
| Ollama / LM Studio | The card gives `ollama run hf.co/ai-sage/GigaChat4-37B-A4B-GGUF:Q4_K_M` and an LM Studio deep link. Whether stock builds load a non-upstream architecture is unconfirmed; assume they do not | [E] |
| MLX-LM | Community card requires `mlx-lm==0.32.2`, a separately downloaded `gigachat4.py`, and `--trust-remote-code`. No upstream PR found | [C] Xylolabs card |
| Chat template | Reasoning on by default; disable with `chat_template_kwargs.reasoning=false`. `llama-server` needs `--jinja --reasoning-format deepseek`. Tool calls use a custom "GCML" format | [P] GGUF card, PR |

`--trust-remote-code` executes third-party Python; for a privacy-first app that is a
supply-chain risk in addition to a maintenance one.

## 3. Memory mathematics

### 3.1 Weights

For N parameters at b bits each:

$$M_{\text{weights}} \approx \frac{N\,b}{8}\ \text{bytes}$$

The nominal bit-width understates real files, because embeddings, norms and some
sensitive tensors are kept at higher precision. The useful quantity is the **effective
bits per weight**:

$$b_{\text{eff}} = \frac{8 \cdot \text{file size (bytes)}}{N}$$

With N = 37×10⁹ and decimal GB:

| Build | File (GB) | b_eff | Russian perplexity, ru-wiki | Evidence |
|---|---|---|---|---|
| Q8_0 | 40.7 | 8.80 | 9.51 | size [P]; ppl [C] skyzer4ever card |
| Q4_K_M | 23.3 | 5.04 | 9.51 | size [P]; ppl [C] |
| MLX 4-bit | 22.3 | 4.82 | not reported; 91.2% top-1 agreement with BF16 | [C] Xylolabs card |
| IQ4_XS | 20.6 | 4.45 | 9.94 | [C] |
| IQ3_M | 17.4 | 3.76 | 9.81 | [C] |
| IQ3_XXS | 15.5 | 3.35 | 10.84 | [C] |
| IQ2_M | 13.3 | 2.88 | 12.26 (+29% vs Q4_K_M) | [C] |

The b_eff column is arithmetic on the published sizes. The perplexity figures come from
one community card and have not been reproduced.

### 3.2 KV cache

For a standard transformer with L layers, n_kv key/value heads of dimension d_head,
context length T and s bytes per element:

$$M_{\text{KV}} = 2 \cdot L \cdot n_{kv} \cdot d_{head} \cdot T \cdot s$$

(the factor 2 is keys plus values; s = 2 for f16, 1 for q8_0).

GigaChat 4 does not follow this formula: only its 8 sparse-attention layers hold a
growing KV cache, with low-rank keys/values. A PR tester reports about **6.4 KB per token
at q8_0** [C] (PR #32767). Derived [E]:

| Context T | KV at q8_0 | KV at f16 (×2) |
|---|---|---|
| 8,192 | 0.05 GB | 0.10 GB |
| 32,768 | 0.21 GB | 0.42 GB |
| 131,072 | 0.84 GB | 1.68 GB |

The 24 linear-attention layers carry a fixed-size recurrent state that is independent of
T; its size is unpublished. The PR advises `-np 1` (one slot).

llama.cpp accepts `-ctk/-ctv` values f32, f16, bf16, q8_0, q5_x, q4_x, iq4_nl
[P] https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md.
MLX-LM `--kv-bits` / `--kv-group-size` were not confirmed from primary docs, and it is
unknown whether they apply to the custom GigaChat 4 model file [E].

### 3.3 Total

$$M_{\text{total}} = M_{\text{weights}} + M_{\text{KV}} + M_{\text{runtime}} + M_{\text{OS}} + M_{\text{other}}$$

The non-LLM terms sum to roughly 9.4–13.6 GB, leaving about 12–14 GB for the LLM
(weights + KV + runtime). The derivation is in [memory-budget.md](memory-budget.md).

| Scenario | LLM total (GB) | Verdict |
|---|---|---|
| GigaChat 4 Q4_K_M | 23.3 + ~1 | Impossible: exceeds RAM minus OS |
| GigaChat 4 MLX 4-bit | 22.3 + ~1 | Impossible, same reason |
| GigaChat 4 IQ3_M | 17.4 + ~1 | Exceeds the default GPU wired limit; only conceivable with every other app closed |
| GigaChat 4 IQ3_XXS | 15.5 + ~1 | Over the concurrent budget; candidate for offline batch mode only |
| GigaChat 4 IQ2_M | 13.3 + ~1 | Fits on paper with about zero headroom; quality loss; unmerged runtime |
| **GigaChat 3.1 Lightning Q6_K** | **8.8 + ~1** | **Fits with 3–4 GB headroom** |
| GigaChat 3.1 Lightning Q4_K_M | 6.5 + ~1 | Fits comfortably |

The "+ ~1" (KV + runtime overhead) is an estimate [E].

### 3.4 macOS limits

- Default GPU wired-memory limit is undocumented. Community sources put it at roughly
  66–75% of RAM, so about 16–18 GB on this machine. `sudo sysctl iogpu.wired_limit_mb=N`
  raises it and resets on reboot. [C] https://github.com/ivanopcode/devnote-override-macos-metal-vram-cap
- This machine reports `iogpu.wired_limit_mb = 0`, i.e. the system default. [M]
- MLX documents that its wired limit cannot exceed the system limit.
  [P] https://ml-explore.github.io/mlx/build/html/python/_autosummary/mlx.core.set_wired_limit.html
- Past the limit, macOS compresses and swaps and throughput collapses. [E, general knowledge]
- Apple's own M5 24 GB MacBook Pro test peaks at 17.31 GB for Qwen3-30B-A3B 4-bit, with
  nothing else running. [P] https://machinelearning.apple.com/research/exploring-llms-mlx-m5
- On unified memory, "CPU/GPU offloading" does not create capacity: both draw on the same
  RAM. It only changes which processor executes the layers.

## 4. Throughput

### 4.1 What has been measured (none of it on a Mac for GigaChat)

| Measurement | Value | Evidence |
|---|---|---|
| GigaChat 4 Q4_K_M, 8×H100 | 150 tok/s | [P] GGUF card (vendor) |
| GigaChat 4 Q4_K_M, dual EPYC, 64 threads, CPU only | 16.8 tok/s | [P] GGUF card |
| GigaChat 4, Vulkan RX 6800 XT | ~233 tok/s prefill and 30 tok/s decode at 1K context; 123 and 10 at 92K depth | [C] PR #32767 |
| GigaChat 4 on any Mac | **No measurement found** | — |
| Qwen3-30B-A3B 4-bit MLX on M5 24 GB | 17.31 GB memory; first token 3.52× faster and generation 1.25× faster than M4; absolute tok/s not in the text | [P] Apple ML Research |
| First token, 4,096-token prompt, M5 | under 3 s for the 30B MoE; under 10 s for a dense 14B | [P] same |
| Qwen3-14B 4-bit MLX on M5 24 GB | 9.16 GB in memory | [P] same |
| M5 memory bandwidth | 153 GB/s (M4: 120 GB/s); GPU Neural Accelerators need macOS 26.2+ | [P] same |

### 4.2 Bandwidth-bound estimate

Token generation on Apple Silicon is limited by how fast weights can be streamed from
memory. Each decoded token reads every active weight once:

$$\text{tok/s} \lesssim \frac{BW}{\text{bytes read per token}}$$

For a mixture-of-experts model only the active experts are read:

$$\text{bytes per token} \approx \frac{N_{\text{active}}}{N_{\text{total}}} \times \text{file size}$$

| Model | Active bytes per token | Upper bound at 153 GB/s | Realistic (30–60% of bound) |
|---|---|---|---|
| GigaChat 3.1 Lightning Q6_K | 8.78 × 1.8/10 = 1.58 GB | ≈ 97 tok/s | **30–60 tok/s** [E] |
| GigaChat 4 IQ2_M | 13.3 × 4/37 = 1.44 GB | ≈ 106 tok/s | 15–35 tok/s [E], only if Metal kernels cover the new attention ops; far lower on CPU fallback |

Both rows are theory. The active-fraction approximation ignores shared layers,
embeddings and routing overhead, so the bound is optimistic. S1 replaces these numbers.

### 4.3 Workload sizing [E]

A 90-minute class is roughly 20–30 k tokens of Russian/Spanish transcript. Summarisation
should be map-reduce over chunks of about 4 k tokens, not one long prompt: prefill cost
is paid per chunk, KV memory stays small, and a failed chunk can be retried.

## 5. Compression options

| Method | Assessment | Evidence |
|---|---|---|
| 4-bit | Largely preserves translation quality for high-resource languages. Does not fit for GigaChat 4 | [P] https://arxiv.org/abs/2508.20893 |
| 3-bit | Small measured perplexity loss on GigaChat 4 (9.81–10.84 vs 9.51) but 15.5–17.4 GB, over budget | [C] skyzer4ever card |
| 2-bit | Significant degradation in the literature; +29% perplexity measured on GigaChat 4 | [P] arXiv 2508.20893; [C] card |
| Script sensitivity | Non-Latin scripts are harmed more by quantisation, and automatic metrics understate the loss | [P] https://arxiv.org/abs/2407.03211 |
| Counter-view | k-quants do not disproportionately hurt multilingual output | [P] https://arxiv.org/abs/2503.03592 |
| Pruning | Not practical for one person; no ready-made pruned build exists | [E] |
| Knowledge distillation | Not practical for one person; a distilled model stays non-commercial under the licence | [E] |
| KV-cache quantisation | Supported in llama.cpp (`-ctk/-ctv q8_0`); minor saving here because GigaChat 4's KV is already small | [P] llama.cpp server README |
| CPU/GPU offloading | No capacity gain on unified memory | [E] |

## 6. Alternatives

| Model | Params | Quant → size (GB) | Licence | Formats | Notes | Evidence |
|---|---|---|---|---|---|---|
| GigaChat4-37B-A4B | 37B MoE (4B active) | IQ2_M 13.3; Q4_K_M 23.3 | Noncommercial | GGUF (draft PR), MLX (custom file) | Does not fit at usable quality | see above |
| **GigaChat3.1-10B-A1.8B (Lightning)** | 10B MoE (1.8B active) | Q4_K_M 6.47; Q6_K 8.78; Q8_0 11.4 | MIT | Official GGUF, llama.cpp build ≥ 8495, Ollama | MMLU-RU 0.68; tool calling | [P] https://huggingface.co/ai-sage/GigaChat3.1-10B-A1.8B-GGUF |
| T-lite-it-2.1 | 8B (Qwen3-8B base) | Q4 ≈ 5 [E] | Apache-2.0 | GGUF, Ollama | Ru Arena Hard 83.9, ruBFCL 56.5 | [P] https://huggingface.co/t-tech/T-lite-it-2.1 |
| T-pro-it-2.1 | 32B (Qwen3-32B base) | Q4_K_M 19.8 | Apache-2.0 | Official GGUF | Ru Arena Hard 92.6 at Q4; too big | [P] https://huggingface.co/t-tech/T-pro-it-2.1-GGUF |
| Gemma 4 26B-A4B | 26B MoE | Q4_K_M ≈ 17 | Apache-2.0 | GGUF, Ollama, LM Studio | Over budget | [C] https://huggingface.co/bartowski/google_gemma-4-26B-A4B-it-GGUF |
| Qwen3.5-9B | 9B | Q4_K_M ≈ 5.7–6.2 | Apache-2.0 (community-stated) | GGUF | Russian standing unverified | [C] https://huggingface.co/bartowski/Qwen_Qwen3.5-9B-GGUF |
| Qwen3-14B | 14B | MLX 4-bit, 9.16 in memory | Apache-2.0 [E] | MLX, GGUF | Measured on M5 24 GB | [P] Apple ML Research |

## 7. Structured output and tool calling

| Runtime | Support | Evidence |
|---|---|---|
| llama.cpp `llama-server` | `--json-schema`, GBNF `grammar`, schema-constrained JSON response format, function calling with `--jinja` | [P] https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md |
| MLX-LM `mlx_lm.server` | Documents `logit_bias` only; no `tools` or `response_format`. Experimental `server_v2` unverified | [P] https://raw.githubusercontent.com/ml-explore/mlx-lm/main/mlx_lm/SERVER.md |
| Constrained decoding on MLX | Third-party `llm-structured-output` package exists; Outlines' MLX integration not confirmed | [C] https://pypi.org/project/llm-structured-output/ |
| Ollama | JSON-schema `format` and tools support not checked | [E] |

For reliable schema-valid JSON, llama.cpp is the safer runtime today.

## 8. Recommendation

1. **Primary:** GigaChat 3.1 Lightning, Q6_K (8.78 GB) with Q4_K_M (6.47 GB) as the
   lighter setting, served by `llama-server` with JSON-schema-constrained output.
2. **Comparators in S1:** T-lite-it-2.1 and Qwen3-14B 4-bit. The primary is confirmed or
   replaced on measured quality, memory and speed.
3. **GigaChat 4 37B remains the tracked target** behind `LLMPort`. S1b is a one-day,
   report-only attempt to run IQ2_M and IQ3_XXS as an *offline batch mode* (Zoom closed,
   other models unloaded). Revisit when llama.cpp support merges upstream or the
   hardware changes.
4. The LLM is loaded on demand and unloaded when idle; it never runs at the same time as
   batch ASR (see [memory-budget.md](memory-budget.md)).

## 9. Not confirmed

- Any GigaChat (3.1 or 4) throughput or memory on Apple Silicon.
- GigaChat 4 head dimension and the size of the recurrent state.
- Whether Ollama / LM Studio stock builds load GigaChat 4.
- MERA ranks for any candidate (the leaderboard is JavaScript-rendered and was not retrievable).
- Spanish quality for any candidate.
- GigaChat 3.1 Lightning layer/head counts, hence its per-token KV size.
- Not researched: YandexGPT 5 Lite, Vikhr, Mistral Small.
- Ollama structured-output support; Outlines on MLX.
- The community perplexity table (single source).

## 10. Open questions for Phase 0

| Question | Spike |
|---|---|
| Decode and prefill tok/s for Lightning Q4/Q6, T-lite-it-2.1, Qwen3-14B at 1 k / 8 k / 32 k context | S1 |
| Peak memory footprint of each candidate under `llama-server` | S1 |
| Per-token KV size for Lightning (measured, since the architecture numbers are unknown) | S1 |
| JSON-schema validity rate and tool-calling reliability | S1 |
| Blind-rated quality on 30 Russian↔Spanish tasks (translation, grammar explanation, example sentences) | S1 |
| Does PR #32767 build with Metal on this machine; do IQ2_M / IQ3_XXS load; tok/s; swap | S1b |
| Does the 2-bit quality loss show up in real learner tasks, not only in perplexity | S1b |
| Effective default GPU wired limit on this machine | S1 / S7 |
| Memory pressure when the LLM runs after batch ASR with Zoom and a browser open | S7 |
