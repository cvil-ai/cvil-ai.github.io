# Figure Image to Structured JSON — DeepChart by CVIL

Extract calibrated (x, y) series, axis scales, units, and pixel-stroke provenance JSON from any figure image — works keyless before signup.

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/figure-to-json`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 1,000/month free (`https://cvil.ai/auth.md`), `$0.003/image` pay-as-you-go, `$0` on failures.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/figure-to-json \
  -F "file=@chart.png"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract("chart.png", include_audit=True)
print(res.model_dump_json(indent=2))
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extract("./chart.png", { includeAudit: true });
console.log(res);
```
