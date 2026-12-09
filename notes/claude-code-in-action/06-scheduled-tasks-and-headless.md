Lesson 6: Scheduled tasks and headless

Link: https://academy.claude.com/courses/claude-code-in-action/routines-and-headless

Once a task works, stop doing it by hand. A spectrum from least to most control.

- Cloud scheduled task: a prompt, a repo and connectors, run on Anthropic's servers. Triggers: cron, an HTTP POST, or a GitHub event. Make it at claude.ai/code/routines or with /schedule in Claude Code.
- Limits: research preview, runs at most hourly, starts from a fresh clone of the default branch and pushes to a claude/ branch.
- Headless: claude -p "..." runs once with no UI and pipes like a shell tool (git diff | claude -p "summarize").
- Structured output: --output-format json with --json-schema, then read structured_output with jq.
- Multi-step: save the JSON, then --resume the session_id in a second call.
- --bare skips hooks, skills, plugins, MCP and CLAUDE.md for steadier CI. It needs ANTHROPIC_API_KEY.
- Agent SDK: the same engine inside my own TypeScript or Python app.

Start with cloud scheduled tasks and go down only when I need more control.
