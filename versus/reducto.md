# DeepChart vs Reducto for Chart Data Extraction

Reducto's r-1 + Advanced Chart Agent ($0.01/page + $0.06/chart = $0.0709/img observed) is the strongest general document parser we tested on of190 (90.51% ChartInfo, 74.43% F1@5, 2.334% NMAE), but runs an iterative reconstruction pipeline averaging 219.50 seconds (~3.7 min) per chart. DeepChart 9/Dec (7978a05) beats Reducto on both of190 (96.40% ChartInfo, 94.68% F1@5, 0.684% NMAE; 133–9 head-to-head) and ParseBench 2 pure-line PDFs (88.23 vs 84.43) — while running 88× faster on images (2.49 s vs 219.50 s) and 23.6× cheaper ($0.003 vs $0.0709).

- **Run date:** 2026-12-18
- **DeepChart (`7978a05`):** `$0.003`/chart (`$3/1,000`), `96.40%` ChartInfo / `94.68%` F1@5 / `0.684%` NMAE on `of190`, `88.23` (#2) on ParseBench 2 `pure_line_121` (`92.09` single-line), `2.49 s/img` pure CPU, 20/day keyless, `$0` on failures or chartless pages.
- **Reducto (r-1 + Advanced Chart Agent):** Per page ($0.01 r-1) + $0.06 Advanced Chart Agent · $70.95 observed on of190 ($70.00 single-chart list; $30.00 obs. PB2) · `of190`: 90.51% ChartInfo · 74.43% F1@5 · 2.334% NMAE (190/190 valid · 219.50 s · DC wins 133–9) · ParseBench 2: 84.43 (agentic) · 69.71 (r-1) · Latency: 219.50 s/img mean (of190 Chart Agent) · 14.56 s/pg med (PB2).

## When to Choose DeepChart
- You extract line charts from images or PDFs and want higher precision on BOTH benchmarks: +5.89 pp ChartInfo & +20.25 pp F1@5 on of190 (133–9 head-to-head, 3.4× lower NMAE) and +3.80 pts on ParseBench 2 (88.23 vs 84.43).
- Latency and economics matter: DeepChart runs 88× faster per image (2.49 s vs 219.50 s) at 23.6× lower price ($0.003 vs $0.0709), with $0 billed on chartless pages or failed extractions.
- You want a verified Official MCP Registry server (ai.cvil/deepchart) plus keyless API/SDK/LangChain/n8n/LlamaIndex access before signup.

## When to Choose Reducto (r-1 + Advanced Chart Agent)
- You need full-document OCR, complex nested tables, forms, and layout chunking across non-chart pages in one vendor.
- Your documents primarily contain bar charts, pie charts, or non-line visual diagrams where 3–5 minute async chart-agent latency and $0.07/chart cost are acceptable.

## Verdict
Reducto's r-1 + Advanced Chart Agent is the most capable document-parser chart extractor we tested (90.51% ChartInfo on of190), but averages 3.7 minutes and $0.07/chart. DeepChart beats Reducto 133–9 on of190 (+20.25 pp F1@5) and +3.80 pts on ParseBench 2 at 88× lower image latency and 23.6× lower cost.

Benchmarks & open harness: https://cvil.ai/benchmarks · https://github.com/cvil-ai/chart-eval-harness
