# Plot Image to Numeric Data — DeepChart by CVIL

Recover exact (x, y) coordinates from static plot images automatically — 17× cheaper than document parsers and 160× cheaper than legacy chart APIs.

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/plot-image-to-data`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 1,000/month free (`https://cvil.ai/auth.md`), `$0.003/image` pay-as-you-go, `$0` on failures.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/plot-image-to-data \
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
