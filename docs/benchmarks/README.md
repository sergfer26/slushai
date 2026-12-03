# Phase 0 benchmark protocols — common conventions

These protocols turn every estimate tagged **[E]** in the feasibility report into a
measurement tagged **[M]** on the target machine. They describe *what* to measure and
*how*; the throwaway scripts that implement them live under `spikes/` and are written
only when Phase 0 starts.

| Spike | Protocol | Decides |
|---|---|---|
| S1 | [s1-llm.md](s1-llm.md) | Primary LLM and quantisation |
| S1b | [s1b-gigachat4.md](s1b-gigachat4.md) | Whether GigaChat 4 37B is usable as an offline batch mode |
| S2 | [s2-capture.md](s2-capture.md) | Two-track capture design, sync and bleed removal |
| S3 | [s3-asr.md](s3-asr.md) | ASR model |
| S4 | [s4-ocr.md](s4-ocr.md) | OCR primary and fallback |
| S5 | [s5-tts.md](s5-tts.md) | TTS and stress pipeline |
| S6 | [s6-wake-word.md](s6-wake-word.md) | Wake-word architecture and whether custom training is justified |
| S7 | [s7-concurrency.md](s7-concurrency.md) | Whether everything coexists in 24 GB |

Results are summarised in [../02-feasibility/measurements.md](../02-feasibility/measurements.md).
Each protocol names the row IDs it fills (for example `S1.3`).

## Evidence tags

- **[M]** measured on this machine under these protocols.
- **[P]** primary source or published benchmark.
- **[C]** community report.
- **[E]** estimate or extrapolation.

A number may be tagged [M] only if the raw log that produced it is in `spikes/results/`
and the script that derives it from the log is committed.

## Environment capture

Every run writes an `env.json` next to its results, captured at start:

| Field | Source |
|---|---|
| Chip, core counts | `sysctl -n machdep.cpu.brand_string hw.perflevel0.physicalcpu hw.perflevel1.physicalcpu` |
| Memory | `sysctl -n hw.memsize` |
| macOS version and build | `sw_vers` |
| GPU wired limit | `sysctl iogpu.wired_limit_mb` |
| Power source and battery level | `pmset -g batt` |
| Low Power Mode | `pmset -g \| grep lowpowermode` |
| Thermal state | `pmset -g therm` |
| Memory pressure before the run | `memory_pressure`, `vm_stat`, `sysctl vm.swapusage` |
| Running foreground apps | `osascript` list of visible processes (names only) |
| Tool versions | llama.cpp commit, Python version, `uv pip freeze`, Swift version, Xcode version |
| Model identity | repository, revision hash, file name, SHA-256, quantisation |
| Inference parameters | every flag and sampling parameter, verbatim |

Reference machine [M]: Apple M5, 4 performance + 6 efficiency cores, 24 GiB
(25 769 803 776 bytes), macOS 26.5.1 (25F80), `iogpu.wired_limit_mb = 0`.

## Run conditions

Two named conditions are used across spikes:

- **Quiet:** only Terminal and the process under test. Wi-Fi may stay on. On mains power,
  Low Power Mode off, display on, lid open.
- **Class:** Zoom in a real or self-hosted call, one browser with about ten tabs,
  Obsidian open. This is the condition the memory budget in the plan assumes.

Unless a protocol says otherwise: mains power, Low Power Mode off, one warm-up run
discarded, at least three measured repetitions, report the median and the range.
If the thermal state changes during a run, discard and repeat it.

## Peak memory

Unified memory makes resident set size (RSS) misleading for GPU-backed models, so two
figures are recorded:

1. **Physical footprint** — `footprint -p <pid>` sampled once per second for the run;
   record the peak of `phys_footprint`. This is the figure macOS uses for memory
   pressure and it includes GPU (IOAccelerator) allocations attributed to the process.
   This is the number compared against gates.
2. **Peak RSS** — `/usr/bin/time -l <command>`, field "maximum resident set size"
   (bytes on macOS) and "peak memory footprint". Recorded as a cross-check; valid only
   for processes started by the harness.

For child processes (for example `llama-server` started by the engine), sum the
footprint of the process tree. Also record system-wide `vm.swapusage` and the
`memory_pressure` level before, at peak, and after. Any swap growth during a run is
reported, never averaged away.

## CPU

