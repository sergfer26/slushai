# S4 — OCR of class screenshots

Conventions: [README.md](README.md). Background: [../02-feasibility/ocr.md](../02-feasibility/ocr.md).

## Purpose and gate

Confirm Apple Vision as the primary OCR (ADR 0007) and decide when the on-demand
fallback is worth loading. Research found no head-to-head Russian accuracy figure that
includes Vision, and no evidence for any engine on stress marks over vowels.

**Gate (plan section 6):** Vision CER ≤ 3% on printed Russian.

## Hypotheses

- H1. Vision `RecognizeDocumentsRequest` with languages `[ru-RU, es-ES, en-US]` reaches
  CER ≤ 3% on printed Russian in screenshots.
- H2. Vision handles Russian and Spanish on the same line without swapping Cyrillic and
  Latin look-alike letters (а/a, е/e, о/o, р/p, с/c, х/x).
- H3. Vision drops or corrupts combining acute accents used as stress marks (я́, о́) [E].
- H4. PaddleOCR-VL is better than Vision on tables, handwriting and formulas, at a
  latency and memory cost that justifies loading it only on request.
- H5. Vision returns a result in under 1 s per screenshot [E].

## Candidates

| ID | Engine | Runtime |
|---|---|---|
| O1 | Apple Vision `RecognizeDocumentsRequest` (accurate path) | Swift, in-process |
| O1b | Apple Vision `RecognizeTextRequest` (accurate) | Swift, for comparison of structure output |
| O2 | PaddleOCR-VL 1.6, 4-bit MLX (≈ 0.7 GB on disk [C]) | `mlx_vlm` in Python |
| O3 (optional) | Surya 2.5 | Python; only if O2 fails to install or run |

Downloads: about 1–5 GB. Surya's weights are licensed for personal use.

## Datasets

**Your screenshots (you provide, D8): 30 images** captured at native Retina resolution
from real classes, chosen to cover:

| Category | n |
|---|---|
| Slides or PDF pages with printed Russian | 8 |
| Mixed Russian + Spanish on the same lines (vocabulary lists, glosses) | 6 |
| Tables (declension or conjugation) | 5 |
| Zoom chat window | 3 |
| Text with stress marks | 4 |
| Whiteboard or handwriting | 3 |
| Small or low-contrast text | 1 |

**Ground truth (you provide, assisted).** A draft from one engine chosen at random and
hidden, corrected by you into: plain text in reading order, and for tables a
row/column grid. Stress marks are typed as combining acute (U+0301).

**Synthetic control set (generated locally).** 20 rendered images with known text:
Russian pangrams, minimal pairs of look-alike letters, stressed vowels in three fonts
and three sizes. Gives exact ground truth with no labelling error.

## Procedure

1. Capture environment. Condition: **Quiet**. Confirm `supportedRecognitionLanguages`
   includes `ru-RU` on this OS and record the list.
2. Run each engine on the synthetic control set, then on the 30 screenshots, three
   times each; record latency per image and peak footprint (for O2 including model
   load, and separately warm).
3. Normalise text for scoring: Unicode NFC, collapse whitespace, keep case, keep
   punctuation. Score twice: with stress marks kept and with U+0301 stripped from both
   sides.
4. Align engine output to ground truth in reading order; compute the metrics below per
   image and per category.
5. Language-order sensitivity for Vision: repeat with `[es-ES, ru-RU]` and with
   automatic language detection on, to see whether order changes look-alike confusions.
6. Resolution sensitivity: re-run Vision on the same images downscaled to 1× (point
   size), since blurry captures were reported when sizes are set in points [C].
7. Tables: compare recovered cell grid with the ground-truth grid.
8. Inspect by hand the ten worst images per engine and classify the errors.

## Metrics

| Metric | Definition |
|---|---|
| CER | (S + D + I) / N at character level, N = reference characters |
| CER_cyr, CER_lat | CER restricted to reference characters in Cyrillic / Latin script |
| WER | word-level, as a secondary figure |
| Look-alike confusion rate | substitutions between a Cyrillic letter and its Latin homoglyph / occurrences of those letters |
| Stress-mark recall | stress marks correctly output on the right vowel / stress marks in reference |
| Stress-mark damage | reference words with a stress mark whose base letters are wrong in output / such words |
| Reading-order errors | number of block transpositions needed to match reference order, per image |
| Table cell accuracy | cells with correct text in the correct row and column / reference cells |
| Latency | wall-clock per image, median and 95th percentile (ms) |
| Peak footprint | per [README.md](README.md) |

## Sample-size reasoning

Thirty screenshots hold on the order of 10 000–20 000 characters, so the pooled CER is
precise (a 3% CER over 10 000 characters has a standard error of about 0.2 points if
errors were independent; they cluster by image, so the interval is computed by
bootstrap over images and will be wider). Per-category figures rest on 3–8 images and
are indicative only. The stress-mark question is close to yes/no: four images plus the
synthetic set are enough to see whether marks survive at all.

## Pass / fail

- **Pass:** O1 pooled CER ≤ 3% over the printed-Russian and mixed-language categories
  (stress marks stripped).
- **Fallback trigger rule (reported):** for each category, if O2's CER or table cell
  accuracy beats O1 by more than the bootstrap interval, that category is listed as a
  reason to offer "re-read with the detailed OCR" in the product.
- **Fail:** if O1 exceeds 3%, check resolution and language settings first; if it still
  fails, O2 becomes primary for text-heavy captures and the memory budget is updated.
- Stress marks: if recall is below 90% for every engine, stress is taken from the
  dictionary pipeline (S5) and never from OCR.

## Outputs

Rows in [measurements.md](../02-feasibility/measurements.md):

- `S4.1` CER (overall, Cyrillic, Latin) per engine
- `S4.2` look-alike confusion rate
- `S4.3` stress-mark recall and damage
- `S4.4` table cell accuracy and reading-order errors
- `S4.5` latency and peak footprint
- `S4.6` sensitivity to language order and resolution

## Threats to validity

- Thirty images from one teacher's materials; fonts and layouts elsewhere may differ.
- Ground truth corrected from an engine draft inherits that engine's reading order.
- Vision's recogniser changes with OS releases; a regression with Cyrillic look-alikes
  was reported after a later OS recogniser change [C]. Results hold for macOS 26.5.1
  only, and the synthetic control set is kept as a regression test for OS upgrades.
- PaddleOCR-VL's MLX route was verified by its authors only on M4 [P]; installation
  problems would be a finding, not a failure of the model.
- Handwriting has three samples; no conclusion beyond "works / does not work at all".
