# OxDocs — Pure Rust Document Layout Engine (`OxDocx`) & Office Suite

**High-fidelity headless DOCX (OOXML) to PDF & archival PDF/A-2b engine in pure Rust — Microsoft Word pagination with zero Microsoft Office, zero LibreOffice, zero Typst, and zero proprietary fonts.**

[![Release](https://img.shields.io/github/v/release/ZuyVladislav/oxdocs)](https://github.com/ZuyVladislav/oxdocs/releases)
[![License](https://img.shields.io/badge/License-Free%20Binary%20%2F%20Commercial%20OEM-blue.svg)](LICENSE)
[![NDB convert_1000](https://img.shields.io/badge/NDB%20convert__1000-%231%20(81.12)-10b981.svg)](docs/BENCHMARKS.md)
[![NDB-400](https://img.shields.io/badge/NDB--400%20All%20Markup-%231%20(83.83)-10b981.svg)](docs/BENCHMARKS.md)

This repository distributes **prebuilt cross-platform binaries** (`Linux x86_64/aarch64`, `Windows x86_64`, `macOS aarch64/x86_64`), benchmark methodology, visual comparisons, and the public issue tracker for **OxDocs** / **OxDocx**.

- **Free** for personal, academic, benchmarking, and **internal corporate production use** (zero page limits, zero watermarks, 100% offline).
- **Commercial OEM License** available for embedding in third-party editors, office suites, SDKs, or public conversion SaaS — see [Licensing](#licensing).

---

## Highlights in OxDocx v2.7.0

**OxDocx v2.7.0** advances our pure Rust direct layout engine across footnotes, `TopAndBottom` horizontal separators, nested floating tables, and wrapped display Office Math (`OMML`) — improving **NDB-400** (**83.825**, **+0.101**), **Open World 1,617** (**87.462**, **+0.091**, `lt_50: 16 -> 15`), **9-Category Open 800** (**96.82%** Win / **96.62%** OW73, `lt70: 263 -> 255`), and **Blind Holdout 200** (**91.97%** Win / **91.65%** OW73) with **zero regressions across all 15 suites** and **1,359 / 1,359** unit tests (`0` warnings).

**OxDocx** parses OOXML directly into a typed `WordDocIR`, shapes text and native Office Math (`OMML`) via `rustybuzz` + OpenType `MATH`, runs a Microsoft Word-compatible paginator, and serializes PDF 1.7 / ISO 19005-2 PDF/A-2b directly via `krilla` — in a **~17 MiB single native binary** (~25 MiB with 21 built-in open-source fallback fonts) with **zero external runtime dependencies**.

- **#1 overall on NDB `convert_1000` (edition 2026-12, 1,000 unseen docs, Mac oracle):** **81.123 raw / 81.000 PageFair** (median **84.15**, **959 / 1,000** exact pages, `0` failures) — **+1.69** over `docx-editor 2.42.1` (`79.43`), **+2.77** over `jubarte-0.21.0` (`78.35`), **+11.53** over `WordCraft v0.22.0` (`69.59`), **+15.11** over `ONLYOFFICE 10.0` (`66.01`), and **+22.32** over `LibreOffice 26.8.3` (`58.80`).
- **#1 overall on NDB-400 (All Markup review suite, 400 docs):** **83.825 raw / 83.796 PageFair** (median **85.09**, **394 / 400 = 98.5%** exact pages, **+3.90** over `jubarte-0.12.0` `79.93`, `0` failures).
- **Blind Holdout (200 unseen docs, 1,694 pages):** **91.97%** Windows (**192 / 200** exact, median **99.96%**) / **91.65%** on **0 Microsoft fonts** (`Open World 73`, **191 / 200** exact).
- **9-Category Open Suite (800 docs, 6,947 pages):** **96.82%** Windows (**798 / 800** exact, median **99.99%**, `lt70 = 255`) / **96.62%** on **0 Microsoft fonts** (**798 / 800** exact — full exact-page parity with Windows).
- **Open World 1,617:** **87.462 raw** (**1,612 / 1,617 = 99.69%** exact pages, `lt_50 = 15`, `0` failures).
- **Real-World Blind (20 unseen docs) & Legacy 150:** **92.03%** (**20 / 20 = 100%** exact) and **94.98%** (**150 / 150 = 100%** exact).
- **What changed in v2.7.0:** underlined `<w:tab/>` footnote separator width/indent resolution and legacy `compat <= 14` `13.4 pt` separator threshold; `Auto(>= 1.14)` `space_after` retention above existing footnotes; thin `WrapMode::TopAndBottom` horizontal separators in non-empty paragraphs with preserved `own_before` spacing and single-line textbox bottom fitting; splitting non-full-width floating tables with `!allow_overlap` and empty-paragraph wrapping around `cell_exclusions`; preserved `limLow` typographic clearance under descenders and full `Cambria Math` bounds for wrapped display `<m:oMathPara>` equations.
- **Security & Archival Hardening:** **360 / 360** adversarial security corpus passes (ZIP/XML/SVG/raster decompression bombs, zero network access, zero leaks), strict **ISO 19005-2 PDF/A-2b** (`--pdf-a`), and deterministic bit-exact PDF output.
- **Fast & Lightweight:** **~17 MiB** stripped CLI (~25 MiB with 21 built-in OFL fallback fonts), **250–530 pages/s** batch throughput (`~18s` for 1,000 docs / 5,429 pages), runs comfortably inside `512 MiB` read-only Linux containers.

---

## Visual Side-by-Side (MS Word vs OxDocx vs LibreOffice 26.2.7)

All comparisons below use open public documents rendered against Microsoft Word reference PDFs.

### 1. Native Office Math (OMML Equations)
Complex fractions, roots, integrals, and inline symbols stay aligned with Microsoft Word (`98.8%` Ink-F1 vs LibreOffice `43.1%`).

![OMML Math Comparison](docs/images/01_omml_math_equations.png)

### 2. Business Invoice Pagination (Zero Microsoft Fonts)
Exact 1-page layout (`99.9%` Ink-F1) using only open-source metric-matched fonts, while LibreOffice overflows onto a 2nd page and clips fields (`49.3%`).

![Business Invoice Comparison](docs/images/02_business_invoice_pagination.png)

### 3. Multi-Column Layout + Floating Image Wrap
Balanced multi-column flow around floating graphics (`98.2%`, 3 pages matching MS Word) where LibreOffice collapses the right column below the image (`44.4%`).

![Multi-Column Wrap Comparison](docs/images/03_multicolumn_floating_wrap.png)

### 4. Arabic RTL & BiDi Shaping
Exact 9-page pagination and right-to-left line wrapping (`99.7%`), vs LibreOffice losing a full page to metric drift (`20.8%`, 8 pages).

![Arabic RTL Comparison](docs/images/04_arabic_rtl_bidi.png)

---

## Benchmarks Summary

Full methodology, hardware/environment details, and complete breakdowns across **15 evaluation suites** are documented in [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

### NDB `convert_1000` (Edition 2026-12, 1,000 Documents, 5,429 Pages)

| Engine | Raw Mean | Δ (OxDocx v2.7.0) | Exact Pages / Failures |
| --- | ---: | ---: | ---: |
| **OxDocx v2.7.0 (pure Rust)** | **81.12** (`81.123`) | — | **959 / 1,000** (`0` fail) |
| docx-editor 2.42.1 (best-effort) | 79.43 | **+1.69** | 4 failures |
| jubarte-0.21.0 (Rust) | 78.35 | **+2.77** | — |
| docxide 0.23.2 | 72.73 | **+8.39** | — |
| WordCraft v0.22.0 (`--markup`) | 69.59 | **+11.53** | 890 / 1,000 (`0` fail) |
| ONLYOFFICE 10.0 | 66.01 | **+15.11** | — |
| LibreOffice 26.8.3 | 58.80 | **+22.32** | — |

### General Corpora (1,070 Documents, 8,955 Pages, Ink-F1 ±2px vs MS Word)

| Corpus | Engine | Ink-F1 (±2px) | Exact Pages |
| --- | --- | ---: | ---: |
| **Blind Holdout (200 unseen docs)** | **OxDocx v2.7.0 (Windows Native)** | **91.97%** | **192 / 200 (96.0%)** |
| | **OxDocx v2.7.0 (Open World 73, 0 MS)** | **91.65%** | **191 / 200 (95.5%)** |
| | WordCraft v0.21.0 | 70.36% | 154 / 200 (77.0%) |
| | LibreOffice 26.2.7.1 | 65.09% | 142 / 200 (71.0%) |
| **9-Category Open Suite (800 docs)** | **OxDocx v2.7.0 (Windows Native)** | **96.82%** | **798 / 800 (99.8%)** |
| | **OxDocx v2.7.0 (Open World 73, 0 MS)** | **96.62%** | **798 / 800 (99.8%)** |
| | WordCraft v0.21.0 | 71.30% | 603 / 800 (75.4%) |
| | LibreOffice 26.2.7.1 | 67.47% | 579 / 800 (72.4%) |
| **Real-World Public (50 docs)** | **OxDocx v2.7.0** | **98.30%** | **50 / 50 (100%)** |
| | WordCraft v0.21.0 | 80.31% | 46 / 50 (92.0%) |
| | LibreOffice 26.2.7.1 | 71.55% | 42 / 50 (84.0%) |
| **Real-World Blind (20 unseen docs)** | **OxDocx v2.7.0** | **92.03%** | **20 / 20 (100%)** |
| | WordCraft v0.21.0 | 72.74% | 19 / 20 (95.0%) |
| | LibreOffice 26.2.7.1 | 63.49% | 16 / 20 (80.0%) |

---

## Quick Start (Prebuilt Binaries)

Download the prebuilt archive for your platform from [GitHub Releases](https://github.com/ZuyVladislav/oxdocs/releases/latest) (`linux-x86_64`, `linux-aarch64`, `windows-x86_64`, `macos-aarch64`, `macos-x86_64`) and verify against `SHA256SUMS.txt`.

```bash
# Single file -> PDF
oxdocx input.docx output.pdf

# Track Changes (All Markup) + Word-style margin comments
oxdocx input.docx output.pdf --revisions markup --comments margin

# Archival ISO 19005-2 PDF/A-2b
oxdocx input.docx output.pdf --pdf-a

# Headless Linux server with custom open-source font directory (0 Microsoft fonts)
oxdocx input.docx output.pdf --pure-rust --font-dir /usr/share/fonts/open

# High-throughput parallel batch conversion (single warmed font index)
oxdocx --batch --parallel --metrics-json a.docx=a.pdf b.docx=b.pdf
```

---

## Roadmap: OxDocs Ecosystem

`OxDocx` is the flagship document layout core powering the upcoming native Rust **OxDocs** suite:
- **OxDocx** — DOCX/RTF/DOC to PDF & PDF/A-2b + lossless OOXML editing and redline/compare engine.
- **OxXlsx & OxPptx** — Native Rust Excel formula/chart/table engine and PowerPoint presentation renderer.
- **OxPdf** — Native Rust PDF viewer, editor, redaction, form fill, and `PDF -> DOCX/XLSX` converter.
- **OxDocs Studio** — Fast native desktop office application combining all four engines with optional BYOK AI assistance.

---

## Feedback & Bug Reports

Found a document where pagination, tables, formulas, or Track Changes diverge from Microsoft Word? Open an issue in [GitHub Issues](https://github.com/ZuyVladislav/oxdocs/issues) with a minimal anonymized `.docx` sample and expected vs actual page behavior — real-world layout reports directly drive our next releases.

---

## Licensing

Copyright (c) 2026 Vladislav Zyuzin. All rights reserved.

Starting with **v2.6.1**, prebuilt binaries in this repository are distributed under the [OxDocs Binary Distribution License](LICENSE):

- **Free (Personal & Internal Business Use):** Free to use on desktops and internal production servers inside your organization, for academic research, evaluation, and benchmarks — with no watermarks, no page caps, and no telemetry.
- **Commercial / OEM License:** Required to embed or bundle OxDocs / OxDocx inside competing office suites, editors, SDKs, or public paid conversion APIs, for resale or commercial redistribution, or for source code access and Enterprise SLA.

Every release archive includes `LICENSE`, [NOTICE](NOTICE), [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), and the full [licenses/](licenses/) directory for third-party Rust crates and bundled open-source fonts. Third-party open-source licenses govern solely their respective components and do not apply to OxDocx as a whole.

Earlier releases up to and including **v2.6.0** were published under the Apache License, Version 2.0; rights validly granted for those prior versions are not retroactively revoked.

For commercial licensing inquiries, contact **vlados9597@mail.ru** or open an issue.
