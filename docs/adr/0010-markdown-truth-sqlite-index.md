# ADR 0010 — Markdown vault is the source of truth; the SQLite index is derived

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

The user wants the same knowledge reachable from Obsidian and from Slushai's own
browser, with no conflicting copies. Obsidian owns no database: a vault is a
folder of Markdown files. Slushai needs fast search (full-text, lemma-aware,
semantic) and link traversal, which plain files do not provide. Both programs
may have the vault open at once. The user chose a **new dedicated vault** owned
by Slushai.

## Decision

1. **Curated knowledge lives only as Obsidian-compatible Markdown** in the vault
   (default `~/Documents/Slushai Vault`): one note per session, summary,
   vocabulary entry, grammar note; attachments for pronunciation clips.
2. Every note has a stable **`id` (ULID) in flat YAML frontmatter**. Identity is
   the `id`, never the path, so renames in Obsidian are safe.
3. Relationships are **wikilinks** plus typed properties.
4. A **single SQLite file outside the vault** is a rebuildable cache:
   `notes` (keyed on `id`), `edges` (from wikilinks and properties), **FTS5**
   over raw text and a lemmatised column, **sqlite-vec** for embeddings.
   Deleting it loses nothing; `reindex` rebuilds it from the files.
5. **Write discipline:** write to a temp file and atomically rename; check
   mtime and content hash immediately before writing; Slushai writes only files
   it created or fenced regions it owns, never the user's prose; on conflict,
   write a sibling copy instead of overwriting.
6. **A file watcher (FSEvents)** re-indexes user edits, debounced, ignoring
   Slushai's own writes by hash.
7. Access goes through `KnowledgePort` (notes) and `IndexPort` (search).

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Database as truth, Markdown exported | Two copies; edits made in Obsidian would be lost or need a sync protocol. |
| Markdown only, no index | No lemma-aware or semantic search; slow traversal. |
| Index stored inside the vault | Pollutes the vault and gets caught by sync tools. |
| LanceDB | Capable (built-in Russian/Spanish stemming) but heavier than needed at this scale. |
| Kùzu graph database | Archived in October 2025. |
| Writing through Obsidian's CLI | Requires Obsidian to be running; kept as a possible optimisation. |
| Subfolder of an existing vault | The user chose a dedicated vault. |

## Consequences

**Positive**
- One copy of the knowledge, readable without Slushai, in a durable format.
- The index is disposable, so schema changes are a rebuild, not a migration.
- Obsidian Bases gives table views over vocabulary properties with no work.

**Negative**
- Obsidian's handling of external edits to an open note is reported as
  unreliable; the ownership rule (5) exists to avoid it.
- Frontmatter must stay flat (Obsidian's UI does not support nested properties).
- `unicode61` FTS has no Russian stemming, hence the lemmatised shadow column
  ([ADR 0012](0012-deterministic-lexicon-before-llm.md)).
- sqlite-vec is pre-1.0; breaking changes are possible (mitigated: rebuildable).
- Do not combine iCloud and Obsidian Sync on the vault.

**Revisit if** the vault outgrows SQLite (unlikely below hundreds of thousands
of notes) or graph queries exceed what an edges table can express
([ADR 0011](0011-atlaskv-not-adopted-graph-port.md)).

## Evidence

- [P] Obsidian properties, Bases, URI, CLI, sync notes — https://obsidian.md/help/properties · https://obsidian.md/help/bases · https://obsidian.md/help/uri · https://obsidian.md/help/cli · https://obsidian.md/help/sync-notes
- [C] External-modification merge behaviour — https://forum.obsidian.md/t/has-been-modified-externally-merging-changes-automatically/111594
- [P] Same pattern in practice — https://github.com/basicmachines-co/basic-memory · https://github.com/tobi/qmd
- [P] SQLite FTS5 tokenizers — https://www.sqlite.org/fts5.html
- [P] sqlite-vec — https://github.com/asg017/sqlite-vec
- [P] Kùzu archived — https://github.com/kuzudb/kuzu
- [E] The safe-write pattern is standard practice, not sourced from Obsidian documentation.

## Related

- [ADR 0011](0011-atlaskv-not-adopted-graph-port.md), [ADR 0012](0012-deterministic-lexicon-before-llm.md), [ADR 0013](0013-raw-store-and-provenance.md)
- [`../02-feasibility/knowledge.md`](../02-feasibility/knowledge.md), [`../03-architecture/schemas.md`](../03-architecture/schemas.md)
