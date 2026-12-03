# Feasibility: memory budget and concurrency

Evidence tags: **[M]** measured on this machine (2026-12-03) · **[P]** primary source ·
**[C]** community report · **[E]** estimate. Almost every per-component figure here is an
estimate; [measurements.md](measurements.md) lists each one with the spike that replaces it.

## Verdict

On 24 GiB of unified memory the non-LLM workloads (macOS, Zoom, a browser, the Slushai
shell and engine, ASR, TTS, embedder, wake word) need an estimated 9.4–13.6 GB, which
leaves about 12–14 GB for the LLM including its KV cache and runtime overhead. That
budget admits a 6.5–9 GB model with headroom and excludes every GigaChat 4 37B build
except a 2-bit one with no margin. Coexistence is feasible if a model scheduler enforces
three rules: nothing heavy runs during a live class, batch ASR and the LLM never overlap,
and the LLM is unloaded when idle. All of this is arithmetic on published sizes and
estimates; spike S7 measures it.

Related: [llm.md](llm.md) · [asr.md](asr.md) · [measurements.md](measurements.md) ·
[S7 protocol](../benchmarks/s7-concurrency.md)

---

## 1. Measured hardware [M]

| Quantity | Value |
|---|---|
| Chip | Apple M5 |
| CPU cores | 10 (4 performance + 6 efficiency) |
| Unified memory | 25,769,803,776 bytes = 24 GiB = 25.77 GB |
| macOS | 26.5.1 (build 25F80) |
| `iogpu.wired_limit_mb` | 0 (system default) |
| Page size | 16,384 bytes |
| Pages wired at measurement time | 191,050 → 3.13 GB |
| Pages active at measurement time | 373,620 → 6.12 GB |
| Free disk | 804 GiB |

Published for this chip: memory bandwidth 153 GB/s
[P] https://machinelearning.apple.com/research/exploring-llms-mlx-m5.
Default GPU wired limit: undocumented, roughly 66–75% of RAM → about 16–18 GB
[C] https://github.com/ivanopcode/devnote-override-macos-metal-vram-cap.

## 2. Formulas

**Weights.** For N parameters at b bits:

$$M_{\text{weights}} \approx \frac{N\,b}{8}$$

Use the effective bits per weight, derived from the real file,
$b_{\text{eff}} = 8 \cdot \text{file size} / N$, because quantised files keep some tensors
at higher precision. Example: GigaChat 4 Q4_K_M is 23.3 GB for N = 37×10⁹, so
b_eff = 5.04, not 4.

**KV cache**, standard transformer (L layers, n_kv KV heads, head dimension d_head,
context T, s bytes per element):

$$M_{\text{KV}} = 2 \cdot L \cdot n_{kv} \cdot d_{head} \cdot T \cdot s$$

