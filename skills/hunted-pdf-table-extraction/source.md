---
name: pdf-table-extraction
description: Detect and extract the transaction table from Nordea statement
  pages using pdfplumber line/geometry detection. Use after text extraction,
  before transaction-parsing, to isolate table rows from headers/footers.
metadata:
  category: document_processing
  priority: CRITICAL
  config_id: pdf_table_extraction
---

# PDF Table Extraction

## Purpose
Isolate the transaction table region (Kirjaandpaev | Maksepaev | Selgitus |
Summa | Saldo columns) so parsing works on clean rows only.

## Inputs / Outputs
- IN: `pdf_path`, `page_no`
- OUT: `list[TableRow]` - raw cell strings per column, preserving row order

## Workflow
1. Open page with pdfplumber
2. Locate table via column X-anchors: date=50-120, value date=120-190,
   description=190-400, amount=400-490, balance=490-545 (A4, 595x842pt)
3. Extract rows between Y=170 and footer Y=800
4. Return rows in reading order

## Code
```python
import pdfplumber

COLUMN_X = {"date": (50, 120), "value_date": (120, 190),
            "description": (190, 400), "amount": (400, 490),
            "balance": (490, 545)}
TABLE_TOP, TABLE_BOTTOM = 170, 800

def extract_table_rows(pdf_path: str, page_no: int) -> list[dict]:
    with pdfplumber.open(pdf_path) as pdf:
        page = pdf.pages[page_no]
        words = page.extract_words()
        rows = {}
        for w in words:
            if not (TABLE_TOP <= w["top"] <= TABLE_BOTTOM):
                continue
            row_key = round(w["top"] / 5)  # cluster words into ~5pt rows
            rows.setdefault(row_key, []).append(w)
        result = []
        for key in sorted(rows):
            row_words = sorted(rows[key], key=lambda w: w["x0"])
            cells = {col: "" for col in COLUMN_X}
            for w in row_words:
                for col, (x0, x1) in COLUMN_X.items():
                    if x0 <= w["x0"] < x1:
                        cells[col] = (cells[col] + " " + w["text"]).strip()
            result.append(cells)
        return result
```

## Integration
- Feeds: `transaction-parsing`
- Uses: coordinates from `document-structure-analysis`

## Errors & Edge Cases
- Multi-line descriptions -> merge consecutive rows lacking a date cell
- Page-break continuation rows -> carry forward to next page's table
