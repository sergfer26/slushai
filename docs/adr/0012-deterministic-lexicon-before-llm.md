# ADR 0012 — Deterministic lexicon data before the LLM

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

A vocabulary entry carries facts a learner will memorise: lemma, part of speech,
gender, verb aspect, stress position, inflected forms. A language model produces
these fluently and is sometimes wrong, with no signal that it is. The primary
LLM is a ~10B model ([ADR 0003](0003-primary-llm.md)), which makes this more
likely. For a learning tool a confidently wrong paradigm or stress is worse than
a missing one.

Open, machine-readable sources exist for exactly these facts.

## Decision

1. Grammatical and phonological facts come from **deterministic sources behind
   `LexiconPort`**:
   - **pymorphy3** — lemma, part of speech, grammatical tags, inflection;
   - **OpenRussian** and **Wiktionary via Kaikki** — stress, translations,
     aspect pairs, paradigms;
   - Spanish: Kaikki and spaCy models.
2. **The LLM writes only what cannot be looked up:** glosses in context, usage
   notes, grammar explanations, example sentences.
3. **Every field records its source** (`pymorphy3`, `openrussian`, `kaikki`,
   `accentor`, `llm`, `user`). Fields the lexicon cannot fill may be filled by
   the LLM, marked as such and shown as unverified.
4. **LLM output is checked against the lexicon:** a generated example must
   contain a valid inflected form of the target lemma (verified with pymorphy3),
   otherwise it is regenerated.
5. The same lemmatiser feeds the search index's lemma column
   ([ADR 0010](0010-markdown-truth-sqlite-index.md)) and the stress resolver
   ([ADR 0008](0008-silero-tts-explicit-stress.md)).
6. User corrections override every source and are kept
   ([ADR 0013](0013-raw-store-and-provenance.md)).

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| LLM generates the whole entry | Silent errors in exactly the fields that get memorised; unverifiable. |
| LLM first, lexicon as validator only | Still presents LLM facts by default; coverage of validation is partial. |
| Lexicon only, no LLM | No contextual explanation or examples — the main value of the assistant. |
| A single source | Each has gaps: pymorphy3 has no stress; OpenRussian's public files are described as somewhat outdated; Kaikki's per-language Russian file is marked deprecated in favour of the full dump. |
| Neural accentor as the stress authority | It is a model, not ground truth; used only as a fallback. |

## Consequences

**Positive**
- Facts are right by construction where the dictionaries cover the word.
- Dictionary lookups are instant and need no model loaded, so basic lookup works
  while the LLM is unloaded.
- Provenance per field tells the learner what to trust.

**Negative**
- Data ingestion work: the Wiktionary extract is hundreds of MB to several GB
  and must be normalised into a local table.
- Coverage gaps for rare words, slang and multi-word expressions.
- Sources are CC BY-SA: share-alike applies to redistributed derived data (not
  an issue for personal use).
- pymorphy3 returns several analyses for ambiguous forms; context
  disambiguation is needed.

**Revisit if** measured lexicon coverage on the user's real class vocabulary is
too low, or a single better-maintained source appears.

## Evidence

- [P] pymorphy3 (MIT; dictionaries CC BY-SA) — https://github.com/no-plagiarism/pymorphy3 · https://pypi.org/project/pymorphy3-dicts-ru/
- [P] OpenRussian data (CC BY-SA 4.0) — https://github.com/Badestrand/russian-dictionary · https://en.openrussian.org/about
- [P] Kaikki Russian extract and raw data — https://kaikki.org/dictionary/Russian/index.html · https://kaikki.org/dictionary/rawdata.html
- [P] RUAccent — https://github.com/Den4ikAI/ruaccent
- [P] spaCy models — https://spacy.io/models/ru · https://spacy.io/models/es
- [E] pymorphy3's aspect and full-paradigm API details, and stress coverage in OpenRussian, were not confirmed in research; verify during ingestion.

## Related

- [ADR 0003](0003-primary-llm.md), [ADR 0008](0008-silero-tts-explicit-stress.md), [ADR 0010](0010-markdown-truth-sqlite-index.md), [ADR 0013](0013-raw-store-and-provenance.md)
- [`../02-feasibility/knowledge.md`](../02-feasibility/knowledge.md), [`../03-architecture/schemas.md`](../03-architecture/schemas.md)
- [`../benchmarks/s5-tts.md`](../benchmarks/s5-tts.md)
