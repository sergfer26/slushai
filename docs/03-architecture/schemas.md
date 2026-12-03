# Data Schemas

Three stores: the **raw store** (append-only originals and model outputs), the **vault**
(curated Markdown, source of truth), and the **index** (derived SQLite). All identifiers
are ULIDs with a type prefix (`ses_`, `trk_`, `seg_`, `shot_`, `run_`, `voc_`, `gram_`,
`ex_`, `sum_`), assigned once and never reused. Schema versions are integers; readers
must reject a higher major version than they know.

## 1. Raw store

Location: `~/Library/Application Support/Slushai/`

```
sessions/<ses_id>/
  manifest.json                 SessionManifest
  audio/
    system/000.caf 001.caf …    native rate, PCM
    system/sync.jsonl           {host_time_ns, sample_index, event?}
    mic/000.caf …
    mic/sync.jsonl
    derived/system.16k.flac     created by the pipeline
    derived/mic.16k.flac
  screenshots/<shot_id>.png
  screenshots/<shot_id>.json    ScreenshotMeta
  ocr/<shot_id>.<run_id>.json   OcrResult
  asr/<trk_id>.<run_id>.jsonl   one Segment per line
  llm/<run_id>.json             prompt, output, schema id
  runs.jsonl                    one ProcessingRun per line
  corrections.jsonl             one Correction per line
voice/
  activations.jsonl             wake-word diagnostics (scores only, no audio by default)
  commands/<id>.flac            only if "keep voice commands" is enabled
datasets/                       exported evaluation / fine-tuning sets
models/                         model files + manifests (revision, sha256, licence)
index/slushai.db                the derived index (may be deleted)
```

### SessionManifest
```json
{
  "schema": 1,
  "id": "ses_01JE…",
  "title": "Class 2026-12-03",
  "started_at": "2026-12-03T17:00:04.120Z",
  "ended_at": "2026-12-03T18:31:40.900Z",
  "pauses": [{"from": 1820.4, "to": 1899.0}],
  "tracks": [
    {"id": "trk_…", "role": "system", "source": "process_tap", "process": "us.zoom.xos",
     "sample_rate": 48000, "channels": 2, "chunks": ["audio/system/000.caf"],
     "gaps": [{"at": 2301.2, "duration": 0.8, "cause": "tap_rebuild"}]},
    {"id": "trk_…", "role": "mic", "source": "input_device", "device": "MacBook Pro Microphone",
     "sample_rate": 48000, "channels": 1, "chunks": ["audio/mic/000.caf"], "gaps": []}
  ],
  "device_events": [{"at": 1204.7, "kind": "output_changed", "to": "AirPods Pro"}],
  "output_route": [{"from": 0, "to": 1204.7, "kind": "speakers"}, {"from": 1204.7, "kind": "headphones"}],
  "app_version": "…", "os_build": "25F80"
}
```
`output_route` records when speakers were in use, so the pipeline knows where bleed
reduction applies.

### Segment (ASR)
```json
{"id": "seg_…", "track": "trk_…", "t0": 12.48, "t1": 15.02, "text": "Сегодня мы повторим падежи",
 "language": "ru", "confidence": 0.93,
 "words": [{"w": "Сегодня", "t0": 12.48, "t1": 12.91, "p": 0.98}], "run": "run_…"}
```

### ScreenshotMeta and OcrResult
```json
{"id": "shot_…", "session": "ses_…", "t": 1310.2, "captured_at": "2026-12-03T17:21:54Z",
 "window": {"title": "Zoom Meeting", "app": "zoom.us", "bundle_id": "us.zoom.xos", "frame": [0,0,1728,1117]},
 "pixel_size": [3456, 2234], "sha256": "…"}
```
```json
{"screenshot": "shot_…", "run": "run_…",
 "blocks": [{"kind": "paragraph", "bbox": [0.12,0.20,0.76,0.31], "text": "Родительный падеж: нет кого? чего?", "language": "ru"},
            {"kind": "table", "bbox": [...], "cells": [{"r":0,"c":0,"text":"кто"}, {"r":0,"c":1,"text":"кого"}]}]}
```

### ProcessingRun (provenance)
```json
{"id": "run_…", "kind": "asr | ocr | llm | tts | align | external_review",
 "started_at": "…", "duration_s": 41.2, "peak_rss_bytes": 1234567890,
 "inputs": [{"ref": "audio/derived/mic.16k.flac", "sha256": "…"}],
 "outputs": [{"ref": "asr/trk_….run_….jsonl", "sha256": "…"}],
 "model": {"family": "parakeet-tdt-v3", "revision": "…", "quantization": null,
           "runtime": "…", "params": {"language": null}},
 "prompt": {"template": "summarise_chunk@3", "sha256": "…"},
 "schema": "ChunkNotes@2", "status": "ok"}
```

### Correction
```json
{"id": "cor_…", "at": "…", "target": {"kind": "segment", "id": "seg_…", "field": "text"},
 "before": "…", "after": "…", "author": "user"}
```
Corrections never mutate the original; consumers apply them as an overlay. Together with
runs they form the basis for evaluation and fine-tuning sets.

### Wake-word activation record
```json
{"at": "…", "kws_score": 0.71, "threshold": 0.45, "verified": false,
 "verifier_text": "слушай сюда", "outcome": "rejected", "user_feedback": null}
```
No audio is stored unless diagnostics are explicitly enabled.

## 2. Vault

Location: `~/Documents/Slushai Vault/` (a dedicated Obsidian vault).

```
Sessions/2026-12-03 Class.md
Vocabulary/писать.md
Grammar/Родительный падеж.md
Attachments/audio/voc_….flac
Attachments/screenshots/shot_….png        (downscaled copies; originals stay in the raw store)
Bases/Vocabulary.base
.slushai/                                  app state for the vault (ignored by Obsidian views)
```

