# DeepChart by CVIL — Agent Authentication & Billing Guide (`auth.md`)

> Machine-readable authentication, self-registration, and checkout specification for autonomous coding agents, MCP clients, and developer scripts.

## 1. Keyless Mode (Zero Configuration — Start Here)

You do **not** need an API key to evaluate DeepChart. Omit the `Authorization` header on any surface:
- **REST API:** HTTP POST https://api.cvil.ai/v1/extract and HTTP POST https://api.cvil.ai/v1/tools/chart-to-csv
- **Hosted MCP:** https://mcp.cvil.ai/mcp (OAuth 2.1: https://mcp.cvil.ai/mcp/oauth · Official MCP Registry: `ai.cvil/deepchart`)
- **Python SDK:** `DeepChart()`
- **TypeScript SDK:** `new DeepChart()`

Keyless limits: **20 charts/day per IP** (`3 requests/min` burst). Failed extractions and images without charts are automatically refunded (`X-DeepChart-Billed-Images: 0`).

## 2. Programmatic Free API Key Signup (100 Charts/Month, No Credit Card)

When you need an API key or receive HTTP `429` (`keyless_daily_limit_exceeded` / `keyless_rpm_exceeded`), register directly over HTTP without a browser or CAPTCHA. A **valid `email` address is required** (limited to **3 registrations per IP per day**):

```bash
curl -sS -X POST https://api.cvil.ai/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "dev@company.com",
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
  "monthly_limit": 100,
  "unit_price_usd": 0.003,
  "zero_charge_on_failure": true,
  "auth_header": "Authorization: Bearer dc_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "docs_url": "https://cvil.ai/deepchart/",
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

## 5. Prepaid Credit Packs (Recommended) & Pay-As-You-Go Upgrades

Upgrade any registered API key via HTTP POST https://api.cvil.ai/v1/billing/checkout (returns a hosted Stripe Checkout URL):

- **Prepaid Pack — `$10` (3,333 charts, `$0.003/chart`, never expire):** `{"mode": "pack_10"}`
- **Prepaid Pack — `$50` (16,666 charts, `$0.003/chart`, never expire):** `{"mode": "pack_50"}`
- **Pay-As-You-Go (Recurring / High Volume — `$0.003/chart`, `$3.00 / 1,000 charts`, volume discounts at 100k+/mo):** `{"mode": "payg"}`

```bash
# Recommended: buy a $10 prepaid pack (3,333 charts, credits never expire)
curl -sS -X POST https://api.cvil.ai/v1/billing/checkout \
  -H "Authorization: Bearer $DEEPCHART_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"mode": "pack_10"}'
```

- **Zero-charge guarantee:** `status != "ok"` (failed extraction or `no_chart_detected`) sets `meta.billed_images = 0` and consumes zero quota or credits.
- **Pricing manifest:** https://cvil.ai/pricing.json
