Generate a comprehensive documentation brief for the current project. This is full project documentation — not a quick README or dev note. The output should give anyone (new contributor, future you, AI agent) a complete understanding of what the project is, how it works, and how to use/extend it.

## Output

Create or update `PROJECT_DOC.md` in the project root. If the file already exists, ask before overwriting — offer to update specific sections instead.

## Doc Brief Format

Use this exact structure. **Omit any section that genuinely has no content** — but try to fill every section by reading the codebase, package files, and existing docs.

```markdown
# {{Project Name}}

> {{One-line tagline — what this project does in plain English}}

**Status:** {{Active / In Development / Maintenance / Archived}}
**Last Updated:** {{YYYY-MM-DD}}
**Owner:** {{Owner name}}

---

## 1. Overview

### What it is
{{2-3 sentences explaining the project at a high level}}

### Why it exists
{{The problem this solves, the motivation, the user need}}

### Who it's for
{{Target users — even if it's just you}}

---

## 2. Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | {{e.g., Python 3.11, TypeScript}} |
| Framework | {{e.g., FastAPI, Next.js, React Native}} |
| Database | {{e.g., PostgreSQL, SQLite, none}} |
| AI/LLM | {{e.g., Anthropic Claude API}} |
| Hosting | {{e.g., Railway, Vercel, local}} |
| Other | {{Any key libraries/services}} |

---

## 3. Architecture

### High-level flow
{{Describe data/control flow in 3-5 bullets — input → process → output}}

### Key components
- **{{Component 1}}** ({{file path}}) — {{what it does}}
- **{{Component 2}}** ({{file path}}) — {{what it does}}
- **{{Component 3}}** ({{file path}}) — {{what it does}}

### Folder structure
\`\`\`
project-root/
├── {{folder}}/        # {{purpose}}
├── {{folder}}/        # {{purpose}}
└── {{file}}           # {{purpose}}
\`\`\`

---

## 4. Setup & Installation

### Prerequisites
- {{e.g., Python 3.11+, Node 20+, API keys}}

### Install
\`\`\`bash
{{exact commands to clone + install}}
\`\`\`

### Environment variables
| Variable | Purpose | Required |
|----------|---------|----------|
| `{{VAR_NAME}}` | {{what it's for}} | Yes/No |

### Run locally
\`\`\`bash
{{exact command to start dev server / run script}}
\`\`\`

---

## 5. Key Files & References

| File | Purpose |
|------|---------|
| `{{path}}` | {{description}} |
| `{{path}}` | {{description}} |

---

## 6. Conventions & Patterns

{{Coding patterns, naming conventions, architectural choices specific to this project}}

- {{Convention 1}}
- {{Convention 2}}

---

## 7. Common Workflows

### {{Workflow 1: e.g., "Add a new feature"}}
1. {{Step 1}}
2. {{Step 2}}
3. {{Step 3}}

### {{Workflow 2: e.g., "Run tests"}}
1. {{Step 1}}
2. {{Step 2}}

---

## 8. API / Interface (if applicable)

### Endpoints / Functions
| Method/Name | Path/Signature | Description |
|-------------|----------------|-------------|
| `{{GET/POST}}` | `{{/path or function()}}` | {{what it does}} |

### Example usage
\`\`\`{{language}}
{{minimal working example}}
\`\`\`

---

## 9. Known Issues & Gotchas

- {{Thing that's fragile or non-obvious}}
- {{Workaround for known bug}}

---

## 10. Roadmap & Next Steps

- [ ] {{Next planned feature}}
- [ ] {{Known improvement}}

See `BACKLOG.md` for full feature list.

---

## 11. References & Resources

- **Repo:** {{GitHub URL or "local only"}}
- **Live:** {{deployed URL if any}}
- **Related projects:** {{links to related projects}}
- **External docs:** {{API docs, framework docs, articles consulted}}
- **Inspiration:** {{tools/projects this borrows from}}

---

## 12. Change Log

See `devlog.md` for full session-by-session history.

**Major milestones:**
- {{YYYY-MM-DD}}: {{milestone}}
- {{YYYY-MM-DD}}: {{milestone}}
```

## Rules

- **Read the codebase first** — scan `package.json`, `pyproject.toml`, `requirements.txt`, `README.md`, `CLAUDE.md`, top-level files, and main source folders before writing
- **Don't fabricate** — if a section can't be filled from real code/context, omit it rather than guess
- **Be specific with file paths** — every component reference should include the actual file path (e.g., `src/api/routes.py:42`)
- **Use today's date** for "Last Updated"
- **Keep it scannable** — tables and bullets over paragraphs
- **No fluff** — every line should add information
- **Match a concise, direct style** — concise, direct, no filler

## Reference Material to Pull From

When writing, prioritize information from these sources (in order):
1. `CLAUDE.md` — project-specific instructions
2. `package.json` / `pyproject.toml` / `requirements.txt` — dependencies
3. `README.md` — existing public-facing docs
4. `devlog.md` — session history
5. `BACKLOG.md` — planned features
6. Source code structure — folder layout, main entry files
7. Conversation history — recent decisions and context

## When to Use

- Setting up a new project (initial doc creation)
- Onboarding a contributor or AI agent
- Before a major refactor (snapshot current state)
- Quarterly project audit
- Before archiving a project (final documentation)
