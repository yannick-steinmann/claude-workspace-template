# CLAUDE.md

This file is automatically loaded at the start of every Claude Code session. It tells Claude how this workspace works.

---

## What This Is

This is a **Claude Workspace** — a structured environment for working with Claude Code across sessions. Instead of starting from scratch every time, Claude reads your context files to understand who you are, what you're working on, and what matters right now.

The key idea: **sessions compound.** Each session builds on what came before through persistent context files, structured plans, and captured learnings.

---

## Workspace Structure

```
.
├── CLAUDE.md              # This file — always loaded, always current
├── .claude/
│   └── commands/          # Slash commands (/prime, /wrap, /setup, etc.)
├── context/               # Your persistent context — the core of the workspace
│   ├── personal-info.md   # Your role, domain, team, preferences
│   ├── business-info.md   # Your organization, products, market
│   ├── strategy.md        # Current priorities and success criteria
│   ├── current-data.md    # Delivery state, risks, recent decisions
│   └── weekly.md          # This week's focus, tasks, decisions
├── demo/                  # Example context files (for reference)
├── plans/                 # Implementation plans (has index.md)
├── outputs/               # Deliverables and work products (has index.md)
├── projects/              # Project-specific context (has index.md)
├── meetings/              # Meeting notes
└── reference/             # Templates, MCP playbooks, guides
    └── mcp/               # MCP server playbooks
```

| Directory | Purpose |
|-----------|---------|
| `context/` | Who you are, what you're working on, what matters now. Read by `/prime` every session. This is the "wiki" — the persistent, compounding knowledge base. |
| `plans/` | Implementation plans created via `/create-plan`. Executed via `/implement`. Has `index.md`. |
| `outputs/` | Deliverables, analyses, reports, and work products. Has `index.md`. |
| `projects/` | Project-specific context files. Loaded on demand when working on a specific project. Has `index.md`. |
| `meetings/` | Meeting notes — added manually or synced via MCP. |
| `reference/` | Reusable templates, MCP playbooks, and guides. |
| `demo/` | Filled-in example context files. Browse these to understand what good context looks like. |

---

## Commands

| Command | Purpose |
|---------|---------|
| `/setup` | Interactive onboarding — fills your context files through conversation |
| `/prime` | Session start — load context, summarize understanding, confirm readiness |
| `/wrap` | Session end — reflection, learning capture, weekly task sync, index updates |
| `/create-plan` | Create a structured implementation plan before significant changes |
| `/implement` | Execute a plan step-by-step |
| `/backup` | Commit all changes and push to your GitHub remote |

---

## Session Workflow

1. **Start**: Run `/prime` to load context
2. **Work**: Use commands, ask questions, create plans, draft documents
3. **Plan**: Use `/create-plan` before significant workspace changes
4. **Execute**: Use `/implement` to execute plans
5. **Close**: Run `/wrap` before ending — captures learnings, syncs weekly tasks, updates indexes

---

## MCP Tool Playbooks

If you connect MCP servers (Jira, Slack, Google Workspace, etc.), maintain playbooks at `reference/mcp/{server-name}.md`. These are a self-improving knowledge base:

- Before using an MCP tool, check if a playbook exists and read it
- After learning something new (efficient patterns, gotchas, mistakes), update the playbook
- If no playbook exists yet, create one from the template at `reference/mcp/_template.md`

---

## Maintaining This File

**Whenever you make structural changes to the workspace, check if CLAUDE.md needs updating.**

After any change — adding commands, modifying structure, adding new directories — ask:

1. Does this change add new functionality?
2. Does it modify the workspace structure documented above?
3. Should a new command be listed?

If yes, update the relevant sections. This file must always reflect the current state of the workspace.

---

## Notes

- Keep context files concise but sufficient — enough for Claude to understand your world, not an exhaustive wiki
- Plans live in `plans/` with dated filenames (e.g., `2026-04-10-website-redesign.md`)
- Outputs are organized by type/purpose in `outputs/`
- Reference materials go in `reference/` for reuse across sessions
