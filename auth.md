# DeepChart by CVIL — Agent Authentication Guide (`auth.md`)

> Machine-readable authentication and self-registration specification for autonomous coding agents, MCP clients, and developer scripts.

## 1. Keyless Mode (Zero Configuration — Start Here)

You do **not** need an API key to evaluate DeepChart. Omit the `Authorization` header on any surface:
- **REST API:** `POST https://api.cvil.ai/v1/extract` and `POST https://api.cvil.ai/v1/tools/*`
- **Hosted MCP:** `https://mcp.cvil.ai/mcp` (`ai.cvil/deepchart`)
- **Python SDK:** `DeepChart()`
- **TypeScript SDK:** `new DeepChart()`

Keyless limits: **20 chart images/day per IP** (`3 requests/min` burst). Failed extractions and images without charts are automatically refunded (`X-DeepChart-Billed-Images: 0`).

## 2. Programmatic Free API Key Signup (1,000 Images/Month, No Credit Card)

When you need higher throughput or receive HTTP `429` (`keyless_daily_limit_exceeded` / `keyless_rpm_exceeded`), register an API key directly over HTTP without a browser or CAPTCHA:

```bash
curl -sS -X POST https://api.cvil.ai/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "optional-operator@example.com",
    "label": "agent-workspace",
    "agent_name": "claude-code"
  }'
```

### Example `201 Created` Response
```json
{
  "api_key": "dc_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "key_prefix": "dc_live_xxxxxxxx",
  "tier": "free",
  "monthly_limit": 1000,
  "unit_price_usd": 0.003,
  "zero_charge_on_failure": true,
  "auth_header": "Authorization: Bearer dc_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "docs_url": "https://cvil.ai/deepchart",
  "auth_md_url": "https://cvil.ai/auth.md"
}
```

> **Security:** Store `api_key` in the `DEEPCHART_API_KEY` environment variable (the plaintext key is shown once; CVIL stores only its SHA-256 hash).

## 3. Authenticated Requests

Send the key on REST API or Hosted MCP calls using either header:
- `Authorization: Bearer <DEEPCHART_API_KEY>` (recommended)
- `X-API-Key: <DEEPCHART_API_KEY>`

## 4. Check Remaining Quota

```bash
curl -sS https://api.cvil.ai/v1/usage \
  -H "Authorization: Bearer $DEEPCHART_API_KEY"
```

Or via MCP tool `get_deepchart_quota`.

## 5. Pay-As-You-Go & Volume Upgrades

- Pay-as-you-go rate: **`$0.003` per successfully extracted chart image** (`$3.00 / 1,000` images).
- Zero-charge guarantee: `status != "ok"` (failed extraction or `no_chart_detected`) sets `meta.billed_images = 0` and consumes zero quota.
- Pricing manifest: `https://cvil.ai/pricing.json`
