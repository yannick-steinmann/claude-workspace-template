# Backup

> Commit all workspace changes and push to GitHub.

## Instructions

1. Run `git status` and `git diff --stat` to see what changed.
2. If there are no changes, say so and stop.
3. Stage all changes: `git add -A`
4. Create a commit with a descriptive message:
   - Format: `Workspace backup — [date]`
   - If the changes have a clear theme, add a brief summary: `Workspace backup — [date] — [summary]`
5. Push to the remote: `git push origin main`
   - If the push fails because no remote is configured, tell the user:
     "No remote configured yet. To set one up:
     1. Create a **private** repository on GitHub
     2. Run: `git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git`
     3. Then run `/backup` again"
6. Confirm success.

## Notes

- This is a convenience command — it's just git add, commit, push
- The commit message doesn't need to be detailed; this is a backup, not a code review
- Never force push unless the user explicitly asks
