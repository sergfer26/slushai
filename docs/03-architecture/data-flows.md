# Data Flows

Sequence and data-flow diagrams for the main scenarios. Names match
[interfaces](interfaces.md) and [schemas](schemas.md).

## 1. Recording a class

```mermaid
sequenceDiagram
  actor U as User
  participant P as Panel (Swift)
  participant C as AudioCapture (Swift)
  participant R as Raw store
  participant E as Engine

  U->>P: Start session
  P->>C: start(sessionId)
  C->>C: find Zoom PIDs, build process tap + aggregate device
  C->>C: open mic input (raw, no voice processing)
  par system track
    C->>R: append system.caf chunks + sync log (hostTime, sampleIndex)
  and mic track
    C->>R: append mic.caf chunks + sync log
  end
  P-->>U: timer + levels
  Note over C: watchdog: N consecutive zero buffers or stalled callback → rebuild tap, write gap marker
  U->>P: Screenshot hotkey
  P->>P: system picker → capture → Vision OCR
  P->>R: screenshot.png + ocr.json + metadata
  U->>P: Stop
  P->>C: stop()
  C->>R: finalise chunks, write session manifest
  P->>E: session.stopped(sessionId)
```

Key properties: the engine is not involved until Stop; a crash at any point leaves valid
CAF chunks and a sync log on disk.

## 2. Post-session processing

```mermaid
sequenceDiagram
  participant E as Engine (SessionPipeline)
  participant S as ModelScheduler
  participant A as ASRPort
  participant L as LLMPort
  participant X as LexiconPort
  participant K as KnowledgePort
  participant I as IndexPort
  participant R as Raw store

  E->>R: read manifest, sync logs
  E->>E: align tracks (common zero, drift resample), bleed reduction, 16 kHz copies
  E->>S: acquire(ASR)
  loop each track
    E->>A: transcribe(track, hints: ru/es)
    A-->>E: segments (text, language, t0, t1, confidence)
  end
  E->>R: asr/*.jsonl + ProcessingRun
  E->>S: release(ASR), acquire(LLM)
  E->>E: merge transcript, anchor OCR blocks, chunk
  loop each chunk (map)
    E->>L: generate(chunk, schema=ChunkNotes)
    L-->>E: validated JSON
  end
  E->>L: generate(all chunk notes, schema=SessionSummary) (reduce)
  E->>L: generate(candidates, schema=VocabularyCandidates)
  E->>R: llm/*.jsonl + ProcessingRun
  E->>S: release(LLM)
  loop each candidate
    E->>X: analyse(word) → lemma, POS, gender, aspect, paradigm, stress
  end
  E->>K: write session note + vocabulary entries (atomic, owned regions)
  E->>I: reindex(changed notes)
```

## 3. Dictionary lookup and pronunciation

```mermaid
sequenceDiagram
  actor U as User
  participant P as Panel
  participant E as DictionaryService
  participant X as LexiconPort
  participant L as LLMPort
  participant T as StressPort + TTSPort
  participant K as KnowledgePort

  U->>P: "писать"
  P->>E: dictionary.lookup(text)
  E->>E: detect script/language
  E->>X: analyse + lookup (deterministic)
  X-->>E: lemma, POS, aspect + partner, forms, stress, translations (with source)
  alt lexicon has translation
    E-->>P: entry (fields tagged source=lexicon)
  else missing fields
    E->>L: generate(gloss/usage, schema=Gloss)
    L-->>E: gloss (tagged source=llm)
    E-->>P: entry
  end
  U->>P: play
  P->>E: tts.speak(entryId)
  E->>T: resolve stress → synthesize
  T-->>E: audio
  E-->>P: audio path
  U->>P: save
  P->>E: knowledge.save(entry)
  E->>K: write Vocabulary/писать.md + audio attachment
```

## 4. Voice activation and command

