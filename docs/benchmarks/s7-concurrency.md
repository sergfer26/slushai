# S7 — Concurrency and memory under real use

Conventions: [README.md](README.md). Background: [../02-feasibility/memory-budget.md](../02-feasibility/memory-budget.md).

## Purpose and gate

The memory budget in the plan is a sum of estimates:
M_total = M_weights + M_KV + M_runtime + M_OS + M_other, with a non-LLM subtotal of
9.4–13.6 GB [E] and 12–14 GB left for the LLM [E]. This spike measures the whole
system together, in the two situations that matter: during a live class, and during
post-session processing.

**Gate (plan section 6):** no swap during class; no red memory pressure in batch.

Runs last, after S1–S6 have chosen their winners.

## Hypotheses

- H1. During a class (Zoom, browser, Obsidian, capture, wake word on, no LLM or ASR
  loaded), memory pressure stays normal and swap does not grow.
- H2. Post-session, batch ASR followed by the LLM (never both loaded) completes a
  90-minute class without critical memory pressure.
- H3. The model scheduler's unload actually returns memory: footprint after unload is
  within 200 MB of the pre-load baseline.
- H4. An interactive request during a class (dictionary lookup that loads the LLM) is
  possible without swap, or else must be served by a smaller path.
- H5. Capture loses no audio while models load and run.

## Configuration under test

The winners of the earlier spikes: LLM and quantisation from S1, ASR from S3, OCR from
S4, TTS and stress pipeline from S5, KWS and system from S6, recorder from S2. Run from
the spike scripts, orchestrated by a simple driver; this is not application code.

## Scenarios

| ID | Scenario | Loaded | Duration |
|---|---|---|---|
| B0 | Baseline: Class condition without any Slushai component | Zoom call, browser (10 tabs), Obsidian | 10 min |
| C1 | Live class, passive | B0 + recorder + wake word (system from S6) | 60 min |
| C2 | Live class, screenshots | C1 + a screenshot and Vision OCR every 2 min | 20 min |
| C3 | Live class, voice command | C1 + every 5 min: trigger → command ASR → LLM load → answer → TTS → LLM idle-unload | 30 min |
| C4 | Live class, LLM kept warm | C1 + LLM loaded throughout, a request every 5 min | 20 min |
| P1 | Post-session batch | Zoom closed, browser and Obsidian open: ASR over both tracks of the 90-min class → unload ASR → load LLM → map-reduce summary and vocabulary extraction → write notes | to completion |
| P2 | Post-session, careless | As P1 but ASR and LLM loaded at the same time | to completion or failure |
| P3 | Interactive learning | Browser and Obsidian open: LLM warm, TTS loaded, 30 dictionary + example-sentence + pronunciation requests | 15 min |
| X1 (only if S1b was positive) | GigaChat 4 batch mode | Everything else closed | one summary |

## Datasets

The class recorded in S2 (both tracks, 60–90 min), the S4 screenshots, 20 recorded
voice commands from S3, and the S1 task set. The Zoom call for C1–C4 is a real call
with a second device playing the S2 stimulus, or a real class if one falls in the
window. Nothing new is needed from you beyond keeping your usual apps open.

## Procedure

1. Reboot, log in, wait five minutes. Capture environment. On mains power.
2. Run B0 and record the system baseline.
3. For each scenario, start a 1 Hz sampler recording: `phys_footprint` per process and
   summed for the Slushai process tree; `vm_stat` (free, active, inactive, wired,
   compressed, pageouts, swapouts); `sysctl vm.swapusage`; the system memory-pressure
   level (normal / warn / critical); CPU per process; thermal state.
4. Mark events in the log: model load start/end, request start/end, unload.
5. C1–C4: at the end, run the S2 gap analysis on the recorded tracks to check for lost
   audio, and ask the remote side whether your audio was normal throughout.
6. P1: record total time and the time of each stage; P2: record whether it completes,
   and at what cost.
