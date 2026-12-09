Lesson 1: Steering long sessions

Link: https://academy.claude.com/courses/claude-code-in-action/steering-long-sessions

Two habits for long tasks: scope the work first, then steer while it runs.

- Plan mode: Claude researches and hands me a plan without editing files. Read it properly and fix gaps there. It is cheaper than cleaning up a run.
- Compact: /compact summarises and frees space. Add instructions after it, like /compact Focus on the --version flag implementation, so the summary keeps what matters.
- Rewind: every prompt is a checkpoint. Double tap Escape on an empty prompt. Restore code, conversation or both, or summarise from or up to a checkpoint.
- Goal: /goal sets what done looks like and Claude keeps going until a fast evaluator agrees. The evaluator only reads the transcript, so the condition must be provable from output, like tests passing. /goal clear cancels it.
- Loop: /loop runs a prompt on an interval to watch CI or a deploy. Escape stops a self-paced wait. A fixed loop runs until cancelled or 7 days.
- Worktrees: claude --worktree feature-auth gives each parallel session its own file tree. A .worktreeinclude file at the repo root lists git-ignored files (env, local config) to copy into each one.

For Roxan: this is why coding goes plan first. Compact with a focus line, rewind instead of arguing, and write goals a test result can prove.

Quiz: my answers go in this folder once I've done it.
