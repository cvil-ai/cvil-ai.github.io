# DeepChart by CVIL — Pricing

- **Instant Keyless:** $0 — 20 charts/day per IP, no signup.
- **Developer Free Tier:** $0/month — **100 charts/month**, valid email required, no credit card (`POST https://api.cvil.ai/v1/auth/register`).
- **Prepaid Credit Packs (Recommended):** **`$0.003` per chart** — **`$10` = 3,333 charts** (`pack_10`) or **`$50` = 16,666 charts** (`pack_50`). Credits never expire (`POST https://api.cvil.ai/v1/billing/checkout`).
- **Pay-As-You-Go (Recurring / High Volume):** **`$0.003` per chart** (`$3.00` per 1,000 charts), Stripe monthly metered billing, volume discounts at 100k+/month.
- **Zero-Charge Policy:** Failed extractions and chartless pages return `billed_images = 0`.
- JSON feed: https://cvil.ai/pricing.json
