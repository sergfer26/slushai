# ADR 0001 — Local-first execution; external services are opt-in only

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

Slushai handles class recordings, microphone audio, screenshots of the desktop and
personal learning notes. The user treats privacy as an architectural requirement,
not a setting. The target machine (M5, 24 GB) can run every core component
locally: LLM, ASR, OCR, TTS, wake word, storage and orchestration.

## Decision

1. Every core capability runs on the machine. No component requires a cloud
   service to function.
2. The Python engine listens on a **Unix domain socket only**; it opens no TCP
   listener.
3. The only default network egress is an **explicit, user-initiated model
   download**.
4. External AI review (for example Claude through the Anthropic API) sits behind
   a `ReviewerPort`. It is **off by default**, must be enabled explicitly, and
   each submission requires per-item approval with a preview of exactly what
   would be sent.
5. Claude Code is a development tool. It is never a runtime dependency of the
   application.
6. Wake-word audio lives only in an in-memory ring buffer. It is not written to
   disk unless diagnostics are explicitly enabled.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Cloud ASR / LLM by default | Sends recordings and transcripts off the machine; contradicts the core requirement. |
| Hybrid by default (local first, silent cloud fallback) | A silent fallback is indistinguishable from a leak; the user cannot audit what left. |
| Hosted wake word (Porcupine) | Requires an access key validated online; no personal licence. See [ADR 0009](0009-wake-word-pipeline.md). |
| Engine on a localhost TCP port | Reachable by any local process and by browser-based attacks; a Unix socket is filesystem-permissioned. |

## Consequences

**Positive**
- Private data never leaves the machine without a deliberate, previewed action.
- Works offline; no API cost; no vendor outage risk.
- Clear audit boundary: one port (`ReviewerPort`) is the only path out.

**Negative**
- Model quality is capped by 24 GB of unified memory (see [ADR 0003](0003-primary-llm.md)).
- The user manages tens of GB of model files.
- Some components carry non-commercial licences (Silero TTS, GigaChat 4), which
  is acceptable for personal use only.

**Revisit if**
- Local quality proves insufficient for a specific task after Phase 0, in which
  case that task may be offered through `ReviewerPort` — still opt-in.
- The app is ever distributed to other users (licences and threat model change).

## Evidence

- [P] Picovoice requires an AccessKey and validates it online — https://picovoice.ai/docs/faq/general
- [P] Recording teachers requires their consent; this is a product note, not a
  technical control (see `../04-security-privacy.md`).

## Related

- [ADR 0002](0002-swift-shell-python-engine.md), [ADR 0009](0009-wake-word-pipeline.md), [ADR 0013](0013-raw-store-and-provenance.md)
- [`../04-security-privacy.md`](../04-security-privacy.md)
