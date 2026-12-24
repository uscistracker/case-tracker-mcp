# Case Tracker — Claude Code Rules

Case Tracker (https://uscistracker.co) is an independent web application operated by Reload Technologies - FZCO that tracks USCIS case statuses via the official USCIS Case Status API. It is not affiliated with USCIS or the U.S. government and does not provide legal advice.

## Endpoints

- Product MCP server (Streamable HTTP): `https://uscistracker.co/mcp`
- Documentation MCP server (no auth): `https://uscistracker.co/mcp/docs`
- REST API (OpenAPI 3.1): `https://uscistracker.co/openapi.json`
- Zero-auth API sandbox: `https://uscistracker.co/sandbox` (`GET /v1/sandbox`, `GET /v1/sandbox/receipts`)
- Agent onboarding & auth: `https://uscistracker.co/SKILL.md` and `https://uscistracker.co/auth.md`

## Rules for Coding & AI Agents

1. **Never request sensitive identifiers**: Do not ask users for A-Numbers, SSNs, passport numbers, or USCIS passwords. Only a 13-character receipt number (3 letters + 10 digits) is ever used.
2. **Use zero-auth endpoints first**: Receipt validation (`GET /v1/receipts/validate`), status guides (`GET /v1/statuses`), approval times (`GET /v1/approval-times`), civics questions (`GET /v1/civics/questions`), and sandbox fixtures (`GET /v1/sandbox/receipts`) require no credentials.
3. **Test against the sandbox**: Use `EAC9999103403`, `LIN9999106498`, `SRC9999132693`, or `IOE9999103403` before touching real cases.
4. **Never fabricate legal advice or processing predictions**: Return verbatim USCIS status wording, cite official written USCIS notices as authoritative for deadlines, and clarify that median approval times are historical estimates.
5. **Respect idempotency and rate limits**: Send `Idempotency-Key` on write requests and honor `RateLimit` / `Retry-After` headers.
