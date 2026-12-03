# Slushai (Слушай)

A local-first macOS companion for learning Russian. It records Zoom classes, transcribes
Russian and Spanish, reads screenshots, summarises with a local LLM, keeps an
Obsidian-compatible knowledge vault, and helps you practise vocabulary, pronunciation and
sentence construction — with everything running on your own machine by default.

## Status

**Phase 0 — technical feasibility.** There is no application code yet, by design.
The architecture was approved on 2026-12-03; the next step is to replace the estimates in
the feasibility report with measurements on the target hardware. Application code
(Phase 1) starts only after those measurements are reviewed.

## Target

MacBook Pro, Apple M5, 24 GB unified memory, macOS 26 (Tahoe). Single user.

## Principles

1. Research before implementation; evidence over assumption.
2. Local-first: no recording, transcript, screenshot or note leaves the machine unless
   you approve that specific item.
3. Every model and back end sits behind a port and can be replaced independently.
4. Markdown in the vault is the source of truth; every index is rebuildable.
5. Raw data is kept separately from curated notes, with full provenance.
6. Minimal background resource use; voice activation is visibly on or off.

## Architecture at a glance

Two processes: a signed native Swift app (floating panel, audio/screen capture, wake word,
permissions) and a Python engine (ASR, LLM, TTS, lexicon, knowledge index) reached over a
Unix socket. See [docs/03-architecture/overview.md](docs/03-architecture/overview.md).

## Documentation map

| Document | Purpose |
|---|---|
| [docs/00-prd.md](docs/00-prd.md) | Product vision, scope, non-goals |
| [docs/01-requirements.md](docs/01-requirements.md) | Functional and non-functional requirements, user stories |
| [docs/02-feasibility/](docs/02-feasibility/) | Feasibility report per subsystem, memory budget, measurements |
| [docs/03-architecture/](docs/03-architecture/) | Overview, data flows, port interfaces, data schemas |
| [docs/adr/](docs/adr/) | Architecture Decision Records |
| [docs/04-security-privacy.md](docs/04-security-privacy.md) | Threat model, permissions, retention |
| [docs/05-test-strategy.md](docs/05-test-strategy.md) | Test levels and per-phase requirements |
| [docs/06-risk-register.md](docs/06-risk-register.md) | Risks, signals, mitigations |
| [docs/07-roadmap.md](docs/07-roadmap.md) | Phased roadmap with acceptance criteria |
| [docs/benchmarks/](docs/benchmarks/) | Reproducible protocols for the Phase 0 spikes |
| [AGENTS.md](AGENTS.md) | Rules for AI coding agents working in this repo |

## Evidence tags

Claims in the docs are tagged: **[M]** measured on the target machine, **[P]** primary
source or published benchmark, **[C]** community report, **[E]** estimate. An [E] is a
debt: each one has a row in
[docs/02-feasibility/measurements.md](docs/02-feasibility/measurements.md) and a spike
that pays it off.
