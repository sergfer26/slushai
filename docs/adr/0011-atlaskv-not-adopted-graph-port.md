# ADR 0011 — AtlasKV is not adopted; a `KnowledgeGraphPort` stands in its place

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

The original brief proposed AtlasKV as a future knowledge-graph backend that
might complement or replace Obsidian, and asked for its real capabilities and
maturity to be investigated.

Findings: **AtlasKV is a research method, not a storage product.** It is a paper
(HKUST and Huawei, arXiv October 2025, ICLR 2026) that injects knowledge-graph
triples into a language model's attention as key-value tokens, with hierarchical
pruning so that a billion triples fit in under 20 GB of GPU memory.

- It trains query and projection heads **for one specific base model**; the only
  one used is LLaMA-3.1-8B-Instruct.
- Experiments ran on a single 48 GB GPU, in PyTorch.
- The code is a research repository: training and evaluation scripts, no
  releases, no API, no server. "Persistence" is JSON and `.npy` files.
- No Russian or Spanish evaluation.
- No GGUF or MLX path: the method modifies attention inside the model, which
  llama.cpp and MLX runtimes do not expose.

## Decision

1. **AtlasKV is not a component of Slushai**, in any phase. It is cited as
   related research only.
2. The underlying need — *graph-aware retrieval over the learner's knowledge* —
   is expressed as a **`KnowledgeGraphPort`** (neighbours, paths, typed
   relations, subgraph for a context window), separate from `KnowledgePort`
   (notes) and `IndexPort` (search).
3. The first adapter is **SQL traversal over the `edges` table** derived from
   wikilinks and frontmatter ([ADR 0010](0010-markdown-truth-sqlite-index.md)).
4. Phase 7 re-evaluates graph backends against a query set drawn from the
   user's own vault.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Adopt AtlasKV as planned | Not a database; ties the app to one 8B model with custom-trained heads; would compete with the main LLM for 24 GB; solves billion-triple scale when the vault has thousands of notes. |
| Replace Obsidian with a graph store | Contradicts the dual-access requirement and [ADR 0010](0010-markdown-truth-sqlite-index.md). |
| LightRAG / GraphRAG now | One LLM call per chunk to build the graph; LightRAG suggests a ~30B model as the local minimum. Deferred. |
| Kùzu | Archived in October 2025. Its fork LadybugDB is a candidate for Phase 7. |
| No graph abstraction at all | Would hard-wire SQL into application services and make a later backend change expensive. |

## Consequences

**Positive**
- No dependency on a research prototype.
- The graph comes for free from links the user can see and edit in Obsidian.
- A real graph backend can be added later behind the port without touching
  callers.

**Negative**
- No learned, model-internal knowledge injection; retrieval stays explicit
  (search → assemble context → prompt).
- Multi-hop queries in SQL are less expressive than a graph query language.

**Revisit if**
- AtlasKV (or a successor) ships a maintained implementation that works with
  GGUF/MLX models and the app's chosen LLM.
- Phase 7 measurements show SQL traversal is insufficient for real queries.

## Evidence

- [P] Paper — https://arxiv.org/html/2510.17934v1
- [P] Project page — https://hhy-huang.github.io/AtlasKV_page/
- [P] Code (MIT, 9 commits, no releases) — https://github.com/HKUST-KnowComp/AtlasKV
- [P] LightRAG requirements — https://github.com/HKUDS/LightRAG
- [P] Kùzu archived; LadybugDB fork — https://github.com/kuzudb/kuzu · https://github.com/LadybugDB/ladybug
- [E] "No GGUF/MLX path" is inferred from the method and the repository, not stated by the authors.

## Related

- [ADR 0010](0010-markdown-truth-sqlite-index.md), [ADR 0003](0003-primary-llm.md)
- [`../02-feasibility/knowledge.md`](../02-feasibility/knowledge.md), [`../03-architecture/interfaces.md`](../03-architecture/interfaces.md)
