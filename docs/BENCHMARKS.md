# OxDocx v2.8 Benchmarks & Methodology

This document records the complete benchmark methodology, engine versions, hardware/environment setup, and quantitative results for **OxDocx v2.8.0 (Pure Rust Direct Layout Engine)** alongside prior **v2.x** and **v1.0** baselines across **1,070 general documents (8,955 pages)**, a **150-document legacy regression suite**, a **22-document non-Word producer suite**, an **extended 281-document open training suite**, the **1,617-document Open World corpus**, the **400-document NDB-400 All Markup suite**, and **NDB `convert_1000` (edition 2026-12, 1,000 documents / 5,429 pages, both Mac Word and WinWord 11 oracles)**.

> Note: `v2.8.0` combines waves `M161..M167` (decorative/dashed/wavy page borders, RTL/Arabic digit delegation & footnote spacing, unreferenced Margin reply filtering, Office 365 `USE_TYPO_METRICS` & display CloudFonts, inline OMML multi-run spacing, and headerless collapsed-table top-border continuation reserves), improving 14 of 15 evaluation suites with zero regressions.

---

## 1. Test Environment & Engine Versions

All measurements were collected in **December 2026 – January 2027** against Microsoft Word reference PDFs generated on the same host (or Microsoft Word for Mac / WinWord 11 for the NDB suites).

| Engine | Version / Build | Configuration |
| --- | --- | --- |
| **OxDocx v2.8 (Windows Native)** | `v2.8.0` (pure Rust direct layout, 0 Typst) | `--batch --parallel` (host Windows fonts) |
| **OxDocx v2.8 (Open World 73)** | `v2.8.0` (pure Rust direct layout, 0 Typst) | `--pure-rust --batch --parallel --font-dir <73 open fonts>` (**0 Microsoft fonts**) |
| **OxDocx v2.8 (Open 53)** | `v2.8.0` (pure Rust direct layout, 0 Typst) | `--pure-rust --batch --parallel --font-dir <53 open fonts>` (**0 Microsoft fonts**) |
| **OxDocx v2.7 (previous)** | `v2.7.0` (pure Rust direct layout, 0 Typst) | Previous minor release retained for v2.7 -> v2.8 comparison |
| **OxDocx v2.6 (previous)** | `v2.6.0` / `v2.6.1` (pure Rust direct layout, 0 Typst) | Previous minor release retained for v2.6 -> v2.7 comparison |
| **OxDocx v2.5 (previous)** | `v2.5.1` (pure Rust direct layout, 0 Typst) | Previous minor release retained for v2.5 -> v2.6 comparison |
| **OxDocx v2.4 (previous)** | `v2.4.0` (pure Rust direct layout, 0 Typst) | Previous minor release retained for v2.4 -> v2.5 comparison |
| **OxDocx v2.3 (previous)** | `v2.3.0` (pure Rust direct layout, 0 Typst) | Previous minor release retained for v2.3 -> v2.4 comparison |
| **OxDocx v2.2 (previous)** | `v2.2.0` (pure Rust direct layout, 0 Typst) | Previous minor release retained for historical comparison |
| **OxDocx v2.1 (previous)** | `v2.1.0` (pure Rust direct layout, 0 Typst) | Previous minor release retained for historical comparison |
| **OxDocx v2.0 (previous)** | `v2.0.0` (pure Rust direct layout, 0 Typst) | Initial direct layout release retained for progression comparison |
| **OxDocx v1.0 (baseline)** | `v1.0.x` (legacy patched Typst pipeline) | Previous major release retained for v1 -> v2 comparison |
| **WordCraft** | `v0.21.0` (general) / `v0.22.0` (`--markup`, NDB `convert_1000`) | Default CLI conversion |
| **LibreOffice** | `26.2.7.1` (general) / `26.8.3` (NDB `convert_1000`) | Clean user profile per worker |

---

