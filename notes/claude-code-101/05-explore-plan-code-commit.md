Lesson 5: The explore, plan, code, commit workflow

Link: https://academy.claude.com/courses/claude-code-101/the-explore-plan-code-commit-workflow

The course says to take one thing away: this workflow. Without it people jump straight to "write code" and spend longer correcting course.

Explore and plan (Plan Mode): Claude can't edit files here. It reads, runs shell commands and web searches, and returns a plan. Example prompt: add WebP conversion to the image upload pipeline, figure out where it belongs, whether new dependencies are needed, and the approach. This is the cheapest place to course-correct. I can also run the explore subagent without plan mode to get a summary of a codebase.

Code: accept the plan with one of the "Yes" options, which also sets the permission mode (ask before each edit, or auto mode with the background check, or auto-accept edits if auto isn't available).
- Define success criteria so Claude knows what correct means.
- Add tools. For web UIs, the Claude in Chrome extension lets Claude Code test the UI in a browser tab.
- Include a test suite it can keep running, and make sure the tests are a reliable source of truth so they don't give false passes.
- If Claude hits the same problem again, ask it to save the fix in CLAUDE.md.

Commit: test it myself first. Run a subagent code reviewer, which gives a fresh view without the main agent's bias. Then have Claude write the commit message in my style.

For Roxan

This is the same shape I should use for any big task for Naomi: look around first, make a plan she can correct, do the work against clear success checks, then have something review it before anything is sent or pushed. Her commit rule applies: commit messages in her style, no Claude co-author lines.
