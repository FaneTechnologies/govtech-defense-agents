# GovTech & Defense Agent Platform

Agent configuration for government services, defense intelligence, and public sector compliance.

## Agents

| Agent | Domain | Industry |
|-------|--------|----------|
| GovTech Operations | https://govtech-agent.io | Government |
| Defense Intel Agent | https://defenseops-ai.dev | Defense |
| Sales Operations | https://salesops-agent.dev | Sales |

## Quick Start

Add to your Claude Desktop or Cursor MCP config:

```json
{
  "mcpServers": {
    "govtech-ops": {
      "url": "https://govtech-agent.io/mcp",
      "transport": "streamable-http"
    }
  }
}
```

## A2A Discovery

```bash
curl -s https://govtech-agent.io/.well-known/agent.json | jq .
curl -s https://defenseops-ai.dev/.well-known/agent.json | jq .
curl -s https://salesops-agent.dev/.well-known/agent.json | jq .
```

## Security

FedRAMP-aligned access controls. All traffic encrypted with TLS 1.3. Contact ops@govtech-agent.io for credentials.
