---
name: pdf-ocr-extraction
description: Extract text from scanned or image-based Nordea PDF pages using
  GLM-OCR (ZhipuAI). Use ONLY when pdf-text-conversion returns empty/garbled
  text (scanned statements). Never use on digitally-born PDFs - they already
  have a text layer.
metadata:
  category: document_processing
  priority: CRITICAL
  config_id: ocr_text_extraction
  provider: ZhipuAI/GLM-skills
---

# PDF OCR Extraction (glmocr)

## Purpose
Fallback text extraction for scanned Nordea statements that have no text layer.

## When to Use
- `pdf-text-conversion` yields < 50 chars per page
- Page renders as image (page.get_images() non-empty, get_text() empty)

## When NOT to Use
- Digital Nordea PDFs (Tiliote files are digital - use pdf-text-conversion)

## Inputs / Outputs
- IN: `pdf_path: Path`, `page_numbers: list[int] | None`
- OUT: `list[OcrPage]` - `{page: int, text: str, confidence: float}`

## Workflow
1. Detect if page has text layer (`page.get_text().strip()`)
2. If not, render page to PNG at 300 DPI (`page.get_pixmap(dpi=300)`)
3. Send image to GLM-OCR endpoint
4. Post-process with `text-normalization` skill
5. Flag pages with confidence < 0.85 for `error-detection`

## Code
```python
import fitz  # PyMuPDF

def needs_ocr(page: fitz.Page) -> bool:
    return len(page.get_text().strip()) < 50

def render_page_for_ocr(pdf_path: str, page_no: int, dpi: int = 300) -> bytes:
    doc = fitz.open(pdf_path)
    pix = doc[page_no].get_pixmap(dpi=dpi)
    return pix.tobytes("png")

def ocr_page(image_bytes: bytes) -> dict:
    """Call GLM-OCR (ModelScope ZhipuAI/GLM-skills). Returns text + confidence."""
    # POST image_bytes to glmocr endpoint; parse response
    raise NotImplementedError  # wire to ModelScope client
```

## Integration
- Feeds: `transaction-parsing`, `text-normalization`
- Triggered by: `pdf-text-conversion` (fallback), `document-structure-analysis`

## Errors & Edge Cases
- Low-confidence Finnish characters (a-umlaut, o-umlaut misread) -> flag, do not guess
- Rotated scans -> detect via pixmap aspect ratio, rotate before OCR
