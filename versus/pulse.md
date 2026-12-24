# DeepChart vs Pulse

On ParseBench 2 PDFs, DeepChart leads Pulse Ultra-2 by +7.07 pts (88.23 vs 81.16) at 3× lower median latency. On of190 scientific charts, DeepChart dominates 174–1 (96.40% vs 38.88% ChartInfo; 94.68% vs 24.16% F1@5) at 10× lower list price.

- **Run date:** 2026-12-18
- **DeepChart:** `$0.003`/chart (`$3/1,000`), `96.40%` ChartInfo / `94.68%` F1@5 / `0.684%` NMAE on `of190`, `88.23` (#2) on ParseBench 2 `pure_line_121` (`92.09` single-line), `2.49 s/img`, 20/day keyless, `$0` on failures or chartless pages.
- **Pulse (Ultra-2 + /charts):** 2 credits/img ($0.015 /parse + $0.015 /charts) · $30.16 (of190) · $15.00 (PB2) · `of190`: 38.88% ChartInfo · 24.16% F1@5 · 62.57% NMAE (DC wins 174–1) · ParseBench 2: 81.16 (Ultra 2) · Latency: 13.62 s/img (of190) · 30.87 s/pg med (PB2).

## Choose DeepChart When
- You extract scientific, financial, or engineering line charts (log axes, scientific notation, date ticks): DeepChart beats Pulse 174–1 on of190 with 0 empty failures.
- You want +7.07 pts higher ParseBench 2 accuracy at 3×–5.5× lower latency and 5×–10× lower price ($0.003 vs $0.015–$0.030).
- You want $0 charge on errors or text-only pages plus keyless API/MCP/SDK access.

## Choose Pulse (Ultra-2 + /charts) When
- You need full-document parsing (tables, text, forms, Excel exports) across mixed business PDFs in one pipeline.
- Your workload focuses on simple bar or pie charts alongside general layout extraction.

## Bottom Line
DeepChart beats Pulse on both ParseBench 2 (+7.07 pts) and of190 (174–1, 96.40% vs 38.88%) at 5.5× lower latency and 10× lower cost.

Open benchmarks: https://openchartbench.org · https://cvil.ai/benchmarks · https://github.com/cvil-ai/chart-eval-harness
