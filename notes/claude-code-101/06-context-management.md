Lesson 6: Context management

Link: https://academy.claude.com/courses/claude-code-101/context-management

Context is Claude's working memory. Every file it reads, command it runs and message I send takes space. When it nears the limit, the window is compacted automatically: key details are summarised and old tool results dropped, which can lose details.

Commands
- /compact: compact everything so far but keep a memory of the work. Use it mid-feature when I'm near the limit and need to continue.
- /clear: wipe it all and start fresh. Use it for a new feature so the old conversation doesn't bias the new one.
- /context: shows the size, which categories take the most space, and a picture of the breakdown.
Things I want remembered across sessions go in CLAUDE.md.

Saving space
- Be specific. A vague prompt costs more in the end, because Claude has to explore and reason on its own.
- Manage MCP servers. A connected server loads only its tool names and instructions by default, and the full details load when a tool is needed. Each one still takes some room, so turn off servers unrelated to the project.
- Use subagents. They have a separate context window and return only a summary, like "where are the authentication endpoints?".

Try it: in a long session run /context, find the biggest item, then /compact (same feature) or /clear (new one), and run /context again.

For Roxan

Roxan loads a lot of skills. The same idea applies: keep skill descriptions short and specific so choosing between them doesn't eat the context, and let subagents do lookups that only need a summary back.