## 2. Evaluation Metrics

Every candidate PDF is rasterized at **100 DPI** alongside the Microsoft Word reference PDF and scored page-by-page:

- **Ink-F1 (±2 px):** Tolerance-aware F1 overlap of non-white ink pixels between candidate and reference pages (using morphological dilation of radius 2 px at 100 DPI, ≈ 1.44 pt). Extra or missing pages score `0%` on unmatched pages, directly penalizing pagination drift.
- **Exact Pages:** Fraction of documents where `candidate_pages == word_reference_pages`.
- **All Markup Raw / Page-Fidelity:** Visual similarity across the NDB Track Changes + Margin Comments suites evaluated against Microsoft Word for Mac reference PDFs.

---

## 3. Blind Holdout Corpora (Strictly Unseen)

Documents in the blind corpora were never inspected, opened, or used during development or tuning; only aggregate metrics were read at evaluation gates.

### 3.1 Blind 200 Suite (200 documents, 1,694 pages)

Covers 9 document classes: floating graphics/wrap, complex tables, multi-column sections, OMML math & footnotes, forms/controls, long structured reports, headers/footers & numbering, CJK & RTL/BiDi scripts, and third-party/Strict OOXML producers (Google Docs, LibreOffice, WPS, Pandoc).

| Engine | Ink-F1 (±2px) | Exact Pages | Δ vs WordCraft v0.21.0 | Δ vs LibreOffice 26.2.7.1 |
| --- | ---: | ---: | ---: | ---: |
| **OxDocx v2.8 (Windows Native)** | **91.98%** | **192 / 200 (96.0%)** | **+21.62 pp** | **+26.89 pp** |
| **OxDocx v2.8 (Open World 73, 0 MS)** | **91.67%** | **191 / 200 (95.5%)** | **+21.31 pp** | **+26.58 pp** |
| **OxDocx v2.8 (Open 53, 0 MS)** | **91.54%** | **191 / 200 (95.5%)** | **+21.18 pp** | **+26.45 pp** |
| OxDocx v2.7 (Windows Native) | 91.97% | 192 / 200 (96.0%) | +21.61 pp | +26.88 pp |
| OxDocx v2.7 (Open World 73, 0 MS) | 91.65% | 191 / 200 (95.5%) | +21.29 pp | +26.56 pp |
| OxDocx v2.7 (Open 53, 0 MS) | 91.52% | 191 / 200 (95.5%) | +21.16 pp | +26.43 pp |
| OxDocx v2.6 (Windows Native) | 91.94% | 192 / 200 (96.0%) | +21.58 pp | +26.85 pp |
| OxDocx v2.6 (Open World 73, 0 MS) | 91.62% | 191 / 200 (95.5%) | +21.26 pp | +26.53 pp |
| OxDocx v2.6 (Open 53, 0 MS) | 91.49% | 191 / 200 (95.5%) | +21.13 pp | +26.40 pp |
| OxDocx v2.5 (Windows Native) | 91.51% | 192 / 200 (96.0%) | +21.15 pp | +26.42 pp |
| OxDocx v2.5 (Open World 73, 0 MS) | 91.20% | 191 / 200 (95.5%) | +20.84 pp | +26.11 pp |
| OxDocx v2.4 (Windows Native) | 91.24% | 192 / 200 (96.0%) | +20.88 pp | +26.15 pp |
| OxDocx v2.4 (Open World 73, 0 MS) | 90.93% | 191 / 200 (95.5%) | +20.57 pp | +25.84 pp |
| OxDocx v2.3 (Windows Native) | 90.33% | — | +19.97 pp | +25.24 pp |
| OxDocx v2.3 (Open World 73, 0 MS) | 90.00% | — | +19.64 pp | +24.91 pp |
| OxDocx v2.2 (Windows Native) | 90.30% | 191 / 200 (95.5%) | +19.94 pp | +25.21 pp |
| OxDocx v2.1 (Windows Native) | 89.98% | 190 / 200 (95.0%) | +19.62 pp | +24.89 pp |
| OxDocx v2.0 (Open World 73, 0 MS) | 88.89% | — | +18.53 pp | +23.80 pp |
| OxDocx v1.0 (Open World 73, legacy Typst) | 84.68% | 185 / 200 (92.5%) | +14.32 pp | +19.59 pp |
| WordCraft v0.21.0 | 70.36% | 154 / 200 (77.0%) | — | +5.27 pp |
| LibreOffice 26.2.7.1 | 65.09% | 142 / 200 (71.0%) | -5.27 pp | — |

