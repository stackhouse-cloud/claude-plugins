# Uptacular Plugin for Claude

Connect Claude Code to [Uptacular](https://www.uptacular.cloud) to manage status pages, components, and monitors, see what is failing, and open, publish, update, and resolve incidents over MCP.

## What's included

- **MCP server (`.mcp.json`)**: Connects over Streamable HTTP to `https://www.uptacular.cloud/v1/mcp` with OAuth 2.1 browser sign-in (PKCE + Dynamic Client Registration).
- **Skill (`skills/uptacular/SKILL.md`, `/uptacular:uptacular`)**: Guides Claude on session bootstrap (`uptacular_context`), page and monitor setup, incident drafts, and untrusted-content safety.

## Setup

```sh
claude plugin marketplace add stackhouse-cloud/claude-plugins
claude plugin install uptacular@stackhouse
```

On first use (or via `/mcp` inside a Claude Code session), your browser opens Uptacular to sign in and approve access. Choose **Full access** or **Read-only** on the consent screen.

> **Managing access:** Disconnect the app anytime on the Uptacular **API keys** page.

## Headless agents

An agent that can't open a browser uses an API key instead (`Authorization: Bearer upt_...`). See the Uptacular MCP docs for that path.
