# Feasibility: local text-to-speech and Russian stress

Evidence tags: **[M]** measured on this machine (2026-12-03) · **[P]** primary source ·
**[C]** community report · **[E]** estimate. No TTS engine has been run on the target M5.

## Verdict

Local Russian pronunciation is feasible with **Silero v5** driven by explicit stress
marks. For a learner, correct lexical stress matters more than voice naturalness, so the
design does not trust the TTS engine's own stress guess: stress comes from a dictionary
first and a neural accentor second, and the UI shows the marked text that will be spoken.
Silero's licence is CC BY-NC-SA, acceptable for a personal, non-distributed app and a
blocker for paid distribution. Spanish uses Kokoro or Apple's built-in voices. There are
no published speed or memory figures for any Russian TTS on Apple Silicon; spike S5
measures them along with stress accuracy.

Related: [knowledge.md](knowledge.md) (lexicon sources) ·
[ADR 0008](../adr/0008-silero-tts-explicit-stress.md) ·
[ADR 0012](../adr/0012-deterministic-lexicon-before-llm.md) · [S5 protocol](../benchmarks/s5-tts.md)

---

## 1. Requirements recap

Pronounce single words and example sentences. Russian lexical stress must be right,
including homographs (за́мок / замо́к) and ё. Spanish also needed. Local, low memory, low
latency for interactive use.

## 2. TTS engines

| Engine | Russian quality / stress | Spanish | Speed / memory | Licence | Integration |
|---|---|---|---|---|---|
| **Silero v5_6_ru** | 5 voices; auto-stress and homographs built in; accepts manual `+` marks [P] https://github.com/snakers4/silero-models. Rated 4/5 naturalness with good stress [C] https://habr.com/ru/articles/991844 | `v3_es` only (older generation) | 10–15 s sentence in 2.6 s on a desktop CPU [C] same Habr; RTF ≈ 0.04 [C] https://huggingface.co/Dimitrius174/silero-v5-tts-ru | CC BY-NC-SA 4.0 [P] https://github.com/snakers4/silero-models/blob/master/LICENSE. Personal use fine; no selling or bundling in a paid product | PyTorch in the Python engine |
| **Piper** | Voices denis, dmitri, irina, ruslan [P] https://huggingface.co/rhasspy/piper-voices/tree/main/ru/ru_RU; stress from espeak-ng rules, expect errors [E] | Voices exist [E] | Very fast on CPU, small models [E] | Engine GPL-3.0 [P] https://github.com/OHF-Voice/piper1-gpl; voice licences vary, ruslan reportedly NC [C] https://huggingface.co/Mr-J-369/TTS-Russian | Python or C library |
| **Kokoro-82M** | No Russian [P] https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md. Community `kokoro-ru` port uses RUAccent, 3 voices [C] https://huggingface.co/zaakirio/kokoro-ru | 3 voices | 82M parameters, light | Apache-2.0 [C] https://tts.ai/blog/open-source-text-to-speech-guide-2026/ | mlx-audio (has a Swift package) [P] https://github.com/Blaizzy/mlx-audio |
| **Qwen3-TTS** (0.6B / 1.7B) | Russian official; cloning "excellent", preset voices slightly accented [C] Habr | Yes | 15 s on an RTX 5070, 40 s on CPU [C] Habr; in mlx-audio, no Mac RTF found | Apache-2.0 [P] https://github.com/QwenLM/Qwen3-TTS | mlx-audio |
| **Chatterbox Multilingual** | Russian among 23 languages [P] https://huggingface.co/ResembleAI/chatterbox; "not quite good", stress mistakes [C] Habr | Yes | Slow on CPU (31 s) | MIT | mlx-audio |
| **F5-TTS Russian (Misha24-10)** | 4.5–5/5; trained with `+` stress marks, recommends RUAccent [P] https://huggingface.co/Misha24-10/F5-TTS_RUSSIAN | No | 2.3 s on GPU, 129 s on CPU [C] Habr; not in mlx-audio's list | CC BY-NC-4.0 | Heavy sidecar |
| **XTTS-v2** | 3/5, intonation glitches [C] Habr | Yes | ~20 s | Coqui Public Model License [P] https://huggingface.co/coqui/XTTS-v2; non-commercial status not confirmed here | Sidecar |
| **Fish S1-mini / S2-Pro** | S1-mini lists Russian; S2 Russian unconfirmed | [E] | Heavy [E] | CC BY-NC-SA / Fish Research License, both non-commercial [P] https://huggingface.co/fishaudio/s1-mini | Not recommended |
| **Apple AVSpeechSynthesizer** | Only Milena (compact) is installed on this Mac [M]. Stress accuracy unmeasured; IPA override reported ignored on macOS 11 [C] https://developer.apple.com/forums/thread/684500 | Mónica, Paulina [M] | Instant, no model memory | OS built-in | Native Swift |