*OxDocx v2.8.0 Blind 200 median page Ink-F1: **99.96%** (Windows) / **99.81%** (Open World 73), low-score pages `<70%`: `179` (down from `180` in v2.6.x, `194` in v2.5.1, and `201` in v2.4.0).*

### 3.2 Real-World Blind 20 Suite (20 documents, 117 pages)

| Engine | Ok | Exact Pages | Ink-F1 (±2px) | Median |
| --- | ---: | ---: | ---: | ---: |
| **OxDocx v2.8.0** | 20/20 | **20/20 (100.0%)** | **92.84%** | **99.84%** |
| OxDocx v2.7.0 | 20/20 | 20/20 (100.0%) | 92.03% | 99.77% |
| OxDocx v2.6.1 | 20/20 | 20/20 (100.0%) | 92.03% | 99.77% |
| OxDocx v2.5.1 | 20/20 | 20/20 (100.0%) | 92.03% | 99.75% |
| OxDocx v2.5.0 | 20/20 | 20/20 (100.0%) | 91.86% | 99.75% |
| OxDocx v2.4 | 20/20 | 20/20 (100.0%) | 91.85% | 99.75% |
| OxDocx v2.2 | 20/20 | 20/20 (100.0%) | 86.84% | 99.21% |
| OxDocx v2.1 | 20/20 | 20/20 (100.0%) | 86.84% | 99.21% |
| OxDocx v2.0 | 20/20 | 20/20 (100.0%) | 87.38% | — |
| OxDocx v1.0 (Open World 73, legacy Typst) | 20/20 | 18/20 (90.0%) | 82.98% | — |
| WordCraft v0.21.0 | 20/20 | 19/20 (95.0%) | 72.74% | — |
| LibreOffice 26.2.7.1 | 20/20 | 16/20 (80.0%) | 63.49% | — |

---

## 4. Open Evaluation Corpora

### 4.1 9-Category Open Suite (800 documents, 6,947 pages)

