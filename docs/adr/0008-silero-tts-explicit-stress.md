# ADR 0008 — Silero TTS fed explicit stress marks

- **Status:** Accepted — provisional, confirmed by S5
- **Date:** 2026-12-03

## Context

The app speaks single words and example sentences so the learner can imitate
them. In Russian, lexical stress is unpredictable and changes meaning; a TTS
that guesses stress wrong teaches the wrong pronunciation. Stress must therefore
be **decided before synthesis, from an auditable source**, and shown to the
learner. Spanish is also needed. TTS must be light enough to stay loaded.

## Decision

1. **Russian synthesis: Silero v5** (`v5_*_ru`), which accepts manual `+` stress
   marks, running on CPU in the engine behind `TTSPort`.
2. **Stress is resolved separately, behind `StressPort`, in this order:**
   1. dictionary lookup (OpenRussian, Wiktionary/Kaikki) for the word form;
   2. a neural accentor (RUAccent or silero-stress) for homographs in sentences
      and for out-of-dictionary words;
   3. the result is marked with its source.
3. The UI **shows the stressed text** that will be spoken, so a wrong mark is
   visible and correctable; corrections are stored.
4. **Spanish:** Kokoro (Apache-2.0) or the system voices (Mónica, Paulina).
5. **Fallback:** `AVSpeechSynthesizer` (Milena) — zero footprint.
6. Generated clips are cached by (text with stress, voice, model version).

**Gate (plan section 6, S5):** **≥ 98% correct word stress** on 200 words plus
30 sentences, with latency and memory recorded.

## Alternatives considered

| Alternative | Why rejected as primary |
|---|---|
| Let the TTS model place stress itself | Not auditable; errors are silent. |
| Piper (Russian voices) | Stress from espeak-ng rules; errors expected; engine is GPL-3.0. |
| Kokoro | No official Russian. |
| Qwen3-TTS (Apache-2.0) | Russian supported but much heavier and slower; the option if the app is ever distributed. |
| F5-TTS Russian fine-tune | Higher quality but very slow on CPU; CC BY-NC. |
| Chatterbox Multilingual, XTTS-v2 | Community tests report stress mistakes and intonation glitches. |
| `AVSpeechSynthesizer` only | Only the compact Milena voice is installed; stress control unverified. |
| LLM-supplied stress | LLMs misplace stress; contradicts [ADR 0012](0012-deterministic-lexicon-before-llm.md). |

## Consequences

**Positive**
- Stress is explicit, sourced and correctable — a teaching feature in itself.
- Fast on CPU, small, leaves memory for the LLM.

**Negative**
- **Silero is CC BY-NC-SA 4.0:** fine for personal use, incompatible with paid
  distribution.
- Homograph disambiguation in sentences is the weak point (self-reported
  accuracies of 0.92–0.96, no common benchmark).
- silero-stress lists x86-64 with AVX as a requirement; arm64 support is
  unconfirmed, so RUAccent is the first choice for the neural step.
- No Apple Silicon speed or memory figures exist for any Russian TTS.

**Revisit if** the gate fails, if the app is to be distributed (switch to
Qwen3-TTS), or if a lighter permissively licensed Russian TTS appears.

## Evidence

- [P] Silero models, stress handling, licence — https://github.com/snakers4/silero-models · https://github.com/snakers4/silero-models/blob/master/LICENSE
- [P] silero-stress — https://github.com/snakers4/silero-stress
- [P] RUAccent — https://github.com/Den4ikAI/ruaccent · https://aclanthology.org/2025.coling-main.444
- [C] Comparative listening test of Russian TTS engines — https://habr.com/ru/articles/991844
- [P] Kokoro voices (no Russian) — https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md
- [P] Qwen3-TTS — https://github.com/QwenLM/Qwen3-TTS
- [M] Installed system voices on this machine: Milena (ru), Mónica and Paulina (es).

## Related

- [ADR 0012](0012-deterministic-lexicon-before-llm.md), [ADR 0013](0013-raw-store-and-provenance.md)
- [`../02-feasibility/tts.md`](../02-feasibility/tts.md)
- [`../benchmarks/s5-tts.md`](../benchmarks/s5-tts.md)
