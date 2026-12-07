Lesson 7: Code review

Link: https://academy.claude.com/courses/claude-code-101/code-review

Claude's summary can be true and still leave out changes I'd want to know about, and the session that wrote the code is a poor judge of it. So check twice: read the diff myself, then get a review from a clean context.

1. Read the diff with /diff. Look every time for:
- changes I didn't ask for (an edited config value, a rewritten helper)
- tests that got weaker because they were skipped, deleted or loosened until they passed
- new packages and hard-coded values, like a key written into the code
New files not yet added to git show as untracked without their lines, so open them in an editor.

2. Undo a wrong change with /rewind, or press Esc twice on an empty prompt, pick the prompt and choose "Restore code and conversation". It rolls back files Claude edited with its file tools, plus later shell changes to those files. It does not roll back files changed only by shell commands, such as a package install.

3. Second opinion with /code-review. It starts from a clean context, reports findings and edits nothing unless I ask. It runs in the background for seconds to minutes and counts toward usage, so save it for changes that deserve it. Plain words also work: "Review the changes you just made. Report problems; don't fix anything yet."

Sort each finding into three piles: fix now (real and it matters), ask why (I can't confirm it; quote the finding back and have Claude check again), leave it (real but small, batch for later). When asking for a fix, ask for evidence: "restore the original assertion, run the tests and show me the output". If a fix grows big, review again.

Do both checks when a change is big, risky or about to be shared. A one-line change may only need a glance at the diff. If the reviewer keeps flagging the same issue, write a rule in CLAUDE.md.

For Roxan

Before telling Naomi "done", read what actually changed, not only my own summary. Watch for weakened checks, extra things I touched, and new things I added.
