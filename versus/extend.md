# DeepChart vs Extend

DeepChart outperforms Extend across both live benchmarks: +14.60 pp ChartInfo and +50.19 pp F1@5 on of190 (96.40% / 94.68% vs 81.80% / 44.49%; DeepChart wins 166–7 at 3.3× lower list price) and +7.62 to +8.86 pts on ParseBench 2 PDFs.

- **Run date:** 2026-12-18
- **DeepChart:** `$0.003`/chart (`$3/1,000`), `96.40%` ChartInfo / `94.68%` F1@5 / `0.684%` NMAE on `of190`, `88.23` (#2) on ParseBench 2 `pure_line_121` (`92.09` single-line), `2.49 s/img`, 20/day keyless, `$0` on failures or chartless pages.
- **Extend 2.5 (Parse Performance + Adv. Chart):** Per page ($0.002 Light / $0.010 Perf. 2.5) · $10.00 list (Parse Perf. 2.5) · `of190`: 81.80% ChartInfo · 44.49% F1@5 · 11.10% NMAE (DC wins 166–7) · ParseBench 2: 80.61 (Parse Light) · 79.37 (Parse 2) · Latency: 5.68 s/img (of190) · 10.57–16.57 s/pg (PB2).

## Choose DeepChart When
- Numeric precision matters: +50.2 pp higher F1@5 on of190 (94.68% vs 44.49%, 16× lower NMAE, 166–7 head-to-head) and +7.6–8.9 pts on ParseBench 2.
- You want 3.3× lower list price ($0.003 vs $0.010), 2.3× faster extraction (2.49 s vs 5.68 s), and keyless testing before signup.

## Choose Extend 2.5 (Parse Performance + Adv. Chart) When
- You need general document extraction workflows (invoices, forms, schemas, tables) with React document viewers.
- Your documents have few line plots and mostly prose or key-value fields.

## Bottom Line
DeepChart beats Extend 2.5 166–7 on of190 (+50.2 pp F1@5) and +7.6–8.9 pts on ParseBench 2 at 3.3× lower list price and 2.3× faster speed.

Open benchmarks: https://openchartbench.org · https://cvil.ai/benchmarks · https://github.com/cvil-ai/chart-eval-harness
