# Chart Image to CSV — DeepChart by CVIL

Convert any PNG, JPEG, or WebP line chart into clean RFC-4180 CSV in ~2.5 seconds — no API key required for your first 20 charts/day.

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/chart-to-csv`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 1,000/month free (`https://cvil.ai/auth.md`), `$0.003/image` pay-as-you-go, `$0` on failures.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/chart-to-csv \
  -H "Accept: text/csv" \
  -F "file=@chart.png"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract("chart.png", include_audit=True)
print(res.csv)
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extract("./chart.png", { includeAudit: true });
console.log(res.csv);
```