| Engine | Ink-F1 (±2px) | Exact Pages | Δ vs WordCraft v0.21.0 | Δ vs LibreOffice 26.2.7.1 |
| --- | ---: | ---: | ---: | ---: |
| **OxDocx v2.8 (Windows Native)** | **96.96%** | **798 / 800 (99.8%)** | **+25.66 pp** | **+29.49 pp** |
| **OxDocx v2.8 (Open World 73, 0 MS)** | **96.75%** | **798 / 800 (99.8%)** | **+25.45 pp** | **+29.28 pp** |
| **OxDocx v2.8 (Open 53, 0 MS)** | **96.53%** | **798 / 800 (99.8%)** | **+25.23 pp** | **+29.06 pp** |
| OxDocx v2.7 (Windows Native) | 96.82% | 798 / 800 (99.8%) | +25.52 pp | +29.35 pp |
| OxDocx v2.7 (Open World 73, 0 MS) | 96.62% | 798 / 800 (99.8%) | +25.32 pp | +29.15 pp |
| OxDocx v2.7 (Open 53, 0 MS) | 96.39% | 798 / 800 (99.8%) | +25.09 pp | +28.92 pp |
| OxDocx v2.6 (Windows Native) | 96.77% | 798 / 800 (99.8%) | +25.47 pp | +29.30 pp |
| OxDocx v2.6 (Open World 73, 0 MS) | 96.57% | 798 / 800 (99.8%) | +25.27 pp | +29.10 pp |
| OxDocx v2.6 (Open 53, 0 MS) | 96.34% | 798 / 800 (99.8%) | +25.04 pp | +28.87 pp |
| OxDocx v2.5 (Windows Native) | 96.45% | 798 / 800 (99.8%) | +25.15 pp | +28.98 pp |
| OxDocx v2.5 (Open World 73, 0 MS) | 95.99% | 795 / 800 (99.4%) | +24.69 pp | +28.52 pp |
| OxDocx v2.4 (Windows Native) | 96.27% | 798 / 800 (99.8%) | +24.97 pp | +28.80 pp |
| OxDocx v2.4 (Open World 73, 0 MS) | 95.80% | 795 / 800 (99.4%) | +24.50 pp | +28.33 pp |
| OxDocx v2.3 (Windows Native) | 95.55% | — | +24.25 pp | +28.08 pp |
| OxDocx v2.2 (Windows Native) | 95.41% | 798 / 800 (99.8%) | +24.11 pp | +27.94 pp |
| OxDocx v2.1 (Windows Native) | 95.31% | 798 / 800 (99.8%) | +24.01 pp | +27.84 pp |
| OxDocx v2.0 (Windows Native) | 93.98% | — | +22.68 pp | +26.51 pp |
| OxDocx v1.0 (Windows Native, legacy Typst) | 92.75% | 799 / 800 (99.9%) | +21.45 pp | +25.28 pp |
| WordCraft v0.21.0 | 71.30% | 603 / 800 (75.4%) | — | +3.83 pp |
| LibreOffice 26.2.7.1 | 67.47% | 579 / 800 (72.4%) | -3.83 pp | — |

*OxDocx v2.8.0 9-Category Open Suite median page Ink-F1: **99.99%**, low-score pages `<70%`: `238` (down from `255` in v2.7.0, `263` in v2.6.x, and `301` in v2.5.1).*

### 4.2 Real-World Public 50 Suite (50 documents, 197 pages)

| Engine | Ink-F1 (±2px) | Exact Pages | Δ vs WordCraft v0.21.0 | Δ vs LibreOffice 26.2.7.1 |
| --- | ---: | ---: | ---: | ---: |
| **OxDocx v2.8 (Windows Native)** | **98.37%** | **50 / 50 (100.0%)** | **+18.06 pp** | **+26.82 pp** |
| OxDocx v2.7 (Windows Native) | 98.30% | 50 / 50 (100.0%) | +17.99 pp | +26.75 pp |
| OxDocx v2.6 (Windows Native) | 98.30% | 50 / 50 (100.0%) | +17.99 pp | +26.75 pp |
| OxDocx v2.5 (Windows Native) | 98.30% | 50 / 50 (100.0%) | +17.99 pp | +26.75 pp |
| OxDocx v2.4 (Windows Native) | 98.28% | 50 / 50 (100.0%) | +17.97 pp | +26.73 pp |
| OxDocx v2.2 (Windows Native) | 97.71% | 50 / 50 (100.0%) | +17.40 pp | +26.16 pp |
| OxDocx v2.1 (Windows Native) | 97.70% | 50 / 50 (100.0%) | +17.39 pp | +26.15 pp |
| OxDocx v2.0 (Windows Native) | 96.09% | — | +15.78 pp | +24.54 pp |
| OxDocx v1.0 (Windows Native, legacy Typst) | 95.19% | 50 / 50 (100.0%) | +14.88 pp | +23.64 pp |
| WordCraft v0.21.0 | 80.31% | 46 / 50 (92.0%) | — | +8.76 pp |
| LibreOffice 26.2.7.1 | 71.55% | 42 / 50 (84.0%) | -8.76 pp | — |

