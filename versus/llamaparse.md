# DeepChart vs LlamaParse for Chart Extraction

On standalone scientific line charts (of190 live run, 2026-12-17), DeepChart 9/Dec beats LlamaParse Agentic Plus v2 by +13.30 pp ChartInfo (96.40% vs 83.10%), +47.24 pp tight F1@5 (94.68% vs 47.44%), and 24× lower Penalized NMAE (0.684% vs 16.22%) — winning 153–10 head-to-head at 8.8× lower latency (2.49 s vs 21.86 s) and 12.5× lower list price ($0.003 vs $0.0375). On multi-panel PDFs in ParseBench 2, LlamaParse leads overall (92.45 vs 88.23).

- **Run date:** 2026-12-18
- **DeepChart (`7978a05`):** `$0.003`/chart (`$3/1,000`), `96.40%` ChartInfo / `94.68%` F1@5 / `0.684%` NMAE on `of190`, `88.23` (#2) on ParseBench 2 `pure_line_121` (`92.09` single-line), `2.49 s/img` pure CPU, 20/day keyless, `$0` on failures or chartless pages.
- **LlamaParse (Agentic Plus v2):** Per page (25 credits = $0.0375 list; $0.0563 obs. on PB2) · $37.50 list ($56.25 obs. on PB2) · `of190`: 83.10% ChartInfo · 47.44% F1@5 · 16.22% NMAE (190/190 valid · 21.86 s · DC wins 153–10) · ParseBench 2: 92.45 (Agentic Plus) · 69.78 (Agentic) · Latency: 21.86 s/img (of190) · 25.64 s/pg med (PB2).

## When to Choose DeepChart
- You need calibrated curve precision on standalone or scientific line charts: DeepChart beats LlamaParse v2 by +47.2 pp on F1@5 (94.68% vs 47.44%) and 24× lower NMAE (0.684% vs 16.22%).
- You already use LlamaIndex (via our official `llama-index-readers-deepchart` & `llama-index-tools-deepchart` packages) and want 12.5× lower cost and 8.8× faster image extraction.
- You need pixel-stroke provenance (`native_stroke_ratio` & calibrated axis bounds) and $0 billing on text-only pages.

## When to Choose LlamaParse (Agentic Plus v2)
- Maximum accuracy on dense multi-panel PDF pages (ParseBench 2 multi_line_50: 91.56 vs 82.75) or non-line charts justifies $0.0375/page and ~22–26s latency.
- You want full-document Markdown parsing across text, tables, forms, and all chart types inside LlamaCloud.

## Verdict
LlamaParse Agentic Plus leads by 4.2 points on ParseBench 2 multi-panel PDFs; on standalone calibrated line charts (of190), DeepChart dominates 153–10 (+47.2 pp F1@5, 24× lower NMAE, 8.8× faster, 12.5× cheaper) and plugs straight into LlamaIndex.

Benchmarks & open harness: https://cvil.ai/benchmarks · https://github.com/cvil-ai/chart-eval-harness
