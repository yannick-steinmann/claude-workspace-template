# MCP Server Overview

> MCP (Model Context Protocol) lets Claude connect to external tools — reading and writing data in systems like Jira, Slack, Google Workspace, Salesforce, databases, and more.

---

## What MCP Does

MCP servers give Claude direct access to your tools. Instead of copying data between systems, Claude can:

- Read your Jira tickets and update their status
- Search your Slack messages for context
- Pull metrics from your analytics tools
- Read and write Google Docs, Sheets, and Calendar
- Query your database directly
- And much more — the ecosystem is growing fast

## How to Add MCP Servers

1. **Find a server** at the [MCP server directory](https://github.com/modelcontextprotocol/servers) or [Smithery](https://smithery.ai/)
2. **Install it** — Claude Code can help you configure MCP servers. Just ask: "Can you help me set up an MCP server for [tool]?"
3. **Create a playbook** at `reference/mcp/{server-name}.md` using the template below

## Configuration

MCP servers are configured in two places:

- **`~/.claude.json`** — User-level servers (available in all workspaces)
- **`.mcp.json`** (in workspace root) — Workspace-specific servers

Claude Code manages these files for you. You can also use the `/mcp` command in Claude Code to manage connections.

## Playbooks

Playbooks are a self-improving knowledge base for each MCP server. The idea: document what you learn about each tool so Claude uses it more effectively over time.

After using an MCP tool and learning something new (efficient query patterns, gotchas, mistakes to avoid), update the relevant playbook. If no playbook exists yet, create one from `_template.md`.

## Common MCP Servers

| Server | What it does |
|--------|-------------|
| Google Workspace | Gmail, Calendar, Docs, Sheets, Drive, Chat |
| Atlassian | Jira, Confluence |
| Slack | Read/search/send messages |
| GitHub | Issues, PRs, repos |
| Salesforce | CRM data, SOQL queries, metadata |
| Looker | Analytics queries, dashboards |
| Linear | Issue tracking |
| Notion | Pages, databases |

See the [full directory](https://github.com/modelcontextprotocol/servers) for all available servers.