*OxDocx v2.8.0 Real-World Public 50 median page Ink-F1: **99.99%**, low-score pages `<70%`: `2`.*

### 4.3 Additional Open Suites & Regression Gates

- **Legacy 150 Regression Gate (150 documents):** **150 / 150 (100.0%)** exact pages, **95.02%** Ink-F1 (median **99.97%**, **+0.04 pp** vs v2.7.0, `lt70 = 319`).
- **Non-Word Producers Suite (22 documents — Google Docs, LibreOffice, WPS, Pandoc, Strict OOXML):** **99.17%** Ink-F1 (median **99.80%**), **22 / 22 (100.0%)** exact pages, `<70% = 0`.
- **Extended Open Training Suite (`OPEN_TRAIN_300`, 281 documents):** **OxDocx v2.8.0** achieves **94.08%** (**+0.04 pp** vs v2.7.0 `94.04%`, **279 / 281** exact pages, median **99.96%**, `lt70 = 633`).
- **Open World 1,617 Corpus (1,617 diverse public documents):** **OxDocx v2.8.0** achieves **87.62%** (`87.623 raw / 87.605 pf`, median **`90.01`**), **1,612 / 1,617 (99.69%)** exact pages, `lt_50 = 15`, `0` failures (**+0.161** vs v2.7.0).

---

## 5. Track Changes & Margin Comments Suites

### 5.1 NDB-400 (400 Documents, All Markup)

Evaluated with `--revisions markup --comments margin` against Microsoft Word for Mac reference renders:

| Engine | Overall Raw / PageFair | Median | Exact Pages |
| --- | ---: | ---: | ---: |
| **OxDocx v2.8.0 (pure Rust)** | **84.000 (`83.9996`) / 83.970** | **85.11** | **394 / 400 (98.5%)** |
| OxDocx v2.7.0 (pure Rust) | 83.825 / 83.796 | 85.09 | 394 / 400 (98.5%) |
| OxDocx v2.6.x (pure Rust) | 83.724 / 83.694 | 84.98 | 394 / 400 (98.5%) |
| OxDocx v2.5.1 (pure Rust) | 83.492 / 83.463 | 84.435 | 394 / 400 (98.5%) |
| OxDocx v2.4.0 (pure Rust) | 82.936 / 82.906 | 83.655 | 394 / 400 (98.5%) |
| OxDocx v2.3.0 (pure Rust) | 79.989 raw | — | — |
| OxDocx v2.2.0 (pure Rust) | 79.98 / 79.91 | — | 388 / 400 (97.0%) |
| jubarte-0.12.0 | 79.93 | — | — |
| OxDocx v2.0.0 (pure Rust) | 77.38 / 77.28 | — | — |
| OxDocx v1.0 (legacy Typst) | 76.09 / 76.06 | — | 393 / 400 (98.3%) |
| LibreOffice | 54.82 | — | — |

*OxDocx v2.8.0 leads NDB-400 by **+4.07** over `jubarte-0.12.0` (`79.93`) with `0` failures.*

### 5.2 NDB `convert_1000` (Edition 2026-12, 1,000 Documents, 5,429 Pages)

Evaluated with CUDA scoring across 1,000 unseen documents (`0` failures):

