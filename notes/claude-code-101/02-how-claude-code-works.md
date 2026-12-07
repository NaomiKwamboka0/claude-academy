Lesson 2: How Claude Code works

Link: https://academy.claude.com/courses/claude-code-101/how-claude-code-works

The agentic loop
1. I give a prompt.
2. Claude gathers the context it needs. The model answers with text or a tool call that Claude Code runs.
3. It acts, for example edits a file or runs a command.
4. It checks the result against what I asked for.
5. If it is done, it stops and waits. If not, it loops and tries again until the result is complete and checkable.
I can add context, interrupt or steer at any point in the loop.

Context: the window holds the conversation, file contents and command output. When it fills up, Claude Code compacts the conversation by summarising or removing parts.

Tools: most assistants take text in and give text out. Tools (read a file, search the web, run a command) let Claude Code run code to get closer to the goal. It decides when to call one.

Permission modes
- Manual: asks before editing a file or running a shell command, except a built-in set of read-only commands like ls and git status.
- Accept edits: edits files without asking, and common filesystem commands like mkdir, mv and rm run without asking. Other commands still ask.
- Plan mode: reads and explores without editing my source files, then writes a plan before any work.
- Auto mode: no routine prompts, and a classifier in the background checks most actions and blocks ones that are irreversible, destructive or aimed outside my environment. If blocked, Claude finds a safer way or asks.

The starting mode depends on version and settings. Everything is configurable in the settings file. Be careful about skipping permissions, because a mistake is harder to catch.

For Roxan

Her loop should end with a check step too: after acting, verify the result against the ask before saying done.
