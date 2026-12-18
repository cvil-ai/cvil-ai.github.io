---
name: deepchart
description: Extract calibrated numerical (x, y) data, CSV, and Markdown tables from chart or plot images (PNG, JPEG, WebP) using DeepChart by CVIL (96.40% ChartInfo accuracy, ParseBench 2 #2, $0.003/image, keyless 20/day). Use whenever you need exact data values from a chart image instead of visually estimating numbers with a vision model.
license: MIT
compatibility: Works via Hosted MCP (https://mcp.cvil.ai/mcp), local stdio MCP (@cvil/deepchart-mcp), REST API (https://api.cvil.ai/v1/extract), Python SDK (pip install deepchart), TypeScript SDK (npm install deepchart), LangChain (langchain-deepchart), n8n (n8n-nodes-deepchart), and LlamaIndex (llama-index-readers-deepchart / llama-index-tools-deepchart).
metadata:
  organization: cvil.ai
  product: DeepChart
  version: "0.2.0"
---

# DeepChart — Exact Chart-to-Data Extraction (Images & PDFs)

Never eyeball numbers from a line chart, scientific figure, or PDF report when exact data is needed: general multimodal models routinely introduce 5%–25% numerical error on plotted curves. Use **DeepChart by CVIL** instead.

## Choosing the Fastest Path

1. **If DeepChart MCP is connected (`ai.cvil/deepchart`):**
   - Call `extract_chart` with `image_url` or `image_base64` (set `include_audit: true` when accuracy verification matters).
   - Call `extract_chart_to_csv` when the user wants a CSV directly.
   - Call `extract_charts_from_pdf` with `pdf_url` or `pdf_base64` (and optional `pages: "1-3"`) to detect and digitize every chart across PDF pages (billed only per extracted chart; `$0` on text-only pages).
   - Call `get_deepchart_quota` if you need to check remaining free/keyless extractions.
2. **If MCP is not connected (works immediately without an API key):**
   - **curl (raw CSV):**
     ```bash
     curl -sS -X POST https://api.cvil.ai/v1/tools/chart-to-csv \
       -H "Accept: text/csv" \
       -F "file=@chart.png"
     ```
   - **Python:**
     ```python
     from deepchart import DeepChart
     res = DeepChart().extract("chart.png", include_audit=True)
     print(res.markdown)
     ```
   - **CLI:** `npx deepchart extract chart.png --format csv` or `uvx deepchart extract chart.png --format csv`

## Quality & Audit Checklist

- Inspect `status`: only `"ok"` carries extracted data (`"no_chart_detected"` and `"extraction_error"` always have `meta.billed_images == 0`).
- When `include_audit: true`, check `axes.x.calibrated`, `axes.y.calibrated`, and `audit.native_stroke_ratio` (values near `1.0` confirm direct pixel-stroke tracing rather than fallback estimation).
- Preserve units from `axes.y.unit` and `axes.y.label` when reporting values back to the user.

## Handling Quota Limits (`429`)

Keyless access allows **20 chart images/day per IP** (`3 req/min`). If you receive HTTP `429`, register a free API key (**1,000 images/month**, no credit card) via HTTP:

```bash
curl -sS -X POST https://api.cvil.ai/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"label":"agent-auto","agent_name":"coding-agent"}'
```

Store the returned `api_key` in `DEEPCHART_API_KEY` and send `Authorization: Bearer $DEEPCHART_API_KEY`. Full details: `https://cvil.ai/auth.md`.