| Engine | Raw Mean | PageFair Mean | Median | Exact Pages | `lt_50` | Δ (v2.8.0 vs) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **OxDocx v2.8.0 (Mac oracle)** | **81.327** | **81.203** | **84.25** | **959 / 1,000 (95.9%)** | **67** | — |
| OxDocx v2.7.0 (previous) | 81.123 | 81.000 | 84.15 | 959 / 1,000 (95.9%) | 68 | +0.20 |
| OxDocx v2.6.x | 81.129 | 81.006 | 84.10 | 959 / 1,000 (95.9%) | 68 | +0.20 |
| OxDocx v2.5.1 | 80.849 | 80.724 | 83.766 | 957 / 1,000 (95.7%) | 68 | +0.48 |
| OxDocx v2.4.0 | 80.285 | 80.158 | 83.638 | 956 / 1,000 (95.6%) | 70 | +1.04 |
| docx-editor 2.42.1 (best-effort) | 79.43 | — | — | 4 failures | — | **+1.90** |
| jubarte-0.21.0 | 78.35 | — | — | — | — | **+2.98** |
| OxDocx v2.3.0 | 76.526 | — | — | 941 / 1,000 (94.1%) | 104 | +4.80 |
| OxDocx v2.2.0 | 76.519 | 76.335 | — | 941 / 1,000 (94.1%) | — | +4.81 |
| docxide 0.23.2 | 72.73 | — | — | — | — | **+8.60** |
| WordCraft v0.22.0 (`--markup`) | 69.590 | 69.258 | 76.643 | 890 / 1,000 (89.0%) | 211 | **+11.74** |
| ONLYOFFICE 10.0 | 66.01 | — | — | — | — | **+15.32** |
| LibreOffice 26.8.3 | 58.80 | — | — | — | — | **+22.53** |

- **WinWord 11 Oracle (`convert_1000`, 1,000 documents):** OxDocx v2.8.0 achieves **`77.212 raw / 77.078 PageFair`**, median **`83.20`**, **`961 / 1,000` (96.1%)** exact pages, `lt_50 = 87` (down from `88`), `0` failures.

---

## 6. Performance, Binary Size & Headless Linux Verification

Removing Typst and `comemo` in v2 eliminated intermediate markup generation, AST parsing, VM evaluation, and global memoization overhead:

| Metric | OxDocx v1.0 (Typst) | OxDocx v2.6.0 | OxDocx v2.7.0 | OxDocx v2.8.0 |
| --- | ---: | ---: | ---: | ---: |
| **Dependency graph (`typst`/`comemo`)** | Vendored Typst + `comemo` | **0 crates** | **0 crates** | **0 crates** |
| **Unit tests (`RUSTFLAGS="-D warnings"`)** | — | 1,350 | 1,359 | **1,371** |
| **Windows `x86_64` CLI (no bundled fonts)** | ~55.6 MiB | 17.15 MiB | 17.16 MiB | **17.19 MiB** |
| **Windows `x86_64` standalone (+21 OFL fonts)** | — | ~25.6 MiB | ~25.6 MiB | **~25.6 MiB** |
| **Distroless Docker (`512 MiB` RO)** | ~140–230 MB | ~81 MB (60 fonts) | ~81 MB (60 fonts) | **~81 MB (60 fonts)** |
| **Engine cold initialization** | ~150–400 ms | 1.4–16.9 ms | 1.4–16.9 ms | **1.4–16.9 ms** |
| **Batch rendering throughput** | ~130–155 pages/s | 250–530 pages/s | 250–530 pages/s | **250–530 pages/s** |

### Headless & Cross-Platform Verification (v2.8.0)

| Check | Environment | Result |
| --- | --- | --- |
| Windows native unit tests (`default`) | Windows `x86_64`, `RUSTFLAGS="-D warnings"` | **1,371 / 1,371 passed** (`1,359` lib + `12` bin), 0 warnings |
| Pure library unit tests (`--no-default-features`) | `RUSTFLAGS="-D warnings"`, `--locked` | **1,359 / 1,359 passed**, 0 warnings |
| WebAssembly check (`wasm32-unknown-unknown`) | `oxdocx-wasm`, `RUSTFLAGS="-D warnings"` | **Passed** |
| Security & untrusted-input suite (`sec_suite_2612`) | Convert + Redline adversarial corpus | **360 / 360 passed** (`0` leaks / network hits) |
| Dependency audit (`cargo tree`) | `oxdocx` | **0** `typst` / `comemo` crates |