The timing figures in the Habr comparison are from a desktop PC, not a Mac, and each
refers to one test sentence.

## 3. Stress tools

| Tool | Accuracy (self-reported) | Size / speed | Licence | Evidence |
|---|---|---|---|---|
| **silero-stress** | 100% on ~4M dictionary forms; homographs F1 0.92, 94% accuracy; 60–70% on unknown words; restores ё | ~50 MB; 0.5 ms/word | MIT | [P] https://github.com/snakers4/silero-stress |
| **RUAccent** | 0.96 on homographs, 0.97 on other words [P] https://aclanthology.org/2025.coling-main.444; a derived package reports 0.82 on homographs [C] https://pypi.org/project/stressonnx/; restores ё | Tiny model needs ≥ 512 MB RAM; ONNX with a CoreML device option | MIT | [P] https://github.com/Den4ikAI/ruaccent |

There is no common benchmark between the two. The silero-stress README lists x86-64 with
AVX as a requirement; whether it runs on arm64 is unconfirmed. StressRNN was not
researched.

## 4. Stress pipeline

```mermaid
flowchart LR
  IN["Word or sentence"] --> LEX{"In lexicon?\n(OpenRussian / Wiktionary)"}
  LEX -- "yes, unambiguous" --> MARK["Stress-marked text"]
  LEX -- "homograph or missing" --> ACC["Neural accentor\n(RUAccent / silero-stress)"]
  ACC --> MARK
  MARK --> UI["Shown to the learner\n(source: dictionary / model)"]
  MARK --> TTS["Silero v5 with + marks"]
  TTS --> WAV["Audio saved to the vault entry"]
```

- A dictionary hit is deterministic; a model guess is labelled as such in the UI and in
  provenance, so a wrong stress can be corrected by hand and the correction is kept.
- Homographs in a sentence need context, which only the neural accentor provides.
- Lexicon sources and their licences are in [knowledge.md](knowledge.md).

## 5. Recommendation

- **Russian primary:** Silero v5_6_ru in the Python engine, always fed explicit `+`
  stress marks produced by the pipeline above, behind `TTSPort` and `StressPort`.
- **Spanish:** Kokoro via mlx-audio (Apache-2.0), or Apple's Mónica/Paulina for zero
  footprint.
- **Fallback:** `AVSpeechSynthesizer` (Milena) — zero footprint, stress control unverified.
- **If Slushai is ever distributed:** Qwen3-TTS 0.6B (Apache-2.0, Russian and Spanish) at
  higher memory and latency cost, replacing Silero behind the same port.

## 6. Not confirmed

- **Mac performance:** no Apple Silicon RTF or memory figures for any Russian TTS.
- **Apple voices:** whether enhanced or premium Russian voices can be downloaded on macOS 26.
- **Piper:** Russian voice quality and per-voice licences.
- **mlx-audio:** it names Russian only for KugelAudio; Russian through its Qwen3-TTS and
  Chatterbox ports is likely but unlisted.
- **silero-stress on arm64.**
- **XTTS-v2 and Kokoro licences** were not read at source.
- **Stress accuracy of any engine on your actual vocabulary** — all figures are
  self-reported by the tool authors.

## 7. Open questions for Phase 0

| Question | Spike |
|---|---|
| Word-stress accuracy of dictionary + accentor on a 200-word list (target ≥ 98%) | S5 |
| Homograph accuracy in 30 sentences: RUAccent vs silero-stress | S5 |
| Does Silero honour every explicit `+` mark, including on ё and secondary stress | S5 |
| Silero latency (single word, sentence) and peak RSS on the M5 | S5 |
| Does silero-stress run on arm64 at all | S5 |
| Spanish voice choice: Kokoro vs Apple voices, by listening test | S5 |
| Are premium Russian system voices available on macOS 26 | S5 |
| Footprint of TTS + accentor alongside the resident LLM | S7 |
