# Case Tracker — Instructions for AI Coding Agents (AGENTS.md)

Use these instructions whenever integrating with [Case Tracker](https://uscistracker.co) via its hosted MCP servers, REST API (`/v1`), TypeScript SDK, or CLI.

## Discovery Entry Points

- **Hosted Product MCP:** `https://uscistracker.co/mcp` (Streamable HTTP; server card at `https://uscistracker.co/mcp/server-card`)
- **Hosted Docs MCP:** `https://uscistracker.co/mcp/docs` (public, no auth)
- **OpenAPI 3.1 Spec:** `https://uscistracker.co/openapi.json`
- **Public Sandbox (no auth):** `GET https://uscistracker.co/v1/sandbox` and `GET https://uscistracker.co/v1/sandbox/receipts`
- **Agent Skill:** `https://uscistracker.co/SKILL.md`
- **Authentication Guide:** `https://uscistracker.co/auth.md`
- **A2A Agent Card:** `https://uscistracker.co/.well-known/agent-card.json`
- **AI Catalog:** `https://uscistracker.co/.well-known/ai-catalog.json`

## Core Integration Rules

1. **Use `/v1/*`, never `/api/*`.** `/api/*` is private to the web and mobile apps. All public REST integrations belong on `/v1/*` with `Authorization: Bearer <token>` or `X-API-Key: <key>`.
2. **Test in Sandbox first.** Use the four synthetic test receipt numbers (`EAC9999103403`, `LIN9999106498`, `SRC9999132693`, `IOE9999103403`) via `GET /v1/sandbox/receipts/{receiptNumber}` or inside any account without contacting USCIS.
3. **Never guess or brute-force receipt numbers.** Only submit receipt numbers printed on the user's official USCIS notice (Form I-797C) with the applicant's permission. Receipt numbers containing an asterisk (`*`) are not supported by the USCIS Case Status API — direct users to `https://www.uscis.gov/casestatus`.
4. **Respect rate limits and idempotency.**
   - Read `RateLimit-Policy`, `RateLimit`, and `Retry-After` headers (300 requests/minute per account/client or per anonymous address).
   - Send a unique `Idempotency-Key` header on mutating requests (`POST`, `PATCH`, `DELETE`) so retries never duplicate actions.
   - For bulk case refreshes, call `POST /v1/jobs` (`202 Accepted` with `Location` and `Retry-After`) and poll `GET /v1/jobs/{id}` until `status` is `completed`.
5. **Handle errors via RFC 9457 `application/problem+json`.** Match programmatically on `code` (never on prose), and surface `hint` to guide recovery.
6. **Verify webhook signatures.** Webhooks follow the Standard Webhooks specification (`webhook-id`, `webhook-timestamp`, `webhook-signature`). Verify with the `standardwebhooks` library using the raw request body before processing events, and deduplicate on `webhook-id`.
7. **Keep private data private.** Never ask users for A-Numbers, Social Security numbers, passport numbers, or USCIS passwords. Never ask users to paste sign-in codes or API keys into chat.
8. **Respect legal and domain boundaries.** Case Tracker is independent of USCIS and does not provide legal advice, file forms, or predict approval outcomes or dates. Always defer to official written USCIS notices for deadlines and required evidence.
9. **Do not stretch status guides.** Case Tracker publishes reviewed guides for five specific statuses (`case-was-received`, `case-is-being-actively-reviewed`, `request-for-initial-evidence`, `fingerprints-were-taken`, `case-was-approved`). When `get_status_guide` or `GET /v1/statuses?q=...` returns no match, do not substitute another status's guide.
