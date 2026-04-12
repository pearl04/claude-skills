Review the full conversation transcript from this session and generate a brief context handoff for the next session.

## Output

Prepend a new entry to `SESSION_CONTEXT.md` in the project root. If the file doesn't exist, create it with a title line `# Session Context` before the first entry.

## Entry format

```markdown
---
## {{YYYY-MM-DD}}

**Status:** Where the project stands right now
**Last worked on:** What was done this session (2-3 bullets max)
**Key decisions:** Any architectural or direction decisions made
**Watch out for:** Mistakes made, things that didn't work, gotchas
**Next up:** What to start with next session
---
```

## Rules

- Read the conversation carefully — fill from what actually happened
- Keep the entire entry under 15 lines — this is a handoff note, not a journal
- Use today's date for the entry
- If `SESSION_CONTEXT.md` already exists, prepend the new entry right after the `# Session Context` title line (newest first)
- **Rolling window: keep only the last 5 entries.** After prepending, count entries (delimited by `---` pairs with `## YYYY-MM-DD` headers). If there are more than 5, delete the oldest ones.
- Do not modify existing entries (except pruning old ones beyond the 5-entry limit)
- Omit any field that has no content — don't include empty labels
