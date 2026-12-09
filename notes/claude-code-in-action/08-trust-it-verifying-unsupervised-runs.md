Lesson 8: Trust it, verifying unsupervised runs

Link: https://academy.claude.com/courses/claude-code-in-action/trust-it-verifying-unsupervised-runs

The less I watched, the more I verify.

- Keep unattended runs in auto mode, not bypass. The classifier catches danger, not wrong code.
- Start with the diff, not Claude's summary. A tidy summary can hide a file I didn't expect to change.
- Run /code-review, then read it myself. Plain git diff misses new and staged files, so use git diff with the starting commit, then git status and open the new files. Plan files first, then anything outside the plan.
- Make tests a gate with hooks: a Stop hook that refuses to end on failure, a PostToolUse hook that lints and type checks. Block with JSON and exit 0 on Stop. Leave --bare off, it skips hooks.
- Get a cold second opinion: a fresh session or subagent reviews the changes with no memory of how they were built.
- Check headless runs by their JSON result and exit code.
