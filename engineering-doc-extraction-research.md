# Local extraction of engineering documents for RAG (as of 11 December 2026)

## Answer

- **No local model, and no cloud model, gives 100% automatically.** 100% is only a property of a process that ends in human sign-off of the fields that matter.
- **No single model is best for your mix.** Use a router: PDF text layer first, a small parser for page structure, a second independent parser as a check, a larger vision model for drawing questions, then rules and review.
- **Shortlist to pilot:**

| Role | Pick | Licence | Why |
|---|---|---|---|
| Main page parser | [PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) (0.9B + layout model, released 3 Dec 2026) | Apache 2.0 | Top of [OmniDocBench](https://github.com/opendatalab/OmniDocBench) (97.43) |
| Second parser (cross-check) | [LightOnOCR-3-4B](https://huggingface.co/lightonai/LightOnOCR-3-4B) | Apache 2.0 | Different model family; [ParseBench-2](https://github.com/run-llama/ParseBench/blob/main/leaderboard-v2.csv) 78.5 |
| Drawing and field questions on crops | Qwen3.8-27B, thinking mode | Apache 2.0 ([third-party report](https://sutopo.com/qwen-38-27b-vision-262k-context/), check the model card) | Strongest general open-weight VLM row I saw on ParseBench-2 (74.9) |
| Large-GPU alternative to the second parser | [Infinity-Parser2-Pro](https://huggingface.co/infly/Infinity-Parser2-Pro) (35B) | Apache 2.0 | ParseBench-2 78.5, tables 86.3 |

**None of these has a published score on GAs, P&IDs or vendor datasheets.** Treat the shortlist as candidates for a pilot on your own documents, not as proven.

## Benchmarks

Two public leaderboards disagree, and each is run by an organisation with its own model in the race: OmniDocBench by OpenDataLab (MinerU), ParseBench by LlamaIndex (OCRia).

| Model | Size | OmniDocBench v1.6 | ParseBench-2 overall / tables / grounding | Licence and catch |
|---|---|---|---|---|
| PaddleOCR-VL-1.8 | 0.9B | 97.43 | 74.2 / 80.8 / 72.9 | Apache 2.0 |
| [Youtu-Parsing-Omni](https://huggingface.co/tencent/Youtu-Parsing-Omni) | 5B | 97.11 | not listed | Custom; [not for use in the EU](https://huggingface.co/tencent/Youtu-Parsing-Omni/blob/main/LICENSE) |
| [TeleOCR](https://huggingface.co/XingChen-AGI/TeleOCR) | 1.2B | 96.91 | 66.0 / 78.8 / 86.3 | Apache 2.0 |
| MinerU2.5-Pro | 1.2B | 95.75 | 77.1 / 80.6 / 85.4 | [MinerU licence](https://github.com/opendatalab/MinerU/blob/master/LICENSE.md): separate licence above 100M monthly users or USD 20M monthly revenue |
| LightOnOCR-3-4B | 5B | not listed | 78.5 / 78.3 / 82.8 | Apache 2.0 |
| Infinity-Parser2-Pro | 35B | not listed | 78.5 / 86.3 / 85.0 | Apache 2.0 |
| [OCRia-1](https://huggingface.co/llamaindex/OCRia-1) | 5B | not listed | 85.8 / 86.3 / 87.2 | Commercial licence needed above USD 2M revenue or funding |
| [Chandra 2](https://huggingface.co/datalab-to/chandra-ocr-2) | 5B | not listed | 78.9 / 85.6 / 78.5 | Same kind of USD 2M limit |
| Qwen3.8-27B (thinking) | 27B | not listed | 74.9 / 76.9 / 71.0 | Apache 2.0 (unconfirmed) |
| Qwen3.8-27B (no thinking) | 27B | not listed | 62.9 / 36.7 / 66.3 | Mode matters a lot |

**Licence warning.** Your email domain suggests a large company (Larsen & Toubro). If this is company work, OCRia-1 and Chandra 2 need paid licences, and MinerU very likely does too. [PyMuPDF](https://pymupdf.readthedocs.io/en/latest/about.html), which your heading extractor uses, is AGPL or commercial. Ask legal before deployment; pdfplumber or pypdfium2 are permissive substitutes.

## By document type

| Type | Born-digital (has text layer) | Scanned | Main risk |
|---|---|---|---|
| Datasheets, spec sheets | Take characters from the text layer; use the parser only for table and section structure; map to a fixed schema per datasheet type | Both parsers, compare field by field | Value attached to the wrong row, unit or revision |
| GA and detail drawings | Text with coordinates from the PDF; crop title block, revision table, BOM and notes separately | Render at high DPI, overlapping tiles, rotated passes | Rotated or small dimensions, tolerances, leader-line association |
| P&IDs and schematics | Tag extraction by regex against your tag grammar | Tiled OCR plus symbol detector | Connectivity between items; do not promise it |

Check each page for a real text layer. CAD exports can draw text as line work, so a "digital" PDF may still need OCR.

### What the drawing evidence says

- Hosted frontier models, reading only overall bounding dimensions on part drawings, scored [130/140, 138/140 and 121/139](https://github.com/garronware/031-vlm-eval) (not peer reviewed, no local models tested). That task is far easier than extracting every dimension on a GA.
- On AEC drawings, an [8-page 2026 paper](https://arxiv.org/abs/2607.18997) reports RF-DETR best at layout detection (mAP50 0.949) and Qwen3-VL at F1 0.911. I read the abstract only.
- A hybrid detector plus small VLM study reached only about [0.53 F1 on title blocks](https://arxiv.org/pdf/2506.17374) (2025, older models).
- A small model [fine-tuned on GD&T](https://arxiv.org/pdf/2411.03707) beat larger closed models of 2024. Fine-tuning on your own drawings is the main lever if the pilot falls short.
- A [public comparison repo](https://github.com/ebubekirdogan/TechDrawOCRvsVLM) covers drawing OCR (eDOCr2), VLM and combined pipelines; worth reusing in the pilot.

## Hardware (Windows 11)

| Machine | What runs | Notes |
|---|---|---|
| CPU only | Text-layer extraction, small parser | Slow; PaddleOCR-VL [supports x64 CPU](https://www.paddleocr.ai/latest/en/version3.x/pipeline_usage/PaddleOCR-VL.html) |
| NVIDIA 8–12 GB | PaddleOCR-VL-1.8 | My estimate; no official VRAM figure. MinerU states [8 GB+](https://github.com/opendatalab/MinerU) |
| NVIDIA 24 GB | Parsers, plus Qwen3.8-27B 4-bit (about [14–18 GB](https://www.yottalabs.ai/post/qwen-3-8-27b-specs-hardware-requirements-how-to-run-2026)), loaded one after another | LightOnOCR memory need not checked |
| NVIDIA 48 GB+ | Qwen3.8-27B 8-bit (about 28–31 GB) or Infinity-Parser2-Pro quantised | Infinity-Parser2-Pro memory need not checked |

PaddleOCR-VL's fast servers (vLLM, SGLang) [do not run natively on Windows](https://www.paddleocr.ai/latest/en/version3.x/pipeline_usage/PaddleOCR-VL.html); use Docker, or the llama.cpp builds. RTX 50-series needs a driver with CUDA 12.9. Windows support for LightOnOCR-3 and Infinity-Parser2 was not checked.

## Recommended ingestion architecture

1. **Register** each file: hash, document number, revision, type. Mark superseded revisions.
2. **Route** each page: text layer or scan; datasheet, drawing or prose.
3. **Extract**: text layer with coordinates; main parser for layout and tables; second parser on scans and key tables; VLM on drawing crops.
4. **Record** every value as `{tag, parameter, value, unit, doc, rev, page, bbox, method, status}`.
5. **Validate** (next section).
6. **Store** three things: field records in a SQL database; text chunks split by section and table (repeat headers) in a hybrid keyword plus vector index; page and crop images for citation. Local retrieval models: [Qwen3-VL-Embedding and Reranker 2B](https://github.com/QwenLM/Qwen3-VL-Embedding) (Apache 2.0). Keyword search is essential for tags and part numbers.
7. **Answer**: numbers come from verified records, not from model memory or free reading; show the source crop; reply "not found" when there is no record.

## Closing the gap to 100%

| Step | What it catches |
|---|---|
| Value must be found in the text layer or OCR of its own bbox | Invented values |
| Two independent extractors must agree | Misreads. Agreement is not proof: in a [clinical-form study](https://arxiv.org/pdf/2611.22252), agreed pages averaged 0.975 accuracy |
| Rules: units, ranges, tag format, totals, design ≥ operating | Implausible values |
| Cross-document check by tag (datasheet, GA, P&ID, tag register) | Wrong association, stale revision |
| Human review of every disagreement, failed rule and scanned drawing field | Most remaining errors |
| Human verification of 100% of safety- or procurement-critical fields | The only route to a "verified" status |

Do not trust a model's self-reported confidence on its own; calibrate it against your reviewed data ([example method](https://arxiv.org/pdf/2606.24420)).

### Measuring it

1. Hand-label 100–200 pages across all document types, including bad scans.
2. Score per field: exact match, wrong, missed, invented. Report by document type.
3. Run each candidate on the same set, then choose.
4. State accuracy with its sample size. With zero errors in 300 independent fields, the 95% upper bound on error rate is still about 1%; for 0.1% you need about 3,000.

A realistic target: near-exact characters on born-digital datasheets, measurably lower on scans and drawings, and 100% only on the reviewed subset. I have no published figure that would let me promise a percentage for your documents.

## Limits of this research

- Nothing was installed or run; all figures are from published pages.
- Several leaderboard entries are weeks old and will move.
- The Qwen3.8 licence, vision support and memory figures come from third-party pages, which partly conflict.
- Qwen4-35B-A3B appeared in early December with high memory use ([reports](https://www.mindstudio.ai/blog/qwen4-35b-a3b-local-test)) and no document benchmark that I found.
