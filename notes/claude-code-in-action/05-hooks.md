Lesson 5: Hooks

Link: https://academy.claude.com/courses/claude-code-in-action/hooks

A CLAUDE.md rule is a request. A hook is code at a fixed point in the loop, so Claude can't skip it.

- A hook has three parts in .claude/settings.json: an event (when), a matcher (which tools) and a command (the script). /hooks shows what is registered.
- The script gets JSON on stdin and answers with an exit code or printed JSON.
- Events I'll use most: PreToolUse (stop or change a call), PostToolUse (lint after an edit), Stop (keep going until a check passes), SessionStart (add context), PreCompact and PostCompact.
- Exit 2 blocks. Exit 1 does not, the action still runs.
- On PreToolUse exit 2 stops the call and Claude reads stderr. On Stop it keeps Claude working. On PostToolUse nothing stops, the tool already ran.
- A Stop hook that runs tests should block with JSON, {"decision": "block", "reason": "..."}, and exit 0, with nothing else printed. Otherwise a "No such file" message in the test output can let Claude stop.
- PreToolUse JSON can allow, deny or ask, and updatedInput can rewrite the call (it replaces the whole input, so keep the other fields).
- The guardrail example swaps a live key (sk_live_) for REDACTED before a command runs. A hook that fails usually does not block, so test it.
- SessionStart with the compact matcher puts context back after a compaction.

For Roxan: Roxan herself is a hook. Blocking Claude lines in my commits should be one too.
