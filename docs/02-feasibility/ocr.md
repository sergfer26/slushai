# Feasibility: local OCR for screenshots

Evidence tags: **[M]** measured on this machine (2026-12-03) · **[P]** primary source ·
**[C]** community report · **[E]** estimate. No OCR accuracy has been measured yet.

## Verdict

Local OCR of Russian and Spanish screenshots is feasible at essentially zero memory cost
by using **Apple Vision** (`RecognizeDocumentsRequest`), which supports `ru-RU` and
`es-ES` on this macOS version and returns paragraphs, lists and tables. It has no math
support and its behaviour on handwriting and on stress marks over Russian vowels is
unknown. A compact vision-language model, **PaddleOCR-VL 1.6 (4-bit MLX, ~0.7 GB)**,
loaded on demand, covers handwriting, math and complex tables. No head-to-head Russian
character-error-rate comparison that includes Vision exists, so spike S4 measures it on
real screenshots.

Related: [desktop-audio.md](desktop-audio.md) (screenshot capture) ·
[tts.md](tts.md) (stress marks) · [ADR 0007](../adr/0007-apple-vision-ocr.md) ·
[S4 protocol](../benchmarks/s4-ocr.md)

---

## 1. Requirements recap

Screenshots of Zoom shared screens, slides, PDFs, whiteboards and chat windows. Mostly
printed Cyrillic, sometimes handwriting; Russian and Spanish/Latin on the same line;
tables; occasionally acute accents marking stress on Russian vowels. Light on memory,
independent of the LLM.

## 2. Comparison

