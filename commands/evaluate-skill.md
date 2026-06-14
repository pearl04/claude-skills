Evaluate a Claude Code skill against Anthropic's best practices rubric. Based on lessons from Thariq's thread (Anthropic engineer, hundreds of skills in production) and the Claude blog on skill testing.

$ARGUMENTS — path to a skill file/folder, skill name, or "all" to audit entire portfolio

## Step 1: Locate the skill

- If path given: read it directly
- If name given: search `~/.claude/commands/` and `./.claude/commands/` and `./.claude/skills/`
- If "all": glob both locations, evaluate each, then produce a portfolio summary at the end
- If nothing given: list all available skills from both locations, ask which to evaluate

## Step 2: Read the skill

- Read the main `.md` file
- If it's a folder (not just a single .md): list all contents — scripts/, references/, assets/, config.json, hooks, etc.
- Note the line count, file count, and folder structure

## Step 3: Score against rubric

Score each criterion 1-5 with a one-line reasoning. Be honest — inflated scores defeat the purpose.

**Category clarity (1-5)**: Which of these 9 categories does it fit?
- Library/API Reference — how to use a library, CLI, SDK correctly
- Product Verification — test/verify code works (playwright, tmux, assertions)
- Data Fetching & Analysis — connect to data/monitoring stacks
- Business Process & Team Automation — automate repetitive workflows
- Code Scaffolding & Templates — generate framework boilerplate
- Code Quality & Review — enforce code quality, review code
- CI/CD & Deployment — fetch, push, deploy code
- Runbooks — symptom → investigation → structured report
- Infrastructure Operations — routine maintenance, operational procedures

Clean fit into ONE category = 5. Straddles 2+ = 3. Confused/unclear purpose = 1.

**Beyond defaults (1-5)**: Does this skill teach Claude something it wouldn't know from training data? Internal conventions, specific workflows, non-obvious tool usage, domain gotchas = high score. Generic coding advice Claude already knows = low score.

**Gotchas section (1-5)**: Has explicit gotchas, anti-patterns, or failure modes documented? 5 = rich gotchas built from real usage failures. 3 = some warnings but not structured. 1 = none at all. This is the highest-signal content in any skill — score it critically.

**Progressive disclosure (1-5)**: Does it use folder structure (references/, scripts/, assets/) or point to external files for detail? Or is it one giant markdown wall? 5 = well-structured folder with split content. 3 = single file but logically sectioned. 1 = wall of text with no structure.

**Description/trigger field (1-5)**: If the skill has a description in its frontmatter or settings.json, is it optimized for WHEN Claude should invoke it (trigger conditions), not just WHAT it does? 5 = clear trigger with examples. 3 = decent but vague. 1 = missing or just a human summary. N/A if it's a slash command (user-invoked only).

**Flexibility (1-5)**: Does it give Claude context + room to adapt? Or micromanage every step rigidly? 5 = provides info and lets Claude decide how to execute. 3 = structured steps but some flexibility. 1 = rigid script with no room for judgment.

**Setup handling (1-5)**: If the skill needs external config (API keys, paths, user preferences, DB), does it handle missing setup gracefully? 5 = auto-detects and asks user. 3 = assumes setup exists but doesn't crash. 1 = crashes without config. N/A if no external dependencies.

**Idempotency (1-5)**: Can you run it twice safely? No duplicate entries, no corrupted state, no double-posts? 5 = fully safe to re-run. 3 = mostly safe with minor edge cases. 1 = creates duplicates or corrupts state every time.

**Error recovery (1-5)**: What happens when dependencies are missing (no DB, no API key, no data, no network)? 5 = graceful skip with explanation. 3 = partial handling. 1 = crashes or silently produces wrong output.

**Composability (1-5)**: Does it reference/reuse other skills where appropriate? Or duplicate logic that exists in other skills? 5 = clean composition, references other skills by name. 3 = standalone but no duplication. 1 = duplicates logic from other skills. N/A if truly standalone with nothing to compose.

## Step 4: Verdict

Calculate: total score / max possible (50, minus 5 per N/A criterion).

- **>= 70%** — Good skill. Keep it. Note any quick wins for minor improvements.
- **50-69%** — Needs work. List the specific fixes that would push it above 70%.
- **< 50%** — Consider dropping or rewriting from scratch. Explain why.

## Step 5: Improvement suggestions

For each criterion scoring 3 or below, give ONE specific, actionable fix. Not vague advice — a concrete change.

Good: "Add a `## Gotchas` section documenting the 3 screenshot-matching failures you've already encountered"
Good: "Split the 193-line file: move test fixtures to `references/fixtures.md`, stack detection to `references/stacks.md`"
Bad: "Consider adding more error handling" (too vague)
Bad: "The skill could be improved" (says nothing)

## Step 6: Portfolio view (only when $ARGUMENTS is "all")

After evaluating every skill individually, produce:

1. **Summary table**: skill name | location | category | score | verdict
2. **Category coverage**: which of the 9 categories are covered vs missing for your project types
3. **Overlap detection**: flag skills with similar purpose or same category that could be merged
4. **Redundancy check**: flag any skill that mostly restates what Claude already knows
5. **Top 3 recommendations**: most impactful changes across the portfolio (merge X+Y, drop Z, add gotchas to W)

## Rules

- Be brutally honest. The whole point is to catch bad skills before they waste context.
- Do NOT inflate scores to be nice. A skill with no gotchas section gets a 1 on gotchas, period.
- Do NOT suggest adding complexity that violates the "minimum complexity" principle.
- Do NOT auto-fix or edit skills. Report only. You decide what to act on.
- If evaluating "all", keep individual evaluations concise (table + key issues only). Save detail for the portfolio summary.
