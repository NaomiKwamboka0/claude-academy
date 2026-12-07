Lesson 12: Hooks

Link: https://academy.claude.com/courses/claude-code-101/hooks

Hooks run commands at set points in Claude Code's lifecycle. Unlike everything else in the course they are deterministic: they always run. A CLAUDE.md line like "run Prettier after every edit" is followed most of the time, a hook is followed every time. The lesson's rule: if something has to happen every time without fail, don't put it in a prompt, put it in a hook.

Uses: auto-format after edits, log commands for compliance, block dangerous operations (production files, rm -rf, commits to main), notify me when Claude finishes.

How: configured in settings.json with an event, an optional matcher for which tools it applies to, and a command. Common events:
- PreToolUse: before a tool call
- PostToolUse: after a tool call completes
- UserPromptSubmit: when I submit a prompt, before Claude processes it
- Stop: when Claude finishes responding
- Notification: when Claude sends a notification
There are many more (see the hooks reference). /hooks shows a read-only list so I can check a new hook appears.

Example: a PostToolUse hook with matcher "Edit|Write" that runs Prettier on the edited file (needs jq). Edits Claude makes through shell commands like sed don't trigger it.

Blocking with PreToolUse: the hook gets the tool name and input as JSON on stdin. Exit 0 proceeds. Exit 2 blocks, and the stderr message goes back to Claude so it knows why and can adjust. Any other exit code is a non-blocking error shown to me.

Sharing: hooks in .claude/settings.json are project level and can be committed. Use the CLAUDE_PROJECT_DIR environment variable in commands so scripts work from any working directory.

For Roxan (the important one)

Roxan is a hook. She is the UserPromptSubmit kind: she runs on every prompt, picks the skills and announces "Calling Roxan". That is exactly why she works every time, where a line in a prompt would sometimes be missed. This lesson gives her three upgrades to consider:
1. A Stop hook that checks the work before Naomi sees it (rules like no em dashes in anything written for her).
2. A PreToolUse hook that blocks things she never wants, such as adding Claude as a co-author on her commits (exit 2 with a message).
3. A Notification or Stop hook that plays a sound or pop-up on her PC when a task finishes, which matches her wish for pop-ups with sound.
Rule of thumb: rules that must never fail go in hooks, preferences go in CLAUDE.md, repeatable jobs go in skills.
