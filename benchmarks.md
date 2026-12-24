# DeepChart by CVIL — Benchmarks (Verified 2026-12-18)

- **Full 38-System Benchmark & Paper (created by CVIL):** https://openchartbench.org
- **Test 20 Charts Free (Live Arena):** https://openchartbench.org/try
- **Open Evaluation Harness (MIT + CC BY 4.0):** https://github.com/cvil-ai/chart-eval-harness
- **Headline Results:** `96.40%` Macro Accuracy (`94.68%` Tight F1@5), `#2 (88.23)` on ParseBench 2 PDFs, `2.49 s` avg latency, `$0.003`/chart (`$0` on failures).

## Live Document Parsers Head-to-Head (`of190`, 190 Charts)

| System | Macro Accuracy (ChartInfo) | Curve Fidelity (F1@5) | Avg Latency | Price / Chart |
|---|---:|---:|---:|---:|
| DeepChart | 96.40% | 94.68% | 2.49 s | $0.003 |
| Reducto (r-1 + Advanced Chart Agent) | 90.51% | 74.43% | 219.50 s | $0.071 |
| LlamaParse (Agentic Plus v2) | 83.10% | 47.44% | 21.86 s | $0.037 |
| Extend 2.5 (Parse Performance + Adv. Chart) | 81.80% | 44.49% | 5.68 s | $0.010 |
| Pulse (Ultra-2 + /charts) | 38.88% | 24.16% | 13.62 s | $0.030 |

## Go Deeper
- Full 34-system VLM table, ParseBench 2 breakdown, multi-suite holdouts, and where DeepChart loses: https://openchartbench.org
- Competitor comparisons: https://cvil.ai/versus
