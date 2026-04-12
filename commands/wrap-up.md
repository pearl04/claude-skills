Review the full conversation transcript from this session and generate a comprehensive project log entry. This is project documentation, not just a developer note — it should give anyone reading it a complete picture of what happened, why, and what it means for the project.

## Output

Prepend (not append) a new entry to `devlog.md` in the project root. If the file doesn't exist, create it with a title line `# Dev Log` before the first entry.

## Entry format

Use this exact structure, but **omit any section that has no content** — do not include empty headings:

```markdown
---
## Session: {{YYYY-MM-DD}}

### Goal
- What we set out to accomplish this session and why (the motivation, not just the task)

### Status
- Where the project stands right now after this session

### Built
- What was actually implemented or shipped this session (include file paths)

### Key Decisions
- Architectural, strategic, or direction decisions made and the reasoning behind them

### Milestones
- Significant achievements or checkpoints reached (e.g., "first deploy", "protocol complete", "repo on GitHub")

### Planned
- What was discussed or planned but not yet built

### Skipped
- Things considered but intentionally dropped (and why)

### Pivots
- Direction changes during the session — what the original plan was, what changed, and why

### Mistakes & Fixes
- Bugs hit, wrong approaches tried, how they were resolved, and what we learned from them

### Learnings
- Technical insights, patterns discovered, things to remember for future work

### Watch Out For
- Gotchas, things that didn't work, risks, or fragile areas to be careful with

### Next Steps
- Concrete items to pick up next session, ordered by priority
---
```

## Rules

- Read the conversation carefully — fill sections from what actually happened, don't ask the user to dictate
- Be specific: include file names, command names, error messages, cost figures where relevant
- Keep bullets concise but informative — one line each, no sub-bullets
- Use today's date for the entry. If multiple sessions on the same day, add a suffix (e.g., `Session: 2026-03-29 (session 2)`)
- If `devlog.md` already exists, prepend the new entry right after the `# Dev Log` title line (newest first)
- Do not modify or remove existing entries
- **No entry limit** — keep all entries forever. This is the project's permanent record.
- Write for project understanding, not just developer reference — someone new to the project should be able to read the devlog and understand the full journey
