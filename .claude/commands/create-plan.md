# Create Plan

> Create a structured implementation plan before making significant changes.

## Instructions

This command is for **planning**, not implementation. The output is a plan document saved to `plans/`.

### Step 1: Understand the Request

Ask clarifying questions if the request is ambiguous. Understand:
- What is the goal?
- What's the current state?
- What constraints exist?
- What does success look like?

### Step 2: Research

Before planning, understand the relevant context:
- Read `CLAUDE.md` and any relevant context files
- Explore the workspace to understand what exists
- Identify dependencies and connections

### Step 3: Write the Plan

Create a plan file at `plans/YYYY-MM-DD-{descriptive-name}.md` using this structure:

```markdown
# Plan: [Title]

> Created: [date] | Status: Draft

## Overview

[1-2 sentence summary of what this plan accomplishes]

## Current State

[What exists today. What's working, what's not.]

## Proposed Changes

[What will change. Be specific.]

## Design Decisions

[Key choices made and why. Document trade-offs.]

## Steps

1. [ ] Step one — [description]
2. [ ] Step two — [description]
3. [ ] Step three — [description]
...

## Validation

- [ ] [How to verify step X worked]
- [ ] [How to verify step Y worked]

## Success Criteria

- [What "done" looks like]
```

### Step 4: Update Index

Add the new plan to `plans/index.md`.

### Step 5: Confirm

Present the plan to the user for review. Don't start implementing until they approve.
