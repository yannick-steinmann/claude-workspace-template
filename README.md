# Claude Workspace Template

A starter template for building a persistent, compounding workspace with [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Why This Exists

Most people use AI assistants as stateless tools — every conversation starts from zero. This workspace flips that: it gives Claude a structured memory of who you are, what you're working on, and what you've learned together. Each session builds on the last.

The template is deliberately minimal. It's a starting point — a set of conventions and commands that you fill with your own context and extend with your own workflows. Clone it, make it yours, and let it grow with you.

### How it works

- **`CLAUDE.md`** tells Claude how the workspace is structured. It's loaded automatically at every session start.
- **`context/`** holds five markdown files that describe who you are, your organization, your priorities, your current state, and this week's tasks. Claude reads these to understand your world and helps you keep them current.
- **Commands** (`/prime`, `/wrap`, `/setup`, etc.) handle the session lifecycle — loading context, capturing learnings, syncing tasks.
- **`plans/`, `outputs/`, `projects/`** are where the work lives. Plans, deliverables, project notes — indexed and easy to find.

### Why this works

- **No cold starts.** `/prime` loads your full context in seconds. Claude knows your role, your priorities, your team — without you repeating it.
- **Sessions compound.** `/wrap` captures what you learned, updates your weekly tasks, and syncs indexes. Next session picks up where you left off.
- **Your context, your control.** Everything is plain markdown files in a git repo. No vendor lock-in, no databases, no magic. You can read, edit, and version everything.
- **You decide what matters.** The template gives you the structure. You fill it with the context that's relevant to your work. Claude does the bookkeeping.

## Who This Is For

Anyone using Claude Code who wants their AI assistant to have persistent context about their work. You don't need to be a developer — if you can open a terminal and type commands, this will work for you.

This template is deliberately generic. It works for product managers, founders, consultants, operations leads, agency owners, freelancers — anyone with ongoing work that benefits from continuity.

## Quick Start

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- A GitHub account (for backup — optional but recommended)

### Setup

```bash
# 1. Clone this template
git clone https://github.com/yannick-steinmann/claude-workspace-template.git my-workspace
cd my-workspace

# 2. Remove the template's git history and start fresh
rm -rf .git
git init

# 3. Launch Claude Code
claude

# 4. Run the onboarding wizard — it'll ask you a few questions and fill your context files
/setup
```

That's it. After `/setup` completes, your workspace is personalized and ready. Every future session starts with `/prime`.

### Daily workflow

```
/prime          # Start of session — loads your context
... work ...    # Ask questions, create plans, draft documents, think through problems
/wrap           # End of session — captures learnings, syncs weekly tasks
```

## What's Inside

### Commands

| Command | What it does |
|---------|-------------|
| `/setup` | Interactive onboarding — fills your context files through conversation |
| `/prime` | Session start — loads context, summarizes understanding, confirms readiness |
| `/wrap` | Session end — reflection, learning capture, weekly task sync, index updates |
| `/create-plan` | Create a structured implementation plan before making changes |
| `/implement` | Execute a plan step-by-step |
| `/backup` | Commit everything and push to your private GitHub remote |

### Context files

| File | What it captures |
|------|-----------------|
| `context/personal-info.md` | Your role, domain, team, collaborators, how you work |
| `context/business-info.md` | Your organization, products, market, tech stack |
| `context/strategy.md` | Current priorities, success criteria, key decisions |
| `context/current-data.md` | Delivery state, risks, blockers, recent decisions |
| `context/weekly.md` | This week's focus, tasks, and decisions needed |

### Directory structure

```
my-workspace/
├── CLAUDE.md                  # Workspace instructions (auto-loaded by Claude)
├── .claude/commands/          # Slash commands
│   ├── setup.md               # /setup — interactive onboarding
│   ├── prime.md               # /prime — session start
│   ├── wrap.md                # /wrap — session end
│   ├── create-plan.md         # /create-plan — planning
│   ├── implement.md           # /implement — execution
│   └── backup.md              # /backup — git backup
├── context/                   # Your persistent context
├── demo/                      # Example context files (fictional company)
├── plans/                     # Implementation plans
├── outputs/                   # Deliverables and work products
├── projects/                  # Project-specific context
├── meetings/                  # Meeting notes
└── reference/                 # Templates, MCP playbooks, guides
    └── mcp/                   # MCP server playbooks (self-improving)
```

## Extending Your Workspace

### Adding MCP servers

[MCP (Model Context Protocol)](https://modelcontextprotocol.io/) lets Claude connect to external tools — Jira, Slack, Google Workspace, Salesforce, databases, and more. To add an MCP server:

1. Find a server at the [MCP server directory](https://github.com/modelcontextprotocol/servers)
2. Add it to your `.mcp.json` (Claude Code manages this for you — just ask)
3. Create a playbook at `reference/mcp/{server-name}.md` using the template at `reference/mcp/_template.md`

Playbooks are a self-improving knowledge base: document what you learn about each tool so Claude uses them more effectively over time.

### Adding custom commands

Create a markdown file in `.claude/commands/` and it becomes a slash command. For example, `.claude/commands/standup.md` becomes `/standup`. See the existing commands for the pattern.

### Adding domain-specific skills

Claude Code supports skills (`.claude/skills/`) for specialized, reusable capabilities. Think of them as expert playbooks — "how to review a PR", "how to analyze survey data", "how to write a brief". Create a `SKILL.md` file in `.claude/skills/{skill-name}/` following the [Claude Code docs](https://docs.anthropic.com/en/docs/claude-code).

## The Demo

The `demo/` folder contains filled-in context files for a fictional design agency. Browse these to see what good context looks like before running `/setup` for your own workspace. The demo persona is a small agency owner — but the structure works for any role or organization size.

## Tips

- **Start small.** Fill `personal-info.md` and `strategy.md` first. The other files can grow organically.
- **Keep context honest.** Outdated context is worse than no context. When priorities shift, update `strategy.md`. When the week changes, update `weekly.md`.
- **Let Claude maintain it.** The `/wrap` command helps keep things current. You focus on decisions; Claude handles the bookkeeping.
- **Back up regularly.** `/backup` commits and pushes everything. Your workspace is a git repo — you get full version history for free.
- **Make it yours.** Add commands for your recurring workflows. Connect MCP servers for your tools. This template is a starting point, not a ceiling.

## License

MIT
