# AgentTrustLabs Daily MCP Schema Drift & Trust Grade Alert (`workflows/agenttrustlabs-mcp-drift-alert.n8n.json`)

Daily **n8n** security monitoring workflow powered by **[AgentTrustLabs](https://agenttrustlabs.com)** (auditing 667+ public Model Context Protocol servers with SHA-256 schema drift checks and DigiCert RFC 3161 Merkle timestamps).

## Environment Variables
- `MCP_SERVER_SLUG`: Target MCP server slug on AgentTrustLabs (e.g. `agenttrustlabs-com-mcp`, `aiact-bigde-live-mcp`, `github-mcp`).
- `SLACK_WEBHOOK_URL`: Slack incoming webhook URL for security alerts.
- `TELEGRAM_BOT_TOKEN` & `TELEGRAM_CHAT_ID`: Optional Telegram alert destination.

## Related Endpoints
- Live MCP Registry & Trust Scores: [https://agenttrustlabs.com](https://agenttrustlabs.com)
- GitHub Action SARIF Gate & OpenAPI Docs: [https://agenttrustlabs.com/docs](https://agenttrustlabs.com/docs)
-MCP Rug-Pull & Tool-Poisoning Scanner: [https://rugpull.bigde.live](https://rugpull.bigde.live)
