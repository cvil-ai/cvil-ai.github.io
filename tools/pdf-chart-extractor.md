# Extract Charts from PDF Reports — DeepChart by CVIL

Automatically detect every line chart panel across PDF pages and extract calibrated Markdown tables, CSV, and JSON — billed only per extracted chart ($0 on text-only pages).

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/pdf-chart-extractor`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 1,000/month free (`https://cvil.ai/auth.md`), `$0.003/image` pay-as-you-go, `$0` on failures.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/pdf-chart-extractor \
  -F "file=@report.pdf" \
  -F "pages=1-3"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract_pdf("report.pdf", pages="1-3", include_audit=True)
print(res.markdown)
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extractPdf("./report.pdf", { pages: "1-3", includeAudit: true });
console.log(res.markdown);
```
