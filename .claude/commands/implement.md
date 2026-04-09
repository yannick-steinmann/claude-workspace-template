# Implement

> Execute a plan created by `/create-plan`.

## Instructions

### Phase 1: Understand the Plan

1. If a plan path is provided as an argument, read that file. Otherwise, read `plans/index.md` and ask which plan to implement.
2. Read the full plan.
3. Check for any blockers or prerequisites that aren't met.
4. Confirm with the user before starting: "I'm about to implement [plan name]. [N] steps. Ready?"

### Phase 2: Execute

Follow the plan's steps in order:

- Complete each step fully before moving to the next
- After each step, mark it as done in the plan file (`[x]`)
- If a step is unclear or blocked, stop and ask rather than guessing
- If you discover something that changes the plan, pause and discuss before continuing

### Phase 3: Validate

Run through the plan's validation checklist:
- Verify each validation item
- Note any items that don't pass

### Phase 4: Update Plan Status

1. Update the plan's status from "Draft" to "Implemented"
2. Add implementation notes at the bottom of the plan:

```markdown
## Implementation Notes

- Implemented: [date]
- [Any deviations from the plan and why]
- [Anything discovered during implementation]
```

3. Update `plans/index.md` to reflect the new status.
