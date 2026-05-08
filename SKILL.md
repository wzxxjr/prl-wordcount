---
name: prl-wordcount
description: Analyze LaTeX files for PRL (Physical Review Letters) word count compliance. Triggers on: PRL word count, PRL字数统计, PRL length check, PRL compliance, check if paper fits PRL limit, PRL 3750, word count APS.
---

# PRL Word Count Analyzer

Automated word-count analysis for Physical Review Letters submissions. Runs `texcount`, parses equations/figures, applies APS conversion formulas, and generates an HTML report.

## Requirements

- **Python 3.8+**
- **texcount** (Perl script from TeX Live) in PATH — `tlmgr install texcount`

## Installation

```bash
pip install prl-wordcount
# or from source:
pip install -e .
```

Verify: `prl-wordcount --version`

## Workflow

### Step 1: Run the analysis

```bash
prl-wordcount paper.tex -o report.html
```

The script runs 5 automated stages:
1. **texcount** — raw word counts + per-section subcounts
2. **Equation parser** — splits main body from appendix, counts `equation`/`align`/`aligned` rows
3. **Figure measurement** — reads PNG/JPEG headers for actual dimensions, computes aspect ratios
4. **PRL conversion** — APS formulas: 16 words/eq-row (1-col), (150/aspect)+20 (1-col fig), (300/aspect)+40 (2-col fig)
5. **HTML generation** — self-contained report with stat cards, tables, bar charts

### Step 2: Review the output

The script prints a summary to stdout:
```
============================================================
  PRL Word Count Summary — paper.tex
============================================================
  Body text:           3,232 words
  Captions:              179 words
  Displayed eqs:         240 words  (15 rows × 16)
  Figures:               641 words  (3 figures)
  ──────────────────────────────────────────────────
  PRL TOTAL:           4,292 words
  PRL LIMIT:           3,750 words
  Status:              OVER by 542 words (14%)
============================================================
```

### Step 3: Present results to user

- Show the verdict (OVER/UNDER), total vs limit, and delta
- Point to the HTML report for full breakdown
- If over limit: identify longest sections as candidates for trimming

### Step 4: For detailed analysis

Open the HTML report for:
- Section-by-section word count table
- Equation inventory with row counts
- Figure dimensions and PRL word-equivalent calculations
- Composition visualization with limit line

## CLI Reference

```
prl-wordcount paper.tex                # Basic analysis
prl-wordcount paper.tex -o report.html # Specify output path
prl-wordcount paper.tex --open         # Auto-open in browser
prl-wordcount paper.tex --json         # JSON output
prl-wordcount paper.tex --limit 4000   # Custom word limit
prl-wordcount --version                # Show version
```

## PRL Counting Rules (Quick Reference)

| Rule | Detail |
|------|--------|
| Letter limit | **3,750 words** (body) |
| Body text | Counted from Introduction to Conclusion |
| Abstract | **Not counted** |
| Displayed equations | **16 words/row** (single-col), **32 words/row** (two-col wide) |
| Figures (1-col) | **(150 / aspect_ratio) + 20** words |
| Figures (2-col) | **(300 / aspect_ratio) + 40** words |
| Tables (1-col) | **13 + 6.5 × lines** words |
| Captions | **Counted** as text |
| Footnotes | **Counted** |
| Title, authors | **Not counted** |
| Acknowledgments | **Not counted** |
| References | **Not counted** |
| Appendix / End Matter | **Not counted** (up to ~2 extra pages) |

## Important Notes

- The script resolves `\input`/`\include` relative to the tex file's directory
- `\appendix` is auto-detected — everything after it is treated as End Matter
- PNG/JPEG dimensions are read directly from binary headers (no Pillow needed)
- For PDF figures, `pdfinfo` (poppler-utils) is used if available; otherwise a 4:3 default aspect ratio is assumed
- Custom word limit via `--limit N` for non-PRL journals (e.g., PRX uses different limits)
