# ADR 0007 — Apple Vision as the primary OCR engine

- **Status:** Accepted — provisional, confirmed by S4
- **Date:** 2026-12-03

## Context

Screenshots of Zoom shared screens, slides, PDFs and chat windows must be turned
into text: printed Cyrillic first, often mixed with Spanish/Latin on the same
line, sometimes tables, occasionally handwriting, math, or stress marks over
Russian vowels. OCR must not compete with the LLM for memory, and image
processing must be independent of the LLM.

## Decision

- **Primary: Apple Vision `RecognizeDocumentsRequest`** with languages
  `[ru-RU, es-ES, en-US]`, run in-process in the Swift app right after capture.
- **Fallback, loaded on demand:** PaddleOCR-VL 1.6 (4-bit MLX, ≈ 0.7 GB on disk)
  in the engine, for handwriting, math and tables Vision gets wrong.
- Both sit behind `OCRPort`. Each result stores engine, version, language list
  and per-block geometry ([ADR 0013](0013-raw-store-and-provenance.md)).
- The LLM receives OCR **text**, deduplicated and attached to the transcript by
  timestamp — never images.

**Gate (plan section 6, S4):** Vision character error rate **≤ 3% on printed
Russian** over 30 real screenshots. S4 also records stress-mark handling, table
structure and latency, against PaddleOCR-VL.

## Alternatives considered

| Alternative | Why rejected as primary |
|---|---|
| PaddleOCR (PP-OCRv5 East Slavic) | CPU-only on macOS arm64; install problems reported; a Python dependency for the common case. |
| PaddleOCR-VL | Strong on documents but a model to load; kept as the on-demand fallback. |
| Surya 2.5 | ≈ 5 s/page and ≈ 4.5 GB peak on an M4 Max; its Russian score regressed from the previous version. |
| dots.ocr (3B), DeepSeek-OCR | Too heavy next to the LLM. |
| Granite-Docling | No Cyrillic support listed. |
| Tesseract 5, EasyOCR | Weaker on Russian in community tests; no layout output. |
| Sending images to a vision LLM | Consumes context and memory; couples OCR to the LLM. |

## Consequences

**Positive**
- No model to download or load; no added memory.
- Native Swift, in the same process as capture: no IPC for the common path.
- Returns paragraphs, lists and table cells.

**Negative**
- No math recognition.
- Stress marks over vowels are expected to be dropped — untested by anyone.
- Accuracy is tied to the OS version: a developer reports Cyrillic look-alikes
  leaking into Latin text after a later recogniser change.
- No published Russian accuracy comparison includes Vision.

**Revisit if** the gate fails, if stress marks matter and are lost (route those
screenshots to the fallback), or after any macOS upgrade (re-run S4 first).

## Evidence

- [M] `ru-RU`, `uk-UA`, `es-ES` supported in the accurate and documents paths on this machine (macOS 26.5.1); the fast path is Latin-only.
- [P] Document recognition with tables (WWDC25) — https://developer.apple.com/videos/play/wwdc2025/272/
- [C] Mixed Cyrillic/Latin recognised regardless of primary language — https://developer.apple.com/forums/thread/777220
- [C] Look-alike regression after a recogniser change — https://developer.apple.com/forums/thread/851862
- [P] PP-OCRv5 East Slavic accuracy — https://www.paddleocr.ai/main/en/version3.x/algorithm/PP-OCRv5/PP-OCRv5_multi_languages.html
- [P] PaddleOCR-VL on Apple Silicon — https://www.paddleocr.ai/main/en/version3.x/pipeline_usage/PaddleOCR-VL-Apple-Silicon.html
- [P] Surya 2.5 figures — https://raw.githubusercontent.com/datalab-to/surya/HEAD/README.md
- [E] Sub-second latency per screenshot for Vision; unmeasured.

## Related

- [ADR 0002](0002-swift-shell-python-engine.md), [ADR 0013](0013-raw-store-and-provenance.md)
- [`../02-feasibility/ocr.md`](../02-feasibility/ocr.md)
- [`../benchmarks/s4-ocr.md`](../benchmarks/s4-ocr.md)
