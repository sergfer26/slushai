# Product Requirements Document — Slushai (Слушай)

Status: approved direction, 2026-12-03 · Owner: Sergio Fernández

## 1. Problem

Learning Russian through live Zoom classes produces a lot of valuable material —
explanations, new words, corrections, slides — and almost all of it is lost when the call
ends. Reviewing means re-watching recordings, vocabulary lives in scattered notes, and
checking a word's stress or aspect means leaving the task at hand. Cloud tools could
help, but class recordings contain another person's voice and personal learning data that
should not leave the machine.

## 2. Vision

A persistent companion that sits in a small floating window, listens to the class with
permission, and turns it into durable, searchable, reviewable knowledge — locally. Between
classes it answers "what does this mean, how do I say it, how is it stressed, give me an
example" by text or voice.

## 3. User

One user: a native Spanish speaker learning Russian with a private teacher over Zoom,
with an AI/ML and applied-mathematics background, working on a MacBook Pro M5 (24 GB)
with two displays. The user wants to understand and control every technical decision.

## 4. Goals

| # | Goal | Measured by |
|---|---|---|
| G1 | Capture every class without babysitting | 90-minute session recorded on two tracks with no lost audio |
| G2 | Turn a class into notes within minutes of ending | Summary, takeaways and vocabulary in the vault < 15 min after stop |
| G3 | Answer word questions faster than a dictionary tab | Dictionary answer with stress and audio < 3 s warm |
| G4 | Keep everything local by default | Zero network egress in default configuration (tested) |
| G5 | Own the knowledge in an open format | Vault readable and editable in Obsidian with the app closed |
| G6 | Hands-free access | Wake phrase with ≤ 0.2 false activations per hour |
| G7 | Stay out of the way | No swap during a class; panel never steals focus |

## 5. Scope

### In scope
- Two-track recording of Zoom classes (system audio, microphone), with pause/resume and
  crash recovery.
- Russian/Spanish transcription with timestamps.
- Screenshots of a chosen window or screen with local OCR, tied to the session timeline.
- Local LLM processing: summary, key takeaways, vocabulary and grammar extraction.
- Dictionary for Russian or Spanish input: translation, meaning, grammar, stress,
  inflected forms, usage, audio.
- Example-sentence generation with translation, explanation and audio.
- Obsidian-compatible vault plus an in-app browser and search over the same files.
- Voice activation by a custom two-word Russian wake phrase, and spoken commands.
- Optional, explicitly approved external review of local model output.
- Raw-data store with provenance, usable later for evaluation and fine-tuning sets.

### Out of scope (for now)
- Any platform other than macOS 26 on Apple Silicon.
- Live, on-screen transcription during the class (post-session first).
- Multi-user accounts, sync, or cloud back end.
- Speaker diarization of several remote participants.
- Recording video.
- Fine-tuning the LLM.
- Listening with the lid closed (the hardware disconnects the microphone).
- Commercial distribution (two chosen components are non-commercial; see ADR 0003, 0008).

## 6. Experience outline

1. **Before class.** The panel shows "ready"; one click or a hotkey starts a session.
   The app finds Zoom's audio automatically.
2. **During class.** A small recording indicator and timer. A hotkey captures the shared
   screen; OCR runs in the background. Nothing else demands attention.
3. **After class.** Stop → transcription → summary, takeaways, vocabulary. A session note
   appears in the vault with links to each new vocabulary entry.
4. **Between classes.** Type or say a word: translation, grammar, stress, audio, an
   example sentence; save to the vault. Browse or search past sessions and vocabulary.
5. **Voice.** Say the wake phrase; a chime confirms; ask for a translation, an example,
   a pronunciation, or a question about the last class.

## 7. Principles and constraints

- Privacy is architectural: the default build has no code path that uploads user data.
- Components are replaceable: LLM, ASR, OCR, TTS, wake word, knowledge back end.
- Feasibility is proven on the target hardware before features are built on it.
- GigaChat 4 37B is the preferred LLM; today it does not fit the hardware, so
  GigaChat 3.1 Lightning is the working primary (ADR 0003).
- Recording another person requires their consent. The app shows a reminder when a
  session starts; obtaining consent is the user's responsibility.

## 8. Success criteria for the first usable version (end of Phase 5)

- Four consecutive real classes recorded and processed without manual repair.
- Summaries judged useful by the user for at least three of the four.
- ≥ 90% of extracted vocabulary entries accepted without correction of lemma, stress,
  gender or aspect.
- No data-loss incident in the vault while Obsidian is open alongside.

## 9. Open product questions

- The exact wake phrase (two-word Russian; chosen during spike S6).
- Whether vocabulary review (spaced repetition) belongs in the app or stays in Anki.
- How much of the session note the user wants to hand-edit versus regenerate.

## 10. Related documents

[Requirements](01-requirements.md) · [Feasibility](02-feasibility/) ·
[Architecture](03-architecture/overview.md) · [Roadmap](07-roadmap.md) ·
[Security and privacy](04-security-privacy.md)
