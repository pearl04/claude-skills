---
description: Analyse any content and surface gaps/opportunities across all projects
---

Analyse content and cross-reference it against all active projects to surface gaps, opportunities, and quick wins.

## Instructions

1. **Ingest content** — `$ARGUMENTS` may contain a URL, file path, or pasted text. Detect which type and follow the matching strategy below. If `$ARGUMENTS` is empty, ask the user for content.

   **Content routing — follow the FIRST match:**

   a. **Pasted text** (no URL or file path detected):
      - Use the text directly as the content to analyse.

   b. **Screenshot or image** (path ends in `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`):
      - Read the file with the Read tool — it supports images via multimodal.
      - Extract and summarise the visible content from the image.

   c. **X / Twitter URL** (contains `x.com/` or `twitter.com/`):
      - Do NOT attempt to fetch. X requires JavaScript and will return an empty shell.
      - Immediately tell the user: "X posts can't be fetched directly. Please either paste the tweet text here, or provide a screenshot path (e.g. `~/Desktop/screenshot.png`)."
      - Wait for their response before continuing.

   d. **YouTube URL** (contains `youtube.com/watch` or `youtu.be/`):
      - Run: `yt-dlp --write-auto-sub --sub-lang en --skip-download --print-to-file "%(subtitles.en.-1.ext)s" /dev/null -o "/tmp/yt-gap-analysis" "URL" 2>/dev/null && cat /tmp/yt-gap-analysis.en.vtt 2>/dev/null || yt-dlp --write-auto-sub --sub-lang en --skip-download -o "/tmp/yt-gap-analysis" "URL" 2>&1`
      - If that works, also grab the title: `yt-dlp --print "%(title)s - %(channel)s" "URL"`
      - If `yt-dlp` is not installed (command not found), tell the user: "YouTube transcripts need yt-dlp. Install it once with `pip install yt-dlp` — it covers 1000+ video sites, not just YouTube." Then wait.
      - If transcript extraction fails for other reasons, try fetching the page with WebFetch as a fallback to at least get the title and description.

   e. **Local file path** (path exists on disk, not an image):
      - Read the file with the Read tool.

   f. **Regular URL** (any other URL):
      - Fetch with WebFetch.
      - **Fallback check:** If the fetched content is mostly empty, contains only JavaScript/CSS, or has no meaningful text, tell the user: "This site didn't return readable content (likely requires JavaScript). Please paste the content or provide a screenshot instead." Then wait.

   g. **Multiple sources:** The user may provide more than one input. Process each using the rules above and combine the extracted content.

2. **Ask for focus (optional):**
   - e.g. "just look at productivity projects" or "focus on AI/automation patterns"
   - Default: all active projects

3. **Ingest and extract key insights** from the content:
   - Core ideas, frameworks, techniques
   - Tools or technologies mentioned
   - Patterns or best practices

4. **Load project context:**
   - Read `~/.claude/project-registry.md` if it exists; otherwise scan `~/projects/` for directories containing a `CLAUDE.md`
   - For each active project (or filtered set):
     - Read its `CLAUDE.md` for purpose and conventions
     - Read its `BACKLOG.md` (if exists) for current feature pipeline
     - Read its `IDEAS.md` (if exists, e.g. ideas project)

5. **Run gap analysis** — for each project, identify:
   - **Applicable insights** — what from the content could improve this project
   - **Missing capabilities** — gaps the content reveals that the project doesn't address
   - **Quick wins** — low-effort, high-impact applications

6. **Present findings** in this format:

```
## Key Insights from [content title/source]
- Insight 1
- Insight 2
- ...

## Gap Analysis by Project

### {Project Name}
**Applicable:** what can be applied and how
**Gaps:** what's missing that the content highlights
**Quick Wins:** low-effort things to try now

### {Project Name 2}
...

## Suggested Actions
1. Action item with project and priority
2. ...
```

7. **Ask:** "Want me to add any of these as features or ideas?"
   - If yes for a specific project's backlog, run the `/add-feature` flow
   - If yes for the ideas registry, add it to your ideas list
   - If the source was an external URL or web search, add: "Tip: run `/security-review` on these recommendations first to validate external tools and links before implementing."
