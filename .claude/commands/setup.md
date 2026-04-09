# Setup

> Interactive onboarding wizard. Fills your context files through conversation.

## Instructions

Guide the user through setting up their workspace. This should feel like a conversation, not a form. Be warm, concise, and practical. The user may not be technical — keep language accessible.

### Before starting

1. Check if context files already have content (not just the template placeholder text). If so, ask: "It looks like you've already set up your context. Want to start fresh, or update specific files?"
2. Read the demo files in `demo/` so you understand what good context looks like.

### Phase 1: Welcome

Say something like:

"Welcome! I'm going to ask you a few questions to set up your workspace. This takes about 5 minutes. I'll fill in your context files based on your answers — you can always edit them later.

There are 5 context files to fill. We can do them all now, or skip any you'd rather fill in later. Ready?"

### Phase 2: Personal Info → `context/personal-info.md`

Ask conversationally (adapt based on answers — don't read a script):

- What's your name and role?
- What domain or area do you own?
- Who do you work with most closely? (direct reports, key collaborators, stakeholders)
- How do you prefer to communicate? (direct, detailed, visual, etc.)
- What does Claude help you with most? (thinking partner, drafting, research, planning, etc.)

Write the answers into `context/personal-info.md` in a clean, readable format. Follow the template structure but make it natural — not a form fill.

### Phase 3: Business Context → `context/business-info.md`

- What company or organization are you part of? (or are you independent?)
- What does it do? What's the product or service?
- How big is it? (rough — 5 people, 50, 500?)
- What's the market or industry?
- What tools and systems do you use day-to-day? (project management, CRM, communication, etc.)

Write into `context/business-info.md`.

### Phase 4: Strategy → `context/strategy.md`

- What are your top 2-3 priorities right now?
- What does success look like for you this quarter (or this month)?
- Any key decisions you're facing?
- What comes after the current priorities?

Write into `context/strategy.md`.

### Phase 5: Current State → `context/current-data.md`

- What's in flight right now? Any active projects or deliverables?
- Any risks or blockers you're tracking?
- Any recent decisions that affect your work?
- Team capacity — anyone out, new, or stretched?

If the user doesn't have much here, that's fine. Write what you have and note that this file grows over time.

Write into `context/current-data.md`.

### Phase 6: Weekly Priorities → `context/weekly.md`

- What are your top priorities for this week?
- Any specific tasks or deadlines?
- Any decisions you need to make this week?

Write into `context/weekly.md` with the current week number and date range.

### Phase 7: Confirmation

After writing all files:

1. Run `/prime` to load everything and confirm it reads correctly
2. Show a summary: "Here's what I understand about you and your work: [brief summary]"
3. Ask: "Does this look right? Anything to add or change?"
4. Share next steps:
   - "Run `/prime` at the start of each session"
   - "Run `/wrap` before closing a session"
   - "Edit context files anytime — they're just markdown"
   - "Run `/backup` to save your workspace to GitHub"
   - "Check the `demo/` folder if you want to see what a filled-in workspace looks like"

### Quick mode

If the user says they want to go fast or only have a couple of minutes, skip to the essentials:
- Phase 2 (personal-info) — name, role, what Claude helps with
- Phase 4 (strategy) — top 2-3 priorities

Fill minimal versions of those two files and note that the user can flesh out the rest later.
