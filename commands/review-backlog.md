---
description: Triage session for the current project's backlog
---

Run a triage session for the current project's BACKLOG.md.

## Instructions

1. **Read the current project's `BACKLOG.md`.**
   - If it doesn't exist, tell the user: "No BACKLOG.md found. Use `/add-feature` to capture your first feature."
   - If it exists, also read `CLAUDE.md` for project context.

2. **Display features grouped by status:**

   ### Up Next (Idea / In Progress, sorted by score)
   For each: `F{N}. {Title} — Score: {score} | Impact: {impact} | Ease: {ease} | Status: {status}`

   ### Done
   For each: `F{N}. {Title}`

3. **For each non-Done feature, ask:**
   - Should Impact or Ease scores change? (re-score if project context has shifted)
   - Should the status change? (`[ ] Idea` → `[~] In Progress` → `[x] Done`)
   - Should it be removed entirely?

4. **Apply all changes** to BACKLOG.md

5. **Rebuild the "Up Next" section:**
   - Include all features with status `[ ] Idea` or `[~] In Progress`
   - Sort by Score descending (highest first)
   - Format: `{rank}. **F{N}. {Title}** — Score: {score} | Impact: {impact} | Ease: {ease}`

6. **Ask:** "Any new features to add?" — if yes, run the `/add-feature` flow

7. **Show summary** of all changes made during this review.
