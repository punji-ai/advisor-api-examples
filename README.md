# Punji Advisor API (v1)

Base URL: `https://api.punji.ai/advisor/v1`
Auth: header `X-API-Key: pa_live_...` on every request. Keys are IP-bound (allowed source IP set at issuance) and plan-metered on distinct client PANs per calendar month.

All responses are JSON. All error responses are `{"detail": <code-or-object>}` with a 4xx/5xx status. `portfolio_ref` is the stable internal id for a client's portfolio — returned by the two ingest endpoints and by `GET /portfolios`; use it for every per-client read below.

## Ingest a client's portfolio

Two ways in. Both run the same storage + analytics pipeline (ISIN match, enrichment, dashboard materialization) and are metered identically (distinct PANs/month against your plan's allowance).

### `POST /statements` — upload a CAS file
CAMS/KFintech PDF (password-optional) or MFCentral (.xlsx detailed / .pdf consolidated-summary). `multipart/form-data`:

| field | required | notes |
|---|---|---|
| `file` | yes | the CAS file |
| `password` | no | PDF password if the statement is encrypted |
| `pan` | no | if sent, must match the PAN read from the statement (`422 pan_mismatch`) |
| `relationship` | no | default `self` |
| `source` | no | default `cams_kfin` |

Returns **202** (parsed in the background):
```json
{"import_id": 123, "portfolio_ref": 456, "status": "processing",
 "pan_masked": "ABXXXXX12X", "statement_from": "2024-01-01", "statement_to": "2026-12-01"}
```
Poll `GET /statements/{import_id}` until `status` is `parsed` or `failed`.

### `POST /portfolios/json` — submit structured JSON instead
No CAS file needed — submit the portfolio data you already have. Synchronous: the response already reflects the final status, no polling.

```json
{
  "investor": {"pan": "ABCDE1234F", "name": "...", "email": "...", "mobile": "...",
               "address_line1": "...", "city": "...", "state": "...", "pincode": "..."},
  "statement_from": "2024-01-01", "statement_to": "2026-12-01",
  "relationship": "self",
  "folios": [{
    "folio_number": "123456", "scheme_name": "...", "isin": "INF...", "amc_name": "...",
    "closing_units": 1234.5, "closing_nav_inr": 45.6, "market_value_inr": 56313.6,
    "total_cost_value_inr": 50000.0,
    "transactions": [{
      "txn_date": "2024-03-15", "txn_category": "monetary", "txn_type": "purchase_lumpsum",
      "flow_direction": "out", "amount_inr": 10000.0, "units": 219.3, "nav_inr": 45.6
    }]
  }]
}
```
`folios`/`transactions` are passed through unvalidated field-by-field beyond the checks below — there's no statement here to cross-check against, so data correctness is on you.

Returns **201**:
```json
{"import_id": 123, "portfolio_ref": 456, "pan_masked": "ABXXXXX12X", "status": "parsed",
 "folios_submitted": 1, "folios_stored": 1, "statement_from": "2024-01-01", "statement_to": "2026-12-01",
 "overwrite": false, "prev_folio_count": null, "warning": null, "errors": []}
```
Re-submitting the same `(pan, statement_from, statement_to)` window overwrites that import (`overwrite: true`); folios/transactions upsert additively and are never deleted by a smaller follow-up submission — if that submission stores fewer folios than the window already had, `warning` says so.

`statement_from`/`statement_to` are optional but **set them and keep them stable across resubmissions of the same client** — omitting them defaults to a moving `date.today()` window, which means every call on a different day creates a new import instead of overwriting the last one.

**Errors** (`detail`):
| code | status | meaning |
|---|---|---|
| `relationship must be one of [...]` | 400 | invalid `relationship` value |
| `folios_empty` | 422 | no folios in the payload |
| `pan_invalid` | 422 | PAN isn't `AAAAA0000A` shape |
| `folio_number_required at folios index [...]` | 422 | a folio is missing `folio_number` (silently dropped otherwise) |
| `statement_from after statement_to` | 422 | date range inverted |
| `invalid_transactions` (`{"code", "errors": [...]}`) | 422 | bad `(txn_category, txn_type, flow_direction)` combo, unparseable or future `txn_date` — one entry per bad transaction, folio/txn index included |
| `investor_email_mismatch` | 409 | this PAN is already on file with a different email; go through support for a genuine email change, don't resubmit |
| `no_holdings_stored` (`{"code", "folio_errors"}`) | 422 | every submitted folio failed to store |
| `ingest_failed` | 502 | unexpected server error (logged server-side with `import_id`/masked PAN) |

## List / find clients

### `GET /portfolios`
Cursor-paginated list of your own clients.
Query: `limit` (default 50, max 200), `after` (cursor — last `portfolio_ref` from the previous page).
```json
{"items": [{"portfolio_ref": 456, "pan_masked": "ABXXXXX12X", "holder_name": "...", "relationship": "self"}],
 "next_after": 460}
```

### `GET /portfolios?pan=ABCDE1234F`
Resolve a real PAN back to its `portfolio_ref`, for when you didn't keep it from the ingest response.
```json
{"items": [{"portfolio_ref": 456, "pan_masked": "ABXXXXX12X", "holder_name": "...", "relationship": "self"}],
 "next_after": null}
```
`422 pan_invalid` if the PAN isn't well-formed.

## Per-client reads

All keyed by `portfolio_ref`. `404 portfolio_not_found` / `403` if it isn't yours or has been disabled.

### `GET /portfolios/{ref}`
Summary: masked PAN, holder name, relationship, XIRR, client link state, latest statement status.

### `GET /portfolios/{ref}/holdings`
Raw per-folio holdings list (`{"items": [...]}`).

### `GET /portfolios/{ref}/transactions`
Raw transaction list, filterable: `folio`, `txn_category`, `txn_type`, `flow`, `date_from`, `date_to`, `limit` (default 100, max 500), `offset`.

### `GET /portfolios/{ref}/analytics`
The full Portfolio Doctor bundle in one call — every analysis card (~34 sections, free + pro), keyed by section id:
```json
{"pan_id": 456, "investor_segment": "...", "stale_enrichment": false, "pro_unlocked": true,
 "disclaimer": "...", "generated_at": "2026-12-18T07:00:00Z",
 "sections": {
   "fund_verdict_table": {"title": "...", "subtitle": "...", "group_label": "...", "sequence": 1,
                           "tier": "free", "ai_required": true, "locked": false, "data": {...}},
   "...": {"...": "..."}
 }}
```
A locked pro section comes back with `"locked": true` and `"data": {"error": "pro_required"}` — not a separate error response. Raw holdings/transactions are not in this bundle; use their own endpoints above for that.

### `DELETE /portfolios/{ref}`
Hides the portfolio from your own view only (doesn't touch a linked client's own view, doesn't refund the month's PAN count). No undelete — re-uploading the same PAN brings it back and merges. Returns 204.

## Account

### `GET /me`
Your plan, PAN allowance/usage this month, and registration validity.
```json
{"plan": {"plan_code": "advisor_bronze", "pans_used_this_month": 7, "pan_cap": 20},
 "registration": {"valid": true}}
```

## Error codes across every endpoint

| code | status | meaning |
|---|---|---|
| (auth failure) | 401 | missing/invalid/unknown `X-API-Key`, or request IP doesn't match the key's registered IP |
| `advisor_subscription_required` | 403 | no active advisor plan |
| `advisor_pan_cap_reached` | 403 | this month's distinct-PAN allowance is used up and this is a new PAN |
| `portfolio_not_found` | 404 | `ref` doesn't exist, isn't yours, or is disabled |
| `statement_not_found` | 404 | unknown `import_id` |
| `pan_invalid` | 422 | malformed PAN |
| `portfolio_failed` / `holdings_failed` / `transactions_failed` / `analytics_failed` | 502 | unexpected server error on that read, logged server-side |

## Not in this API

Mandate inputs, the advisor's planning/execution workflow (action ledger, fund-card drill-down, fund search, plan review, release) are a web-only flow — there's no programmatic equivalent. This API is the portfolio-ingest-and-analytics surface only.
