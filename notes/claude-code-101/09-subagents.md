Lesson 9: Subagents

Link: https://academy.claude.com/courses/claude-code-101/subagents

Claude can hand work to subagents that run in parallel, each in its own separate context window. Exploring a codebase or researching on the web fills the main context with things that aren't relevant to the feature. A subagent does the exploring, then returns only a summary, so I get the answer without the whole journey cluttering the main context.

Making one: subagents are Markdown files with YAML frontmatter. Let Claude write it, for example: "Create a code-reviewer subagent in .claude/agents/ that reviews code for bugs and readability. Make it read-only." In .claude/agents/ it works in this project, in ~/.claude/agents/ it works in all projects. If the folder didn't exist when the session started, restart Claude Code. Claude writes the name, description and prompt, and the description tells Claude when to call it.

Extras
- Persistent memory so the subagent keeps what it learned across conversations.
- Preloaded skills through a skills key. Unlike skills in the main chat, the whole skill is loaded into the subagent's context.

Deeper course: Introduction to subagents (on my list).

For Roxan

A good pattern for her: a read-only reviewer subagent that checks a CV or email against Naomi's rules before it is shown, and a lookup subagent for the SkyCastle Slack read that returns only a short summary.
