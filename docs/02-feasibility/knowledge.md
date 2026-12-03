# Feasibility: knowledge layer, retrieval and AtlasKV

Evidence tags: **[M]** measured on this machine · **[P]** primary source ·
**[C]** community report · **[E]** estimate. Nothing in this area needed measurement to
establish feasibility; quality of retrieval is evaluated in Phase 7.

## Verdict

The knowledge layer is feasible with ordinary, light components: **Obsidian-compatible
Markdown as the single source of truth and a rebuildable SQLite index as a derived
cache** (FTS5 for lexical search, sqlite-vec for vectors, an edge table for the wikilink
graph). This is an established pattern with working open-source precedents. The one real
risk is concurrent modification while Obsidian has a file open, handled by ownership
rules and safe-write discipline. **AtlasKV is a research method, not a database**: it
trains attention heads for one specific 8B model in PyTorch on a 48 GB GPU, has no API
and no GGUF/MLX path, and solves a billion-triple scale problem this project does not
have. It is not adopted as a component; the requirement behind it is expressed as a
`KnowledgeGraphPort`.

Related: [tts.md](tts.md) (stress) · [ADR 0010](../adr/0010-markdown-truth-sqlite-index.md) ·
[ADR 0011](../adr/0011-atlaskv-not-adopted-graph-port.md) ·
[ADR 0012](../adr/0012-deterministic-lexicon-before-llm.md) ·
[ADR 0013](../adr/0013-raw-store-and-provenance.md)

---

## 1. AtlasKV

| Aspect | Finding | Evidence |
|---|---|---|
| Identity | Huang, Tsang, Bai, Song (HKUST) with Peng and Zhang (Huawei Theory Lab); arXiv October 2025, ICLR 2026 | [P] https://arxiv.org/html/2510.17934v1, https://hhy-huang.github.io/AtlasKV_page/ |
| KG2KV | Each triple becomes query-key-value data (one entity masked, relation rewritten as a noun via GPT-4o-mini) and is injected through attention, KBLaM-style | [P] arXiv |
| HiKVP | Keys clustered into 3 layers (UMAP + GMM), pruned top-k from root to leaf at inference, giving sub-linear memory. Basis of "1B triples in under 20 GB VRAM" | [P] arXiv |
| Requirements | KG-specific query heads and projection heads trained for one base LLM (not updated). Only base model used: LLaMA-3.1-8B-Instruct. All experiments on a single 48 GB GPU in bfloat16. Key encoders: all-MiniLM-L6-v2 or OpenAI embeddings | [P] arXiv |
| Languages | Evaluated on Enron and ATLAS sets; no Russian or Spanish evaluation | [P] arXiv |
| Code | MIT, 9 commits, no releases, 1 open issue. Checkpoints on OneDrive. Training and eval scripts only; no API or server. "Persistence" is JSON plus `.npy` embeddings and cluster maps | [P] https://github.com/HKUST-KnowComp/AtlasKV |
| Apple Silicon | No GGUF or MLX path. The method modifies attention inside a PyTorch model, which llama.cpp and MLX runtimes do not expose | [E], inferred from the paper and repo |

**Assessment.** Research prototype. It cannot replace the vault and is not a realistic
complement either:

- It addresses billion-triple scale; Slushai will hold thousands of notes.
- It binds the system to one 8B model with custom-trained heads, defeating the
  replaceable-`LLMPort` requirement.
- It would compete for the same 24 GB the main LLM needs
  (see [memory-budget.md](memory-budget.md)).
- KG construction as published uses a cloud model (GPT-4o-mini), contrary to local-first.

Treat "AtlasKV" as a requirement label — graph-aware retrieval — not as a component.

## 2. Retrieval and graph alternatives

