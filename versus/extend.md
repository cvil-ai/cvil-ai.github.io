# DeepChart vs Extend for Chart Extraction

On live benchmarks across both suites, DeepChart 9/Dec outperforms Extend decisively: +14.60 pp ChartInfo and +50.19 pp tight F1@5 on of190 (96.40% / 94.68% vs Extend 2.5's 81.80% / 44.49%; DeepChart wins 166–7 with 16× lower NMAE at 3.3× lower list price) and +7.62 to +8.86 pts on ParseBench 2 pure-line PDFs (88.23 vs 80.61 / 79.37).

- **Run date:** 2026-12-18
- **DeepChart (`7978a05`):** `$0.003`/chart (`$3/1,000`), `96.40%` ChartInfo / `94.68%` F1@5 / `0.684%` NMAE on `of190`, `88.23` (#2) on ParseBench 2 `pure_line_121` (`92.09` single-line), `2.49 s/img` pure CPU, 20/day keyless, `$0` on failures or chartless pages.
- **Extend 2.5 (Parse Performance + Adv. Chart):** Per page ($0.002 Light / $0.010 Performance 2.5; $0.0063–$0.025 obs.) · $10.00 list (Parse Performance 2.5) · $2.00–$25.00 · `of190`: 81.80% ChartInfo · 44.49% F1@5 · 11.10% NMAE (190/190 valid · 5.68 s · DC wins 166–7) · ParseBench 2: 80.61 (Parse Light) · 79.37 (Parse 2) · Latency: 5.68 s/img (of190 2.5) · 10.57–16.57 s/pg (PB2).

## When to Choose DeepChart
- Curve precision matters: DeepChart beats Extend 2.5 by +50.2 pp on of190 F1@5 (94.68% vs 44.49%, 16× lower NMAE, 166–7 head-to-head) and +7.6 to +8.9 pts on ParseBench 2.
- You want 3.3× lower list price ($0.003 vs $0.010/img for Extend 2.5 Performance), 2.3× faster image latency (2.49 s vs 5.68 s), and keyless access before signup.

## When to Choose Extend 2.5 (Parse Performance + Adv. Chart)
- You need general document extraction workflows (invoices, forms, structured schemas, tables) with React document viewers.
- Your documents have few line plots and mostly prose/key-value extraction.

## Verdict
Extend 2.5 is fast and capable for general document parsing, but sparse visual table estimation leaves 11.1% NMAE on calibrated charts. DeepChart wins 166–7 on of190 (+50.2 pp F1@5) and +7.6–8.9 pts on ParseBench 2 at 3.3× lower list price.

Benchmarks & open harness: https://cvil.ai/benchmarks · https://github.com/cvil-ai/chart-eval-harness