Rules: frontmatter is flat YAML (Obsidian's property UI does not support nesting);
wikilinks inside properties are quoted; the file name can change but `id` cannot;
app-generated content sits in fenced regions:

```markdown
<!-- slushai:begin summary run=run_… -->
…generated text…
<!-- slushai:end summary -->
```
The app rewrites only inside its own fences. Everything outside belongs to the user.

### Session note
```yaml
---
id: ses_01JE…
type: session
schema: 1
date: 2026-12-03
duration_min: 91
teacher: ""
languages: [ru, es]
status: processed          # recorded | transcribed | processed | reviewed
vocabulary_count: 23
tags: [slushai/session]
---
```
Body sections: Summary · Key takeaways · Vocabulary (links) · Grammar (links) ·
Screenshots (embeds with timestamps) · Transcript (collapsed, or a link into the app).

### Vocabulary entry
```yaml
---
id: voc_01JE…
type: vocabulary
schema: 1
lemma: писать
stressed: писа́ть
language: ru
pos: verb
gender:                    # nouns: m | f | n
animacy:                   # nouns
aspect: imperfective
aspect_partner: "[[написать]]"
translation_es: [escribir]
frequency_rank: 221
first_seen: "[[2026-12-03 Class]]"
sources: [pymorphy3, openrussian]
llm_fields: [usage]        # which parts of the body were model-generated
audio: "[[voc_01JE….flac]]"
review_due:
tags: [slushai/vocabulary]
---
```
Body sections: Meaning and usage · Forms (table from the paradigm, stress marked) ·
Examples (each with id, Russian, Spanish, optional note, audio) · Seen in (session links
with timestamps) · My notes (user-owned, never touched).

### Grammar note
```yaml
---
id: gram_01JE…
type: grammar
schema: 1
topic: Родительный падеж
level:
related: ["[[Винительный падеж]]"]
first_seen: "[[2026-12-03 Class]]"
tags: [slushai/grammar]
---
```

### Relations
Edges come from wikilinks plus typed properties (`aspect_partner`, `first_seen`,
`related`) and, in bodies, lines of the form `- relation:: [[Target]]`. The graph is
derived; nothing about it is stored outside the Markdown.

## 3. Index (SQLite, derived)

```sql
CREATE TABLE notes (
  id TEXT PRIMARY KEY, kind TEXT NOT NULL, path TEXT NOT NULL UNIQUE,
  title TEXT, content_hash TEXT NOT NULL, mtime_ns INTEGER NOT NULL,
  props_json TEXT NOT NULL, app_written_hash TEXT        -- last hash the app itself wrote
);
CREATE TABLE edges (
  src TEXT NOT NULL, dst TEXT NOT NULL, relation TEXT NOT NULL,
  PRIMARY KEY (src, dst, relation)
);
CREATE VIRTUAL TABLE notes_fts USING fts5(
  title, body, body_lemmas,            -- body_lemmas: pymorphy3-lemmatised shadow text
  content='', tokenize='unicode61 remove_diacritics 0'
);
CREATE VIRTUAL TABLE notes_trigram USING fts5(body, content='', tokenize='trigram');
CREATE VIRTUAL TABLE chunks_vec USING vec0(chunk_id TEXT PRIMARY KEY, embedding FLOAT[1024]);
CREATE TABLE chunks (chunk_id TEXT PRIMARY KEY, owner_id TEXT NOT NULL, kind TEXT, t0 REAL, t1 REAL, text TEXT);
CREATE TABLE jobs (
  id TEXT PRIMARY KEY, session_id TEXT, kind TEXT, input_hash TEXT, state TEXT,
  attempts INTEGER DEFAULT 0, error TEXT, created_at TEXT, updated_at TEXT,
  UNIQUE (session_id, kind, input_hash)
);
CREATE TABLE reviews (card_id TEXT, reviewed_at TEXT, rating INTEGER, state_json TEXT);
```

Notes: `remove_diacritics 0` keeps `й`/`ё` distinct; stress marks are stripped before
indexing so `писа́ть` matches `писать`. Transcript chunks are indexed (`chunks`,
`chunks_vec`) so "ask about this class" can retrieve without loading the transcript.
The embedding dimension follows the chosen embedder (1024 for BGE-M3). `jobs` and
`reviews` are the only non-derivable tables; they are exported to the raw store on
shutdown so the database file stays disposable.

## 4. LLM output schemas (examples)

```json
{"$id": "VocabularyCandidates@1", "type": "object", "required": ["items"],
 "properties": {"items": {"type": "array", "items": {"type": "object",
   "required": ["surface", "language", "segment_id", "why"],
   "properties": {"surface": {"type": "string"}, "language": {"enum": ["ru", "es"]},
                  "segment_id": {"type": "string"}, "why": {"enum": ["new_word", "corrected", "explained", "repeated"]},
                  "gloss_es": {"type": "string"}}}}}}
```
```json
{"$id": "Example@1", "type": "object", "required": ["ru", "es", "target_form"],
 "properties": {"ru": {"type": "string"}, "es": {"type": "string"},
                "target_form": {"type": "string"}, "note": {"type": "string"}}}
```
`Example.target_form` is checked against the lexicon paradigm of the requested lemma;
a mismatch triggers one regeneration and then a visible warning.

## 5. Versioning and migration

- Each schema has an integer version in the document itself.
- Raw-store records are never rewritten; readers handle old versions.
- Vault migrations are explicit, logged, dry-runnable commands that touch frontmatter
  and app-owned fences only.
- The index has no migrations: a version bump means rebuild.
