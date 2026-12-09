Lesson 2: Writing a CLAUDE.md that Claude actually follows

Link: https://academy.claude.com/courses/claude-code-in-action/a-claude-md-that-follows

CLAUDE.md is guidance, not enforcement. Every line competes with every other line, so the longer the file, the less of it Claude follows. Keep it lean.

- Hard rules go in a pre-tool-use hook, not CLAUDE.md. A hook runs before an action and can block it. "Never push to main" is a hook.
- Four locations, all loaded together at launch: managed policy (org), user (~/.claude/CLAUDE.md), project (shared in the repo), local (CLAUDE.local.md, this repo only, add to .gitignore).
- Imports like @.claude/conventions/testing.md only tidy the file. Everything still loads up front, so they don't save context.
- Be specific and checkable: "Put new API routes in src/api/handlers, one per file", not "follow best practices".
- Name the replacement: "Use named exports, not default exports".
- Word it plainly. IMPORTANT and YOU MUST make Claude over-apply a rule. If it can't bend, make it a hook. If it gets lost, shorten the file.
- Treat each miss as a bug report on the file. Tell Claude "add that to the CLAUDE.md".
- If I can't justify a line, delete it.

For Roxan: my rule about no Claude lines in commits is a hard line, so it should be a hook, not a sentence.
