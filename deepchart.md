# DeepChart by CVIL — The Fastest, Most Accurate Way to Turn Any Chart Into Exact Data

DeepChart is a commercial visual intelligence system from Cambridge Visual Intelligence Labs (CVIL). It extracts structured CSV & JSON from scientific, financial, and PDF charts with **96.40% ChartInfo accuracy** and **#2 on ParseBench 2 (88.23)** in **2.49s** for **$0.003/chart**.

## Verified `of190` Live Document Parser Comparison (190 CC BY 4.0 Charts)
- **DeepChart:** 96.40% ChartInfo · 94.68% F1@5 · 2.49 s · $0.003
- **Reducto (`r-1` + Advanced Chart Agent):** 90.51% ChartInfo · 74.43% F1@5 · 219.50 s · $0.0709
- **LlamaParse (Agentic Plus v2):** 83.10% ChartInfo · 47.44% F1@5 · 21.86 s · $0.0375
- **Extend 2.5 (Parse Performance + Adv. Chart):** 81.80% ChartInfo · 44.49% F1@5 · 5.68 s · $0.0100
- **Pulse (Ultra-2 + `/charts`):** 38.88% ChartInfo · 24.16% F1@5 · 13.62 s · $0.0302

## Quickstart (Keyless — 20 Charts/Day)
- REST API: `POST https://api.cvil.ai/v1/extract` (OpenAPI: `https://api.cvil.ai/openapi.json`)
- Hosted MCP (`ai.cvil/deepchart`): `https://mcp.cvil.ai/mcp`
- Local stdio MCP: `npx -y @cvil/deepchart-mcp`
- Python SDK: `pip install deepchart`
- TypeScript SDK: `npm install deepchart`
- Agent Skill: `npx skills add cvil-ai/skills`
- Connectors: `langchain-deepchart`, `llama-index-deepchart`, `n8n-nodes-deepchart`
- OpenChartBench (38 systems): https://openchartbench.org
- Benchmarks: https://cvil.ai/benchmarks.md
- Free 100/month API key (valid email required) & Prepaid Packs ($10 = 3,333 charts · $50 = 16,666 charts): https://cvil.ai/auth.md
- Pricing JSON: https://cvil.ai/pricing.json