`top -l 0 -s 1 -pid <pid> -stats pid,cpu,threads` sampled at 1 Hz, reported as mean and
95th percentile of percent of one core. For always-on components also report
*milliseconds of CPU per second of audio* from `getrusage` deltas.

## Energy

`sudo powermetrics --samplers cpu_power,gpu_power,tasks -i 1000 -n <seconds>` on
**battery power** (mains power hides package power on some configurations), display at
fixed 50% brightness, Wi-Fi on, no other foreground work.

- Report combined CPU + GPU + ANE power in milliwatts: mean over the window.
- Always measure an **idle baseline** of the same length immediately before, and report
  the difference (Δ mW) as the cost of the component.
- Per-process "energy impact" from the `tasks` sampler is recorded but treated as
  relative, not absolute.
- Minimum window: 10 minutes per condition, three repetitions, alternating order
  (baseline, test, baseline, test, …) to cancel thermal drift.

`powermetrics` requires `sudo`; the user runs these commands themselves.

## Timing

Wall-clock timings use a monotonic clock (`time.perf_counter_ns` in Python,
`ContinuousClock` in Swift). Audio timings are expressed in samples and host time
(`mach_absolute_time` converted with `mach_timebase_info`), never in wall-clock time.

Real-time factor is defined as RTF = (processing time) / (audio duration), and
RTFx = 1 / RTF. Lower RTF is faster.

## Result file format

```
spikes/results/<spike>/<YYYYMMDD-HHMMSS>-<short-label>/
  env.json          environment capture (above)
  config.json       candidate, parameters, dataset manifest hash
  raw/              unprocessed logs: stdout, footprint samples, powermetrics output
  items.jsonl       one JSON object per evaluated item
  summary.json      aggregated metrics, each with n, median, min, max
  NOTES.md          anything that went wrong, in plain words
```

`items.jsonl` records carry at least: `item_id`, `candidate`, `repetition`, `input_ref`
(path or hash, never the content of private recordings), `output`, per-item metrics,
`started_at`, `duration_ms`.

`summary.json` is produced only by a script reading `items.jsonl` and `raw/`. Numbers
are never typed into it by hand.

## Reproducibility rules

1. Pin every model by repository revision and SHA-256; pin every Python dependency with
   a `uv` lock file; record the llama.cpp commit.
2. Fix random seeds wherever the tool allows it; when it does not, say so in `NOTES.md`.
3. Deterministic decoding for accuracy measurements (temperature 0 or greedy) unless the
   protocol is explicitly about sampling.
4. Dataset manifests list each item with a hash. Changing a dataset creates a new
   manifest version; old results are never silently re-scored.
5. A failed or aborted run is kept with its `NOTES.md`, not deleted.
6. Any deviation from a protocol is written in `NOTES.md` and repeated in
   `measurements.md` beside the affected row.
7. Gates are evaluated exactly as written in the protocol. If a gate turns out to be
   badly chosen, it is changed by an explicit edit with a reason, before looking at the
   new result.

## Privacy of your recordings

Class recordings, screenshots and your voice samples are private data, and recordings
also contain your teacher's voice.

- They stay on this machine under `~/Library/Application Support/Slushai/phase0/`,
  outside the git repository. The repository holds only manifests with hashes.
- `spikes/results/` is git-ignored except `summary.json`, `config.json`, `env.json`
  and `NOTES.md`. Before committing a summary, check that it contains no transcript
  text beyond short, deliberately chosen examples.
- No benchmark sends audio, images or transcripts to any external service. Model and
  public-dataset downloads are the only network use, and each is listed in the protocol.
- Synthetic speech for wake-word training is generated locally.
- Get your teacher's agreement before recording a class for S2, S3 and S6.
- Public datasets are used under their own licences; the protocols name them.

## What you need to provide (decision D8)

| Input | Used by | Amount |
|---|---|---|
| One recorded class, both tracks (recorded during S2 if none exists) | S2, S3, S6, S7 | 60–90 min |
| Hand-corrected transcript of an excerpt | S3 | 10 min (5 min per track) |
| Real screenshots from classes | S4 | 30 |
| The chosen two-word wake phrase | S6 | 1 |
| Recordings of you saying the wake phrase | S6 | 50–200 |
| Ratings of LLM answers (blind, A/B) | S1 | 30 tasks × candidates |
| Listening judgements of TTS stress | S5 | 200 words + 30 sentences |
