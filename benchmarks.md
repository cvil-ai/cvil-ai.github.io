# DeepChart by CVIL — Public Benchmarks (Verified 2026-12-18)

- **Open Evaluation Harness (MIT + CC BY 4.0 `of190`):** https://github.com/cvil-ai/chart-eval-harness
- **Engine Evaluated:** `DeepChart 9/Dec` (`7978a05`, pure CPU, live at `https://api.cvil.ai`)
- **Pricing:** `$0.003` per extracted chart (`$3/1,000`), 20/day keyless, 1,000/month free, `$0` on failures or chartless pages.

## Document Parsers on Scientific Styles `of190` (Live Runs, 2026-12-17..18, 190 Charts)

| System | Valid | ChartInfo | Median | F1 h=5 | F1 h=10 | Pen. NMAE | Latency | List Price / Img | Head-to-Head |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| DeepChart 9/Dec (7978a05) | 190/190 | 96.40% | 99.28% | 94.68% | 97.46% | 0.684% | 2.49 s | $0.0030 list ($0.00039 COGS; $0 on failures) | — |
| Reducto (r-1 + Advanced Chart Agent) | 190/190 | 90.51% | 97.26% | 74.43% | 86.33% | 2.334% | 219.50 s | $0.01/pg + $0.06/chart ($0.0709 mean) | DeepChart 133-9 (48 ties) |
| LlamaParse (Agentic Plus v2) | 190/190 | 83.10% | 91.78% | 47.44% | 57.50% | 16.219% | 21.86 s | 25 credits/page ($0.0375 list) | DeepChart 153-10 (27 ties) |
| Extend 2.5 (Parse Performance + Adv. Chart) | 190/190 | 81.80% | 92.21% | 44.49% | 58.00% | 11.095% | 5.68 s | 1 credit/page ($0.0100 list) | DeepChart 166-7 (17 ties) |
| Pulse (Ultra-2 + /charts) | 175/190 | 38.88% | 24.66% | 24.16% | 27.84% | 62.567% | 13.62 s | 2 credits/img: /parse + /charts ($0.0302 list) | DeepChart 174-1 (15 ties) |

Reproduce offline: `chart-eval reproduce-parsers-of190 --assert-expected`.

## ParseBench 2 (`pure_line_121` — 121 PDFs, Official `chart_next.py`, 2026-12-13)

| Rank | System | All 121 | Single (71) | Multi-Line (50) | Median Latency | Cost / Page |
|---:|---|---:|---:|---:|---:|---:|
| 1 | LlamaParse (Agentic Plus) | 92.45 | 93.07 | 91.56 | 25.64 s | $0.0563/pg ($0.0375 list) |
| 2 | DeepChart 9/Dec (7978a05) | 88.23 | 92.09 | 82.75 | 10.34 s | $0.0035 API ($0.003/chart list) |
| 3 | Reducto (agentic) | 84.43 | 89.20 | 77.67 | 14.56 s | $0.0300/pg |
| 4 | Pulse (Ultra 2) | 81.16 | 88.54 | 70.69 | 30.87 s | $0.0150/pg |
| 5 | Extend (Parse Light) | 80.61 | 89.49 | 68.01 | 10.57 s | $0.0063/pg |
| 6 | Extend (Parse 2) | 79.37 | 87.05 | 68.47 | 16.57 s | $0.0250/pg |
| 7 | LlamaParse (Agentic) | 69.78 | 77.22 | 59.21 | 3.43 s | $0.0125/pg |
| 8 | Reducto (r-1) | 69.71 | 75.44 | 61.57 | 2.15 s | $0.0100/pg |
| 9 | GPT-6.2 sol (medium) | 63.51 | 70.83 | 53.13 | 18.33 s | $0.0188/pg |
| 10 | Claude Opus 5.5 | 51.61 | 61.21 | 37.98 | 12.05 s | $0.0451/pg |

## Scientific Styles `of190` (Top 12 of 38 VLM & DeepChart Configurations, CC BY 4.0)

| # | Configuration | ChartInfo | Median | F1 h=5 | F1 h=10 | Pen. NMAE | Latency | Price / Cost |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | DeepChart 9/Dec | 96.40% | 99.28% | 94.68% | 97.46% | 0.684% | 2.49 s | $0.003 list ($0.00039 COGS) |
| 2 | DeepChart 3/Dec | 96.29% | 99.07% | 94.22% | 97.36% | 0.620% | 3.45 s | $0.0005 |
| 3 | DeepChart 27/Nov | 95.75% | 98.37% | 89.67% | 93.29% | 4.318% | 6.06 s | $0.0029 |
| 4 | GPT 6.2 Astra (Maximum) | 95.69% | 99.38% | 97.06% | 98.99% | 0.286% | 333.09 s | $0.7930 |
| 5 | Claude Fable 5.2 (Low) | 95.60% | 98.88% | 89.73% | 95.47% | 0.562% | 13.16 s | $0.0901 |
| 6 | GPT 6.2 Sol (Maximum) | 95.41% | 99.37% | 97.00% | 98.89% | 0.337% | 207.63 s | $0.1902 |
| 7 | Claude Fable 5.2 (Medium) | 95.15% | 98.88% | 89.55% | 95.29% | 0.555% | 14.75 s | $0.0992 |
| 8 | Gemini 4 Neon (Maximum) | 94.99% | 98.56% | 88.43% | 95.22% | 0.544% | 613.22 s | $1.2456 |
| 9 | GPT 6.2 Astra (Medium) | 94.65% | 99.16% | 93.70% | 97.26% | 0.618% | 35.91 s | $0.1341 |
| 10 | Claude Fable 5.2 (Maximum) | 94.31% | 99.20% | 93.12% | 96.61% | 1.412% | 446.38 s | $2.0112 |
| 11 | Gemini 4 Neon (Medium) | 94.03% | 98.57% | 88.55% | 95.16% | 0.574% | 77.92 s | $0.1454 |
| 12 | Claude Opus 5.5 (Medium) | 94.01% | 98.33% | 83.08% | 91.59% | 0.856% | 17.90 s | $0.0540 |

## Multi-Suite Holdouts (`7978a05`)
- `official_2000` (`science-styles-v1`): **95.12%** ChartInfo (2,000/2,000 valid, 0 failures, 2.49 s/img)
- `fresh128` (unseen scientific): **99.75%** ChartInfo (median 99.93%)
- `health-finance blind100`: **94.07%** HF-Sim (Health 96.35%, Finance 91.78%)
- `ICDAR ICPR 2022 test280`: **82.84%** ChartInfo b1 (TEST-240: 83.25%)

## Where DeepChart Loses
- Non-line chart types (bars, pies, stacked) and full-page text/form OCR are outside DeepChart's scope.
- LlamaParse Agentic Plus beats DeepChart on ParseBench 2 `pure_line_121` (92.45 vs 88.23, especially `multi_line_50`: 91.56 vs 82.75) at 8×–16× higher cost and 2.5× higher latency.
- On `of190`, Reducto (`r-1` + Advanced Chart Agent) beat DeepChart on 9/190 charts (e.g. `style--audit-reactive-transport-front--r015--a`: 95.5% vs 84.5%), LlamaParse v2 on 10/190 (`style--mat-integral-01--r009--a`: 75.0% vs 54.2%), Extend 2.5 on 7/190 (`style--mat-approx-02--r003--a`: 88.9% vs 82.3%), and Pulse on 1/190.
- `GPT 6.2 Astra max` (97.06% F1@5, 0.286% NMAE) exceeds DeepChart (94.68% F1@5, 0.684% NMAE) at 264× list price and 134× latency.
