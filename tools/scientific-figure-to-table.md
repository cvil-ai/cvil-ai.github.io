# Scientific Figure to Table — DeepChart by CVIL

Extract publication-ready Markdown, CSV, and JSON tables from papers and preprints — 96.40% ChartInfo accuracy (#1 of 34).

- **Keyless POST Endpoint:** `POST https://api.cvil.ai/v1/tools/scientific-figure-to-table`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Pricing:** 20/day keyless, 100/month free (valid email required, `https://cvil.ai/auth.md`), `$10`/`$50` prepaid packs & `$0.003/chart` pay-as-you-go, `$0` on errors.

## curl
```bash
curl -X POST https://api.cvil.ai/v1/tools/scientific-figure-to-table \
  -F "file=@chart.png"
```

## Python
```python
from deepchart import DeepChart

res = DeepChart().extract("chart.png")
print(res.markdown)
```

## TypeScript
```ts
import { DeepChart } from "deepchart";

const res = await new DeepChart().extract("./chart.png");
console.log(res.markdown);
```
