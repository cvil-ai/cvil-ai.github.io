# Scientific Figure to Table — DeepChart by CVIL

Extract publication-ready Markdown, CSV, and JSON tables from scientific papers and preprints — 96.40% ChartInfo accuracy (#1 of 38 configurations).

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/scientific-figure-to-table`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 1,000/month free (`https://cvil.ai/auth.md`), `$0.003/image` pay-as-you-go, `$0` on failures.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/scientific-figure-to-table \
  -F "file=@chart.png"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract("chart.png", include_audit=True)
print(res.markdown)
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extract("./chart.png", { includeAudit: true });
console.log(res.markdown);
```
