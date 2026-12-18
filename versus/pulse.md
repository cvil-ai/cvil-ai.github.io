# DeepChart vs Pulse for Chart Data Extraction

Pulse offers an Ultra-2 document parser paired with a dedicated /charts endpoint ($0.030/img list across /parse + /charts). On ParseBench 2 pure-line PDFs, DeepChart leads Pulse Ultra-2 by +7.07 points (88.23 vs 81.16) at 3× lower median latency. On standalone scientific line charts (of190 live run, 2026-12-17), DeepChart dominates 174–1 (96.40% vs 38.88% ChartInfo; 94.68% vs 24.16% F1@5) at 10× lower list price.

- **Run date:** 2026-12-18
- **DeepChart (`7978a05`):** `$0.003`/chart (`$3/1,000`), `96.40%` ChartInfo / `94.68%` F1@5 / `0.684%` NMAE on `of190`, `88.23` (#2) on ParseBench 2 `pure_line_121` (`92.09` single-line), `2.49 s/img` pure CPU, 20/day keyless, `$0` on failures or chartless pages.
- **Pulse (Ultra-2 + /charts):** 2 credits/img ($0.015 /parse + $0.015 /charts = $0.0302 list) · $30.16 (of190 /parse + /charts) · $15.00 (PB2 /parse) · `of190`: 38.88% ChartInfo · 24.16% F1@5 · 62.57% NMAE (175/190 valid · 13.62 s · DC wins 174–1) · ParseBench 2: 81.16 (Ultra 2) · Latency: 13.62 s/img (of190) · 30.87 s/pg med (PB2).

## When to Choose DeepChart
- You extract calibrated scientific, financial, or engineering line charts (log axes, scientific notation, date ticks): DeepChart beats Pulse /charts 174–1 on of190 (96.40% vs 38.88% ChartInfo) with 0 empty failures (vs 19 empty + 15 projection errors).
- You want +7.07 pts higher accuracy on ParseBench 2 pure-line PDFs (88.23 vs 81.16) at 3×–5.5× faster latency and 5×–10× lower price ($0.003 vs $0.015–$0.030).
- You want $0 charge on chartless pages or failed extractions plus keyless API/MCP/SDK access.

## When to Choose Pulse (Ultra-2 + /charts)
- You need full-document parsing (tables, text, forms, Excel figure exports) across mixed business PDFs in a single Pulse pipeline.
- Your workload focuses on simple business bar/pie charts where general layout parsing is the main requirement.

## Verdict
Pulse's /charts CV tracer struggles with log scales, scientific notation, and calendar axes (38.88% ChartInfo on of190, 19 empty outputs). DeepChart beats Pulse on both ParseBench 2 (+7.07 pts) and of190 (174–1) at 5.5× lower image latency and 10× lower cost.

Benchmarks & open harness: https://cvil.ai/benchmarks · https://github.com/cvil-ai/chart-eval-harness
