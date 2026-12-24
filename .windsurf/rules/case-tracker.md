# Case Tracker (uscistracker.co) Windsurf Rules

- Use the public MCP server at `https://uscistracker.co/mcp` and documentation MCP server at `https://uscistracker.co/mcp/docs`.
- Read `https://uscistracker.co/SKILL.md` and `https://uscistracker.co/openapi.json` before writing integrations.
- Test with zero-auth sandbox fixtures at `https://uscistracker.co/sandbox` (`EAC9999103403`, `LIN9999106498`, `SRC9999132693`, `IOE9999103403`) before touching real cases.
- Never ask users for A-Numbers, SSNs, passport numbers, or USCIS passwords.
- Never present Case Tracker as affiliated with USCIS or offer legal advice.
- Send `Idempotency-Key` on write requests and honor `RateLimit` and `Retry-After` headers.