```mermaid
sequenceDiagram
  participant M as Mic fan-out (Swift)
  participant B as Ring buffer (3 s, RAM)
  participant W as KWS (ONNX, CPU)
  participant V as VAD
  participant E as VoiceCommandService
  participant A as ASRPort (short)
  participant L as LLMPort
  participant T as TTSPort
  participant P as Panel

  loop while voice activation enabled
    M->>B: 16 kHz mono frames
    B->>W: 80 ms hop
  end
  W-->>P: score ≥ θ₁ (permissive)
  P->>E: voice.verify(buffered audio)
  E->>A: transcribe(buffer)
  A-->>E: text
  alt phrase present
    E-->>P: activated → chime + visual state
    M->>V: frames until end of speech (timeout)
    P->>E: voice.command(audio)
    E->>A: transcribe(command)
    E->>E: intent routing (rules first, LLM for open questions)
    E->>L: generate(...) if needed
    E-->>P: answer
    E->>T: speak(answer) (optional)
  else phrase absent
    E-->>P: rejected (logged as near-miss with scores, no audio kept)
  end
```

The ring buffer is the only place wake-word audio exists. Disabling voice activation
detaches the detector from the fan-out; if no session is recording, the microphone input
is closed and the system indicator goes off.

## 5. Shared microphone

```mermaid
flowchart LR
  MIC["Mic input (device rate, raw)"] --> FAN["Fan-out (lock-free ring)"]
  FAN -->|"if session active"| REC["CAF writer (native rate)"]
  FAN -->|"if voice activation on"| RS["Resampler → 16 kHz mono"] --> KWS["KWS + command capture"]
```

One input, two independent consumers. Either can be switched without touching the other.
The recorder path is never resampled; the detector path never blocks the recorder.

## 6. Vault coexistence with Obsidian

```mermaid
sequenceDiagram
  participant O as Obsidian
  participant F as Vault files
  participant W as File watcher (FSEvents)
  participant K as KnowledgeService
  participant I as Index

  O->>F: user edits note
  F-->>W: change event (debounced)
  W->>K: changed(path)
  K->>K: hash ≠ last written by app → external edit
  K->>I: re-parse frontmatter + links, update FTS/vectors
  Note over K: App write path
  K->>F: read current hash
  alt unchanged since last read
    K->>F: write temp file → atomic rename (owned file or fenced region only)
  else changed
    K->>K: re-merge owned regions into new content; if impossible, write sibling ".conflict" copy
  end
```

## 7. Optional external review

```mermaid
sequenceDiagram
  actor U as User
  participant P as Panel
  participant E as Engine
  participant R as ReviewerPort (network)

  U->>P: "Review this summary externally"
  P->>E: reviewer.preview(itemId)
  E-->>P: exact payload (text only, minimised)
  U->>P: Approve
  P->>E: reviewer.send(itemId, approvalToken)
  E->>R: request
  R-->>E: structured critique
  E-->>P: critique shown as suggestions (never auto-applied)
  E->>E: ProcessingRun(kind=external_review, payload hash, time)
```

Disabled by default; requires an API key the user provides; one approval per item.

## 8. Data lineage

```mermaid
flowchart LR
  A1["system.caf"] --> T1["asr/system.jsonl"]
  A2["mic.caf"] --> T2["asr/mic.jsonl"]
  S1["screenshots/*.png"] --> O1["ocr/*.json"]
  T1 & T2 & O1 --> C["context chunks"] --> L1["llm/chunk_notes.jsonl"] --> L2["llm/summary.json"]
  L1 --> L3["llm/vocab_candidates.json"] --> X["lexicon enrichment"]
  L2 & X --> V["Vault notes"]
  H["Human corrections"] --> V
  H --> D["datasets/ (eval + fine-tuning)"]
  T1 & T2 & L2 --> D
```

Every arrow is recorded as a `ProcessingRun` with input hashes, so any vault note can be
traced back to raw inputs and regenerated.
