# Extract Charts from PDF Reports — DeepChart by CVIL

Detect every line chart across PDF pages and return Markdown, CSV, and JSON — billed only per extracted chart ($0 on text-only pages).

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/pdf-chart-extractor`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 100/month free (valid email required, `https://cvil.ai/auth.md`), `$10`/`$50` prepaid packs & `$0.003/chart` pay-as-you-go, `$0` on errors.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/pdf-chart-extractor \
  -F "file=@report.pdf" \
  -F "pages=1-3"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract_pdf("report.pdf", pages="1-3")
print(res.markdown)
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extractPdf("./report.pdf", { pages: "1-3" });
console.log(res.markdown);
```
