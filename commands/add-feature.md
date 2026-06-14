---
description: Quick-capture a feature idea for the current project's BACKLOG.md
---

Quick-capture a feature idea for the current project's BACKLOG.md.

## Instructions

1. **Detect project context:**
   - Read the current project's `CLAUDE.md` to understand the project name and purpose
   - If no `CLAUDE.md` exists, use the directory name as the project name and ask the user to describe the project briefly

2. **Ask the user for:**
   - **Title** — short name for the feature
   - **What** — one-liner description

3. **Suggest Impact and Ease scores with reasoning:**
   - **Impact (1-5):** How much does this matter for the project's core purpose? (5 = game-changer, 1 = nice-to-have)
   - **Ease (1-5):** How fast can it be built? (5 = hour, 4 = day, 3 = weekend, 2 = week, 1 = month+)
   - Explain your reasoning briefly based on the project context
   - Ask the user to confirm or adjust the scores

4. **Calculate Score:** Impact x Ease (max 25)

5. **Read or create `BACKLOG.md`:**
   - If `BACKLOG.md` exists, read it and find the highest feature number (look for `### F{N}.` patterns)
   - If it doesn't exist, create it with this header:

```markdown
# Backlog — {project name}

## Up Next
> Prioritized by score (Impact x Ease). Build from top.

## Feature List
```

6. **Append the new feature** to the Feature List section using this exact format:

```
---

### F{N}. {Title}
**Impact:** {1-5}
**Ease:** {1-5}
**Score:** {Impact x Ease}
**Status:** [ ] Idea
**What:** {one-liner}
**Notes:** (none)
```

7. **Rebuild the "Up Next" section:**
   - Include all features with status `[ ] Idea` or `[~] In Progress`
   - Sort by Score descending (highest first)
   - Format: `{rank}. **F{N}. {Title}** — Score: {score} | Impact: {impact} | Ease: {ease}`

8. **Confirm** the feature was added and show the updated Up Next list.