| Engine | Russian / mixed-script evidence | Layout, tables, math | Apple Silicon speed / memory | Licence | Integration |
|---|---|---|---|---|---|
| **Apple Vision** (`RecognizeTextRequest`, `RecognizeDocumentsRequest`) | `ru-RU`, `uk-UA`, `es-ES` in the accurate and documents paths (30 languages); the fast path is Latin-only, no Russian [M]. One developer reports Cyrillic and Latin both recognised whichever language is primary [C] https://developer.apple.com/forums/thread/777220 | Tables (cells with row/column spans), lists, paragraphs, detected data [P] https://developer.apple.com/videos/play/wwdc2025/272/. No math. Paragraph grouping can be imperfect [C] https://developer.apple.com/forums/tags/vision | No published latency; sub-second per screenshot is an estimate [E]. No model to load | OS built-in | Native Swift, in-process |
| **PP-OCRv5 `eslav`** | 85.8% on a 7,031-image East Slavic set (81.6% in older docs); covers ru/be/uk plus English [P] https://www.paddleocr.ai/main/en/version3.x/algorithm/PP-OCRv5/PP-OCRv5_multi_languages.html | PP-StructureV3 adds layout and tables; not evaluated here [E] | Paddle on macOS arm64 is CPU-only [P] https://www.paddlepaddle.org.cn/documentation/docs/en/install/pip/macos-pip_en.html; install failures reported [C] https://github.com/PaddlePaddle/PaddleOCR/discussions/15549 | Apache-2.0 [E] | Python sidecar; ONNX ports exist [C] https://huggingface.co/monkt/paddleocr-onnx |
| **PaddleOCR-VL 1.6** (0.9B) | 1.0 lists 109 languages incl. Russian; handwriting claimed [P] https://arxiv.org/html/2510.14528v3. 1.5 scores 94.5% on OmniDocBench v1.5 [P] https://arxiv.org/abs/2601.21957 | Text, tables, formulas, charts | Official MLX-VLM route, verified only on M4, no numbers published [P] https://www.paddleocr.ai/main/en/version3.x/pipeline_usage/PaddleOCR-VL-Apple-Silicon.html. 4-bit MLX build ~0.68 GB on disk [C] https://huggingface.co/mlx-community/PaddleOCR-VL-1.6-4bit | Apache-2.0 [E] | Sidecar: CPU Paddle for layout plus `mlx_vlm.server` |
| **Surya 2.5** (689M) | Russian pass rate 71.7%, down from 77.8% in Surya 2 (vendor's internal benchmark) | Layout, HTML tables, inline LaTeX | M4 Max via llama.cpp: ~0.19 pages/s (~5 s/page), 4.3–4.8 GB peak RSS; MLX backend experimental | Code Apache-2.0; weights free for research, personal use and startups under $5M | Sidecar (llama-server or mlx_vlm). All cells [P] https://raw.githubusercontent.com/datalab-to/surya/HEAD/README.md |
| **dots.ocr / dots.mocr** (3B) | "Virtually any script"; a Russian sample is shown but Russian is not named | Layout, HTML tables, LaTeX; admits complex tables and formulas are still hard [P] https://github.com/rednote-hilab/dots.ocr | Core ML + MLX port exists, no numbers [C] https://huggingface.co/blog/dots-ocr-ne; too heavy next to an LLM [E] | MIT plus a separate licence agreement; interaction unclear | Sidecar |
| **Granite-Docling 258M** | Latin-optimised; experimental Japanese/Chinese/Arabic only, no Cyrillic listed [P] https://huggingface.co/ibm-granite/granite-docling-258M | Good structure, unsuitable for Russian | Small | Apache-2.0 | — |
| **DeepSeek-OCR** | No Russian evidence found | — | ~6–13 GB by community reports [C] https://huggingface.co/LoJexLLM/Unlimited-OCR-MLX | [E] | Too heavy |
| **Tesseract 5 (rus+spa)** | Returned the least text of four classic engines on Russian handwriting (411 chars vs 795 for EasyOCR) [C] https://habr.com/ru/articles/1065182/ | None | Fast on CPU, tiny | Apache-2.0 [E] | CLI or library |
| **EasyOCR** | Russian supported, `cyrillic_g2` model [P] https://github.com/JaidedAI/EasyOCR/blob/master/releasenotes.md; gibberish on some Russian TV frames [C] https://blog.gdeltproject.org/ocring-television-news-experiments-with-easyocr/ | None | Apple Silicon support since 1.7.0 | Apache-2.0 [E] | Sidecar |

## 3. Findings

- **Vision language support was checked locally**: a read-only Swift query on this Mac
  returned `ru-RU`, `uk-UA` and `es-ES` for the accurate and document paths. [M]
- **Structured output** from `RecognizeDocumentsRequest` (tables with spans, lists,
  paragraphs) maps directly onto Markdown for the vault. [P]
- **Vision runs in the Swift app**, in the same process that captured the screenshot. No
  image crosses the IPC boundary and no model is held in memory by Slushai.
- **PaddlePaddle on macOS arm64 is CPU-only** and has reported install failures, which is
  why the classic PP-OCRv5 pipeline is not the primary. The VL model avoids the Paddle
  runtime for recognition via MLX. [P] / [C]
- **Surya 2.5's Russian score regressed** against Surya 2 in the vendor's own benchmark,
  and it peaks at 4.3–4.8 GB. [P]
- **OS upgrade risk:** a developer reports Cyrillic look-alike characters leaking into
  Latin text after the iOS 27 recogniser change
  [C] https://developer.apple.com/forums/thread/851862. Re-run S4 before moving off
  macOS 26.

## 4. Context assembly for the LLM

OCR is independent of the LLM; the LLM never receives images. To avoid spending context
window:

1. Store OCR output as structured blocks (text, bounding box, block type, confidence)
   with the capture timestamp.
2. Deduplicate near-identical consecutive screenshots (same slide captured twice) by text
   similarity before assembly.
3. Attach each OCR block to the transcript by timestamp, so each ~4 k-token
   summarisation chunk carries only the screen text visible during that span.

This policy is a design decision [E], validated in Phase 4, not a research finding.

## 5. Recommendation

- **Primary:** Apple Vision `RecognizeDocumentsRequest` with languages
  `[ru-RU, es-ES, en-US]`, in the Swift app, behind `OCRPort`.
- **Fallback, on demand:** PaddleOCR-VL 1.6 (4-bit MLX) in the Python engine, triggered
  by the user ("re-OCR with the heavy model") or by low Vision confidence. Loaded for the
  request and released.
- **Alternative fallback:** Surya 2.5 (licence allows personal use), slower and ~4.5 GB.
- **Not in the first version:** math and handwriting as first-class features.

## 6. Not confirmed

- **Stress marks:** no evidence for any engine on acute accents over Russian vowels.
  Expect Vision to drop them [E].
- **Russian accuracy:** no head-to-head printed-Russian CER comparison includes Vision.
- **Latency and memory:** no M5 numbers for any engine.
- **Mixed Russian/Spanish on one line:** one developer report only.
- **Licences marked [E]** (Paddle, Tesseract, EasyOCR) were not read at source.
- **Not researched:** docTR, GOT-OCR2 and olmOCR Cyrillic support.
- **dots.ocr** licence interaction (MIT plus a separate agreement).

## 7. Open questions for Phase 0

| Question | Spike |
|---|---|
| Vision CER on printed Russian across 30 real screenshots (slides, PDFs, Zoom share, chat) | S4 |
| Does Vision preserve stress marks (acute accents) over Russian vowels; does PaddleOCR-VL | S4 |
| Mixed Russian + Spanish on the same line: script confusion rate | S4 |
| Table structure fidelity from `RecognizeDocumentsRequest` | S4 |
| Vision latency per Retina screenshot | S4 |
| PaddleOCR-VL latency, peak RSS and install friction on the M5 | S4 |
| Handwriting (whiteboard) accuracy for both engines | S4 |
| Memory impact of loading the fallback model while the LLM is resident | S7 |
