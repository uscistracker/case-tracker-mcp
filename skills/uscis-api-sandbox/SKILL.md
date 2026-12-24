---
name: uscis-api-sandbox
description: Exercise the Case Tracker REST API (/v1), zero-auth sandbox fixtures (/v1/sandbox), async refresh jobs (/v1/jobs), webhooks, and agent authentication (/auth.md). Use when integrating Case Tracker programmatically, testing API workflows safely, or setting up an agent account.
---

# Integrate and test the Case Tracker REST API

Use Case Tracker's public REST API (`https://uscistracker.co/v1`) and zero-auth sandbox (`https://uscistracker.co/v1/sandbox`) to build and verify USCIS case-tracking workflows safely.

## 1. Start in the zero-auth sandbox

Never test with real people's receipt numbers. Exercise the API with the four built-in synthetic fixtures first:

- `EAC9999103403` (Form I-485 — Case Was Received)
- `LIN9999106498` (Form I-765 — Case Is Being Actively Reviewed by USCIS)
- `SRC9999132693` (Form I-130 — Request for Initial Evidence Was Sent)
- `IOE9999103403` (Form N-400 — Case Was Approved)

```bash
curl "https://uscistracker.co/v1/sandbox"
curl "https://uscistracker.co/v1/sandbox/receipts"
curl "https://uscistracker.co/v1/sandbox/receipts/IOE9999103403"
```

These same four receipt numbers also work inside any signed-in account without calling USCIS.

## 2. Public reference endpoints (no credentials)

- `GET /v1/receipts/validate?receiptNumber=IOE0912345678` — validate format & decode prefix
- `GET /v1/statuses` & `GET /v1/statuses/{slug}` — reviewed USCIS status guides
- `GET /v1/forms` & `GET /v1/approval-times` — common USCIS forms & recent approval times
- `GET /v1/civics/questions?test=2025` — official USCIS civics test questions
- `GET /v1/news?official=1` — official USCIS newsroom alerts
- `GET /v1/plans` — Free and Premium plan details

## 3. Authenticate safely

Follow `https://uscistracker.co/auth.md`:

- **Your user's account:** OAuth 2.1 with PKCE (`S256`) via `https://uscistracker.co/.well-known/oauth-authorization-server`, or `POST https://uscistracker.co/agent/identity` with `"type": "service_auth"`.
- **An agent's own email inbox:** `POST https://uscistracker.co/agent/identity` with `"type": "own_inbox"`, then verify the emailed 6-digit code at `POST https://uscistracker.co/agent/identity/verify` to receive a `ct_key_...` API key.
- Verify credentials with `GET https://uscistracker.co/v1/me`.

## 4. Handle async jobs, rate limits, and idempotency

- **Async bulk refresh:** `POST /v1/jobs` with `{"type": "cases.refresh"}` returns `202 Accepted`, `Location: /v1/jobs/{id}`, and `Retry-After`. Poll `GET /v1/jobs/{id}` until `status === "completed"`.
- **Idempotency:** Include `Idempotency-Key: <uuid>` on `POST`, `PATCH`, and `DELETE` requests.
- **Rate limits:** Read `RateLimit-Policy` and `RateLimit` on every response (300 requests/minute); back off by `Retry-After` seconds on `429`.
- **Errors:** Parse RFC 9457 `application/problem+json` responses using the stable `code` field and `hint`.

## 5. Verify webhooks

Webhooks follow Standard Webhooks (`webhook-id`, `webhook-timestamp`, `webhook-signature`). Always verify signatures against the raw request body using the `standardwebhooks` package, and deduplicate deliveries by `webhook-id`.
