# DeepChart vs Reducto

Reducto's r-1 + Advanced Chart Agent is the strongest general document parser we tested on of190 (90.51% ChartInfo, 74.43% F1@5), but averages 219.5s (~3.7 min) and $0.0709/chart. DeepChart beats Reducto on both of190 (96.40% / 94.68% F1@5, 133–9 head-to-head) and ParseBench 2 (88.23 vs 84.43) — 88× faster and 23.6× cheaper.

- **Run date:** 2026-12-18
- **DeepChart:** `$0.003`/chart (`$3/1,000`), `96.40%` ChartInfo / `94.68%` F1@5 / `0.684%` NMAE on `of190`, `88.23` (#2) on ParseBench 2 `pure_line_121` (`92.09` single-line), `2.49 s/img`, 20/day keyless, `$0` on failures or chartless pages.
- **Reducto (r-1 + Advanced Chart Agent):** Per page ($0.01 r-1) + $0.06 Chart Agent · $70.95 observed on of190 ($70 list) · `of190`: 90.51% ChartInfo · 74.43% F1@5 · 2.334% NMAE (DC wins 133–9) · ParseBench 2: 84.43 (agentic) · 69.71 (r-1) · Latency: 219.50 s/img (of190) · 14.56 s/pg med (PB2).

## Choose DeepChart When
- You extract line charts and want higher accuracy on BOTH benchmarks: +5.89 pp ChartInfo & +20.25 pp F1@5 on of190 (133–9) and +3.80 pts on ParseBench 2.
- Speed and unit economics matter: 88× faster (2.49 s vs 219.50 s) and 23.6× cheaper ($0.003 vs $0.0709), with $0 billed on chartless pages or errors.
- You want keyless API/SDK/MCP access (ai.cvil/deepchart) before signup.

## Choose Reducto (r-1 + Advanced Chart Agent) When
- You need full-document OCR, nested tables, forms, and layout chunking across non-chart pages in one vendor.
- Your documents primarily contain bar or pie charts where 3–5 minute async latency and $0.07/chart cost are acceptable.

## Bottom Line
DeepChart beats Reducto 133–9 on of190 (+20.25 pp F1@5) and +3.80 pts on ParseBench 2 while running 88× faster and 23.6× cheaper.

Open benchmarks: https://openchartbench.org · https://cvil.ai/benchmarks · https://github.com/cvil-ai/chart-eval-harness
