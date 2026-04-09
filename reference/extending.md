# Extending Your Workspace

> How to add custom commands, skills, and integrations.

---

## Adding Commands

Any markdown file in `.claude/commands/` becomes a slash command. The filename (without `.md`) is the command name.

**Example:** Create `.claude/commands/standup.md` and it becomes `/standup`.

### Command structure

Commands are markdown files with instructions for Claude. They typically include:

- **A heading** — the command name
- **A description** — what the command does (in a blockquote)
- **Instructions** — what Claude should do when the command is run

Look at the existing commands (`prime.md`, `wrap.md`, etc.) for the pattern.

### Ideas for custom commands

- `/standup` — Generate a standup update from recent work
- `/weekly-review` — Summarize the week's accomplishments and plan next week
- `/draft-email [topic]` — Draft a professional email
- `/research [topic]` — Deep-dive research on a topic with sources
- `/meeting-prep [meeting]` — Prepare for a specific meeting with agenda and talking points

## Adding Skills

Skills are reusable capabilities that live in `.claude/skills/{skill-name}/SKILL.md`. They're more structured than commands — think of them as expert playbooks for specific tasks.

**Example:** `.claude/skills/proposal-writer/SKILL.md` could define how to write client proposals in your style.

See the [Claude Code docs](https://docs.anthropic.com/en/docs/claude-code) for the full skill format.

## Adding MCP Servers

See `reference/mcp/overview.md` for how to connect external tools via MCP.

## Modifying CLAUDE.md

When you add new commands, directories, or workflows, update `CLAUDE.md` to document them. This file is loaded at every session start — it's the source of truth for how the workspace works.

## Tips

- **Start with commands.** They're the easiest to create and the most immediately useful.
- **Document as you go.** When you discover a useful pattern, save it as a command or add it to a playbook.
- **Keep it simple.** A 10-line command that does one thing well is better than a 100-line command that tries to do everything.