| Option | Fit | Notes | Evidence |
|---|---|---|---|
| SQLite FTS5 | Core | `unicode61` is the default with no Russian stemming; `porter` is English-only; `trigram` gives substring/LIKE matching with a 3-character minimum; custom tokenizers via a C API | [P] https://www.sqlite.org/fts5.html |
| Snowball for FTS5 | Good | `fts5-snowball` (BSD-3) wraps libstemmer; Snowball lists Russian and Spanish. A pymorphy3-lemmatised shadow column is better than stemming [E] | [P] https://github.com/abiliojr/fts5-snowball, https://snowballstem.org/algorithms/ |
| ICU tokenizer | Skip | Not checked | [E] |
| sqlite-vec | Core | Pre-v1, breaking changes expected; pure C; Apache-2.0/MIT; float, int8 and binary vectors; successor to sqlite-vss | [P] https://github.com/asg017/sqlite-vec |
| LanceDB | Viable, heavier | Built-in FTS with Russian and Spanish stemming, ICU and ngram tokenizers; needs `optimize()` after writes | [P] https://docs.lancedb.com/search/full-text-search |
| DuckDB | Not needed | FTS docs could not be fetched | [E] |
| Kùzu | Avoid | Archived 2025-10-10; last release v0.11.3; MIT. LadybugDB continues it (MIT, Cypher, FTS, vector); its release cadence is known only from secondary sources | [P] https://github.com/kuzudb/kuzu, https://www.theregister.com/2025/10/14/kuzudb_abandoned/, https://github.com/LadybugDB/ladybug; [C] https://oneuptime.com/blog/post/2026-08-12-kuzu-archived-pin-0-11-3-fork-or-migrate/view |
| LightRAG / GraphRAG | Defer | LightRAG makes one LLM call per chunk and suggests a ~30B model as local minimum; MIT. nano-graphrag and MS GraphRAG not checked | [P] https://github.com/HKUDS/LightRAG |
| Wikilinks + frontmatter graph | Core | Edge tables in SQLite. Basic Memory does this with `- relation [[Target]]` syntax | [P] https://github.com/basicmachines-co/basic-memory |

Russian is highly inflected, so lexical search over raw text misses most forms of a word.
Indexing a lemmatised copy of each note (pymorphy3) alongside the raw text addresses that
deterministically.

## 3. Embedding models

| Model | Size / dim / context | Licence | Russian standing | Formats | Evidence |
|---|---|---|---|---|---|
| multilingual-e5-base | 12 layers / 768 / 512 | MIT | Mr.TyDi ru MRR@10 62.7 | ONNX tag | [P] https://huggingface.co/intfloat/multilingual-e5-base |
| BGE-M3 | 1024 / 8192; dense, sparse and multi-vector | MIT | 0.689 average on a 30-dataset Russian MTEB subset, per the USER card | ONNX tag | [P] https://huggingface.co/BAAI/bge-m3, https://huggingface.co/deepvk/USER-bge-m3 |
| USER-bge-m3 | ~0.4B / 1024 | Apache-2.0 | 0.706 on the same subset; Russian and English only, so unsuitable for Spanish | [E] | [P] USER card |
| Qwen3-Embedding-0.6B | 0.6B / 32–1024 (MRL) / 32K | Apache-2.0 | MTEB multilingual 64.33; no ruMTEB figure found | GGUF used by qmd | [P] https://huggingface.co/Qwen/Qwen3-Embedding-0.6B, https://github.com/tobi/qmd |
| EmbeddingGemma-300m | 0.3B / 768 (MRL) / 2048 | Gemma terms (gated) | MTEB multilingual v2 61.15 | Q8 GGUF ~300 MB via qmd | [P] https://huggingface.co/google/embeddinggemma-300m |
| ru-en-RoSBERTa | 0.4B / 512 | MIT | Full ruMTEB average not retrieved | [E] | [P] https://huggingface.co/ai-forever/ru-en-RoSBERTa |
| FRIDA | 0.8B / 512, task prefixes | MIT | Self-described top-1 under 3B on ruMTEB; no number visible | [E] | [P] https://huggingface.co/ai-forever/FRIDA |
| GigaEmbeddings | ~2.5–3B / 2048 | [E] | 69.1 ruMTEB, self-reported | Too heavy | [P] https://arxiv.org/html/2510.22369v1 |

The live ruMTEB leaderboard would not load, so there is no head-to-head ranking.
Russian-only models (USER, FRIDA, RoSBERTa) have no stated Spanish quality, and the vault
is bilingual.

## 4. Obsidian interoperability

- **Properties:** YAML frontmatter with text, list, number, checkbox, date and tags
  types. Wikilinks in properties must be quoted. Nested properties are unsupported in the
  UI, so frontmatter stays flat. [P] https://obsidian.md/help/properties
- **Bases:** a core plugin whose rows are files and columns are properties, stored as
  `.base` files; vocabulary properties get table views for free.
  [P] https://obsidian.md/help/bases
