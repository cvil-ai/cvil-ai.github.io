# Privacy Policy — Cambridge Visual Intelligence Labs (CVIL)

Updated: January 1, 2027 · Contact: hello@cvil.ai

- **Data collected:** Account email & hashed API keys, Stripe customer/billing references (never raw card data), ephemerally processed chart/PDF inputs, and rate-limit/usage logs.
- **Data retention & criteria:**
  - **Submitted charts & staged uploads:** Ephemeral in-memory processing; single-use MCP staged uploads auto-expire within 15 minutes (or immediately after extraction); hash-keyed operational cache expires within 24 hours.
  - **Account & OAuth data:** Retained while account is active; OAuth access tokens expire in 1 hour and refresh tokens in 30 days. Deleted or anonymized within 30 days of a deletion request to `hello@cvil.ai` (encrypted backups roll off in 7 days).
  - **Billing & tax records:** Retained 6–7 years per UK/international statutory accounting and anti-fraud requirements.
  - **Operational & IP logs:** Retained up to 30 days for security, abuse prevention, and rate limiting, then purged or aggregated.
  - **Retention criteria:** Determined by active account status, operational necessity, security/abuse windows, and statutory legal/tax obligations. CVIL never sells personal or customer data.
- **Sub-processors:** Google Cloud Platform (hosting, database, monitoring), Anthropic Commercial API (inference on user-submitted chart images/PDFs under zero-training commercial API terms; never receives Google Workspace data), Stripe (payments & billing), GitHub Pages (static site).
- **Security:** TLS in transit, SHA-256 hashed API/OAuth credentials, HMAC-verified webhooks, encrypted managed backups.
- **Rights:** Email `hello@cvil.ai` for access, export, or deletion requests under UK/EU GDPR.

## Google Workspace APIs & Google Sheets Add-on

DeepChart by CVIL's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

- **Data accessed:** Only `spreadsheets.currentonly` (inserting extracted tables and optional native charts into the single active spreadsheet) and `script.container.ui` (rendering the HTML sidebar and About modal). No other spreadsheets, Drive files, Gmail, Calendar, or Contacts are accessed, and existing spreadsheet cells are never sent to CVIL servers.
- **Data use & sharing:** Used exclusively to render the sidebar UI and write user-initiated chart extraction results into the active spreadsheet. Raw, aggregated, anonymized, or derived Google Workspace user data is never sold, shared with third parties, or used to develop, improve, or train generalized AI/ML models.
- **Storage, retention & deletion:** HTTPS/TLS 1.2+ in transit; optional CVIL API keys are stored solely in Google's per-user Apps Script `PropertiesService.getUserProperties()`. CVIL stores no Google Sheets content. Revoke access anytime at `https://myaccount.google.com/permissions` or request deletion via `hello@cvil.ai` (processed within 30 days).
