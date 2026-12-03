# Security and Privacy Analysis

Privacy is an architectural requirement: the default configuration has no code path that
sends user data off the machine. This document states what is protected, from what, and
how each control is verified.

## 1. Data inventory

| Data | Sensitivity | Where | Retention |
|---|---|---|---|
| Class audio (teacher + user) | High — third party's voice | Raw store | Until the user deletes the session |
| Transcripts | High | Raw store; excerpts in vault | Same |
| Screenshots and OCR | Medium–high (may show anything on screen) | Raw store; downscaled copies in vault | Same |
| Wake-word audio | High if stored | **RAM ring buffer only, ≤ 3 s** | Never written by default |
| Voice commands | Medium | Not stored by default | Only if "keep voice commands" is on |
| Wake-word diagnostics | Low (scores, verifier text of near-misses) | Raw store | Rolling 30 days |
| Vocabulary, notes | Low–medium | Vault | User-managed |
| LLM prompts/outputs | High (contain transcript text) | Raw store | With the session |
| API key for external review | Secret | macOS Keychain | Until removed |

## 2. Trust boundaries

```mermaid
flowchart LR
  subgraph Machine["User's Mac (trusted)"]
    APP["Slushai.app"] <-->|"Unix socket, 0600"| ENG["Engine"]
    ENG --> LS["llama-server on a Unix socket / loopback only"]
    APP & ENG --> FS["Raw store · Vault · Index"]
  end
  ENG -. "only via ReviewerPort, per-item approval" .-> EXT["External model API"]
  DL["Model hosting"] -. "explicit, user-initiated download" .-> FS
  OBS["Obsidian + its plugins/sync"] <--> FS
```

Three crossings exist: optional external review, explicit model downloads, and whatever
the user's own tools (Obsidian plugins, Obsidian Sync, iCloud, backups) do with files.

## 3. Threats and controls

| # | Threat | Control | Verification |
|---|---|---|---|
| T1 | Data leaves the machine through a dependency (telemetry, auto-update, model hub call at import) | Engine runs with network libraries' telemetry disabled and offline flags set (e.g. hub offline mode); no auto-update; model files loaded from local paths only | Privacy test: full class + processing cycle with outbound connections blocked and logged; expect zero attempts |
| T2 | Engine or LLM server reachable by other machines | Unix sockets; if a TCP port is unavoidable, bind 127.0.0.1 with a random per-launch token | Port scan in tests |
| T3 | Another local process talks to the engine | Socket in the app's own directory, mode 0600; handshake token passed by the supervisor at spawn | Test |
| T4 | Always-on microphone records more than intended | Detector consumes from a fan-out it can be detached from; ring buffer in RAM only; visible state in panel and menu bar; macOS indicator shown by the OS | Test: with voice activation off and no session, no input stream is open |
| T5 | Wake-word false activation captures private speech as a "command" | Two-stage verification; command capture bounded by VAD and a hard timeout; commands not stored by default | S6 metrics; retention test |
| T6 | Recording a person without consent | Start-of-session reminder; recording state always visible; this is a legal/ethical duty of the user, not something software can enforce | UX review |
| T7 | Screenshot captures unrelated sensitive windows | Capture only via the system picker (user chooses each time or pins a window); no background or periodic capture | Design |
| T8 | External review leaks more than intended | Off by default; text only; exact payload previewed; approval token bound to payload hash; one approval per item; logged | Contract test on `ReviewerPort` |
| T9 | Malicious or tampered model file | Model manifests pin revision and SHA-256; no `trust-remote-code` in the application path; weights in safe formats (GGUF, safetensors, ONNX) — pickled checkpoints only from pinned sources after checksum | Load-time check |
| T10 | Prompt injection via transcript or OCR text (e.g. a slide saying "ignore instructions") | LLM has no tools with side effects on the pipeline path; output is schema-constrained; vault writes are limited to app-owned regions; reviewer never auto-invoked | Red-team cases in golden set |
| T11 | Vault synced to a cloud by Obsidian/iCloud without the user realising | Raw store kept outside the vault; vault holds curated text and downscaled images only; documentation warns about sync choices | Docs |
| T12 | Data at rest read by another user/app | Relies on FileVault and macOS user separation; files created 0600/0700 | Check at startup that FileVault is on; warn if not |
| T13 | Loss of data | Raw store is append-only; vault writes are atomic with conflict copies; index is disposable | Recovery tests |
| T14 | Licence breach through redistribution | Non-commercial components (Silero TTS; GigaChat 4 if used) are for personal use; share-alike lexical data is not redistributed | Licence table in model manifests |

## 4. macOS permissions

| Permission | Why | Asked when | If denied |
|---|---|---|---|
| Microphone | Mic track, wake word, voice commands | First session or first enabling voice activation | Feature disabled with an explanation |
| System Audio Recording Only | Zoom process tap | First session | **Silent zeros** — the app must detect this and tell the user, not record silence |
| Screen Recording (via system picker) | Screenshots | First screenshot | Screenshot disabled |
| Accessibility / Input Monitoring | Only if a global hotkey implementation needs it | First hotkey setup | Hotkeys fall back to menu-bar actions |

Rules: all capture APIs are called from the signed app (never the engine); the app is
signed with a stable Apple Development identity so grants persist across builds; the
settings screen shows the live status of each permission.

## 5. Voice activation privacy contract

1. Off by default.
2. When on: the panel and menu-bar icon show it; the OS shows its microphone indicator.
3. Audio for detection exists only in a ≤ 3 s RAM buffer that is overwritten continuously.
4. On a candidate, that buffer goes to the local verifier; if rejected, only scores and
   the verifier's text are logged.
5. On activation, the command audio is transcribed locally and discarded, unless the
   user enabled command retention.
6. Turning it off detaches the detector immediately; if no session is recording, the
   input stream is closed.
7. Diagnostics mode (keeps clips of activations and near-misses for tuning) is a
   separate explicit switch with its own indicator and a retention limit.

## 6. Deletion

- Deleting a session removes its raw-store directory, its index rows, and (after
  confirmation) the generated session note; vocabulary entries keep working but lose
  their "seen in" link.
- "Forget voice data" clears diagnostics and stored commands.
- Because the index is derived, deletion there is a rebuild away from being complete.

## 7. Residual risks

- A compromised dependency inside the engine could read local files; mitigations are
  pinned versions, minimal dependencies, and the egress test — not a sandbox. Running
  the engine under a stricter sandbox profile is a later hardening step.
- The user's own sync and backup tools are outside the app's control.
- Consent for recording depends on the user.
