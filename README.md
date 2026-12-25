# Case Tracker MCP Server & Agent Plugin

[![Case Tracker MCP connector](https://glama.ai/mcp/connectors/co.uscistracker/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/co.uscistracker/mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-uscistracker-case-tracker-mcp-cdc488a4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-uscistracker-case-tracker-mcp-cdc488a4)


Official public repository for the **Case Tracker** Model Context Protocol (MCP) server, Agent Plugin manifest, coding-agent rules, and reusable agent skills for [uscistracker.co](https://uscistracker.co).

Case Tracker is an independent application operated by Reload Technologies - FZCO. It is not affiliated with or endorsed by USCIS or any U.S. government agency, and it does not provide legal advice or predict case decisions.

## Hosted MCP Servers

There is nothing to run locally — connect your MCP client directly over Streamable HTTP:

- **Product MCP Server:** `https://uscistracker.co/mcp` ([Server Card](https://uscistracker.co/mcp/server-card))
- **Documentation MCP Server:** `https://uscistracker.co/mcp/docs` ([Server Card](https://uscistracker.co/mcp/docs/server-card))
- **MCP Registry ID:** [`co.uscistracker/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/co.uscistracker%2Fmcp/versions/latest)
- **Glama Directory:** [Case Tracker MCP Connector](https://glama.ai/mcp/connectors/co.uscistracker/mcp) (browse tools, quality score, and test online with MCP Inspector)
- **Authentication:** Public USCIS reference tools work without credentials. Personal case tracking, alerts, and citizenship test practice use OAuth 2.1 (CIMD / Dynamic Client Registration) or `Authorization: Bearer <API_KEY>` (see [auth.md](https://uscistracker.co/auth.md)).

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http case-tracker https://uscistracker.co/mcp
```

### Codex
```bash
codex mcp add case-tracker --url https://uscistracker.co/mcp
codex mcp login case-tracker
```

### Cursor / Grok Build
Add to `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "case-tracker": {
      "url": "https://uscistracker.co/mcp"
    }
  }
}
```

### VS Code
Run **MCP: Add Server** → **HTTP** → `https://uscistracker.co/mcp`.

### Gemini CLI
```bash
gemini mcp add --transport http case-tracker https://uscistracker.co/mcp
```

## Agent Skills (`skills.sh`)

Install Case Tracker's skills into your coding agent:

```bash
npx skills add uscistracker/case-tracker-mcp
```

Included skills under `skills/`:

| Skill | Purpose |
| --- | --- |
| `get-started` | Set up Case Tracker and start following a first USCIS case |
| `review-cases` | Review all tracked USCIS cases by action needed and recent changes |
| `case-summary` | Write an accurate, audience-tailored case timeline for a lawyer, employer, school, or family |
| `explain-notice` | Explain a USCIS notice, letter, or case status in plain language with official sources |
| `citizenship-test` | Practice official 2025 (128-question) and 2008 (100-question) USCIS civics questions and mock exams |
| `uscis-api-sandbox` | Exercise the REST API (`/v1`), zero-auth sandbox (`/v1/sandbox`), async refresh jobs (`/v1/jobs`), and agent auth (`/auth.md`) |

## REST API & Documentation

- **API Documentation:** https://uscistracker.co/developers
- **MCP Guide:** https://uscistracker.co/developers/mcp
- **OpenAPI 3.1 Spec:** https://uscistracker.co/openapi.json
- **Sandbox (zero-auth):** https://uscistracker.co/v1/sandbox
- **Agent Onboarding (`SKILL.md`):** https://uscistracker.co/SKILL.md
- **Agent Authentication (`auth.md`):** https://uscistracker.co/auth.md
- **TypeScript SDK & CLI:** https://github.com/uscistracker/case-tracker-sdk
- **Support:** support@uscistracker.co

## License

Apache-2.0 — see [LICENSE](./LICENSE).
