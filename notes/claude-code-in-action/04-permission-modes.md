Lesson 4: Permission modes

Link: https://academy.claude.com/courses/claude-code-in-action/permission-modes

I decide once what Claude may run without asking. Shift-tab cycles manual, accept edits, plan and auto. The status bar shows the current mode.

- Manual: reads only, asks for everything else.
- Accept edits: reads, file edits and common file commands run freely. Good when I review afterwards.
- Plan: research and propose, no edits.
- Auto: a separate classifier reviews most actions first. It blocks things like production deploys, force pushes, piping downloads into a shell, sending sensitive data out, destroying existing files.
- Don't ask: anything that would prompt is auto-denied. For CI, scheduled jobs and overnight runs. Start it with claude --permission-mode dontAsk (not in the shift-tab cycle).
- Bypass permissions: skips prompts. Only inside an isolated container or VM.

The classifier checks intent, not correctness. Broken code passes. So pair auto with a stop hook that runs the tests.
