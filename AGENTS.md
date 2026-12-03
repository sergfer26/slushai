# AGENTS.md

Rules for AI coding agents (and humans) working in this repository.

## Current phase and what is allowed

The project is in **Phase 0 — feasibility spikes**. Allowed work:

- Documentation under `docs/`.
- Throwaway benchmark code under `spikes/` that follows a protocol in `docs/benchmarks/`.

Not allowed until the owner reviews the Phase 0 measurements and approves Phase 1:

- Application code (the Swift app, the Python engine, anything under a future `app/` or
  `engine/` directory).

Each later phase has a gate in [docs/07-roadmap.md](docs/07-roadmap.md). Do not start a
phase whose dependencies have not met their acceptance criteria.

## Non-negotiable constraints

1. **Local-first.** No code path may send audio, transcripts, screenshots, OCR text or
   notes to a network service unless it goes through `ReviewerPort` with explicit
   per-item user approval. The engine listens on a Unix socket only. Model downloads are
   explicit, user-initiated steps, never implicit at import time.
2. **Never commit private or bulky data.** Recordings, screenshots, transcripts, model
   weights and vault contents stay out of git. Benchmarks read them from paths outside
   the repo or from git-ignored directories.
3. **Capture lives in the signed Swift app.** Microphone, system-audio and screen APIs
   are never called from the Python engine or any helper executable (macOS permission
   attribution breaks otherwise).
4. **No voice-processing I/O on the microphone path.** It ducks other audio and can break
   Zoom's input.
5. **Wake-word audio is never written to disk** unless the user has switched diagnostics
   on. When voice activation is off, the detector consumes no audio.
6. **Ports before adapters.** New model or back-end integrations implement an existing
   port in [docs/03-architecture/interfaces.md](docs/03-architecture/interfaces.md). The
   domain layer imports no I/O, no model library and no framework.
7. **Markdown is the source of truth.** The SQLite index must be deletable and
   rebuildable from the vault and the raw store at any time. Only write vault files or
   fenced regions the app owns; never rewrite the user's prose.
8. **Deterministic sources before the LLM.** Lemma, part of speech, gender, aspect,
   paradigms and stress come from lexical resources. The LLM writes glosses, explanations
   and examples, and its output is validated against a schema.

## Evidence discipline

- Tag factual claims in docs: `[M]` measured here, `[P]` primary source, `[C]` community
  report, `[E]` estimate. Give the URL for `[P]` and `[C]`.
- Never upgrade an `[E]` to a fact without a measurement recorded in
  `docs/02-feasibility/measurements.md` together with the script and raw log that
  produced it.
- A benchmark result is only valid with: machine, OS build, model id and revision,
  quantisation, runtime version, command line, and date.

## Decisions

- Architectural decisions are recorded as ADRs in `docs/adr/` (next free number,
  one decision per file). Changing a decision means a new ADR that supersedes the old
  one, not an edit that erases history.
- Decisions marked "provisional" name the spike that confirms or overturns them.
- GigaChat 4 37B is the owner's preferred LLM target. Do not remove it from the plan;
  see ADR 0003 for the conditions that reopen that decision.

## Repository layout

```
docs/        product, feasibility, architecture, ADRs, benchmarks protocols
spikes/      Phase 0 throwaway code, one directory per spike (s1-llm, s2-capture, …)
```

Spike conventions: Python via `uv` (one `pyproject.toml` per spike, pinned versions);
Swift spikes as Swift Package Manager command-line targets; each spike has a `README.md`
with the exact commands, and writes results as JSON or CSV next to a `run.log`.

## Toolchain on the target machine

Present: Xcode toolchain (`swift`, `xcodebuild`), `uv`, Homebrew, `ffmpeg`.
Absent (install only when a spike needs it, and say so): `llama.cpp`, Rust, Node.

## Working style

- Small, reviewable steps. State what was verified and what was not.
- If a measurement contradicts the plan, stop and report; do not quietly work around it.
- Commit or push only when the owner asks.