It grows linearly in T and is halved by q8_0 KV quantisation relative to f16.
GigaChat 4 is an exception (8 sparse layers, low-rank KV): about 6.4 KB/token at q8_0
[C] (llama.cpp PR #32767).

**Total.**

$$M_{\text{total}} = M_{\text{weights}} + M_{\text{KV}} + M_{\text{runtime}} + M_{\text{OS}} + M_{\text{other}}$$

- M_runtime: inference-engine buffers, compute graph, tokenizer, Metal allocations.
- M_OS: kernel, WindowServer, system daemons, compressor, minimum file cache.
- M_other: every other process — Zoom, browser, editor, Obsidian, and the rest of Slushai.

**Feasibility condition.**

$$M_{\text{total}} \le M_{\text{RAM}} - M_{\text{headroom}}, \qquad
M_{\text{weights}} + M_{\text{KV}} + M_{\text{runtime}} \le M_{\text{GPU wired limit}}$$

The second inequality matters independently: a model that fits in RAM but exceeds the
GPU wired limit is paged, and throughput collapses.

**Throughput bound** (decode is memory-bandwidth limited):

$$\text{tok/s} \lesssim \frac{BW}{\text{bytes read per token}}, \qquad
\text{bytes per token}_{\text{MoE}} \approx \frac{N_{\text{active}}}{N_{\text{total}}} \times \text{file size}$$

## 3. Budget

| Term | Estimate (GB) | Basis |
|---|---|---|
| macOS + background services | 4.5–5.5 | [M] 3.1 GB wired at measurement time, plus compressor and file cache [E] |
| Zoom in a call | 0.6–1.0 | [E] |
| Browser / editor / Obsidian | 2.0–3.0 | [E] |
| Slushai shell + Python engine (no models) | 0.5–0.7 | [E] |
| ASR model loaded | 1.0–2.0 | [E] — no published RAM figure for any candidate |
| TTS + stress model + embedder | 0.8–1.2 | [E] |
| Wake word + VAD | < 0.2 | [P] model sizes (Silero VAD ≈ 2 MB); runtime overhead [E] |
| OCR (Apple Vision) | ≈ 0 | OS-managed, no model loaded by the app |
| **Non-LLM subtotal** | **9.4–13.6** | sum of the rows |
| Headroom kept free | ≈ 1.5 | [E] |
| **Left for LLM (weights + KV + runtime)** | **≈ 12–14** | 25.77 − subtotal − headroom, central range |

The extremes of the subtotal give 10.7–14.9 GB; 12–14 GB is the planning range.

## 4. Scenarios

| Scenario | Weights (GB) | + KV/runtime [E] | Against 12–14 GB budget | Against ~16–18 GB wired limit | Verdict |
|---|---|---|---|---|---|
| GigaChat 4 Q4_K_M | 23.3 | ~1 | exceeds | exceeds | Impossible |
| GigaChat 4 MLX 4-bit | 22.3 | ~1 | exceeds | exceeds | Impossible |
| GigaChat 4 IQ3_M | 17.4 | ~1 | exceeds | at or over | Only with everything else closed, if at all |
| GigaChat 4 IQ3_XXS | 15.5 | ~1 | exceeds | inside | Offline batch mode candidate (S1b) |
| GigaChat 4 IQ2_M | 13.3 | ~1 | at the limit | inside | Fits on paper, zero headroom, −29% perplexity quality |
| **GigaChat 3.1 Lightning Q6_K** | 8.78 | ~1 | **inside, 3–4 GB spare** | inside | **Recommended** |
| GigaChat 3.1 Lightning Q4_K_M | 6.47 | ~1 | inside, 5–6 GB spare | inside | Lighter setting |
| Qwen3-14B 4-bit (MLX) | 9.16 measured in memory [P] | incl. | inside | inside | Comparator |

Reference point: Apple measured 17.31 GB for a 30B MoE on this exact machine class with
nothing else running [P]. That is the practical single-process ceiling, and it is
incompatible with Zoom plus a browser.

## 5. Concurrency policy

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> LiveClass: start session
    LiveClass --> Idle: stop session
    Idle --> BatchASR: session stopped / job queued
    BatchASR --> BatchLLM: transcript ready (ASR unloaded first)
    BatchLLM --> Idle: summary written (LLM unloaded after idle timeout)
    Idle --> Interactive: dictionary / voice command
    Interactive --> Idle: idle timeout
```

| State | Loaded | Estimated Slushai footprint [E] |
|---|---|---|
| Idle | shell, engine, wake word (if enabled) | < 1 GB |
| LiveClass | + capture; **no ASR, no LLM** | < 1 GB |
| BatchASR | + ASR model | 2–3 GB |
| BatchLLM | + LLM (ASR unloaded) | 10–11 GB |
| Interactive | LLM + command ASR + TTS | 11–13 GB |

Rules enforced by the engine's model scheduler:

1. During a live class only capture and (optionally) wake word are active. Zoom is the
   memory priority; no model inference competes with the call.
2. Batch ASR and the LLM never hold memory at the same time.
3. The LLM is loaded on first use and unloaded after an idle timeout.
4. The fallback OCR model (PaddleOCR-VL) loads on demand and is released immediately.
5. `Interactive` is the tightest state: LLM + command ASR + TTS together. If S7 shows
   pressure there, the command ASR is the component to shrink.

## 6. Not confirmed

- Peak RAM for every ASR, TTS and diarization candidate (none published).
- Zoom and browser footprints on this machine.
- The effective GPU wired limit on this machine.
- Runtime overhead of `llama-server` for the candidate models.
- Whether macOS begins compressing before the nominal headroom is exhausted.

## 7. Open questions for Phase 0

| Question | Spike |
|---|---|
| Peak footprint of each LLM candidate (weights + KV + runtime) | S1 |
| Peak footprint of each ASR candidate on a 90-minute track | S3 |
| Footprint of Silero TTS + stress model | S5 |
| Footprint and CPU of the wake-word detector + VAD | S6 |
| Capture process footprint over 60 minutes | S2 |
| Memory pressure and swap during a live class with Zoom, a browser and wake word | S7 |
| Memory pressure and swap in BatchASR → BatchLLM and in Interactive | S7 |
| Whether the wired limit must be raised for the recommended model (expected: no) | S1 / S7 |
