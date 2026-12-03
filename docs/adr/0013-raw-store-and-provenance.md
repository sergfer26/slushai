# ADR 0013 — Raw store separate from the vault, with provenance on every output

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

Models will be swapped: the ASR is chosen by benchmark
([ADR 0006](0006-asr-selection-method.md)), the LLM may change
([ADR 0003](0003-primary-llm.md)). When that happens, old sessions should be
reprocessable from the original inputs, and it must be possible to tell which
model produced which output. The user also wants to build fine-tuning and
evaluation datasets later from raw data and their own corrections. The vault
([ADR 0010](0010-markdown-truth-sqlite-index.md)) is for curated notes a person
reads; hours of audio and machine output do not belong in it.

## Decision

1. A **raw store** at `~/Library/Application Support/Slushai/`, separate from
   the vault, laid out by session id:
   - original audio tracks and sync logs;
   - original screenshots with window metadata;
   - ASR, OCR and LLM outputs as **append-only JSONL**;
   - human corrections, as records that reference what they correct.
2. **Raw inputs are immutable.** Reprocessing adds new output records; it never
   overwrites old ones.
3. **Every derived record carries a `ProcessingRun`:** component, model
   identifier, version or file hash, quantisation, inference parameters, prompt
   hash, input record ids, start/end timestamps, app version.
4. Vault notes hold curated content and **link back to raw records by id**.
5. **Stable identifiers (ULID)** for sessions, tracks, segments, screenshots,
   runs and notes.
6. **Retention rules:**
   - continuous wake-word audio is never stored;
   - wake-word diagnostics (timestamps, scores, user-reported false
     activations) are stored only when diagnostics are on;
   - voice-command audio is kept only when explicitly enabled or when it occurs
     inside an intentional recording session.
7. A dataset export reads the raw store and corrections; nothing is exported
   automatically.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Keep everything in the vault | Bloats the vault with GBs of audio; machine output drowns curated notes; sync tools choke. |
| Keep only final notes | No reprocessing after a model change; no dataset; no audit trail. |
| Overwrite outputs on reprocessing | Destroys the comparison between model versions and breaks links from corrections. |
| Store raw outputs in SQLite | Opaque and harder to inspect, diff or export; JSONL plus an index is simpler. The job table stays in SQLite. |
| Provenance only in logs | Logs rotate and are not joined to records. |

## Consequences

**Positive**
- Any session can be re-run with a better model, and results compared.
- Corrections accumulate into a ground-truth set for evaluation and fine-tuning.
- Clear deletion story: removing a session directory removes its raw data.

**Negative**
- Disk use grows with audio (mitigated by FLAC transcoding and 804 GB free [M]).
- Two locations to back up (vault and raw store).
- A schema for `ProcessingRun` must be kept stable or versioned.
- Deleting a session must also remove or tombstone the notes that link to it.

**Revisit if** the raw store needs to move to external storage, or if a
retention policy (automatic deletion of old audio) becomes necessary.

## Evidence

- [M] 804 GB free disk on the target machine.
- [C] CAF remains valid if never finalised — https://developer.apple.com/library/ios/documentation/MusicAudio/Reference/CAFSpec/CAF_spec/CAF_spec.html
- [E] Per-session storage size has not been measured; S2 records it.

## Related

- [ADR 0001](0001-local-first-opt-in-external.md), [ADR 0005](0005-core-audio-taps-separate-mic.md), [ADR 0010](0010-markdown-truth-sqlite-index.md), [ADR 0012](0012-deterministic-lexicon-before-llm.md)
- [`../03-architecture/schemas.md`](../03-architecture/schemas.md), [`../04-security-privacy.md`](../04-security-privacy.md)
- [`../benchmarks/s2-capture.md`](../benchmarks/s2-capture.md)
