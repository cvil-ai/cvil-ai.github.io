# Automated Line Chart Digitizer — DeepChart by CVIL

Stop clicking axis ticks by hand. DeepChart digitizes multi-series line curves automatically via API, MCP, CLI, or drag-and-drop.

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/line-chart-digitizer`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 100/month free (valid email required, `https://cvil.ai/auth.md`), `$10`/`$50` prepaid packs & `$0.003/chart` pay-as-you-go, `$0` on errors.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/line-chart-digitizer \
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
