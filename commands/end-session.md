Run session-end skills in sequence, then offer a GitHub push:

1. First, run `/session-context` — prepend a brief handoff note to SESSION_CONTEXT.md
2. Then, run `/wrap-up` — prepend a detailed session log to devlog.md
3. After both complete, ask the user: "Want to push this to GitHub?"
   - If **yes**: commit changes, run the privacy scan, and push. Always push to a **private** repo unless the user explicitly says public. If no remote exists, create one with `gh repo create --private`.
   - If **no**: done — no commit or push.

Do NOT ask for confirmation between steps 1 and 2. Run both back-to-back automatically. Only ask at step 3.
