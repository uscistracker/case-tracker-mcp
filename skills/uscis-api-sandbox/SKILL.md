---
name: uscis-api-sandbox
description: Exercise Case Tracker's independent REST API (/v1), zero-auth sandbox fixtures (/v1/sandbox), GraphQL API (/graphql), async refresh jobs (/v1/jobs), and webhooks. Use when integrating Case Tracker programmatically or testing API workflows safely without touching real immigration cases.
---

# Integrate and test the Case Tracker REST & GraphQL APIs

Use Case Tracker's public REST API (`https://uscistracker.co/v1`), GraphQL API (`https://uscistracker.co/graphql`), and zero-auth sandbox (`https://uscistracker.co/v1/sandbox`) to build and verify case-tracking integrations safely.

> **Independent service:** Case Tracker is an independent product operated by Reload Technologies - FZCO. It is not affiliated with USCIS or any U.S. government agency and does not provide legal advice.

## 1. Start in the zero-auth sandbox

Never test with real people's receipt numbers. Exercise your client against the four built-in synthetic fixtures first:

- `EAC9999103403` (Form I-485 — Case Was Received)
- `LIN9999106498` (Form I-765 — Case Is Being Actively Reviewed by USCIS)
- `SRC9999132693` (Form I-130 — Request for Initial Evidence Was Sent)
- `IOE9999103403` (Form N-400 — Case Was Approved)

Endpoints:
- `GET https://uscistracker.co/v1/sandbox` — sandbox overview and capabilities
- `GET https://uscistracker.co/v1/sandbox/receipts` — list all four synthetic cases
- `GET https://uscistracker.co/v1/sandbox/receipts/IOE9999103403` — inspect one synthetic case

## 2. Public reference endpoints (no credentials required)

- `GET /v1/receipts/validate?receiptNumber=IOE0912345678` — validate receipt format and decode service center prefix
- `GET /v1/statuses` and `GET /v1/statuses/{slug}` — reviewed USCIS status explanations with source citations
- `GET /v1/forms` and `GET /v1/approval-times` — supported USCIS forms and historical median approval durations
- `GET /v1/civics/questions?test=2025` — published 2025 and 2008 U.S. citizenship civics study questions
- `GET /v1/news?official=1` — USCIS newsroom alerts and immigration news feed
- `GET /v1/plans` — Free and Premium plan limits
- `POST /graphql` — typed GraphQL API with Relay pagination, typed errors, and sandbox async jobs

## 3. Authenticated access

For user-owned case tracking and alerts, use standard OAuth 2.1 with PKCE (`S256`) discovered via `https://uscistracker.co/.well-known/oauth-authorization-server` or let the user supply their own API key via environment variables (never ask a user to paste secrets into chat). Full authentication details are published at `https://uscistracker.co/auth.md`.

## 4. Handle async jobs, rate limits, and idempotency

- **Async refresh jobs:** `POST /v1/jobs` with `{"type": "cases.refresh"}` returns `202 Accepted`, `Location: /v1/jobs/{id}`, and `Retry-After`. Poll `GET /v1/jobs/{id}` until `status === "completed"`.
- **Idempotency:** Send `Idempotency-Key: <uuid>` on write requests (`POST`, `PATCH`, `DELETE`).
- **Rate limits:** Read `RateLimit-Policy` and `RateLimit` response headers (300 requests/minute) and back off by `Retry-After` on `429`.
- **Errors:** Parse RFC 9457 `application/problem+json` responses using `code` and `hint`.

## 5. Verify webhooks

Webhooks follow Standard Webhooks (`webhook-id`, `webhook-timestamp`, `webhook-signature`). Always verify signatures against the raw request body using `standardwebhooks` and deduplicate deliveries by `webhook-id`.
