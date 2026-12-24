# Figure Image to Structured JSON — DeepChart by CVIL

Extract calibrated (x, y) series, axis scales, units, and audit metadata as clean JSON — works keyless before signup.

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/figure-to-json`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 100/month free (valid email required, `https://cvil.ai/auth.md`), `$10`/`$50` prepaid packs & `$0.003/chart` pay-as-you-go, `$0` on errors.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/figure-to-json \
  -F "file=@chart.png"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract("chart.png")
print(res.model_dump_json(indent=2))
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extract("./chart.png");
console.log(res);
```