- **External edits while open:** Obsidian auto-merges ("has been modified externally,
  merging changes automatically"). Users report unreliable merges, lost text, and cases
  where the open buffer does not reload. No official documentation was found.
  [C] https://forum.obsidian.md/t/editor-add-a-toggle-to-disable-automatic-merging-of-changes-non-obsidian-sync/14874,
  https://forum.obsidian.md/t/obsidian-doesnt-reload-the-current-file-when-it-is-changed-outside-of-obsidian/114185,
  https://forum.obsidian.md/t/has-been-modified-externally-merging-changes-automatically/111594
- **Stable IDs:** an `id:` in frontmatter, with the index keyed on it rather than the
  path, survives renames. Basic Memory uses a `permalink` field this way. [P]
- **Deep links:** `obsidian://open?vault=…&file=…` or `path=`, with encoded `#Heading`
  and `#^block`; also `new`, `search`, `daily`. [P] https://obsidian.md/help/uri
- **Official CLI:** needs installer 1.12.7+, enabled in Settings → General, remote-controls
  the running app (`open`, `read`, `create`, `search`, `property:set`)
  [P] https://obsidian.md/help/cli. Routing writes through it would let Obsidian own the
  write [E].
- **Sync:** do not combine Obsidian Sync with iCloud on one vault; with iCloud, set "Keep
  Downloaded", because offloaded files are unreadable.
  [P] https://obsidian.md/help/sync-notes
- **Not researched:** Dataview conventions and attachment-folder conventions. [E]

### 4.1 Safe-write protocol [E, standard practice]

1. Slushai writes only files it created, or a fenced region it owns inside a note; it
   never rewrites user prose.
2. Before writing, re-check the file's mtime and content hash against the index; if
   changed, re-read and re-merge or abort.
3. Write to a temporary file in the same directory, then atomically rename.
4. Debounce FSEvents and ignore events whose content hash matches Slushai's own last write.
5. On an unresolvable conflict, write a sibling "conflict" copy and surface it in the UI.

```mermaid
sequenceDiagram
    participant S as Slushai engine
    participant F as Vault file
    participant O as Obsidian
    participant I as SQLite index
    S->>F: stat (mtime, hash)
    alt unchanged since index
        S->>F: write temp + atomic rename
        F-->>O: file changed (Obsidian reloads)
        F-->>S: FSEvent (own hash → ignored)
        S->>I: update row by id
    else changed by user
        S->>F: re-read, merge owned region only
        S->>F: write temp + atomic rename
    end
    O->>F: user edit
    F-->>S: FSEvent (foreign hash)
    S->>I: re-index note by id
```

### 4.2 "Markdown as truth + rebuildable index"

This is an established pattern. Basic Memory uses Markdown plus a local SQLite index and
is Obsidian-compatible (AGPL-3.0) [P] https://github.com/basicmachines-co/basic-memory.
qmd indexes Markdown into SQLite with FTS5 BM25, sqlite-vec and GGUF embedders (MIT)
[P] https://github.com/tobi/qmd. The index can be deleted and rebuilt from the vault at
any time, so index corruption never loses knowledge.

## 5. Deterministic linguistic data

| Source | Provides | Licence / size | Caveats | Evidence |
|---|---|---|---|---|
| pymorphy3 | Russian and Ukrainian POS tagging and inflection; Python 3.9–3.14 | Code MIT; dictionaries CC BY-SA, ~8.4 MB, last released January 2022 | No stress data. Aspect and full-paradigm API details not confirmed on the page [E] | [P] https://github.com/no-plagiarism/pymorphy3, https://pypi.org/project/pymorphy3-dicts-ru/ |
| OpenRussian | CSVs for nouns, verbs, adjectives and others | CC BY-SA 4.0 | Repo CSVs "a bit outdated"; audio not open. Stress marks and word counts not confirmed [E] | [P] https://github.com/Badestrand/russian-dictionary, https://en.openrussian.org/about |
| Kaikki / Wiktextract | English-Wiktionary Russian extract: 428,275 words, 904.6 MB JSONL, extracted 2026-10-30 (that per-language file is marked deprecated). Full dump 2.9 GB gzipped. ru-Wiktionary extract 294.6 MB gzipped, "work in progress" | Licence not stated on the page; Wiktionary's CC BY-SA presumed [E] | — | [P] https://kaikki.org/dictionary/Russian/index.html, https://kaikki.org/dictionary/rawdata.html |
| RUAccent | Stress, homograph disambiguation, ё restoration; ONNX-style runtime with CoreML option | MIT; tiny model needs ≥ 512 MB RAM | Neural model: a fallback, not ground truth [E] | [P] https://github.com/Den4ikAI/ruaccent |
| spaCy | `ru_core_news_sm/md/lg`, `es_core_news_sm/md/lg`, `es_dep_news_trf` exist | Licences and accuracy did not load | — | [P] https://spacy.io/models/ru, https://spacy.io/models/es |

All CC BY-SA sources impose share-alike on redistributed derived data; fine for personal
use [E]. Not confirmed: Zaliznyak dictionaries, Stanza, Natasha, FreeLing.

**Principle:** vocabulary fields that have a deterministic source (lemma, part of speech,
gender, aspect, inflected forms, stress) are filled from these sources. The LLM writes
only glosses, usage explanations and example sentences, and an example sentence is
checked with pymorphy3 to confirm it contains a valid form of the target lemma.

## 6. Spaced repetition (optional, Phase 7)

- The FSRS algorithm wiki documents FSRS-7 with 34 parameters, two stabilities and
  fractional same-day intervals.
  [P] https://github.com/open-spaced-repetition/awesome-fsrs/wiki/The-Algorithm
- py-fsrs: MIT, 21 weights, optional optimiser via `fsrs[optimizer]`
  [P] https://github.com/open-spaced-repetition/py-fsrs. Twenty-one weights corresponds
  to FSRS-6 [E].
- Review logs stored as JSONL allow re-optimising parameters later.
- AnkiConnect and `.apkg` export could not be verified (sources unreachable). [E]

## 7. Abstraction layer

| Port | Responsibility | First adapter |
|---|---|---|
| `KnowledgePort` | Create/read/update notes by stable id; enforce ownership and safe writes | Markdown vault |
| `IndexPort` | Lexical and vector search over notes | SQLite FTS5 + sqlite-vec |
| `KnowledgeGraphPort` | Relationships and traversal | Edge table from wikilinks + frontmatter |
| `LexiconPort` | Deterministic linguistic facts | pymorphy3 + OpenRussian + Kaikki |
| `EmbeddingPort` | Text → vector | BGE-M3 or Qwen3-Embedding-0.6B |

Presentation (Obsidian, the in-app browser) reads the same files and the same index;
there is one copy of the knowledge. A graph database or a KBLaM-style method could later
implement `KnowledgeGraphPort` without touching creation or storage.

## 8. Recommendation

- **Storage:** a new dedicated vault (your decision), flat YAML properties, an `id`
  (ULID) per note, wikilinks as edges. Raw recordings and model outputs live outside the
  vault in the raw store and are referenced by id.
- **Index:** one rebuildable SQLite file — notes keyed on `id`, a links/edges table, FTS5
  over raw text plus a pymorphy3-lemmatised column (trigram for substrings), sqlite-vec
  for vectors.
- **Embedder:** BGE-M3 as the conservative bilingual choice; Qwen3-Embedding-0.6B
  (Apache-2.0, GGUF) or EmbeddingGemma-300m as lighter options.
- **Vocabulary fields:** from pymorphy3, OpenRussian and Kaikki; LLM for glosses and examples.
- **Graph retrieval:** SQL traversals over the edge table. Revisit LadybugDB or LightRAG
  only if those prove insufficient.
- **AtlasKV:** not a component; cited as related research.

## 9. Not confirmed

- Obsidian's documented behaviour on external edits (community reports only).
- ruMTEB head-to-head ranking of the embedding candidates.
- Spanish quality of the Russian-specialised embedders.
- pymorphy3 aspect and full-paradigm API; OpenRussian stress coverage and size.
- Kaikki licence statement; currency of the non-deprecated extract.
- LadybugDB maturity; DuckDB FTS; ICU tokenizer for FTS5.
- AnkiConnect / `.apkg` interop.
- Whether AtlasKV could run on Apple Silicon at all (inferred negative).
- Dataview and attachment-folder conventions.

## 10. Open questions for Phase 0

The knowledge layer has no dedicated feasibility spike: nothing here threatens the
hardware budget. The questions below are answered inside other spikes or deferred.

| Question | Spike / phase |
|---|---|
| Does OpenRussian / Kaikki stress coverage reach ≥ 98% on a 200-word class vocabulary list | S5 |
| Does pymorphy3 return aspect and full paradigms as needed for vocabulary entries | S5 (lexicon check) |
| Memory footprint of the embedder alongside the LLM | S7 |
| Does a vault note round-trip with Obsidian open without data loss under the safe-write protocol | Phase 1 acceptance test |
| Lemmatised FTS vs raw FTS vs vectors on queries drawn from your own vault | Phase 7 |
| Is SQL traversal over wikilink edges sufficient, or is a graph back end needed | Phase 7 |