7. Between scenarios, quit all Slushai processes and wait until swap stops changing;
   if swap is non-zero from a previous scenario, reboot before the next.
8. Repeat C1 and P1 twice more on other days (total three runs each).
9. Sum the per-process peaks and compare with the budget table in the plan, line by line.

## Metrics

| Metric | Definition |
|---|---|
| Swap growth | `vm.swapusage` used at end − at start (MB); and maximum over the scenario |
| Swap-outs | Δ `Swapouts` in `vm_stat` (pages × 16 384 bytes) |
| Compressed memory | peak "Pages occupied by compressor" × page size (GB) |
| Memory pressure | worst level reached and seconds spent at warn and at critical |
| Per-component peak footprint | peak `phys_footprint` of each Slushai process (GB) — fills the budget table |
| System non-Slushai footprint | sum over Zoom, browser, Obsidian, WindowServer and kernel wired memory at the peak moment (GB) |
| Headroom | 25.77 GB − (everything at the peak moment) |
| Unload residue | footprint after unload − footprint before load (MB) |
| Lost audio | as in S2, per scenario |
| Time to answer | wake or hotkey → first spoken audio, cold (LLM not loaded) and warm (s) |
| LLM cold-load time | load start → ready (s) |
| Batch time | wall-clock for P1, per stage and total (min) |
| Decode throughput under load | LLM tok/s in C3/C4 ÷ tok/s in S1 Quiet condition |
| Thermal | any thermal-pressure state above nominal, with duration |

## Sample-size reasoning

Memory behaviour is largely deterministic given the same apps, so three runs of the two
key scenarios are enough to see run-to-run variation; what varies more is *your* other
software (browser tabs), which no sample size fixes. The 60-minute C1 run exists
because leaks and compressor growth show only over time. Results are therefore stated
together with the non-Slushai footprint measured in the same run, so they can be
re-read when your usage differs.

## Pass / fail

- **Pass (class):** in C1 and C2, swap growth = 0 MB, memory pressure normal
  throughout, lost audio = 0.
- **Pass (batch):** P1 completes with no time at critical (red) memory pressure.
  Time at warn is reported.
- C3 and C4 decide a design rule rather than the gate:

| Observation | Design rule |
|---|---|
| C4 passes (no swap, normal pressure) | LLM may stay warm during class |
| C4 fails, C3 passes | LLM loads on demand and unloads after idle; cold time-to-answer is the user-visible cost |
| C3 fails | No LLM during a live class; in-class requests are queued or served by the lexicon only |

- P2 is expected to fail or degrade; it documents why the scheduler forbids loading
  batch ASR and the LLM together.
- **Fail:** if C1 swaps, find the component (per-process peaks) and reduce: smaller
  quantisation from S1, ASR not resident during class, or documented guidance on
  closing other apps. The plan's memory budget table is then rewritten with measured
  values.

## Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S7.1` per-component peak footprint (the measured memory budget)
- `S7.2` swap growth and memory pressure per scenario
- `S7.3` headroom at peak per scenario
- `S7.4` unload residue
- `S7.5` lost audio per scenario
- `S7.6` time to answer cold / warm; LLM cold-load time
- `S7.7` batch time for a 90-minute class
- `S7.8` design rule chosen from C3 / C4

It also replaces every [E] row of the budget table in
[memory-budget.md](../02-feasibility/memory-budget.md) with [M] values.

## Threats to validity

- Spike scripts are not the application; the real Swift shell and Python engine will
  have different overheads (expected small relative to models).
- "Browser with ten tabs" is not a standard load; your real usage may be heavier.
  Record what is actually open.
- macOS compresses memory before swapping, so "no swap" can still hide heavy
  compression; that is why compressed memory and pressure level are recorded as well.
- A synthetic Zoom call may use less memory than a real class with screen sharing and
  video; repeat C1 in a real class when possible.
- The GPU wired limit is left at its default; results would change if it were raised.
- OS and Zoom updates change baselines; re-run B0 and C1 after major updates.
