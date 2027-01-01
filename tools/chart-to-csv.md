# Chart Image to CSV — DeepChart by CVIL

Turn any PNG, JPEG, or WebP line chart into clean RFC-4180 CSV in ~2.5 seconds — 20 free charts/day without an API key.

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/chart-to-csv`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 100/month free (valid email required, `https://cvil.ai/auth.md`), `$10`/`$50` prepaid packs & `$0.003/chart` pay-as-you-go, `$0` on errors.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/chart-to-csv \
  -H "Accept: text/csv" \
  -F "file=@chart.png"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract("chart.png")
print(res.csv)
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extract("./chart.png");
console.log(res.csv);
```
