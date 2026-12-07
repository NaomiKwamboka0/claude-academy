Lesson 8: The CLAUDE.md file

Link: https://academy.claude.com/courses/claude-code-101/the-claude-md-file

Without written instructions Claude Code starts each session knowing little about the project, re-explores the code and sometimes guesses. CLAUDE.md is a Markdown file in the project root that it reads automatically at the start of every session, like an onboarding script for the codebase. Its contents are added to my prompt. If a project has AGENTS.md and no CLAUDE.md or CLAUDE.local.md at or above the working directory, Claude Code reads AGENTS.md instead.

What goes in: the stack, the commands (dev server, tests, lint) and the code style rules. The lesson's example is a Next.js 15 app with Tailwind and Drizzle, 2-space indentation, named exports, and API routes in app/api/.

Who it is for
- Project-level CLAUDE.md in the repo root, shared with the team and committed to version control.
- User-level CLAUDE.md in my configuration folder, personal, applies to all my projects.

Tips
- Save corrections. If I keep fixing the same thing, ask Claude to add the rule to CLAUDE.md.
- Reference docs with @path, for example "See @README.md". An imported file loads every session, so import only what it always needs.
- Start without one, see where I keep correcting the model, and keep the file small. When ready, /init generates one.

Try it: pick a project with no CLAUDE.md, run /init, cut every line I wouldn't tell a new teammate, add one repeated correction, start a new session and check it followed it.

For Roxan

This is the closest thing to a Bible in Claude Code. Naomi's standing rules (human tone, no em dashes, one-page CVs, no Claude co-author lines, links with claims, calendar kept current) belong in a user-level CLAUDE.md so every session starts with them. Keep it short and only what she has actually had to repeat.
