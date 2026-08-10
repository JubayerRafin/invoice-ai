# Invoice AI 🧾

**OCR-powered invoice & receipt data extraction** — upload an invoice (JPG/PNG/PDF), review the extracted data next to the original image, save it to a searchable database, export to Excel/CSV/JSON.

> Built as a production-style pipeline with benchmark-driven engineering decisions — every accuracy claim below is measured against a labeled test set, and every design choice (including the counterintuitive ones) has numbers behind it.

<!-- TODO: add demo GIF here: upload -> extract -> review -> save -->

## The pipeline

```
Upload (JPG/PNG/PDF)
  └─> OCR (PaddleOCR PP-OCRv4, bounding boxes preserved)
       └─> Field extraction  (rules engine + optional LLM refinement)
       └─> Table extraction  (geometric row/column clustering)
            └─> Review & Edit (confidence-coded form, live validation)
                 └─> SQLite (search, duplicates, audit trail)
                      └─> Dashboard (currency-aware analytics)
                      └─> Export (Excel / CSV / JSON, filter-aware)
```

## Engineering highlights

**Preprocessing: built, measured, turned off.** The classic OpenCV pipeline
(deskew, denoise, CLAHE, thresholding) was implemented and then ablation-tested
per-step against a labeled set of scans and phone photos. Result: with modern
PP-OCRv4, every step was neutral-to-harmful (the model normalizes internally).
Preprocessing ships **off by default**, available as an opt-in for genuinely
degraded scans. The full ablation lives in `benchmarks.md`.

**Hybrid extraction with honest confidence.** A rules engine (row clustering
from OCR bounding boxes, keyword matching with OCR-damage tolerance — "Tota1"
matches "total" — currency un-gluing, sanity guards) provides a fast, offline
baseline. An optional LLM layer (Anthropic API) refines low-confidence fields
with strict JSON validation and graceful degradation: no key, no network, or a
malformed response all fall back to rules silently. Every field carries a
confidence score; the review screen color-codes them.

**Validation flags, never silently corrects.** Receipts round, discount, and
use inclusive tax. When subtotal + tax ≠ total, or line items don't sum to the
printed subtotal, the app warns the reviewer instead of "fixing" data.

**Currency-aware analytics.** Totals are never summed across currencies (or
across unknown currencies) — the dashboard groups by currency and says why.

## Measured accuracy (labeled test set: SROIE scans + phone photos)

| Stage | Vendor | Date | Total |
|---|---|---|---|
| Rules extraction (exact field match) | 68% | 95% | 68% |
| — phone photos subset | 100% | 100% | 100% |
| **Hybrid (rules + LLM)** | **68%\*** | **95%** | **100%** |

\* Hybrid vendor accuracy is understated by label convention: on manual
audit, several "misses" are the LLM returning the correct storefront brand
(e.g. "McDonald's") where the ground-truth label uses the registered legal
entity. Total-amount extraction reached **100%** across all 19 test
receipts under hybrid extraction.

Raw OCR text-capture baseline: ~94–96% confidence, 100% of totals present in
text. The gap between "text captured" and "field extracted" is the hard part —
see `benchmarks.md` for the full progression and `scripts/` for the
reproducible benchmark harness.

## Setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Requirements: Python 3.11 or 3.12 (PaddlePaddle does not yet support 3.13+).
First OCR run downloads models (~20 MB) and takes ~30s to initialize.

**Optional LLM refinement:** set `ANTHROPIC_API_KEY` in your environment and
`USE_LLM_EXTRACTION = True` in `config.py`. The app is fully functional
offline without it.

## Tests & benchmarks

```bash
pytest                                   # 38 tests, ~2s
python scripts/benchmark_ocr.py          # raw OCR vs ground truth
python scripts/benchmark_fields.py       # field extraction accuracy
python scripts/benchmark_fields.py --llm # hybrid accuracy (needs API key)
python scripts/ablate_preprocess.py      # per-step preprocessing ablation
python scripts/debug_extract.py FILE     # row-level extraction trace
```

Test data: place labeled invoices in `data/test_invoices/` with
`ground_truth.json` (see `scripts/import_sroie.py` for SROIE import).
SROIE images are research-licensed — used for benchmarking only, never
redistributed or displayed.

## Docker (optional)

```bash
docker build -t invoice-ai .
docker run -p 8501:8501 -v invoice_data:/app/data invoice-ai
```

## Project structure

```
app/
├── ocr/            PaddleOCR wrapper (normalized OcrLine output)
├── preprocessing/  OpenCV pipeline (opt-in, ablation-tested)
├── extraction/     rules.py + llm.py (fields), tables.py (line items)
├── review/         confidence-coded review & edit screen
├── database/       SQLAlchemy models + repository (UI never sees the ORM)
├── export/         Excel / CSV / JSON exporters
└── utils/          file handling, rotating logs
scripts/            benchmarks, ablation, debugging tools
tests/              38 regression tests from real-receipt failure cases
```